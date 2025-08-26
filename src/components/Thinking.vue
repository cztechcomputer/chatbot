<template>
  <div class="flex items-center gap-2">
    <div class="flex space-x-1">
      <div 
        v-for="i in 3" 
        :key="i"
        class="size-2 rounded-full bg-primary/60 animate-bounce"
        :style="{ animationDelay: `${(i - 1) * 0.15}s` }"
      ></div>
    </div>
    <span class="text-sm text-gray-600 dark:text-gray-400 font-medium">AI is thinking...</span>
  </div>
</template>

<script setup lang="ts">
// No props needed
</script>

<style scoped>
@keyframes bounce {
  0%, 80%, 100% {
    transform: scale(0);
    opacity: 0.5;
  }
  40% {
    transform: scale(1);
    opacity: 1;
  }
}

.animate-bounce {
  animation: bounce 1.4s ease-in-out infinite both;
}
</style>
