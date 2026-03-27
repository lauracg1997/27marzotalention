<script setup lang="ts">
import { ref, computed } from 'vue';
import { Megaphone, Calendar, Plus, Search, Filter, MessageSquare, Heart, Share2, MoreVertical, Edit, Trash2 } from 'lucide-vue-next';
import Card from '@/components/common/Card.vue';
import Modal from '@/components/common/Modal.vue';
import { useAppState, UserRole } from '@/store/appState';

const { state } = useAppState();
const isAdminOrHR = computed(() => [UserRole.ADMIN, UserRole.HR].includes(state.currentRole));

const activeTab = ref('eventos'); // 'eventos' or 'comunicados'
const searchQuery = ref('');
const isEventModalOpen = ref(false);

const events = ref([
  {
    id: 1,
    title: 'Cena de Empresa Primavera 2026',
    date: '2026-04-15',
    time: '21:00',
    location: 'Restaurante El Jardín',
    description: 'Celebramos la llegada de la primavera con una cena para todo el equipo. ¡No faltéis!',
    attendees: 45,
    author: 'RRHH',
    category: 'Social'
  },
  {
    id: 2,
    title: 'Taller de Mindfulness y Productividad',
    date: '2026-04-02',
    time: '10:00',
    location: 'Sala Creativa',
    description: 'Aprende técnicas para gestionar el estrés y mejorar tu enfoque diario.',
    attendees: 12,
    author: 'Bienestar',
    category: 'Formación'
  }
]);

const filteredEvents = computed(() => {
  return events.value.filter(e => 
    e.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
    e.description.toLowerCase().includes(searchQuery.value.toLowerCase())
  );
});

const newEvent = ref({
  title: '',
  date: '',
  time: '',
  location: '',
  description: '',
  category: 'Social'
});

const createEvent = () => {
  events.value.unshift({
    id: Date.now(),
    ...newEvent.value,
    attendees: 0,
    author: state.user.name
  });
  isEventModalOpen.value = false;
  newEvent.value = { title: '', date: '', time: '', location: '', description: '', category: 'Social' };
};

const deleteEvent = (id: number) => {
  if (confirm('¿Estás seguro de que deseas eliminar este evento?')) {
    events.value = events.value.filter(e => e.id !== id);
  }
};
</script>

<template>
  <div class="p-6 space-y-6">
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
      <div class="flex items-center gap-6">
        <h2 class="text-2xl font-bold text-slate-800 tracking-tight">Foro y Eventos</h2>
        
        <div class="flex items-center gap-1 bg-slate-100 p-1 rounded-xl shadow-inner">
          <button @click="activeTab = 'eventos'" :class="{'bg-white shadow-sm text-indigo-600': activeTab === 'eventos', 'text-slate-500 hover:text-slate-700': activeTab !== 'eventos'}" class="px-4 py-1.5 rounded-lg text-xs font-bold transition-all">Eventos</button>
          <button @click="activeTab = 'comunicados'" :class="{'bg-white shadow-sm text-indigo-600': activeTab === 'comunicados', 'text-slate-500 hover:text-slate-700': activeTab !== 'comunicados'}" class="px-4 py-1.5 rounded-lg text-xs font-bold transition-all">Comunicados</button>
        </div>
      </div>

      <button v-if="isAdminOrHR" @click="isEventModalOpen = true" class="px-4 py-2 bg-indigo-600 text-white rounded-xl text-sm font-bold hover:bg-indigo-700 transition-all flex items-center gap-2 shadow-sm shadow-indigo-200">
        <Plus :size="16" />
        Crear Evento
      </button>
    </div>

    <div class="flex flex-col md:flex-row gap-4 items-center">
      <div class="relative flex-1 w-full">
        <Search class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" :size="18" />
        <input v-model="searchQuery" type="text" placeholder="Buscar eventos o noticias..." class="w-full pl-12 pr-4 py-3 bg-white border border-slate-200 rounded-2xl text-sm outline-none focus:ring-2 focus:ring-indigo-500 transition-all shadow-sm" />
      </div>
      <div class="flex gap-2 w-full md:w-auto">
        <button class="flex-1 md:flex-none px-4 py-3 bg-white border border-slate-200 text-slate-600 rounded-2xl text-sm font-bold hover:bg-slate-50 transition-all flex items-center justify-center gap-2 shadow-sm">
          <Filter :size="18" />
          Filtros
        </button>
      </div>
    </div>

    <div v-if="activeTab === 'eventos'" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <Card v-for="event in filteredEvents" :key="event.id" variant="white" class="group hover:shadow-xl transition-all duration-500 overflow-hidden border-none ring-1 ring-slate-100">
        <div class="relative h-48 bg-slate-100 -mx-6 -mt-6 mb-6 overflow-hidden">
          <img :src="`https://picsum.photos/seed/${event.id}/800/600`" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700" referrerPolicy="no-referrer" />
          <div class="absolute top-4 left-4 px-3 py-1 bg-white/90 backdrop-blur-md rounded-lg text-[10px] font-bold uppercase tracking-widest text-indigo-600 shadow-sm">
            {{ event.category }}
          </div>
          <div v-if="isAdminOrHR" class="absolute top-4 right-4 flex gap-2">
            <button class="p-2 bg-white/90 backdrop-blur-md rounded-lg text-slate-600 hover:text-indigo-600 shadow-sm transition-colors">
              <Edit :size="14" />
            </button>
            <button @click="deleteEvent(event.id)" class="p-2 bg-white/90 backdrop-blur-md rounded-lg text-slate-600 hover:text-rose-600 shadow-sm transition-colors">
              <Trash2 :size="14" />
            </button>
          </div>
        </div>

        <div class="space-y-4">
          <div class="flex items-center gap-2 text-[10px] font-bold text-slate-400 uppercase tracking-wider">
            <Calendar :size="12" />
            {{ event.date }} • {{ event.time }}
          </div>
          <h3 class="text-lg font-bold text-slate-800 leading-tight group-hover:text-indigo-600 transition-colors">{{ event.title }}</h3>
          <p class="text-sm text-slate-500 line-clamp-2 leading-relaxed">{{ event.description }}</p>
          
          <div class="flex items-center justify-between pt-4 border-t border-slate-50">
            <div class="flex items-center gap-2">
              <div class="flex -space-x-2">
                <div v-for="i in 3" :key="i" class="w-6 h-6 rounded-full border-2 border-white bg-slate-200 flex items-center justify-center text-[8px] font-bold text-slate-500">
                  {{ ['AG', 'LM', 'ST'][i-1] }}
                </div>
              </div>
              <span class="text-[10px] font-bold text-slate-400">+{{ event.attendees }} asistentes</span>
            </div>
            <button class="text-xs font-bold text-indigo-600 hover:text-indigo-800 transition-colors">Asistir</button>
          </div>
        </div>
      </Card>
    </div>

    <div v-else class="space-y-6">
      <Card v-for="i in 3" :key="i" variant="white" class="p-6">
        <div class="flex gap-4">
          <div class="w-12 h-12 rounded-2xl bg-indigo-50 flex items-center justify-center text-indigo-600 shrink-0">
            <Megaphone :size="24" />
          </div>
          <div class="flex-1 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-[10px] font-bold text-indigo-600 uppercase tracking-widest">Comunicado Oficial</span>
              <span class="text-[10px] text-slate-400 font-bold">Hace {{ i }} días</span>
            </div>
            <h3 class="text-lg font-bold text-slate-800">Actualización de las políticas de teletrabajo</h3>
            <p class="text-sm text-slate-600 leading-relaxed">Estimados colaboradores, les informamos que a partir del próximo mes entraremos en una nueva fase de flexibilidad laboral...</p>
            <div class="flex items-center gap-4 pt-4">
              <button class="flex items-center gap-1.5 text-xs font-bold text-slate-400 hover:text-rose-500 transition-colors">
                <Heart :size="14" />
                24
              </button>
              <button class="flex items-center gap-1.5 text-xs font-bold text-slate-400 hover:text-indigo-500 transition-colors">
                <MessageSquare :size="14" />
                12
              </button>
              <button class="flex items-center gap-1.5 text-xs font-bold text-slate-400 hover:text-slate-600 transition-colors">
                <Share2 :size="14" />
              </button>
            </div>
          </div>
        </div>
      </Card>
    </div>

    <Modal :show="isEventModalOpen" title="Crear Nuevo Evento" @close="isEventModalOpen = false">
      <form @submit.prevent="createEvent" class="space-y-4">
        <div class="space-y-1">
          <label class="text-xs font-bold text-slate-400 uppercase">Título del evento</label>
          <input v-model="newEvent.title" required class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Ej. Cena de Navidad" />
        </div>
        
        <div class="grid grid-cols-2 gap-4">
          <div class="space-y-1">
            <label class="text-xs font-bold text-slate-400 uppercase">Fecha</label>
            <input v-model="newEvent.date" type="date" required class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-bold text-slate-400 uppercase">Hora</label>
            <input v-model="newEvent.time" type="time" required class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <div class="space-y-1">
          <label class="text-xs font-bold text-slate-400 uppercase">Ubicación</label>
          <input v-model="newEvent.location" required class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Ej. Sala de juntas o Restaurante..." />
        </div>

        <div class="space-y-1">
          <label class="text-xs font-bold text-slate-400 uppercase">Categoría</label>
          <select v-model="newEvent.category" class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm outline-none focus:ring-2 focus:ring-indigo-500">
            <option>Social</option>
            <option>Formación</option>
            <option>Corporativo</option>
            <option>Bienestar</option>
          </select>
        </div>

        <div class="space-y-1">
          <label class="text-xs font-bold text-slate-400 uppercase">Descripción</label>
          <textarea v-model="newEvent.description" rows="3" class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Detalles del evento..."></textarea>
        </div>
        
        <div class="pt-4">
          <button type="submit" class="w-full py-3 bg-indigo-600 text-white rounded-xl font-bold shadow-lg shadow-indigo-100 hover:bg-indigo-700 transition-all">
            Publicar Evento
          </button>
        </div>
      </form>
    </Modal>
  </div>
</template>
