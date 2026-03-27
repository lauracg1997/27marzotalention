<script setup lang="ts">
import { ref, computed } from 'vue';
import { 
  User, Mail, Phone, MapPin, Briefcase, Calendar, 
  ShieldCheck, Lock, Clock, Trash2, Camera, 
  Settings, UserCircle, CreditCard, Shield, 
  ChevronRight, ExternalLink, FileText, PauseCircle,
  Palette
} from 'lucide-vue-next';
import { Motion } from '@motionone/vue';
import { useAppState, UserRole } from '@/store/appState';

const { state, setThemeColor, updateUser, saveThemeSettings } = useAppState();
const activeTab = ref('personal');
const isEditing = ref(false);

const handleSaveTheme = () => {
  saveThemeSettings();
  alert('Tema guardado correctamente');
};

const editForm = ref({
  name: state.user.name,
  nationality: 'Española',
  birthDate: '1990-05-12',
  gender: 'Masculino',
  dni: '12345678X',
  civilStatus: 'Casado',
  email: 'juan.perez@talention.com',
  phone: '+34 600 000 000',
  address: 'Paseo de la Castellana 200',
  location: 'Madrid, 28046'
});

const handleSave = () => {
  if (isEditing.value) {
    // Update global state
    updateUser({ name: editForm.value.name });
    // In a real app, we would call an API here
    console.log('Guardando cambios...', editForm.value);
  }
  isEditing.value = !isEditing.value;
};

const joinedDate = new Date('2024-06-15');
const timeWithUs = computed(() => {
  const now = new Date();
  const diff = now.getTime() - joinedDate.getTime();
  const years = Math.floor(diff / (1000 * 60 * 60 * 24 * 365));
  const months = Math.floor((diff % (1000 * 60 * 60 * 24 * 365)) / (1000 * 60 * 60 * 24 * 30));
  return `${years} años y ${months} meses`;
});

const isAdmin = computed(() => [UserRole.ADMIN, UserRole.HR].includes(state.currentRole));

const themeColors = [
  { id: 'blue', name: 'Azul', bg: 'bg-blue-600', border: 'border-blue-600', text: 'text-blue-600', lightBg: 'bg-blue-50', lightBorder: 'border-blue-100' },
  { id: 'indigo', name: 'Índigo', bg: 'bg-indigo-600', border: 'border-indigo-600', text: 'text-indigo-600', lightBg: 'bg-indigo-50', lightBorder: 'border-indigo-100' },
  { id: 'emerald', name: 'Esmeralda', bg: 'bg-emerald-600', border: 'border-emerald-600', text: 'text-emerald-600', lightBg: 'bg-emerald-50', lightBorder: 'border-emerald-100' },
  { id: 'rose', name: 'Rosa', bg: 'bg-rose-600', border: 'border-rose-600', text: 'text-rose-600', lightBg: 'bg-rose-50', lightBorder: 'border-rose-100' },
  { id: 'amber', name: 'Ámbar', bg: 'bg-amber-600', border: 'border-amber-600', text: 'text-amber-600', lightBg: 'bg-amber-50', lightBorder: 'border-amber-100' },
  { id: 'slate', name: 'Gris', bg: 'bg-slate-700', border: 'border-slate-700', text: 'text-slate-700', lightBg: 'bg-slate-100', lightBorder: 'border-slate-200' },
];

const currentTheme = computed(() => themeColors.find(c => c.id === state.themeColor) || themeColors[0]);
</script>

<template>
  <div class="max-w-6xl mx-auto px-4 py-8">
    <!-- Header Minimalista -->
    <div class="bg-white border border-slate-200 rounded-xl p-6 mb-6 shadow-sm">
      <div class="flex flex-col md:flex-row items-center md:items-start gap-6">
        <div class="relative group">
          <div :class="['w-24 h-24 rounded-lg overflow-hidden border-2 bg-slate-50 transition-colors', currentTheme.border]">
            <img :src="state.user.avatar" class="w-full h-full object-cover" />
          </div>
          <button class="absolute -bottom-2 -right-2 p-1.5 bg-white border border-slate-200 rounded-md shadow-sm hover:bg-slate-50 transition-colors">
            <Camera :size="14" class="text-slate-500" />
          </button>
        </div>

        <div class="flex-1 text-center md:text-left">
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <h1 class="text-xl font-semibold text-slate-900">{{ state.user.name }}</h1>
              <p class="text-sm text-slate-500 flex items-center justify-center md:justify-start gap-2 mt-1">
                <Briefcase :size="14" />
                Senior Product Designer • IT Department
              </p>
            </div>
            <div class="flex flex-col items-center md:items-end gap-3">
              <div class="flex items-center gap-1.5 p-1.5 bg-slate-50 rounded-xl border border-slate-100 shadow-inner">
                <button 
                  v-for="color in themeColors" 
                  :key="color.id"
                  @click="setThemeColor(color.id)"
                  :class="[
                    'w-6 h-6 rounded-full transition-all flex items-center justify-center relative group',
                    state.themeColor === color.id 
                      ? 'ring-2 ring-offset-2 ' + color.border
                      : 'hover:scale-110'
                  ]"
                  :title="color.name"
                >
                  <div :class="['w-full h-full rounded-full', color.bg]"></div>
                  <div v-if="state.themeColor === color.id" class="absolute inset-0 flex items-center justify-center">
                    <div class="w-1 h-1 bg-white rounded-full"></div>
                  </div>
                </button>
                <button @click="handleSaveTheme" class="ml-2 px-3 py-1 bg-slate-800 text-white text-xs font-medium rounded-lg hover:bg-slate-900 transition-colors">
                  Guardar
                </button>
              </div>
              <button @click="handleSave" :class="['px-4 py-2 text-white text-sm font-medium rounded-lg transition-all shadow-sm active:scale-95 flex items-center gap-2', currentTheme.bg]">
                <Settings v-if="!isEditing" :size="16" />
                <ShieldCheck v-else :size="16" />
                {{ isEditing ? 'Guardar cambios' : 'Editar perfil' }}
              </button>
            </div>
          </div>
          
          <div class="mt-4 flex flex-wrap justify-center md:justify-start gap-4">
            <div class="flex items-center gap-2 text-xs font-medium text-slate-500 bg-slate-50 px-3 py-1.5 rounded-md border border-slate-100">
              <Clock :size="12" />
              Antigüedad: {{ timeWithUs }}
            </div>
            <div :class="['flex items-center gap-2 text-xs font-medium px-3 py-1.5 rounded-md border transition-colors', currentTheme.text, currentTheme.lightBg, currentTheme.lightBorder]">
              <ShieldCheck :size="12" />
              Estado: Activo
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Tabs Navegación Sobria -->
    <div class="flex border-b border-slate-200 mb-6 overflow-x-auto">
      <button 
        v-for="tab in [
          { id: 'personal', label: 'Información Personal', icon: UserCircle },
          { id: 'laboral', label: 'Datos Laborales', icon: FileText },
          { id: 'seguridad', label: 'Seguridad', icon: Shield }
        ]" 
        :key="tab.id"
        @click="activeTab = tab.id"
        :class="[
          'px-6 py-3 text-sm font-medium transition-colors relative whitespace-nowrap',
          activeTab === tab.id 
            ? currentTheme.text + ' border-b-2 ' + currentTheme.border
            : 'text-slate-500 hover:text-slate-700'
        ]"
      >
        <div class="flex items-center gap-2">
          <component :is="tab.icon" :size="16" />
          {{ tab.label }}
        </div>
      </button>
    </div>

    <!-- Contenido -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <div class="lg:col-span-2">
        <Motion 
          v-if="activeTab === 'personal'"
          :initial="{ opacity: 0, y: 10 }"
          :animate="{ opacity: 1, y: 0 }"
          class="space-y-6"
        >
          <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/50">
              <h3 class="text-sm font-semibold text-slate-800">Datos Personales</h3>
            </div>
            <div class="p-6 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Nombre completo</label>
                <input v-if="isEditing" v-model="editForm.name" type="text" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.name }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Nacionalidad</label>
                <input v-if="isEditing" v-model="editForm.nationality" type="text" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.nationality }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Fecha de nacimiento</label>
                <input v-if="isEditing" v-model="editForm.birthDate" type="date" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.birthDate }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Género</label>
                <select v-if="isEditing" v-model="editForm.gender" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']">
                  <option>Masculino</option>
                  <option>Femenino</option>
                  <option>Otro</option>
                </select>
                <p v-else class="text-sm text-slate-700">{{ editForm.gender }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">DNI / NIE</label>
                <input v-if="isEditing" v-model="editForm.dni" type="text" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.dni }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Estado civil</label>
                <select v-if="isEditing" v-model="editForm.civilStatus" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']">
                  <option>Soltero/a</option>
                  <option>Casado/a</option>
                  <option>Divorciado/a</option>
                  <option>Viudo/a</option>
                </select>
                <p v-else class="text-sm text-slate-700">{{ editForm.civilStatus }}</p>
              </div>
            </div>
          </div>

          <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/50">
              <h3 class="text-sm font-semibold text-slate-800">Contacto y Residencia</h3>
            </div>
            <div class="p-6 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Email corporativo</label>
                <input v-if="isEditing" v-model="editForm.email" type="email" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.email }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Teléfono</label>
                <input v-if="isEditing" v-model="editForm.phone" type="text" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.phone }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Dirección</label>
                <input v-if="isEditing" v-model="editForm.address" type="text" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.address }}</p>
              </div>
              <div>
                <label class="text-xs font-medium text-slate-400 block mb-1">Localidad</label>
                <input v-if="isEditing" v-model="editForm.location" type="text" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 outline-none transition-all" :class="['focus:ring-' + state.themeColor + '-500/20', 'focus:border-' + state.themeColor + '-500']" />
                <p v-else class="text-sm text-slate-700">{{ editForm.location }}</p>
              </div>
            </div>
          </div>
        </Motion>

        <Motion 
          v-if="activeTab === 'laboral'"
          :initial="{ opacity: 0, y: 10 }"
          :animate="{ opacity: 1, y: 0 }"
          class="space-y-6"
        >
          <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/50">
              <h3 class="text-sm font-semibold text-slate-800">Detalles Contractuales</h3>
            </div>
            <div class="p-6 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div v-for="field in [
                { label: 'Tipo de contrato', value: 'Indefinito' },
                { label: 'Categoría', value: 'Senior Product Designer' },
                { label: 'Centro de trabajo', value: 'HQ - Madrid' },
                { label: 'Jornada', value: 'Completa (40h)' },
                { label: 'Seguridad Social', value: '28 12345678 90' },
                { label: 'Fecha de alta', value: '15/06/2024' }
              ]" :key="field.label">
                <label class="text-xs font-medium text-slate-400 block mb-1">{{ field.label }}</label>
                <p class="text-sm text-slate-700">{{ field.value }}</p>
              </div>
            </div>
          </div>

          <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/50">
              <h3 class="text-sm font-semibold text-slate-800">Datos Bancarios</h3>
            </div>
            <div class="p-6">
              <div class="flex items-center gap-4 p-4 bg-slate-50 rounded-lg border border-slate-100">
                <CreditCard class="text-slate-400" :size="24" />
                <div>
                  <label class="text-xs font-medium text-slate-400 block">IBAN</label>
                  <p class="text-sm font-mono text-slate-700">ES80 0049 1234 5678 9012 3456</p>
                </div>
              </div>
            </div>
          </div>
        </Motion>


        <Motion 
          v-if="activeTab === 'seguridad'"
          :initial="{ opacity: 0, y: 10 }"
          :animate="{ opacity: 1, y: 0 }"
          class="space-y-6"
        >
          <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/50">
              <h3 class="text-sm font-semibold text-slate-800">Cambiar Contraseña</h3>
            </div>
            <div class="p-6 space-y-4 max-w-md">
              <div class="space-y-2">
                <label class="text-xs font-medium text-slate-600">Nueva contraseña</label>
                <input type="password" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 focus:ring-blue-500/20 outline-none transition-all" />
              </div>
              <div class="space-y-2">
                <label class="text-xs font-medium text-slate-600">Repetir contraseña</label>
                <input type="password" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:ring-2 focus:ring-blue-500/20 outline-none transition-all" />
              </div>
              <button :class="['px-4 py-2 text-white text-sm font-medium rounded-lg transition-colors', currentTheme.bg]">
                Actualizar contraseña
              </button>
            </div>
          </div>
        </Motion>
      </div>

      <!-- Sidebar -->
      <div class="space-y-6">
        <div class="bg-white border border-slate-200 rounded-xl p-6 shadow-sm">
          <h3 class="text-sm font-semibold text-slate-800 mb-4">Acciones de gestión</h3>
          <div class="space-y-2">
            <button class="w-full flex items-center justify-between px-4 py-2 text-sm text-slate-600 hover:bg-slate-50 rounded-lg transition-colors group">
              <span>Solicitar vacaciones</span>
              <ChevronRight :size="14" class="text-slate-300 group-hover:text-slate-500" />
            </button>
            <button class="w-full flex items-center justify-between px-4 py-2 text-sm text-slate-600 hover:bg-slate-50 rounded-lg transition-colors group">
              <span>Descargar última nómina</span>
              <ExternalLink :size="14" class="text-slate-300 group-hover:text-slate-500" />
            </button>
          </div>
        </div>

        <!-- Gestión Administrativa (Solo Admin/RRHH) -->
        <div v-if="isAdmin" class="bg-slate-50 border border-slate-200 rounded-xl p-6">
          <h3 class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-4">Gestión Administrativa</h3>
          <div class="space-y-3">
            <button class="w-full flex items-center gap-2 px-4 py-2 text-sm text-amber-600 bg-white border border-amber-100 hover:bg-amber-50 rounded-lg transition-colors">
              <PauseCircle :size="16" />
              Poner en pausa
            </button>
            <button class="w-full flex items-center gap-2 px-4 py-2 text-sm text-red-600 bg-white border border-red-100 hover:bg-red-50 rounded-lg transition-colors">
              <Trash2 :size="16" />
              Dar de baja empleado
            </button>
          </div>
          <p class="text-[10px] text-slate-400 mt-4 leading-tight">
            Estas acciones son definitivas y afectarán al acceso del usuario a la plataforma.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
</style>
