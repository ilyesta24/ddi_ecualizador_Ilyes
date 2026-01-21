<template>
  <button class="power-button" @click="$emit('toggle')">
    <svg class="power-icon" :class="{ active: isOn }" viewBox="0 0 24 24">
      <path d="M12 2v10M18.4 6.6a9 9 0 1 1-12.8 0" stroke-linecap="round"/>
    </svg>
  </button>
</template>

<script setup>
defineProps({
  isOn: Boolean
})

defineEmits(['toggle'])
</script>

<style scoped>
.power-button {
  position: absolute;
  bottom: 16px;
  right: 16px;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  cursor: pointer;
  background: linear-gradient(180deg, #c8ccd4 0%, #b0b4bc 50%, #a0a4ac 100%);
  box-shadow: 0 2px 8px rgba(0,0,0,0.3), inset 0 1px 0 rgba(255,255,255,0.5);
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.power-button:hover {
  box-shadow: 0 2px 12px rgba(0,0,0,0.4), inset 0 1px 0 rgba(255,255,255,0.5);
}

.power-button:active {
  box-shadow: 0 1px 4px rgba(0,0,0,0.3), inset 0 2px 4px rgba(0,0,0,0.2);
}

.power-icon {
  width: 20px;
  height: 20px;
  stroke: #6a7080;
  stroke-width: 2;
  fill: none;
  transition: stroke 0.2s;
}

.power-icon.active {
  stroke: #3b9eff;
}
</style>