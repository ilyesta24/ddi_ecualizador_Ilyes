<template>
  <div class="slider-wrapper">
    <div class="slider-track" ref="track" @mousedown="startDrag" @touchstart="startDrag">
      <div class="track-bg"></div>
      <div class="track-lines">
        <div class="track-line" v-for="n in 20" :key="n"></div>
      </div>
      <div class="knob" :style="{ bottom: (modelValue - 12) + 'px' }">
        <div class="knob-body">
          <div class="knob-indicator"></div>
        </div>
      </div>
    </div>
    <span class="freq-label">{{ frequency }}</span>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  frequency: String,
  modelValue: Number,
  disabled: Boolean
})

const emit = defineEmits(['update:modelValue'])

const track = ref(null)
const isDragging = ref(false)

const updateValue = (e) => {
  if (props.disabled || !track.value) return
  const rect = track.value.getBoundingClientRect()
  const clientY = e.touches ? e.touches[0].clientY : e.clientY
  const percentage = Math.max(0, Math.min(192, rect.bottom - clientY))
  emit('update:modelValue', Math.round(percentage))
}

const startDrag = (e) => {
  if (props.disabled) return
  isDragging.value = true
  updateValue(e)
  
  const onMove = (e) => {
    if (isDragging.value) updateValue(e)
  }
  
  const onEnd = () => {
    isDragging.value = false
    document.removeEventListener('mousemove', onMove)
    document.removeEventListener('mouseup', onEnd)
    document.removeEventListener('touchmove', onMove)
    document.removeEventListener('touchend', onEnd)
  }
  
  document.addEventListener('mousemove', onMove)
  document.addEventListener('mouseup', onEnd)
  document.addEventListener('touchmove', onMove)
  document.addEventListener('touchend', onEnd)
}
</script>

<style scoped>
.slider-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.slider-track {
  position: relative;
  width: 12px;
  height: 192px;
  cursor: pointer;
}

.track-bg {
  position: absolute;
  inset: 0;
  background: #2a2f3a;
  border-radius: 9999px;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.5);
}

.track-lines {
  position: absolute;
  top: 8px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: calc(100% - 16px);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.track-line {
  width: 100%;
  height: 1px;
  background: rgba(255,255,255,0.1);
}

.knob {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  width: 24px;
  height: 24px;
  transition: bottom 0.075s;
}

.knob-body {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: linear-gradient(180deg, #eaeaea 0%, #c8ccd4 50%, #b0b4bc 100%);
  box-shadow: 0 2px 8px rgba(0,0,0,0.4), inset 0 1px 0 rgba(255,255,255,0.8);
  position: relative;
}

.knob-indicator {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 16px;
  height: 2px;
  background: rgba(100,100,100,0.4);
  border-radius: 9999px;
}

.freq-label {
  font-size: 12px;
  font-weight: 500;
  color: #4a5060;
  user-select: none;
}
</style>