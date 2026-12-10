<script setup>
import { onMounted, onUnmounted, watch, useTemplateRef, inject, ref, computed } from 'vue'
import { storeToRefs } from 'pinia'
import { useRouter } from 'vue-router'
import usePlaylistStore from '@/stores/playlist'
import useCoversStore from '@/stores/covers'
import useCacheStore from '@/stores/cache'
import useCollectionStore from '@/stores/collection'
import useClientLogStore from '@/stores/clientLog'
import { useStreamedAudio } from '@/composables/useStreamedAudio'
import { useCacheFeeder } from '@/composables/useCacheFeeder'
import logger from '@/plugins/logger'
import { saveBlob } from '@/composables/saveBlob'
import { playerMetaOf } from '@/composables/songUtils'

const API = inject('API');
const router = useRouter();

// store init
const playlistStore = usePlaylistStore();
const coversStore = useCoversStore();
const cacheStore = useCacheStore();
const collectionStore = useCollectionStore();
const clientLogStore = useClientLogStore();

// streamed audio (MSE, chunks pulled via the cache feeder)
const streamer = useStreamedAudio();
// feeder: used here to prefetch the next song in background (warm the IDB cache)
// and to refresh the cache TTL of the song being played (touchSong)
const feeder = useCacheFeeder();

let coverObjectURL = null;

// prefetch del brano successivo: se fallisce (rete assente oltre i retry del feeder)
// si riprova ogni PREFETCH_RETRY_MS finché il brano corrente non cambia
const PREFETCH_RETRY_MS = 30000;
let prefetchReadyIndex = -1; // brano che ha già emesso 'canplay': da lì il prefetch del successivo può partire
let prefetchToken = 0; // un nuovo giro di prefetch fa uscire quello precedente
// gapless: indice del brano in cui la riproduzione è appena entrata da sola (brano accodato
// dallo streamer sullo stesso MediaSource): il watch su songIndex non deve ricaricarlo
let gaplessIndex = -1;

// refs
const audioElement = useTemplateRef('audioElement');
const playerBar = useTemplateRef('playerBar'); // Toolbar del player (fixed in basso)
const { songIndex, isPlaying, currentSongDuration: songDuration, currentSong } = storeToRefs(playlistStore);
const volumeValue = ref(100); // volume slider/ 
const muted = ref(false); // mute button
const songCurrentTime = ref(0); // song time from audioelement updates
const sliderTime = ref(0); // time slider
const manualSeek = ref(false); // active while manual seeking on time slider
const showRemaining = ref(false); // toggle elapsed ↔ remaining
const buffering = ref(false); // true while initial load or mid-playback stall
const WAITING_SPINNER_MS = 300; // stall più brevi di così non mostrano lo spinner

// punto di ascolto in localStorage (ripreso dopo refresh / chiusura dell'app):
// durante la riproduzione si salva ogni POSITION_SAVE_SECS di brano, in pausa il punto esatto
const POSITION_SAVE_SECS = 5;
let lastSavedTime = -1;
function savePosition(time) {
  if (songIndex.value < 0) { return; }
  lastSavedTime = time;
  playlistStore.savePosition(playlistStore.songId, time);
}

// playback rate: stato locale per sessione (nessun dato da salvare). La proprietà nativa
// HTMLMediaElement.playbackRate funziona anche con MSE; defaultPlaybackRate fa sì che la
// velocità scelta sopravviva al load() del brano successivo (la spec resetta playbackRate
// a defaultPlaybackRate a ogni nuovo caricamento)
const RATE_MIN = 0.5;
const RATE_MAX = 2.0;
const RATE_STEP = 0.05;
const playbackRate = ref(1);
const showTools = ref(false); // riga strumenti (rate, e in futuro bookmark) a scomparsa

// player ridotto (solo mobile, vedi CSS): nasconde la riga home/tempo/volume e lo slider.
// Salvato in localStorage come lo shuffle; di default è ridotto (espanso solo se scelto)
const COMPACT_KEY = 'playerCompact';
const compact = ref(localStorage.getItem(COMPACT_KEY) !== '0');
function toggleCompact() {
  compact.value = !compact.value;
  localStorage.setItem(COMPACT_KEY, compact.value ? '1' : '0');
}
const rateText = computed(() => `${playbackRate.value.toFixed(2)}×`); // 2 decimali: passo da 0.05
// arrotonda al multiplo di RATE_STEP (0.05): evita derive float tipo 1.1500000000000001
function clampRate(r) {
  return Math.min(RATE_MAX, Math.max(RATE_MIN, Math.round(r / RATE_STEP) * RATE_STEP));
}
function decRate() { playbackRate.value = clampRate(playbackRate.value - RATE_STEP); }
function incRate() { playbackRate.value = clampRate(playbackRate.value + RATE_STEP); }
function resetRate() { playbackRate.value = 1; }

// download dell'mp3 del brano corrente (file intero dal server, tag ID3 quelli su disco)
const downloading = ref(false);
async function downloadSong() {
  const song = currentSong.value;
  if (!song?.song_id || downloading.value) {
    return;
  }
  downloading.value = true;
  try {
    const blob = await API.getBlob('/download/song', { id: song.song_id });
    if (blob) {
      // nome "artista - titolo.mp3", senza i caratteri vietati nei nomi file
      const name = `${song.artist} - ${song.title}`.replace(/[\\/:*?"<>|]/g, '_');
      saveBlob(blob, `${name}.mp3`);
    }
  } finally {
    downloading.value = false;
  }
}

// loop A-B (solo sessione, si azzera cambiando brano): A = inizio, B = fine. Premendo B
// si salta subito ad A e il loop parte. Il salto B→A lo fa un timer ricalcolato a ogni
// timeupdate (preciso, e i timer non vengono rallentati nelle pagine che riproducono audio,
// anche in background / car-player); requestAnimationFrame invece si ferma a schermo spento
const loopA = ref(null); // secondi, null = non impostato
const loopB = ref(null);
const loopActive = computed(() => loopA.value !== null && loopB.value !== null);
// A e B sono tempi della timeline dell'elemento audio (come currentTime): con il gapless il
// brano può non iniziare da 0, quindi l'etichetta li mostra relativi all'inizio del brano
const loopText = computed(() => {
  if (!loopActive.value) {
    return '';
  }
  const base = streamer.songBase.value;
  return `${secsToTime(loopA.value - base)}–${secsToTime(loopB.value - base)}`;
});
// oltre questa durata il loop funziona lo stesso, ma senza tenere tutto nel buffer MSE
// (rischio QuotaExceededError): il salto B→A ricarica i dati, con una breve pausa
const LOOP_KEEP_MAX_SECS = 180;
let loopTimer = null;

function setLoopA() {
  const t = audioElement.value.currentTime;
  loopA.value = t;
  if (loopB.value !== null && loopB.value <= t) {
    loopB.value = null; // B prima del nuovo A: non ha più senso
  }
  updateLoop();
}

function setLoopB() {
  const t = audioElement.value.currentTime;
  const a = loopA.value ?? streamer.songBase.value; // B senza A: loop dall'inizio del brano
  if (t <= a) {
    return;
  }
  loopA.value = a;
  loopB.value = t;
  updateLoop();
  audioElement.value.currentTime = a; // il loop parte subito
}

function clearLoop() {
  loopA.value = null;
  loopB.value = null;
  updateLoop();
}

// da chiamare a ogni cambio di A/B: buffer da tenere nello streamer + timer del salto
function updateLoop() {
  const keep = loopActive.value && (loopB.value - loopA.value) <= LOOP_KEEP_MAX_SECS;
  streamer.setKeepFrom(keep ? loopA.value : null);
  scheduleLoopJump();
}

function scheduleLoopJump() {
  clearTimeout(loopTimer);
  loopTimer = null;
  const el = audioElement.value;
  if (!loopActive.value || !el || el.paused) {
    return;
  }
  const t = el.currentTime;
  if (t > loopB.value + 0.5) {
    return; // l'utente è andato oltre B con un seek: il loop non lo riporta indietro
  }
  const ms = Math.max(0, ((loopB.value - t) / el.playbackRate) * 1000);
  loopTimer = setTimeout(() => {
    if (loopActive.value && el.currentTime >= loopB.value - 0.02) {
      el.currentTime = loopA.value;
    }
    else {
      scheduleLoopJump(); // non ancora a B (es. buffering): ricalcola
    }
  }, ms);
}

// log diagnostico su DB (tabella logs, "CLIENT player:<evento>"): ogni evento porta lo
// stato del player e della pagina, per ricostruire i cambi brano in background
function trace(event, extra) {
  const el = audioElement.value;
  clientLogStore.log(`player:${event}`, {
    visibility: document.visibilityState,
    songIndex: songIndex.value,
    song_id: playlistStore.songId,
    isPlaying: isPlaying.value,
    paused: el?.paused,
    currentTime: el ? Math.round(el.currentTime * 100) / 100 : null,
    songBase: Math.round(streamer.songBase.value * 100) / 100,
    readyState: el?.readyState,
    ...extra,
  });
}

// formatting utils
function padTime(time) {
  return (time<10) ? `0${time}`:`${time}`
}
function secsToTime(secs) {
  if (!secs) return '00:00';
  // parse hh mm ss
  const hh = Math.floor(secs/3600);
  const mmss = secs%3600;
  const mm = Math.floor(mmss / 60);
  const ss = Math.floor(mmss % 60);
  if (hh>0) {
    return `${padTime(hh)}:${padTime(mm)}:${padTime(ss)}`;
  }
  else {
    return `${padTime(mm)}:${padTime(ss)}`;
  }
};

// con il gapless più brani stanno sulla stessa timeline dell'elemento audio:
// il tempo del brano è currentTime meno l'inizio del brano (streamer.songBase).
// Limitato a [0, durata]: la fine reale del brano sulla timeline (inizio del brano accodato)
// può superare di poco la durata dichiarata, e nel tick del passaggio gapless questo
// listener gira prima di quello dello streamer (songBase ancora del brano vecchio):
// senza limite il tempo residuo diventava negativo ("-0-1:0-1")
function songTime() {
  const t = Math.max(0, (audioElement.value.currentTime || 0) - streamer.songBase.value);
  if (songDuration.value > 0) {
    return Math.min(t, songDuration.value);
  }
  return t;
}
// seek dentro il brano in riproduzione; arrivare alla fine (slider in fondo, +15s oltre
// la durata) = passare al brano successivo, invece di un seek oltre i dati del brano
function seekSong(seconds) {
  if (songDuration.value > 0 && seconds >= songDuration.value) {
    playlistStore.gotoNext();
    return;
  }
  audioElement.value.currentTime = streamer.songBase.value + Math.max(0, seconds);
}

// gapless: lo streamer ha appeso tutto il brano `key` e chiede il successivo da accodare
// (il successivo segue l'ordine di riproduzione dello store: con lo shuffle non è key + 1)
function queueNext(key) {
  const nextKey = playlistStore.nextIndex(key);
  const next = playlistStore.playList[nextKey];
  if (!next?.song_id) {
    return null;
  }
  trace('queue-next', { next_song_id: next.song_id });
  return { key: nextKey, songId: next.song_id, meta: playerMetaOf(next) };
}

// gapless: la riproduzione è entrata nel brano accodato. Se nel frattempo la playlist è
// cambiata (il brano `key` non è più quello accodato, o lo shuffle ha cambiato il
// successivo) si passa al successivo da capo
function onGaplessChange(key, songId) {
  const expected = playlistStore.nextIndex(songIndex.value);
  if (key !== expected || playlistStore.playList[key]?.song_id !== songId) {
    trace('gapless-mismatch', { key, queued_song_id: songId });
    playlistStore.gotoNext();
    return;
  }
  gaplessIndex = key;
  songIndex.value = key;
}

// computed
const songTimeText = computed(() => {
  if (songDuration.value > 0) {
    if (showRemaining.value) {
      const remaining = songDuration.value - songCurrentTime.value;
      return `-${secsToTime(remaining)} / ${secsToTime(songDuration.value)}`;
    }
    return `${secsToTime(songCurrentTime.value)} / ${secsToTime(songDuration.value)}`;
  }
  if (songCurrentTime.value > 0) {
    return `${secsToTime(songCurrentTime.value)} / -`;
  }
  return '- / -';
});

// audioelement player utils
const music = {
  play: function() {
    audioElement.value.play().catch(err => {
      logger.log('audioplayer: play() rejected', err);
      trace('play-rejected', { name: err?.name, message: err?.message });
      // AbortError = play() interrotto dal load di un altro brano (skip rapido): l'intento
      // dell'utente resta "play", azzerarlo lascerebbe in pausa il brano successivo
      if (err?.name === 'AbortError') { return; }
      isPlaying.value = false;
    });
  },
  pause: function() {
    audioElement.value.pause();
  },
  stop: function() {
    audioElement.value.pause();
    audioElement.value.currentTime = 0;
    streamer.stop();
    audioElement.value.src = "";
    audioElement.value.removeAttribute('src');
  },
}

// altezza reale del player → variabile CSS --player-height, usata da App.vue come
// padding-bottom delle pagine: il player è fixed e la sua altezza cambia (riga strumenti
// aperta/chiusa, mobile su due righe, player nascosto senza brani → 0)
let playerResizeObserver = null;
function watchPlayerHeight() {
  const el = playerBar.value?.$el;
  if (!el) { return; }
  playerResizeObserver = new ResizeObserver(() => {
    document.documentElement.style.setProperty('--player-height', `${el.offsetHeight}px`);
  });
  playerResizeObserver.observe(el);
}
onUnmounted(() => {
  if (playerResizeObserver) {
    playerResizeObserver.disconnect();
    playerResizeObserver = null;
  }
});

// init audioelement events
onMounted(() => {
  // pulizia dei chunk scaduti: dallo store cache (non da idxDB diretto), così anche le
  // icone "in cache" della pagina album si aggiornano
  cacheStore.sweep().catch((err) => logger.error('audioplayer: cache sweep failed', err));
  watchPlayerHeight();

  audioElement.value.onended = (event) => {
      trace('ended');
      isPlaying.value = true; // ended != stopped: user intent remains "play" (es: gotoNext)
      playlistStore.gotoNext();
  }

  if ('mediaSession' in navigator) {
    navigator.mediaSession.setActionHandler('play',          () => { trace('session-play');  isPlaying.value = true;  music.play(); });
    navigator.mediaSession.setActionHandler('pause',         () => { trace('session-pause'); isPlaying.value = false; music.pause(); });
    navigator.mediaSession.setActionHandler('nexttrack',     () => playlistStore.gotoNext());
    navigator.mediaSession.setActionHandler('previoustrack', () => playlistStore.gotoPrev());
  }

  // resume only if user intent is "play" (isPlaying): a pause from the Android
  // notification must not be overridden when the app comes back to foreground
  document.addEventListener('visibilitychange', () => {
    trace('visibilitychange');
    if (!document.hidden && isPlaying.value && audioElement.value.paused) {
      music.play();
    }
  });

  audioElement.value.onerror = (event) => {
      logger.log('audioplayer:  Error: ' + audioElement.value.error.code);
      logger.log('audioplayer:  Error: ' + audioElement.value.error.message);
      logger.log('audioplayer:  Error evt: ' + event.currentTarget.error.code);
      logger.log('audioplayer:  Error evt: ' + event.currentTarget.error.message);
      trace('error', { code: audioElement.value.error?.code, message: audioElement.value.error?.message });
      buffering.value = false;
      isPlaying.value = false;
      music.stop();
  };

  // un 'waiting' breve (salto del loop A-B, piccoli seek dentro il buffered) faceva
  // lampeggiare lo spinner al posto del pulsante pausa: lo si mostra solo se dopo
  // WAITING_SPINNER_MS l'audio è ancora senza dati (readyState < HAVE_FUTURE_DATA)
  let waitingTimer = null;
  audioElement.value.addEventListener('waiting', () => {
    trace('waiting');
    clearTimeout(waitingTimer);
    waitingTimer = setTimeout(() => {
      if (audioElement.value.readyState < HTMLMediaElement.HAVE_FUTURE_DATA) {
        buffering.value = true;
      }
    }, WAITING_SPINNER_MS);
  });
  audioElement.value.addEventListener('playing', () => {
    trace('playing');
    clearTimeout(waitingTimer);
    buffering.value = false;
  });

  // sync isPlaying with the real audio element state (handles phone calls, system interruptions)
  // and keep the media session playbackState aligned (Android notification play/pause icon)
  audioElement.value.addEventListener('play',  () => {
    trace('play');
    isPlaying.value = true;
    if ('mediaSession' in navigator) { navigator.mediaSession.playbackState = 'playing'; }
    scheduleLoopJump();
  });
  audioElement.value.addEventListener('pause', () => {
    trace('pause');
    isPlaying.value = false;
    savePosition(songTime());
    if ('mediaSession' in navigator) { navigator.mediaSession.playbackState = 'paused'; }
    scheduleLoopJump(); // in pausa: cancella il timer del loop
  });
  // loop A-B: ricalcola il salto dopo un seek e se cambia la velocità
  audioElement.value.addEventListener('seeked', scheduleLoopJump);
  // seek a player fermo: nessun timeupdate di riproduzione lo salverebbe
  audioElement.value.addEventListener('seeked', () => {
    if (audioElement.value.paused) { savePosition(songTime()); }
  });
  audioElement.value.addEventListener('canplay', () => { trace('canplay'); });
  audioElement.value.addEventListener('ratechange', scheduleLoopJump);

  audioElement.value.addEventListener('timeupdate', function() {
    const val = songTime();
    songCurrentTime.value = val;
    if (!audioElement.value.paused && Math.abs(val - lastSavedTime) >= POSITION_SAVE_SECS) {
      savePosition(val);
    }
    // updates the slider when not dragging
    if (manualSeek.value === false) {
      sliderTime.value = val;
    }
    // loop A-B: il timer del salto si ricalcola sul tempo aggiornato
    if (loopActive.value) {
      scheduleLoopJump();
    }
    // progress bar in the Android notification
    if ('mediaSession' in navigator && songDuration.value > 0) {
      try {
        navigator.mediaSession.setPositionState({
          duration: songDuration.value,
          position: Math.min(val, songDuration.value), // position > duration throws
          playbackRate: audioElement.value.playbackRate,
        });
      }
      catch (_) { /* ignore */ }
    }
  })
})

// media session metadata (Android notification): set text right away, then
// add the artwork when the cover arrives (coversStore.get may hit the network)
async function updateMediaSession(song, val) {
  if (!('mediaSession' in navigator)) { return; }
  navigator.mediaSession.metadata = new MediaMetadata({
    title: song.title,
    artist: song.artist,
    album: song.album,
  });
  let blob = null;
  try {
    blob = await coversStore.get(song.album_id);
  }
  catch (err) {
    logger.log('audioplayer: cover for media session failed', err);
  }
  // bail if songIndex changed while fetching the cover (user skipped song)
  if (songIndex.value !== val || !blob) { return; }
  coverObjectURL = URL.createObjectURL(blob);
  navigator.mediaSession.metadata = new MediaMetadata({
    title: song.title,
    artist: song.artist,
    album: song.album,
    artwork: [{ src: coverObjectURL, type: blob.type }],
  });
}

// scarica in cache il brano dopo `val`. In background (Android, schermo spento) è ciò
// che tiene in vita la riproduzione: se al cambio brano il successivo non è già in
// IndexedDB, la pagina resta muta durante il download e il sistema può congelarla.
// I chunk già in cache non si riscaricano: un nuovo tentativo riparte da dove si era fermato
async function prefetchNext(val) {
  prefetchToken += 1;
  const token = prefetchToken;
  while (token === prefetchToken && songIndex.value === val) {
    const nextSong = playlistStore.playList[playlistStore.nextIndex(val)];
    if (!nextSong?.song_id) {
      return;
    }
    try {
      await feeder.prefetch(nextSong.song_id, playerMetaOf(nextSong));
      return;
    }
    catch (err) {
      logger.log(`audioplayer: prefetch next failed, retry in ${PREFETCH_RETRY_MS}ms`, err);
      await new Promise((resolve) => setTimeout(resolve, PREFETCH_RETRY_MS));
    }
  }
}

// watch
watch(songIndex, async (val) => {
    prefetchReadyIndex = -1; // il nuovo brano non è ancora pronto (vedi 'canplay' sotto)
    clearLoop(); // il loop A-B vale per il brano su cui è stato creato
    if (coverObjectURL) {
      URL.revokeObjectURL(coverObjectURL);
      coverObjectURL = null;
    }
    // brano già in riproduzione sullo stesso MediaSource (gapless): niente load,
    // solo l'aggiornamento di notifica, statistiche e prefetch qui sotto
    const gapless = (val === gaplessIndex);
    gaplessIndex = -1;
    lastSavedTime = -1; // brano nuovo: il primo timeupdate salva subito il punto
    // got another song to play
    if (val !== -1) {
      const shouldPlay = isPlaying.value;
      const song = playlistStore.playList[val];
      const song_id = playlistStore.songId;

      logger.log(`audioplayer: ${gapless ? 'gapless' : (shouldPlay ? 'running' : 'loading')} ${song_id}`);
      playlistStore.saveLastPlayed();
      if (!gapless) {
        buffering.value = true;
        songDuration.value = 0; // nel gapless la durata l'ha già impostata lo streamer
      }

      const playerMeta = playerMetaOf(song);

      // fire-and-forget: streamer.load below resolves near the END of the song
      // (backpressure keeps ~30s buffered ahead), so the notification must not wait for it
      updateMediaSession(song, val);

      // play = rinnovo della scadenza cache di TUTTO il brano (fire-and-forget):
      // lo streamer legge i chunk progressivamente, da solo non coprirebbe la coda
      // se il brano viene cambiato a metà
      cacheStore.touchSong(song_id).catch(() => {});

      // registra l'ascolto; la risposta (riga user_stats) porta il nuovo "played" con cui
      // si aggiorna subito la Collection ordinata per ultimo ascolto
      API.post('/stream/song', { song_id }).then((rows) => {
        const played = rows?.[0]?.played;
        if (played) {
          collectionStore.markPlayed(song.album_id, played);
        }
      });

      if (gapless) {
        trace('gapless');
        // nessun 'canplay' arriverà per questo brano: il prefetch del successivo parte subito
        prefetchReadyIndex = val;
        prefetchNext(val);
        return;
      }
      // start playing as soon as the browser has enough data buffered (before full load)
      // so trimBuffer can work during the loading phase and prevent MSE quota overflow
      const earlyPlay = () => { buffering.value = false; if (isPlaying.value) { music.play(); } };
      audioElement.value.addEventListener('canplay', earlyPlay, { once: true });

      // warm the cache for the next track as soon as this one can play: waiting for
      // streamer.load() would start the prefetch only near the END of the current song
      // (backpressure), leaving the next track cold for most of the playback
      const onCanPlayPrefetch = () => {
        // bail if songIndex changed meanwhile (user skipped song)
        if (songIndex.value !== val) { return; }
        prefetchReadyIndex = val;
        prefetchNext(val);
      };
      audioElement.value.addEventListener('canplay', onCanPlayPrefetch, { once: true });

      // brano ripristinato dopo refresh / riapertura: si porta al punto salvato appena lo
      // streamer conosce la durata (chunk 1 appeso, durata impostata anche nel MediaSource,
      // senza la quale il browser limiterebbe il seek ai dati già appesi)
      const resumeAt = playlistStore.takeResume(song_id);
      if (resumeAt > 0) {
        const stopResume = watch(songDuration, (duration) => {
          if (duration <= 0) { return; }
          stopResume();
          if (songIndex.value === val && resumeAt < duration - 1) {
            trace('resume', { resumeAt });
            seekSong(resumeAt);
          }
        });
      }

      trace('load-start', { shouldPlay });
      await streamer.load(audioElement.value, song_id, playerMeta, { key: val, getNext: queueNext, onSongChange: onGaplessChange });
      trace('load-end', { loadedIndex: val });

      audioElement.value.removeEventListener('canplay', earlyPlay);
      // bail if songIndex changed while loading (user skipped song)
      if (songIndex.value !== val) { return; }

      if (shouldPlay) {
        music.play();
      }
    }
    else { // no more songs
      buffering.value = false;
      isPlaying.value = false;
      music.stop();
      songDuration.value = 0;
      songCurrentTime.value = 0;
      if ('mediaSession' in navigator) {
        navigator.mediaSession.metadata = null;
        navigator.mediaSession.playbackState = 'none';
      }
    }
})

// il brano successivo può cambiare senza cambio di brano corrente (album accodato mentre
// suona l'ultimo brano, playlist modificata, shuffle attivato/disattivato): se il corrente
// è già pronto, si riparte.
// Al cambio di songIndex non fa nulla: lì ci pensa il 'canplay' del nuovo brano.
// NB: dichiarato DOPO watch(songIndex), così nello stesso flush gira dopo il reset di prefetchReadyIndex
watch(() => playlistStore.playList[playlistStore.nextIndex(songIndex.value)]?.song_id, (nextId) => {
  if (nextId && prefetchReadyIndex === songIndex.value) {
    prefetchNext(songIndex.value);
  }
})

watch(muted, (val) => {
  audioElement.value.muted = val;
})

watch(volumeValue, (val) => {
  audioElement.value.volume = val / 100;
})

// applica la velocità all'elemento; defaultPlaybackRate così resta valida anche per il
// brano successivo (il load() resetterebbe altrimenti playbackRate a 1)
watch(playbackRate, (val) => {
  if (!audioElement.value) { return; }
  audioElement.value.playbackRate = val;
  audioElement.value.defaultPlaybackRate = val;
})

// events
// inizio trascinamento: pointerdown vale per mouse e dito (col dito mousedown non arriva).
// Solo sul pallino: un tocco sulla barra non è un trascinamento, lo Slider non emette
// slideend e il seek lo fa slideDrag
function slideStart(evt) {
  if (evt.target.getAttribute('data-pc-section') === 'handle') {
    manualSeek.value = true;
  }
}

// gesto interrotto dal sistema: niente seek, lo slider torna a seguire il brano
function slideCancel() {
  manualSeek.value = false;
}

function slideEnd(evt) {
  const newTime = sliderTime.value; // evt.value
  seekSong(newTime); // update needed by drag and drop
  manualSeek.value = false;
}

function slideDrag() {
  if (manualSeek.value === false) { // ended drag, needed to update value once more
    const newTime = sliderTime.value;
    seekSong(newTime); // update needed by single click on timebar
  }
}

function btnPlayClick() {
  if (playlistStore.hasSongs) {
      isPlaying.value = true;
      music.play();
  }
}

function btnPauseClick() {
  isPlaying.value = false;
  music.pause();
}

// play/pausa chiesti da fuori (pulsante play della pagina album)
watch(() => playlistStore.toggleRequest, () => {
  if (isPlaying.value) {
    btnPauseClick();
  }
  else {
    btnPlayClick();
  }
});

function gotoDisc() {
  router.push({ name: 'album', params: { albumid: playlistStore.albumId }});
}

function gotoNext() {
  playlistStore.gotoNext();
}

// tasto back: un tap riporta subito a inizio brano, un secondo tap ravvicinato va al
// brano precedente (la notifica Android e Android Auto vanno sempre al precedente)
const DOUBLE_TAP_MS = 400;
let lastBackTap = 0;

function gotoPrev() {
  const now = Date.now();
  if (now - lastBackTap <= DOUBLE_TAP_MS) {
    lastBackTap = 0;
    playlistStore.gotoPrev();
    return;
  }
  lastBackTap = now;
  seekSong(0);
}

function skipBack() {
  const newTime = sliderTime.value - 15;
  seekSong(newTime); // update needed by single click on timebar
}

function skipForward() {
  const newTime = sliderTime.value + 15;
  seekSong(newTime); // update needed by single click on timebar
}
</script>

<template>
  <Toolbar ref="playerBar" v-show="playlistStore.hasSongs" class="app-footer fixed bottom-0 left-0 w-full shadow-6 z-5 p-0">
    <template #start>
      <div class="player-wrap">
        <!-- song info row -->
        <div v-if="currentSong" class="song-info-row">
          <span class="song-text">
            <span class="song-artist">{{ currentSong.artist }}</span>
            <span class="song-sep"> · </span>
            <span class="song-title">{{ currentSong.title }}</span>
          </span>
          <!-- toggle riga strumenti (rate / in futuro bookmark): piccolo, fuori dalle righe
               principali, così su mobile la prima riga resta a 3 pulsanti e ci sta in larghezza -->
          <Button class="tools-toggle" icon="pi pi-sliders-h" @click="showTools = !showTools" :severity="showTools ? 'primary' : 'secondary'" rounded text aria-label="strumenti" />
          <Button class="tools-toggle compact-toggle" :icon="compact ? 'pi pi-chevron-up' : 'pi pi-chevron-down'" @click="toggleCompact" severity="secondary" rounded text :title="compact ? 'Espandi il player' : 'Riduci il player'" :aria-label="compact ? 'espandi player' : 'riduci player'" />
        </div>
        <!-- tools row: playback rate (e in futuro bookmark sul brano), sotto al titolo, a scomparsa -->
        <div v-show="showTools" class="player-tools-row">
          <!-- loop A-B: A = inizio, B = fine (premendo B il loop parte), × = toglie il loop -->
          <div class="tool-group loop-group">
            <Button class="loop-btn" label="A" @click="setLoopA" :severity="loopA !== null ? 'primary' : 'secondary'" rounded text title="Inizio loop (punto attuale)" aria-label="inizio loop" />
            <Button class="loop-btn" label="B" @click="setLoopB" :severity="loopB !== null ? 'primary' : 'secondary'" rounded text title="Fine loop (punto attuale): il loop parte" aria-label="fine loop" />
            <Button v-if="loopA !== null || loopB !== null" class="rate-btn" icon="pi pi-times" @click="clearLoop" severity="secondary" rounded text title="Togli il loop" aria-label="togli loop" />
            <span v-if="loopActive" class="loop-label">{{ loopText }}</span>
          </div>
          <!-- TODO: bookmark del brano qui -->
          <!-- download dell'mp3 del brano corrente -->
          <div class="tool-group">
            <Button class="rate-btn" icon="pi pi-download" @click="downloadSong" :loading="downloading" :disabled="!currentSong" severity="secondary" rounded text title="Scarica l'mp3" aria-label="scarica mp3" />
          </div>
          <!-- velocità: in fondo alla riga, allineata a destra -->
          <div class="tool-group rate-group">
            <Button class="rate-btn" icon="pi pi-minus" @click="decRate" :disabled="playbackRate <= RATE_MIN" severity="secondary" rounded text aria-label="rallenta" />
            <Button class="rate-label" :label="rateText" @click="resetRate" severity="secondary" rounded text title="Velocità di riproduzione (click per 1×)" aria-label="velocità normale" />
            <Button class="rate-btn" icon="pi pi-plus" @click="incRate" :disabled="playbackRate >= RATE_MAX" severity="secondary" rounded text aria-label="velocizza" />
          </div>
        </div>
        <div class="player-layout" :class="{ compact }">
          <!-- home -->
          <Button class="p-item p-home" icon="pi pi-bullseye" @click="gotoDisc" severity="secondary" rounded text aria-label="return" />
          <!-- play/pause/loading -->
          <Button v-if="buffering" class="p-item p-play" :loading="true" severity="secondary" rounded text aria-label="caricamento" />
          <Button v-else-if="isPlaying" class="p-item p-play" icon="pi pi-pause" @click="btnPauseClick" severity="primary" rounded text aria-label="pause" />
          <Button v-else class="p-item p-play" :disabled="!playlistStore.hasSongs" icon="pi pi-play" @click="btnPlayClick" severity="secondary" rounded text aria-label="play" />
          <!-- time chip -->
          <Chip v-if="currentSong" :label="songTimeText" class="p-item p-time" style="cursor:pointer" @click="showRemaining = !showRemaining" />
          <!-- prev -->
          <Button class="p-item p-prev" :disabled="!playlistStore.hasSongs" icon="pi pi-fast-backward" @click="gotoPrev" severity="secondary" rounded text aria-label="prev" />
          <!-- skip back -->
          <Button class="p-item p-skip-back" :disabled="!playlistStore.hasSongs" icon="pi pi-backward" @click="skipBack" severity="secondary" rounded text aria-label="skip-back" />
          <!-- time slider row break on mobile -->
          <div class="p-row-break"></div>
          <!-- time slider -->
          <div class="p-item p-slider-time">
            <Slider
                v-model="sliderTime"
                :min="0"
                :max="songDuration > 0 ? songDuration : 1"
                :disabled="songDuration === 0"
                @pointerdown="slideStart"
                @pointercancel="slideCancel"
                @slideend="slideEnd"
                @update:modelValue="slideDrag"
                :show-value="false"
            />
          </div>
          <!-- skip forward -->
          <Button class="p-item p-skip-fw" :disabled="!playlistStore.hasSongs" icon="pi pi-forward" @click="skipForward" severity="secondary" rounded text aria-label="next" />
          <!-- next -->
          <Button class="p-item p-next" :disabled="!playlistStore.hasSongs" icon="pi pi-fast-forward" @click="gotoNext" severity="secondary" rounded text aria-label="next" />
          <!-- volume -->
          <div class="p-item p-vol">
            <Slider v-model="volumeValue" :disabled="muted" :min="0" :max="100" :show-value="false" />
          </div>
          <!-- mute -->
          <Button v-if="muted" class="p-item p-mute" @click="muted=false" icon="pi pi-bell" severity="primary" rounded text aria-label="unmute" />
          <Button v-else        class="p-item p-mute" @click="muted=true"  icon="pi pi-bell-slash" severity="secondary" rounded text aria-label="mute" />
        </div>
      </div>
    </template>
  </Toolbar>

  <audio v-show="false" ref="audioElement" controls></audio>
</template>

<style scoped>
:deep(.p-toolbar-start) {
  flex: 1;
  min-width: 0;
}

.player-wrap {
  display: flex;
  flex-direction: column;
  width: 100%;
  min-width: 0;
}

.song-info-row {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.3rem 0.25rem 0 0.75rem;
  font-size: 0.75rem;
}

.song-text {
  flex: 1;
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  opacity: 0.75;
}

/* toggle riga strumenti: piccolo, in fondo alla riga del titolo. La specificità maggiore
   vince sul :deep(.p-button) del media query mobile (pulsanti grandi) */
.song-info-row :deep(.tools-toggle.p-button) {
  flex-shrink: 0;
  width: 1.75rem;
  height: 1.75rem;
}
.song-info-row :deep(.tools-toggle .p-button-icon) {
  font-size: 0.85rem;
}

/* riduci/espandi player: esiste solo su mobile */
.song-info-row :deep(.compact-toggle.p-button) {
  display: none;
}

.song-sep {
  opacity: 0.5;
}

.song-title {
  font-weight: 600;
}

.player-layout {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  width: 100%;
  padding: 0 0.5rem;
}

.p-slider-time {
  flex: 1;
  min-width: 0;
}

.p-vol {
  width: 80px;
}

.p-row-break {
  display: none;
}

/* tools row: playback rate (bookmark del brano in futuro), sotto al titolo */
.player-tools-row {
  display: flex;
  flex-wrap: wrap; /* velocità + loop A-B: su un telefono stretto vanno a capo */
  align-items: center;
  column-gap: 0.5rem;
  row-gap: 0.25rem;
  width: 100%;
  padding: 0.1rem 0.5rem 0;
}
.tool-group {
  display: flex;
  align-items: center;
  gap: 0.1rem;
}
/* loop a sinistra, velocità spinta a destra (anche quando va a capo su mobile) */
.rate-group {
  margin-left: auto;
}
/* label della velocità: è un Button (raggiungibile da tastiera), largo quanto il testo */
.player-tools-row :deep(.rate-label.p-button) {
  width: auto;
  min-width: 2.75rem;
  height: 2.5rem;
  padding: 0 0.25rem;
}
.player-tools-row :deep(.rate-label .p-button-label) {
  font-size: 0.85rem;
  font-weight: normal;
}
/* i pulsanti della riga strumenti restano compatti (controlli secondari),
   anche su mobile: la specificità maggiore vince sul media query globale */
.player-tools-row :deep(.rate-btn.p-button),
.player-tools-row :deep(.loop-btn.p-button) {
  width: 2.5rem;
  height: 2.5rem;
}
/* A / B: lettere al posto dell'icona, stessa misura dei pulsanti della velocità */
.player-tools-row :deep(.loop-btn .p-button-label) {
  font-size: 0.9rem;
  font-weight: bold;
}
.loop-label {
  font-size: 0.8rem;
  opacity: 0.85;
  white-space: nowrap;
}
.player-tools-row :deep(.rate-btn .p-button-icon) {
  font-size: 0.9rem;
}

/* Mobile: tre righe
   1) home · tempo · volume · mute (secondari)
   2) slider del tempo a tutta larghezza
   3) prev · indietro · play · avanti · next, grandi, distribuiti su tutta la riga
   Lo slider ha una riga sua perché coi pulsanti grandi accanto resterebbe troppo corto */
@media (max-width: 767px) {
  .player-layout {
    flex-wrap: wrap;
    justify-content: space-between;
    padding: 0.25rem 0.5rem;
    /* niente gap orizzontale: i pulsanti li distribuisce space-between, e a 360px
       un gap fisso farebbe andare a capo il "next" */
    row-gap: 0.25rem;
    column-gap: 0;
  }

  /* Riga 1 */
  .p-home       { order: 1; }
  .p-time       { order: 2; margin-left: 0.25rem; }
  .p-vol        { order: 3; width: 60px; margin: 0 0.25rem 0 auto; }
  .p-mute       { order: 4; }

  /* Riga 2: flex-basis 100% manda lo slider su una riga sua (il p-row-break non serve) */
  .p-slider-time  { order: 5; flex: 1 1 100%; padding: 0.5rem 0.75rem; }

  /* Riga 3 */
  .p-prev         { order: 6; }
  .p-skip-back    { order: 7; }
  .p-play         { order: 8; }
  .p-skip-fw      { order: 9; }
  .p-next         { order: 10; }

  /* pulsanti secondari (riga 1): misura di prima. Il prefisso .player-layout serve: con
     la sola :deep(.p-button) l'height di PrimeVue per i tondi solo-icona (stessa
     specificità, caricata dopo) vinceva → pulsanti 60x40, ovali */
  .player-layout :deep(.p-button) {
    width: 3.75rem;
    height: 3.75rem;
  }
  .player-layout :deep(.p-button .p-button-icon) {
    font-size: 1.4rem;
  }

  /* trasporto (riga 3) più grande, play ancora di più. min() con vw: su un telefono
     da 360px i 5 pulsanti stanno comunque in una riga */
  .player-layout :deep(.p-prev.p-button),
  .player-layout :deep(.p-skip-back.p-button),
  .player-layout :deep(.p-skip-fw.p-button),
  .player-layout :deep(.p-next.p-button) {
    width: min(4.25rem, 17vw);
    height: min(4.25rem, 17vw);
  }
  .player-layout :deep(.p-play.p-button) {
    width: min(4.75rem, 19vw);
    height: min(4.75rem, 19vw);
  }
  .player-layout :deep(.p-prev .p-button-icon),
  .player-layout :deep(.p-skip-back .p-button-icon),
  .player-layout :deep(.p-skip-fw .p-button-icon),
  .player-layout :deep(.p-next .p-button-icon) {
    font-size: 1.6rem;
  }
  .player-layout :deep(.p-play .p-button-icon) {
    font-size: 2rem;
  }

  .song-info-row {
    font-size: 0.9rem;
  }
  .p-time {
    font-size: 0.95rem;
  }

  /* la riga strumenti resta compatta anche col bump mobile */
  .player-tools-row :deep(.rate-btn.p-button),
  .player-tools-row :deep(.loop-btn.p-button) {
    width: 2.75rem;
    height: 2.75rem;
  }
  .player-tools-row :deep(.rate-label.p-button) {
    height: 2.75rem;
  }
  /* toggle strumenti: piccolo ma con area di tocco sufficiente */
  .song-info-row :deep(.tools-toggle.p-button) {
    width: 2.25rem;
    height: 2.25rem;
  }
  .song-info-row :deep(.compact-toggle.p-button) {
    display: inline-flex;
  }

  /* player ridotto: restano solo titolo e riga del trasporto (righe 1 e 2 nascoste) */
  .player-layout.compact .p-home,
  .player-layout.compact .p-time,
  .player-layout.compact .p-vol,
  .player-layout.compact .p-mute,
  .player-layout.compact .p-slider-time {
    display: none;
  }
}
</style>