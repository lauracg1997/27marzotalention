<script setup lang="ts">
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router';
import { useAppState } from '@/store/appState';
import { User, Settings, LogOut, ChevronDown } from 'lucide-vue-next';

const router = useRouter();
const { state, setRole } = useAppState();

const themeColors = [
  { id: 'blue', text: 'text-blue-600', hoverBg: 'hover:bg-blue-50', hoverText: 'hover:text-blue-600' },
  { id: 'indigo', text: 'text-indigo-600', hoverBg: 'hover:bg-indigo-50', hoverText: 'hover:text-indigo-600' },
  { id: 'emerald', text: 'text-emerald-600', hoverBg: 'hover:bg-emerald-50', hoverText: 'hover:text-emerald-600' },
  { id: 'rose', text: 'text-rose-600', hoverBg: 'hover:bg-rose-50', hoverText: 'hover:text-rose-600' },
  { id: 'amber', text: 'text-amber-600', hoverBg: 'hover:bg-amber-50', hoverText: 'hover:text-amber-600' },
  { id: 'slate', text: 'text-slate-700', hoverBg: 'hover:bg-slate-100', hoverText: 'hover:text-slate-700' },
];

const currentTheme = computed(() => themeColors.find(c => c.id === state.themeColor) || themeColors[0]);

const isOpen = ref(false);

const handleLogout = () => {
  setRole(null as any);
  router.push({ name: 'login' });
};
</script>

<template>
  <div class="relative">
    <button 
      @click="isOpen = !isOpen"
      class="flex items-center gap-2 hover:bg-slate-50 p-1 rounded-lg transition-colors"
    >
      <img 
        :src="state.user.avatar" 
        alt="User" 
        class="w-8 h-8 rounded-full object-cover border border-slate-200"
        referrerpolicy="no-referrer"
      />
      <div class="hidden sm:block text-left">
        <p class="text-sm font-medium text-slate-700 leading-none">{{ state.user.name }}</p>
      </div>
      <ChevronDown :size="16" class="text-slate-400" />
    </button>

    <!-- Dropdown -->
    <div 
      v-if="isOpen"
      class="absolute right-0 mt-2 w-48 bg-white rounded-xl shadow-lg border border-slate-100 py-2 z-50 animate-in fade-in zoom-in-95 duration-100"
    >
      <router-link :to="{ name: 'perfil' }" @click="isOpen = false" class="flex items-center gap-3 px-4 py-2 text-sm text-slate-600 transition-colors" :class="[currentTheme.hoverBg, currentTheme.hoverText]">
        <User :size="18" :class="[$route.name === 'perfil' ? currentTheme.text : '']" />
        <span :class="[$route.name === 'perfil' ? 'font-semibold' : '']">Mi perfil</span>
      </router-link>
      <router-link :to="{ name: 'configuracion' }" @click="isOpen = false" class="flex items-center gap-3 px-4 py-2 text-sm text-slate-600 transition-colors" :class="[currentTheme.hoverBg, currentTheme.hoverText]">
        <Settings :size="18" :class="[$route.name === 'configuracion' ? currentTheme.text : '']" />
        <span :class="[$route.name === 'configuracion' ? 'font-semibold' : '']">Configuración</span>
      </router-link>
      <hr class="my-2 border-slate-100" />
      <button 
        @click="handleLogout"
        class="w-full flex items-center gap-3 px-4 py-2 text-sm text-red-600 hover:bg-red-50 transition-colors"
      >
        <LogOut :size="18" />
        <span>Cerrar sesión</span>
      </button>
    </div>
  </div>
</template>
