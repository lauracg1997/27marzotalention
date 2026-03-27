<template>
  <router-view />
</template>

<script setup lang="ts">
import { watch } from 'vue';
import { useAppState } from '@/store/appState';

const { state } = useAppState();

watch(() => state.isDarkMode, (isDark) => {
  if (isDark) {
    document.documentElement.classList.add('dark');
  } else {
    document.documentElement.classList.remove('dark');
  }
}, { immediate: true });
// Main entry point using Vue Router
</script>
