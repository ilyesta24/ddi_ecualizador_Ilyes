<template>
  <div class="audio-player-wrapper">
    <!-- Equalizer Section -->
    <div class="equalizer-wrapper">
      <div class="equalizer-panel">
        <div class="texture-overlay"></div>
        
        <!-- VU Meter que reacciona al audio real -->
        <div class="vumeter" v-if="isOn">
          <div class="vumeter-bar" :style="{ width: vuMeterWidth + '%' }"></div>
        </div>
        
        <div class="sliders-container" :class="{ disabled: !isOn }">
          <EqualizerSlider
            v-for="(freq, index) in frequencies"
            :key="freq"
            :frequency="freq"
            v-model="equalizerValues[index]"
            :disabled="!isOn"
          />
        </div>
        <PowerButton :isOn="isOn" @toggle="togglePower" />
        <div class="side-indicators">
          <div class="indicator"></div>
          <div class="indicator"></div>
        </div>
      </div>
    </div>

    <!-- Cassette Tape Player -->
    <div class="cassette-player">
      <div class="cassette-body">
        <!-- Audio Controls -->
        <div class="audio-controls">
          <input 
            type="file" 
            ref="fileInput" 
            accept="audio/*" 
            @change="handleFileUpload" 
            class="file-input"
            :disabled="!isOn"
          />
          <button class="file-btn" @click="$refs.fileInput.click()" :disabled="!isOn">
            <svg width="20" height="20" viewBox="0 0 24 24">
              <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8l-6-6zm4 18H6V4h7v5h5v11zm-9-9l4 4H9v-4zm0 6h6v-2H9v2z"/>
            </svg>
            Cargar Audio
          </button>
          
          <div class="volume-control">
            <svg width="16" height="16" viewBox="0 0 24 24">
              <path d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1.02-3.29-2.5-4.03v8.05c1.48-.73 2.5-2.25 2.5-4.02zM14 3.23v2.06c2.89.86 5 3.54 5 6.71s-2.11 5.85-5 6.71v2.06c4.01-.91 7-4.49 7-8.77s-2.99-7.86-7-8.77z"/>
            </svg>
            <input 
              type="range" 
              v-model="volume" 
              min="0" 
              max="100" 
              step="1"
              :disabled="!isOn"
              class="volume-slider"
            />
            <span class="volume-value">{{ volume }}%</span>
          </div>
        </div>

        <!-- Cassette Window -->
        <div class="cassette-window">
          <div class="reel reel-left" :class="{ spinning: isPlaying && isOn }">
            <div class="reel-hub"></div>
            <div class="reel-teeth"></div>
          </div>
          <div class="tape" :style="{ left: tapePosition + '%' }"></div>
          <div class="reel reel-right" :class="{ spinning: isPlaying && isOn, reverse: isPlaying && isOn }">
            <div class="reel-hub"></div>
            <div class="reel-teeth"></div>
          </div>
          <div class="window-frame"></div>
        </div>

        <!-- Playback Controls -->
        <div class="playback-controls">
          <button class="control-btn" @click="rewind" :disabled="!isOn || !currentAudio">
            <svg width="20" height="20" viewBox="0 0 24 24">
              <path d="M11 18V6l-8.5 6 8.5 6zm.5-6l8.5 6V6l-8.5 6z"/>
            </svg>
          </button>
          
          <button class="control-btn play-btn" @click="togglePlay" :disabled="!isOn || !currentAudio">
            <svg v-if="!isPlaying" width="24" height="24" viewBox="0 0 24 24">
              <path d="M8 5v14l11-7z"/>
            </svg>
            <svg v-else width="24" height="24" viewBox="0 0 24 24">
              <path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/>
            </svg>
          </button>
          
          <button class="control-btn" @click="fastForward" :disabled="!isOn || !currentAudio">
            <svg width="20" height="20" viewBox="0 0 24 24">
              <path d="M4 18l8.5-6L4 6v12zm9-12v12l8.5-6L13 6z"/>
            </svg>
          </button>
        </div>

        <!-- Progress Bar -->
        <div class="progress-container">
          <div class="progress-bar" @click="seekAudio">
            <div class="progress-fill" :style="{ width: progress + '%' }"></div>
            <div class="progress-handle" :style="{ left: progress + '%' }"></div>
          </div>
        </div>

        <!-- Status Display -->
        <div class="status-display">
          <div class="time-display">
            <span>{{ formatTime(currentTime) }}</span>
            <span class="time-separator">/</span>
            <span>{{ formatTime(duration) }}</span>
          </div>
          <div class="track-info">
            <span v-if="currentTrackName" class="track-name">{{ currentTrackName }}</span>
            <span v-else class="track-name">No hay audio cargado</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Elemento de Audio HTML5 oculto -->
    <audio 
      ref="audioElement" 
      @timeupdate="updateProgress" 
      @loadedmetadata="updateDuration"
      @ended="onAudioEnded"
      @canplay="onAudioReady"
    ></audio>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import EqualizerSlider from './components/EqualizerSlider.vue'
import PowerButton from './components/PowerButton.vue'

// Tu código original del ecualizador
const frequencies = ['32', '64', '125', '250', '500', '1k', '2k', '4k', '8k', '16k']
const equalizerValues = ref([67, 87, 134, 115, 106, 96, 106, 96, 87, 144])
const isOn = ref(true)

// Variables para el audio
const audioElement = ref(null)
const isPlaying = ref(false)
const currentTime = ref(0)
const duration = ref(0)
const progress = ref(0)
const volume = ref(70)
const currentTrackName = ref('')
const currentAudio = ref(null)
const vuMeterWidth = ref(0)

let audioContext = null
let analyser = null
let source = null
let animationFrame = null

// Inicializar Audio Context
const initAudioContext = () => {
  if (!audioContext) {
    audioContext = new (window.AudioContext || window.webkitAudioContext)()
    analyser = audioContext.createAnalyser()
    analyser.fftSize = 256
  }
}

// Configurar ecualizador básico (simulado)
const setupEqualizer = () => {
  if (!audioContext || !source) return
  
  // Para un ecualizador real necesitaríamos crear filtros biquad
  // Por simplicidad, solo ajustamos el volumen general basado en valores promedio
  const avgValue = equalizerValues.value.reduce((a, b) => a + b, 0) / equalizerValues.value.length
  const gain = avgValue / 100 // Normalizar a 0-1
  audioContext.resume().then(() => {
    if (audioElement.value) {
      audioElement.value.volume = (volume.value / 100) * gain
    }
  })
}

// Toggle power
const togglePower = () => {
  isOn.value = !isOn.value
  if (!isOn.value) {
    pauseAudio()
    stopVUMeter()
  } else if (audioContext && audioContext.state === 'suspended') {
    audioContext.resume()
    if (isPlaying.value) {
      startVUMeter()
    }
  }
}

// Cargar archivo de audio
const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (!file) return
  
  currentTrackName.value = file.name
  const objectUrl = URL.createObjectURL(file)
  currentAudio.value = objectUrl
  
  if (audioElement.value) {
    audioElement.value.src = objectUrl
    audioElement.value.load()
  }
}

// Control de reproducción
const togglePlay = () => {
  if (!audioElement.value || !currentAudio.value) return
  
  if (isPlaying.value) {
    pauseAudio()
  } else {
    playAudio()
  }
}

const playAudio = () => {
  if (!audioContext) initAudioContext()
  
  audioContext.resume().then(() => {
    audioElement.value.play()
    isPlaying.value = true
    connectAudioNodes()
    startVUMeter()
  }).catch(error => {
    console.error('Error al reproducir:', error)
  })
}

const pauseAudio = () => {
  if (audioElement.value) {
    audioElement.value.pause()
    isPlaying.value = false
    stopVUMeter()
  }
}

// Conectar nodos de audio para el VU meter
const connectAudioNodes = () => {
  if (!audioContext || !source) {
    source = audioContext.createMediaElementSource(audioElement.value)
    source.connect(analyser)
    analyser.connect(audioContext.destination)
  }
}

// VU Meter en tiempo real
const startVUMeter = () => {
  if (!analyser) return
  
  const updateVU = () => {
    if (!isPlaying.value || !isOn.value) return
    
    const dataArray = new Uint8Array(analyser.frequencyBinCount)
    analyser.getByteFrequencyData(dataArray)
    
    // Calcular promedio de frecuencias
    const average = dataArray.reduce((a, b) => a + b, 0) / dataArray.length
    vuMeterWidth.value = Math.min((average / 255) * 100, 100)
    
    animationFrame = requestAnimationFrame(updateVU)
  }
  
  updateVU()
}

const stopVUMeter = () => {
  if (animationFrame) {
    cancelAnimationFrame(animationFrame)
    vuMeterWidth.value = 0
  }
}

// Control de progreso
const updateProgress = () => {
  if (audioElement.value) {
    currentTime.value = audioElement.value.currentTime
    duration.value = audioElement.value.duration || 0
    progress.value = duration.value ? (currentTime.value / duration.value) * 100 : 0
    tapePosition.value = progress.value
  }
}

const updateDuration = () => {
  if (audioElement.value) {
    duration.value = audioElement.value.duration
  }
}

// Buscar en el audio
const seekAudio = (event) => {
  if (!audioElement.value || !duration.value) return
  
  const progressBar = event.currentTarget
  const clickPosition = event.offsetX
  const barWidth = progressBar.clientWidth
  const seekTime = (clickPosition / barWidth) * duration.value
  
  audioElement.value.currentTime = seekTime
  currentTime.value = seekTime
}

// Rebobinar y avance rápido
const rewind = () => {
  if (audioElement.value) {
    audioElement.value.currentTime = Math.max(0, audioElement.value.currentTime - 10)
  }
}

const fastForward = () => {
  if (audioElement.value && duration.value) {
    audioElement.value.currentTime = Math.min(duration.value, audioElement.value.currentTime + 10)
  }
}

// Event handlers
const onAudioEnded = () => {
  isPlaying.value = false
  stopVUMeter()
  currentTime.value = 0
  progress.value = 0
}

const onAudioReady = () => {
  console.log('Audio listo para reproducir')
}

// Formatear tiempo
const formatTime = (seconds) => {
  if (!seconds || isNaN(seconds)) return '00:00'
  
  const mins = Math.floor(seconds / 60)
  const secs = Math.floor(seconds % 60)
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}

// Watchers
watch(volume, (newVolume) => {
  if (audioElement.value) {
    audioElement.value.volume = newVolume / 100
  }
})

watch(equalizerValues, () => {
  if (isPlaying.value) {
    setupEqualizer()
  }
}, { deep: true })

watch(isOn, (newValue) => {
  if (!newValue) {
    pauseAudio()
  }
})

// Lifecycle
onMounted(() => {
  initAudioContext()
})

onUnmounted(() => {
  stopVUMeter()
  if (audioContext) {
    audioContext.close()
  }
  if (currentAudio.value) {
    URL.revokeObjectURL(currentAudio.value)
  }
})
</script>

<style>
/* Tus estilos originales del ecualizador SIN CAMBIOS */
.equalizer-wrapper {
  background: #363b45;
  padding: 16px;
  border-radius: 16px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.5);
}

.equalizer-panel {
  position: relative;
  background: linear-gradient(180deg, #c8ccd4 0%, #b8bcc4 100%);
  border-radius: 12px;
  padding: 32px;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.1), 0 1px 0 rgba(255,255,255,0.1);
}

.texture-overlay {
  position: absolute;
  inset: 0;
  border-radius: 12px;
  opacity: 0.3;
  pointer-events: none;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%' height='100%' filter='url(%23noise)'/%3E%3C/svg%3E");
}

.sliders-container {
  display: flex;
  gap: 24px;
  transition: opacity 0.3s;
}

.sliders-container.disabled {
  opacity: 0.5;
}

.side-indicators {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.indicator {
  width: 4px;
  height: 16px;
  background: rgba(100,100,100,0.3);
  border-radius: 9999px;
}

/* VU Meter */
.vumeter {
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 80%;
  height: 6px;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 3px;
  overflow: hidden;
}

.vumeter-bar {
  height: 100%;
  background: linear-gradient(90deg, #4CAF50, #FFEB3B, #F44336);
  border-radius: 3px;
  transition: width 0.1s ease-out;
}

/* Nuevos estilos para la pletina con audio */
.audio-player-wrapper {
  display: flex;
  flex-direction: column;
  gap: 20px;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.cassette-player {
  background: #363b45;
  padding: 16px;
  border-radius: 16px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.5);
}

.cassette-body {
  position: relative;
  background: linear-gradient(180deg, #c8ccd4 0%, #b8bcc4 100%);
  border-radius: 12px;
  padding: 24px;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.1), 0 1px 0 rgba(255,255,255,0.1);
}

/* Audio Controls */
.audio-controls {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
  flex-wrap: wrap;
  align-items: center;
}

.file-input {
  display: none;
}

.file-btn {
  background: linear-gradient(180deg, #c8ccd4 0%, #b0b4bc 100%);
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  color: #4a5060;
  font-size: 14px;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.2s;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

.file-btn:hover:not(:disabled) {
  background: linear-gradient(180deg, #d8dce4 0%, #c0c4cc 100%);
  transform: translateY(-1px);
}

.file-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.file-btn svg {
  fill: currentColor;
}

.volume-control {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(0,0,0,0.05);
  padding: 8px 12px;
  border-radius: 6px;
  flex-grow: 1;
  min-width: 200px;
}

.volume-control svg {
  fill: #4a5060;
  flex-shrink: 0;
}

.volume-slider {
  flex-grow: 1;
  height: 4px;
  -webkit-appearance: none;
  background: #a0a4ac;
  border-radius: 2px;
  outline: none;
}

.volume-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #4a5060;
  cursor: pointer;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

.volume-slider::-moz-range-thumb {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #4a5060;
  cursor: pointer;
  border: none;
}

.volume-value {
  font-size: 12px;
  color: #4a5060;
  font-weight: 500;
  min-width: 40px;
  text-align: right;
}

/* Cassette Window */
.cassette-window {
  position: relative;
  width: 100%;
  height: 100px;
  background: #1a1a1a;
  border-radius: 8px;
  margin-bottom: 20px;
  overflow: hidden;
  border: 2px solid #2a2a2a;
}

.window-frame {
  position: absolute;
  inset: 0;
  border: 2px solid #444;
  border-radius: 6px;
  pointer-events: none;
}

.reel {
  position: absolute;
  width: 40px;
  height: 40px;
  top: 50%;
  transform: translateY(-50%);
  background: #2a2a2a;
  border-radius: 50%;
  border: 2px solid #555;
  z-index: 2;
}

.reel-left {
  left: 20px;
}

.reel-right {
  right: 20px;
}

.reel-hub {
  position: absolute;
  width: 16px;
  height: 16px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: #444;
  border-radius: 50%;
  border: 1px solid #666;
}

.reel-teeth {
  position: absolute;
  width: 100%;
  height: 100%;
  background: conic-gradient(
    transparent 0deg 30deg,
    #666 30deg 60deg,
    transparent 60deg 90deg,
    #666 90deg 120deg,
    transparent 120deg 150deg,
    #666 150deg 180deg,
    transparent 180deg 210deg,
    #666 210deg 240deg,
    transparent 240deg 270deg,
    #666 270deg 300deg,
    transparent 300deg 330deg,
    #666 330deg 360deg
  );
  border-radius: 50%;
}

.reel.spinning {
  animation: spin 4s linear infinite;
}

.reel.spinning.reverse {
  animation-direction: reverse;
}

.tape {
  position: absolute;
  width: 80px;
  height: 8px;
  top: 50%;
  transform: translateY(-50%);
  background: linear-gradient(90deg, 
    #8B4513 0%, 
    #D2691E 20%, 
    #8B4513 40%,
    #D2691E 60%,
    #8B4513 80%,
    #D2691E 100%
  );
  border-radius: 2px;
  z-index: 1;
}

/* Playback Controls */
.playback-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 24px;
  margin-bottom: 16px;
}

.control-btn {
  background: linear-gradient(180deg, #c8ccd4 0%, #b0b4bc 100%);
  border: none;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  color: #4a5060;
  transition: all 0.2s;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

.control-btn:hover:not(:disabled) {
  background: linear-gradient(180deg, #d8dce4 0%, #c0c4cc 100%);
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.3);
}

.control-btn:active:not(:disabled) {
  transform: translateY(0);
  box-shadow: 0 1px 2px rgba(0,0,0,0.2);
}

.control-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.control-btn svg {
  fill: currentColor;
}

.play-btn {
  width: 56px;
  height: 56px;
  background: linear-gradient(180deg, #ff6b6b 0%, #ff5252 100%);
  color: white;
}

.play-btn:hover:not(:disabled) {
  background: linear-gradient(180deg, #ff7b7b 0%, #ff6262 100%);
}

/* Progress Bar */
.progress-container {
  margin-bottom: 16px;
}

.progress-bar {
  position: relative;
  height: 6px;
  background: #a0a4ac;
  border-radius: 3px;
  cursor: pointer;
  overflow: hidden;
}

.progress-fill {
  position: absolute;
  height: 100%;
  background: linear-gradient(90deg, #4a90e2, #3b9eff);
  border-radius: 3px;
  transition: width 0.1s;
}

.progress-handle {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 14px;
  height: 14px;
  background: white;
  border-radius: 50%;
  box-shadow: 0 2px 4px rgba(0,0,0,0.3);
  pointer-events: none;
}

/* Status Display */
.status-display {
  display: flex;
  flex-direction: column;
  gap: 8px;
  background: rgba(0, 0, 0, 0.1);
  padding: 12px 16px;
  border-radius: 6px;
  border: 1px solid rgba(0,0,0,0.1);
}

.time-display {
  font-family: 'Courier New', monospace;
  color: #4a5060;
  font-size: 14px;
  font-weight: 500;
  display: flex;
  justify-content: center;
  align-items: center;
}

.time-separator {
  margin: 0 8px;
  color: #8a90a0;
}

.track-info {
  text-align: center;
}

.track-name {
  font-size: 14px;
  color: #4a5060;
  font-weight: 500;
  display: block;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

@keyframes spin {
  from {
    transform: translateY(-50%) rotate(0deg);
  }
  to {
    transform: translateY(-50%) rotate(360deg);
  }
}
</style>