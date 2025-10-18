<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from "vue";

const props = defineProps({
  timestamp: {
    type: Number,
    required: true,
  },
});

console.log(props.timestamp);

const emit = defineEmits(["finished"]);

const now = ref(Date.now());
let intervalId = null;

const diffInSeconds = computed(() => {
  return Math.max(0, Math.floor((props.timestamp - now.value) / 1000));
});

const formattedCountdown = computed(() => {
  const minutes = Math.floor(diffInSeconds.value / 60);
  const seconds = diffInSeconds.value % 60;
  return `${minutes.toString().padStart(2, "0")}:${seconds
    .toString()
    .padStart(2, "0")}`;
});

const isFinished = computed(() => diffInSeconds.value <= 0);

// 🔥 Watch for when timer finishes
watch(isFinished, (finished) => {
  if (finished) {
    emit("finished");
    if (intervalId) clearInterval(intervalId); // stop interval
  }
});

onMounted(() => {
  intervalId = setInterval(() => {
    now.value = Date.now();
  }, 1000);
});

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId);
});
</script>

<template>
  <span
    class="text-[#FFFF00] text-[.9em] flex justify-center items-center font-roboto tracking-widest rounded-tr-sm rounded-br-sm shadow-sm"
  >
    {{ isNaN(timestamp) || isFinished ? "00:00" : formattedCountdown }}
  </span>
</template>
