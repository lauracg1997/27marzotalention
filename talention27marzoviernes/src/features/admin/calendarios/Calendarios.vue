<script setup lang="ts">
import { ref, computed } from 'vue';
import Card from '@/components/common/Card.vue';
import { 
  Calendar as CalendarIcon, ChevronLeft, ChevronRight, 
  Clock, MapPin, Users, Info, Plus, Filter,
  PartyPopper, Megaphone, ShieldCheck, Cake, X,
  ChevronDown, Search
} from 'lucide-vue-next';

const currentMonth = ref(2); // 0-indexed, 2 = Marzo
const currentYear = ref(2026);
const selectedDay = ref(24);
const hoveredDay = ref<number | null>(null);

const months = ['Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio', 'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'];
const weekDays = ['Lun', 'Mar', 'Mié', 'Jue', 'Vie', 'Sáb', 'Dom'];

const events = ref([
  { id: 1, day: 5, title: 'Reunión de Equipo', time: '10:00', type: 'reunion', description: 'Repaso semanal de objetivos y KPIs.', location: 'Sala A' },
  { id: 2, day: 12, title: 'Formación Interna', time: '15:30', type: 'formacion', description: 'Sesión sobre nuevas herramientas de IA.', location: 'Online' },
  { id: 3, day: 19, title: 'Día del Padre (Festivo)', time: 'Todo el día', type: 'festivo', description: 'Festivo nacional.', location: '-' },
  { id: 4, day: 25, title: 'Cumpleaños de Ana', time: 'Todo el día', type: 'cumple', description: '¡Felicidades Ana! Habrá tarta en el office.', location: 'Office' },
  { id: 5, day: 25, title: 'Planificación Trimestral', time: '11:00', type: 'reunion', description: 'Definición de OKRs para el Q2.', location: 'Sala de Juntas' },
  { id: 6, day: 28, title: 'Afterwork Mensual', time: '18:30', type: 'social', description: 'Cervezas y picoteo para celebrar el mes.', location: 'Terraza' },
]);

const getEventsForDay = (day: number) => {
  return events.value.filter(e => e.day === day);
};

const selectedDayEvents = computed(() => {
  return getEventsForDay(selectedDay.value);
});

const getEventColor = (type: string) => {
  switch (type) {
    case 'reunion': return 'bg-indigo-500';
    case 'formacion': return 'bg-sky-500';
    case 'festivo': return 'bg-rose-500';
    case 'cumple': return 'bg-amber-400';
    case 'social': return 'bg-emerald-500';
    default: return 'bg-slate-400';
  }
};

const getEventIcon = (type: string) => {
  switch (type) {
    case 'reunion': return Users;
    case 'formacion': return ShieldCheck;
    case 'festivo': return Megaphone;
    case 'cumple': return Cake;
    case 'social': return PartyPopper;
    default: return Info;
  }
};

const daysInMonth = computed(() => {
  return new Date(currentYear.value, currentMonth.value + 1, 0).getDate();
});

const firstDayOfMonth = computed(() => {
  let day = new Date(currentYear.value, currentMonth.value, 1).getDay();
  return day === 0 ? 6 : day - 1; // Adjust to start on Monday
});

const calendarDays = computed(() => {
  const days = [];
  // Padding for previous month
  for (let i = 0; i < firstDayOfMonth.value; i++) {
    days.push({ day: null, currentMonth: false });
  }
  // Current month days
  for (let i = 1; i <= daysInMonth.value; i++) {
    days.push({ day: i, currentMonth: true });
  }
  return days;
});

const nextMonth = () => {
  if (currentMonth.value === 11) {
    currentMonth.value = 0;
    currentYear.value++;
  } else {
    currentMonth.value++;
  }
};

const prevMonth = () => {
  if (currentMonth.value === 0) {
    currentMonth.value = 11;
    currentYear.value--;
  } else {
    currentMonth.value--;
  }
};
</script>

<template>
  <div class="p-6 space-y-8 max-w-[1600px] mx-auto animate-in fade-in duration-500">
    <!-- Header -->
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
      <div class="space-y-1">
        <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Calendario de Eventos</h2>
        <p class="text-slate-500 text-sm font-medium flex items-center gap-2">
          <CalendarIcon :size="14" class="text-indigo-500" />
          Gestiona y consulta todos los hitos corporativos y festivos
        </p>
      </div>
      
      <div class="flex items-center gap-4">
        <div class="flex items-center bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition-all">
          <button @click="prevMonth" class="p-3 hover:bg-slate-50 transition-colors border-r border-slate-100">
            <ChevronLeft :size="20" class="text-slate-400" />
          </button>
          <div class="px-8 py-3 font-bold text-slate-800 text-sm min-w-[160px] text-center uppercase tracking-widest">
            {{ months[currentMonth] }} {{ currentYear }}
          </div>
          <button @click="nextMonth" class="p-3 hover:bg-slate-50 transition-colors border-l border-slate-100">
            <ChevronRight :size="20" class="text-slate-400" />
          </button>
        </div>
        <button class="px-6 py-3 bg-indigo-600 text-white rounded-2xl text-sm font-bold hover:bg-indigo-700 transition-all shadow-xl shadow-indigo-100 flex items-center gap-2 group">
          <Plus :size="20" class="group-hover:rotate-90 transition-transform duration-300" />
          NUEVO EVENTO
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
      <!-- Calendar Grid -->
      <div class="lg:col-span-8 space-y-6">
        <div class="bg-white rounded-[2.5rem] border border-slate-100 shadow-sm overflow-hidden p-6">
          <div class="grid grid-cols-7 mb-4">
            <div v-for="day in weekDays" :key="day" class="py-2 text-center text-xs font-bold text-slate-400 uppercase tracking-widest">
              {{ day }}
            </div>
          </div>
          
          <div class="grid grid-cols-7 gap-2 md:gap-4">
            <div 
              v-for="(item, index) in calendarDays" 
              :key="index" 
              @click="item.day && (selectedDay = item.day)"
              :class="[
                'aspect-square rounded-2xl flex flex-col items-center justify-center relative cursor-pointer transition-all duration-300',
                item.day ? 'hover:bg-slate-50 hover:scale-105 hover:shadow-md' : 'opacity-0 pointer-events-none',
                item.day === selectedDay ? 'bg-indigo-600 text-white shadow-xl shadow-indigo-200/50 scale-105' : 'bg-white border border-slate-100 text-slate-700'
              ]"
            >
              <span class="text-lg md:text-xl font-bold">
                {{ item.day }}
              </span>
              
              <!-- Event Dots -->
              <div class="absolute bottom-3 flex gap-1.5">
                <div 
                  v-for="event in getEventsForDay(item.day || 0).slice(0, 3)" 
                  :key="event.id"
                  class="w-1.5 h-1.5 rounded-full"
                  :class="item.day === selectedDay ? 'bg-white' : getEventColor(event.type)"
                ></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Legend -->
        <div class="flex flex-wrap gap-4 p-6 bg-slate-50 rounded-[2rem] border border-slate-100">
          <div v-for="type in ['reunion', 'formacion', 'festivo', 'cumple', 'social']" :key="type" class="flex items-center gap-3 px-4 py-2 bg-white rounded-xl border border-slate-200 shadow-sm">
            <div class="w-2.5 h-2.5 rounded-full" :class="getEventColor(type)"></div>
            <span class="text-[10px] font-bold text-slate-600 uppercase tracking-widest">{{ type }}</span>
          </div>
        </div>
      </div>

      <!-- Side Information -->
      <div class="lg:col-span-4 space-y-8">
        <!-- Selected Day Details -->
        <div class="bg-white rounded-[2.5rem] border border-slate-100 shadow-sm p-8 space-y-8">
          <div class="flex items-center justify-between">
            <div class="flex flex-col">
              <span class="text-[10px] font-bold text-slate-400 uppercase tracking-[0.2em]">Seleccionado</span>
              <h3 class="text-2xl font-bold text-slate-900">{{ selectedDay }} {{ months[currentMonth] }}</h3>
            </div>
            <div class="w-12 h-12 bg-indigo-50 rounded-2xl flex items-center justify-center text-indigo-600">
              <CalendarIcon :size="24" />
            </div>
          </div>

          <div v-if="selectedDayEvents.length > 0" class="space-y-4">
            <div 
              v-for="event in selectedDayEvents" 
              :key="event.id" 
              class="p-6 rounded-3xl border border-slate-50 bg-slate-50/50 hover:bg-white hover:shadow-xl hover:shadow-slate-100 transition-all group cursor-pointer"
            >
              <div class="flex items-start gap-4 mb-4">
                <div :class="['w-12 h-12 rounded-2xl flex items-center justify-center shrink-0 shadow-lg', getEventColor(event.type)]">
                  <component :is="getEventIcon(event.type)" :size="24" class="text-white" />
                </div>
                <div class="flex-1">
                  <div class="flex items-center justify-between mb-1">
                    <span :class="['px-2 py-0.5 rounded-lg text-[8px] font-bold uppercase tracking-widest text-white', getEventColor(event.type)]">
                      {{ event.type }}
                    </span>
                    <span class="text-[10px] font-bold text-slate-400">{{ event.time }}</span>
                  </div>
                  <h4 class="font-bold text-slate-900 text-lg leading-tight">{{ event.title }}</h4>
                </div>
              </div>
              
              <p class="text-xs text-slate-500 font-medium leading-relaxed mb-4">
                {{ event.description }}
              </p>

              <div class="flex items-center gap-4 pt-4 border-t border-slate-100">
                <div class="flex items-center gap-1.5 text-[10px] font-bold text-slate-400 uppercase tracking-widest">
                  <MapPin :size="12" class="text-slate-300" />
                  {{ event.location }}
                </div>
                <div class="flex items-center gap-1.5 text-[10px] font-bold text-slate-400 uppercase tracking-widest">
                  <Users :size="12" class="text-slate-300" />
                  Todo el equipo
                </div>
              </div>
            </div>
          </div>
          
          <div v-else class="py-12 flex flex-col items-center justify-center text-center space-y-4">
            <div class="w-16 h-16 bg-slate-50 rounded-full flex items-center justify-center text-slate-200">
              <CalendarIcon :size="32" />
            </div>
            <div>
              <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Sin eventos</p>
              <p class="text-xs text-slate-400 font-medium">No hay actividades programadas para este día</p>
            </div>
            <button class="px-4 py-2 bg-indigo-50 text-indigo-600 rounded-xl text-[10px] font-bold uppercase tracking-widest hover:bg-indigo-100 transition-all">
              Añadir Evento
            </button>
          </div>
        </div>

        <!-- Quick Stats -->
        <div class="grid grid-cols-2 gap-4">
          <div class="bg-indigo-600 rounded-[2rem] p-6 text-white shadow-xl shadow-indigo-100">
            <p class="text-[10px] font-bold text-indigo-200 uppercase tracking-widest mb-1">Este Mes</p>
            <h4 class="text-3xl font-bold">12</h4>
            <p class="text-[10px] font-medium text-indigo-100 mt-2">Eventos totales</p>
          </div>
          <div class="bg-emerald-500 rounded-[2rem] p-6 text-white shadow-xl shadow-emerald-100">
            <p class="text-[10px] font-bold text-emerald-100 uppercase tracking-widest mb-1">Próximo</p>
            <h4 class="text-3xl font-bold">19</h4>
            <p class="text-[10px] font-medium text-emerald-50 text-white/80 mt-2">Día del Padre</p>
          </div>
        </div>

        <!-- Search Events -->
        <div class="bg-slate-900 rounded-[2.5rem] p-8 text-white relative overflow-hidden group">
          <div class="absolute -right-12 -top-12 w-40 h-40 bg-indigo-500/20 rounded-full blur-3xl group-hover:bg-indigo-500/30 transition-all duration-500"></div>
          <div class="relative z-10 space-y-6">
            <div>
              <h3 class="font-bold text-xl mb-2 tracking-tight">Buscador de Eventos</h3>
              <p class="text-slate-400 text-xs font-medium leading-relaxed">
                Encuentra rápidamente cualquier evento pasado o futuro en el calendario.
              </p>
            </div>
            <div class="relative">
              <input 
                type="text" 
                placeholder="Buscar por nombre..." 
                class="w-full bg-white/10 border border-white/10 rounded-2xl py-3 pl-10 pr-4 text-sm focus:bg-white/20 focus:outline-none transition-all placeholder:text-slate-500"
              />
              <Search :size="16" class="absolute left-3.5 top-3.5 text-slate-500" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

