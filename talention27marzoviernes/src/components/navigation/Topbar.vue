<script setup lang="ts">
import { ref, computed } from 'vue';
import { Search, Bell, Menu, ShieldCheck, X, Sun, Moon } from 'lucide-vue-next';
import UserMenu from './UserMenu.vue';
import { useAppState } from '@/store/appState';

const { state, removeNotification, setDarkMode, saveThemeSettings } = useAppState();

const themeColors = [
  { id: 'blue', bg: 'bg-blue-800', text: 'text-blue-800', ring: 'focus:ring-blue-700/20', border: 'focus:border-blue-200', shadow: 'shadow-blue-800/10', lightBg: 'bg-blue-100/80' },
  { id: 'indigo', bg: 'bg-indigo-800', text: 'text-indigo-800', ring: 'focus:ring-indigo-700/20', border: 'focus:border-indigo-200', shadow: 'shadow-indigo-800/10', lightBg: 'bg-indigo-100/80' },
  { id: 'emerald', bg: 'bg-emerald-800', text: 'text-emerald-800', ring: 'focus:ring-emerald-700/20', border: 'focus:border-emerald-200', shadow: 'shadow-emerald-800/10', lightBg: 'bg-emerald-100/80' },
  { id: 'rose', bg: 'bg-rose-800', text: 'text-rose-800', ring: 'focus:ring-rose-700/20', border: 'focus:border-rose-200', shadow: 'shadow-rose-800/10', lightBg: 'bg-rose-100/80' },
  { id: 'amber', bg: 'bg-amber-800', text: 'text-amber-800', ring: 'focus:ring-amber-700/20', border: 'focus:border-amber-200', shadow: 'shadow-amber-800/10', lightBg: 'bg-amber-100/80' },
  { id: 'slate', bg: 'bg-slate-900', text: 'text-slate-900', ring: 'focus:ring-slate-700/20', border: 'focus:border-slate-300', shadow: 'shadow-slate-900/10', lightBg: 'bg-slate-200/80' },
];

const currentTheme = computed(() => themeColors.find(c => c.id === state.themeColor) || themeColors[0]);

const formatTime = (totalSeconds: number) => {
  const h = Math.floor(totalSeconds / 3600);
  const m = Math.floor((totalSeconds % 3600) / 60);
  const s = totalSeconds % 60;
  return `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
};

const emit = defineEmits(['toggle-sidebar']);

const isNotificationsOpen = ref(false);
</script>

<template>
  <header :class="['h-20 backdrop-blur-md border-b border-slate-100 px-4 md:px-8 flex items-center justify-between sticky top-0 z-40 relative transition-colors duration-500', currentTheme.lightBg]">
    <div class="absolute inset-0 bg-grid-mesh-slate-200 pointer-events-none opacity-50" style="mask-image: linear-gradient(to bottom, black 10%, transparent 90%); -webkit-mask-image: linear-gradient(to bottom, black 10%, transparent 90%);"></div>
    <div class="relative flex items-center gap-4 md:gap-6 flex-1 w-full">
      <button 
        @click="emit('toggle-sidebar')"
        class="lg:hidden p-2.5 text-slate-500 hover:bg-slate-50 rounded-2xl transition-all active:scale-90"
      >
        <Menu :size="20" />
      </button>
      
      <div class="relative max-w-md w-full hidden md:block group">
        <Search class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400 transition-colors" :class="['group-focus-within:' + currentTheme.text]" :size="18" />
        <input 
          type="text" 
          placeholder="Buscar empleados, documentos, tareas..." 
          class="w-full pl-12 pr-4 py-2.5 bg-slate-50 border border-transparent rounded-2xl text-sm font-medium outline-none focus:bg-white transition-all"
          :class="[currentTheme.border, currentTheme.ring, 'focus:ring-4']"
        />
      </div>
    </div>

    <div class="relative z-10 flex items-center gap-4">
      <!-- Fichar Button & Timer -->
      <div class="hidden sm:flex items-center gap-4 px-5 py-2.5 bg-white rounded-2xl border border-slate-100 mr-2 shadow-sm relative overflow-hidden group">
        <div 
          class="absolute inset-0 bg-grid-mesh-slate-200 opacity-50 group-hover:scale-110 transition-transform duration-700"
        ></div>
        <div class="relative flex items-center gap-4">
          <div class="flex flex-col items-end">
            <span class="text-[10px] font-semibold text-slate-400 uppercase tracking-widest leading-none mb-1">
              {{ state.isClockedIn ? (state.isPaused ? 'En Pausa' : 'En Curso') : 'Sin Fichar' }}
            </span>
            <span class="text-sm font-semibold font-mono text-slate-700 tracking-tighter leading-none">
              {{ formatTime(state.secondsToday) }}
            </span>
          </div>
          <button 
            class="px-6 py-2 text-white text-[11px] font-semibold rounded-xl transition-all active:scale-95 flex items-center gap-2"
            :class="[currentTheme.bg, 'hover:opacity-90', currentTheme.shadow]"
            @click="$router.push({ name: 'fichajes' })"
          >
            <div class="w-1.5 h-1.5 rounded-full bg-white animate-pulse" v-if="state.isClockedIn && !state.isPaused"></div>
            FICHAR
          </button>
        </div>
      </div>

      <div class="relative">
        <button 
          @click="setDarkMode(!state.isDarkMode)"
          class="p-2.5 text-slate-500 hover:bg-slate-50 rounded-2xl transition-all active:scale-90"
        >
          <Sun v-if="state.isDarkMode" :size="20" />
          <Moon v-else :size="20" />
        </button>
      </div>

      <div class="relative">
        <button 
          @click="isNotificationsOpen = !isNotificationsOpen"
          class="p-2.5 text-slate-500 hover:bg-slate-50 rounded-2xl relative transition-all active:scale-90"
        >
          <Bell :size="20" />
          <span v-if="state.notifications.length > 0" class="absolute top-2.5 right-2.5 w-2.5 h-2.5 bg-rose-500 rounded-full border-2 border-white"></span>
        </button>

        <!-- Dropdown -->
        <div 
          v-if="isNotificationsOpen"
          class="absolute right-0 mt-4 w-80 bg-white rounded-3xl shadow-2xl border border-slate-100 p-5 z-50 animate-in fade-in slide-in-from-top-2 duration-200"
        >
          <div class="flex items-center justify-between mb-5">
            <h3 class="font-bold text-slate-900 tracking-tight">Notificaciones</h3>
            <button @click="isNotificationsOpen = false" class="text-slate-400 hover:text-slate-600 p-1">
              <X :size="16" />
            </button>
          </div>
          <ul v-if="state.notifications.length > 0" class="space-y-4 max-h-96 overflow-y-auto no-scrollbar">
            <li v-for="n in state.notifications" :key="n.id" class="p-4 bg-slate-50/50 rounded-2xl border border-slate-100 hover:bg-white hover:shadow-md transition-all cursor-pointer relative group">
              <button @click.stop="removeNotification(n.id)" class="absolute top-2 right-2 p-1 text-slate-300 hover:text-rose-500 opacity-0 group-hover:opacity-100 transition-opacity">
                <X :size="12" />
              </button>
              <h4 class="text-sm font-bold text-slate-900 tracking-tight">{{ n.title }}</h4>
              <p class="text-xs text-slate-500 mt-1 leading-relaxed">{{ n.description }}</p>
              <span class="text-[10px] font-bold text-indigo-500 mt-3 block uppercase tracking-wider">{{ n.date }}</span>
            </li>
          </ul>
          <div v-else class="py-8 text-center">
            <p class="text-sm text-slate-400">No tienes notificaciones</p>
          </div>
        </div>
      </div>
      
      <div class="h-8 w-px bg-slate-100 mx-2"></div>
      
      <UserMenu />
    </div>
  </header>
</template>
