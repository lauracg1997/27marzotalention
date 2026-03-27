<script setup lang="ts">
import { computed } from 'vue';
import { useAppState } from '@/store/appState';

const props = withDefaults(defineProps<{
  title?: string;
  variant?: 'white' | 'blue' | 'indigo' | 'sky' | 'emerald' | 'rose' | 'amber' | 'slate' | 'theme';
}>(), {
  variant: 'white'
});

const { state } = useAppState();

const themeColors = [
  { id: 'blue', bg: 'bg-blue-50/50', border: 'border-blue-100', pattern: 'text-blue-200', circle1: 'text-blue-500', circle2: 'text-indigo-500' },
  { id: 'indigo', bg: 'bg-indigo-50/50', border: 'border-indigo-100', pattern: 'text-indigo-200', circle1: 'text-indigo-500', circle2: 'text-indigo-600' },
  { id: 'emerald', bg: 'bg-emerald-50/50', border: 'border-emerald-100', pattern: 'text-emerald-200', circle1: 'text-emerald-500', circle2: 'text-teal-500' },
  { id: 'rose', bg: 'bg-rose-50/50', border: 'border-rose-100', pattern: 'text-rose-200', circle1: 'text-rose-500', circle2: 'text-pink-500' },
  { id: 'amber', bg: 'bg-amber-50/50', border: 'border-amber-100', pattern: 'text-amber-200', circle1: 'text-amber-500', circle2: 'text-orange-500' },
  { id: 'slate', bg: 'bg-slate-50/50', border: 'border-slate-200', pattern: 'text-slate-300', circle1: 'text-slate-500', circle2: 'text-slate-600' },
];

const currentTheme = computed(() => themeColors.find(c => c.id === state.themeColor) || themeColors[0]);

const variantClasses = computed(() => ({
  white: 'bg-white border-slate-100',
  blue: 'bg-blue-50/50 border-blue-100',
  indigo: 'bg-indigo-50/50 border-indigo-100',
  sky: 'bg-sky-50/50 border-sky-100',
  emerald: 'bg-emerald-50/50 border-emerald-100',
  rose: 'bg-rose-50/50 border-rose-100',
  amber: 'bg-amber-50/50 border-amber-100',
  slate: 'bg-slate-50/50 border-slate-200',
  theme: `${currentTheme.value.bg} ${currentTheme.value.border}`
}));

const patternClasses = computed(() => ({
  white: 'text-blue-200',
  blue: 'text-blue-300',
  indigo: 'text-indigo-300',
  sky: 'text-sky-300',
  emerald: 'text-emerald-300',
  rose: 'text-rose-300',
  amber: 'text-amber-300',
  slate: 'text-slate-300',
  theme: currentTheme.value.pattern
}));

const circle1Classes = computed(() => ({
  white: 'text-blue-500',
  blue: 'text-blue-600',
  indigo: 'text-indigo-600',
  sky: 'text-sky-600',
  emerald: 'text-emerald-600',
  rose: 'text-rose-600',
  amber: 'text-amber-600',
  slate: 'text-slate-600',
  theme: currentTheme.value.circle1
}));

const circle2Classes = computed(() => ({
  white: 'text-indigo-500',
  blue: 'text-indigo-600',
  indigo: 'text-indigo-700',
  sky: 'text-sky-700',
  emerald: 'text-teal-600',
  rose: 'text-pink-600',
  amber: 'text-orange-600',
  slate: 'text-slate-700',
  theme: currentTheme.value.circle2
}));
</script>

<template>
  <div :class="[variantClasses[variant], 'rounded-[2.5rem] shadow-premium border overflow-hidden transition-all hover:shadow-hover relative group/card']">
    <!-- Subtle Geometric Background -->
    <div class="absolute inset-0 opacity-[0.08] pointer-events-none overflow-hidden">
      <svg class="w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
        <defs>
          <pattern id="grid" width="20" height="20" patternUnits="userSpaceOnUse">
            <path d="M 20 0 L 0 0 0 20" fill="none" stroke="currentColor" stroke-width="0.5"/>
          </pattern>
          <linearGradient id="grad" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" style="stop-color:currentColor;stop-opacity:1" />
            <stop offset="100%" style="stop-color:currentColor;stop-opacity:0.3" />
          </linearGradient>
        </defs>
        <rect width="100" height="100" fill="url(#grid)" :class="patternClasses[variant]" />
        <circle cx="90" cy="10" r="30" fill="url(#grad)" :class="circle1Classes[variant]" />
        <circle cx="10" cy="90" r="40" fill="url(#grad)" :class="circle2Classes[variant]" />
      </svg>
    </div>

    <div v-if="title" class="px-8 py-6 border-b border-slate-50 relative z-10">
      <h3 class="font-bold text-slate-800 tracking-tight">{{ title }}</h3>
    </div>
    <div class="p-8 relative z-10">
      <slot />
    </div>
  </div>
</template>
