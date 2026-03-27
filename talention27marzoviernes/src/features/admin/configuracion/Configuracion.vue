<script setup lang="ts">
import { ref, computed } from 'vue';
import { 
  Info, 
  Building2, 
  Clock, 
  Calendar as CalendarIcon, 
  Zap, 
  Smartphone,
  ChevronRight,
  Save,
  Plus,
  Trash2,
  Edit2,
  MapPin,
  Layers,
  Briefcase,
  Users as UsersIcon,
  Globe,
  Mail,
  CreditCard,
  Hash,
  Phone,
  Shield,
  Coffee,
  Umbrella,
  AlertCircle,
  Monitor,
  Tablet,
  LogOut,
  Settings2,
  Bell,
  FileText,
  CheckCircle,
  Lock
} from 'lucide-vue-next';
import { useAppState } from '@/store/appState';
import AdminAutomatizaciones from './AdminAutomatizaciones.vue';

const { state } = useAppState();

// Information state
const infoGeneral = ref({
  nombre: 'Talention HR Solutions',
  email: 'notificaciones@talention.com',
  idioma: 'Español',
  divisa: 'Euro (€)',
  pais: 'España',
  sector: 'Tecnología / RRHH'
});

const datosFiscales = ref({
  razonSocial: 'Talention HR Solutions S.L.',
  cif: 'B12345678',
  domicilio: 'Calle de la Innovación, 42',
  provincia: 'Madrid',
  municipio: 'Madrid',
  cp: '28001',
  pais: 'España',
  emailFacturacion: 'facturacion@talention.com',
  registroSS: '28/1234567/89',
  telefono: '+34 912 345 678'
});

const showSuccessToast = ref(false);
const successMessage = ref('');

const triggerSuccess = (msg: string) => {
  successMessage.value = msg;
  showSuccessToast.value = true;
  setTimeout(() => {
    showSuccessToast.value = false;
  }, 3000);
};

const saveInfoGeneral = () => {
  triggerSuccess('Información general guardada correctamente');
};

const saveDatosFiscales = () => {
  triggerSuccess('Datos fiscales guardados correctamente');
};

// Roles and Permissions state
const rolesPermissions = ref({
  empleado: {
    verDashboard: true,
    fichar: true,
    solicitarVacaciones: true,
    verCompañeros: true,
    editarPerfil: true
  },
  rrhh: {
    gestionarEmpleados: true,
    aprobarVacaciones: true,
    verInformes: true,
    configurarHorarios: true,
    gestionarNominas: true
  },
  admin: {
    accesoTotal: true,
    configuracionEmpresa: true,
    gestionRoles: true,
    logsSistema: true,
    facturacion: true
  }
});

const activeRoleTab = ref<'empleado' | 'rrhh' | 'admin'>('empleado');

// Mock data for Empresa management
const centrosTrabajo = ref([
  { id: 1, codigo: 'CT001', nombre: 'Sede Central', direccion: 'Calle Mayor 1', municipio: 'Madrid', provincia: 'Madrid', cp: '28001', pais: 'España' },
  { id: 2, codigo: 'CT002', nombre: 'Oficina Norte', direccion: 'Av. Libertad 10', municipio: 'Barcelona', provincia: 'Barcelona', cp: '08001', pais: 'España' }
]);

const departamentos = ref([
  { id: 1, codigo: 'DEP01', nombre: 'Recursos Humanos', principal: true, depPrincipalId: null },
  { id: 2, codigo: 'DEP02', nombre: 'IT', principal: true, depPrincipalId: null },
  { id: 3, codigo: 'DEP03', nombre: 'Desarrollo', principal: false, depPrincipalId: 2 }
]);

const puestos = ref([
  { id: 1, codigo: 'PST01', nombre: 'HR Manager', departamentoId: 1, manager: true },
  { id: 2, codigo: 'PST02', nombre: 'Frontend Dev', departamentoId: 3, manager: false }
]);

// Mock data for Horarios
const horarios = ref([
  { id: 1, codigo: 'HOR-01', nombre: 'Jornada Completa (Fijo)', tipo: 'Fijo', horas: '40h/semana' },
  { id: 2, codigo: 'HOR-02', nombre: 'Flexibilidad Total', tipo: 'Flexible', horas: 'Variable' }
]);

const turnos = ref([
  { id: 1, codigo: 'TRN-M', nombre: 'Turno Mañana', horario: '08:00 - 16:00' },
  { id: 2, codigo: 'TRN-T', nombre: 'Turno Tarde', horario: '14:00 - 22:00' }
]);

const descansos = ref([
  { id: 1, nombre: 'Comida', duracion: '60 min', obligatorio: true },
  { id: 2, nombre: 'Café', duracion: '15 min', obligatorio: false }
]);

const tiposFichaje = ref([
  { id: 1, nombre: 'Web / Desktop', activo: true },
  { id: 2, nombre: 'App Móvil', activo: true },
  { id: 3, nombre: 'Terminal Biométrico', activo: false }
]);

const vacaciones = ref<any[]>([]);
const ausencias = ref<any[]>([]);

const festivos = ref([
  { id: 1, nombre: 'Año Nuevo', fecha: '2024-01-01', tipo: 'Nacional' },
  { id: 2, nombre: 'Día del Trabajador', fecha: '2024-05-01', tipo: 'Nacional' }
]);

const tiposVacaciones = ref([
  { id: 1, nombre: 'Vacaciones Anuales', dias: 22, devengo: 'Anual' },
  { id: 2, nombre: 'Asuntos Propios', dias: 3, devengo: 'Anual' }
]);

const tiposAusencia = ref([
  { id: 1, nombre: 'Baja Médica', requiereJustificante: true },
  { id: 2, nombre: 'Mudanza', requiereJustificante: true },
  { id: 3, nombre: 'Formación', requiereJustificante: false }
]);

// Mock data for Automatizaciones
const automatizaciones = ref([
  { id: 1, nombre: 'Aprobación Inteligente', descripcion: 'Auto-aprobar vacaciones < 3 días si no hay solapamientos.', icono: Umbrella, color: 'text-emerald-500' },
  { id: 2, nombre: 'Alerta de Retrasos', descripcion: 'Notificar al manager si un empleado no ficha tras 15 min.', icono: Bell, color: 'text-rose-500' },
  { id: 3, nombre: 'Onboarding Automático', descripcion: 'Enviar kit de bienvenida al nuevo empleado en su primer día.', icono: Mail, color: 'text-blue-500' },
  { id: 4, nombre: 'Cierre Mensual', descripcion: 'Generar reporte de horas extra el último día de cada mes.', icono: FileText, color: 'text-amber-500' }
]);

// Mock data for Dispositivos
const dispositivos = ref([
  { id: 1, nombre: 'MacBook Pro 16"', tipo: 'PC', terminal: 'Chrome / macOS', ip: '192.168.1.15', ultimaConexion: 'Hace 2 min', activo: true, icono: Monitor },
  { id: 2, nombre: 'iPhone 15 Pro', tipo: 'Móvil', terminal: 'App Talention iOS', ip: '85.23.12.4', ultimaConexion: 'Ayer, 18:45', activo: true, icono: Smartphone },
  { id: 3, nombre: 'iPad Air', tipo: 'Tablet', terminal: 'Safari / iPadOS', ip: '192.168.1.22', ultimaConexion: 'Hace 5 días', activo: false, icono: Tablet }
]);

const themeColors = [
  { id: 'blue', bg: 'bg-blue-600', text: 'text-blue-600', ring: 'focus:ring-blue-500/20', border: 'focus:border-blue-100', shadow: 'shadow-blue-500/10', lightBg: 'bg-blue-50/80' },
  { id: 'indigo', bg: 'bg-indigo-600', text: 'text-indigo-600', ring: 'focus:ring-indigo-500/20', border: 'focus:border-indigo-100', shadow: 'shadow-indigo-500/10', lightBg: 'bg-indigo-50/80' },
  { id: 'emerald', bg: 'bg-emerald-600', text: 'text-emerald-600', ring: 'focus:ring-emerald-500/20', border: 'focus:border-emerald-100', shadow: 'shadow-emerald-500/10', lightBg: 'bg-emerald-50/80' },
  { id: 'rose', bg: 'bg-rose-600', text: 'text-rose-600', ring: 'focus:ring-rose-500/20', border: 'focus:border-rose-100', shadow: 'shadow-rose-500/10', lightBg: 'bg-rose-50/80' },
  { id: 'amber', bg: 'bg-amber-600', text: 'text-amber-600', ring: 'focus:ring-amber-500/20', border: 'focus:border-amber-100', shadow: 'shadow-amber-500/10', lightBg: 'bg-amber-50/80' },
  { id: 'slate', bg: 'bg-slate-700', text: 'text-slate-700', ring: 'focus:ring-slate-500/20', border: 'focus:border-slate-200', shadow: 'shadow-slate-700/10', lightBg: 'bg-slate-50/80' },
];

const currentTheme = computed(() => themeColors.find(c => c.id === state.themeColor) || themeColors[0]);

const activeTab = ref('informacion');
const showModal = ref(false);
const modalType = ref<'centro' | 'departamento' | 'puesto' | 'horario' | 'turno' | 'descanso' | 'fichaje' | 'festivo' | 'vacaciones' | 'ausencia' | 'automatizacion' | 'roles'>('centro');
const modalMode = ref<'add' | 'edit'>('add');
const selectedItem = ref<any>(null);

const showVerificationModal = ref(false);
const pendingRoleAction = ref<(() => void) | null>(null);

const openModal = (type: 'centro' | 'departamento' | 'puesto' | 'horario' | 'turno' | 'descanso' | 'fichaje' | 'festivo' | 'vacaciones' | 'ausencia' | 'automatizacion' | 'roles', mode: 'add' | 'edit', item: any = null) => {
  if (type === 'roles') {
    // Require 2FA for roles configuration
    showVerificationModal.value = true;
    pendingRoleAction.value = () => {
      modalType.value = type;
      modalMode.value = mode;
      selectedItem.value = item ? { ...item } : {};
      showModal.value = true;
      showVerificationModal.value = false;
    };
    return;
  }
  modalType.value = type;
  modalMode.value = mode;
  selectedItem.value = item ? { ...item } : {};
  showModal.value = true;
};

const handleVerificationSuccess = () => {
  if (pendingRoleAction.value) {
    pendingRoleAction.value();
    pendingRoleAction.value = null;
  }
};

const closeModal = () => {
  showModal.value = false;
  selectedItem.value = null;
};

const tabs = [
  { id: 'informacion', name: 'Información', icon: Info },
  { id: 'permisos', name: 'Permisos', icon: Shield },
  { id: 'empresa', name: 'Empresa', icon: Building2 },
  { id: 'horarios', name: 'Horarios', icon: Clock },
  { id: 'calendarios', name: 'Calendarios', icon: CalendarIcon },
  { id: 'automatizaciones', name: 'Automatizaciones', icon: Zap },
  { id: 'dispositivos', name: 'Dispositivos', icon: Smartphone },
];

const handleSave = () => {
  if (selectedItem.value) {
    if (modalType.value === 'festivo') {
      festivos.value.push({ ...selectedItem.value, id: Date.now() });
    } else if (modalType.value === 'vacaciones') {
      vacaciones.value.push({ ...selectedItem.value, id: Date.now() });
    } else if (modalType.value === 'ausencia') {
      ausencias.value.push({ ...selectedItem.value, id: Date.now() });
    } else if (modalType.value === 'centro') {
      centrosTrabajo.value.push({ ...selectedItem.value, id: Date.now() });
    } else if (modalType.value === 'departamento') {
      departamentos.value.push({ ...selectedItem.value, id: Date.now() });
    } else if (modalType.value === 'puesto') {
      puestos.value.push({ ...selectedItem.value, id: Date.now() });
    }
    triggerSuccess('Configuración guardada correctamente');
  }
  
  closeModal();
};
</script>

<template>
  <div :class="['min-h-screen transition-colors duration-500', currentTheme.lightBg]">
    <div class="p-4 md:p-6 lg:p-8 max-w-7xl mx-auto space-y-8">
      <!-- Header -->
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div>
          <h1 class="text-xl font-bold text-slate-800 tracking-tight">Configuración</h1>
          <p class="text-slate-500 text-[10px] mt-1 uppercase tracking-widest">Gestiona los ajustes globales de tu organización.</p>
        </div>
      </div>

      <!-- Success Toast -->
      <Transition
        enter-active-class="transition duration-300 ease-out"
        enter-from-class="transform translate-y-4 opacity-0"
        enter-to-class="transform translate-y-0 opacity-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="transform translate-y-0 opacity-100"
        leave-to-class="transform translate-y-4 opacity-0"
      >
        <div v-if="showSuccessToast" class="fixed bottom-8 right-8 z-[100] flex items-center gap-3 px-6 py-4 bg-emerald-600 text-white rounded-[2rem] shadow-2xl shadow-emerald-500/20">
          <CheckCircle :size="20" />
          <span class="font-bold text-sm">{{ successMessage }}</span>
        </div>
      </Transition>

      <!-- Verification Modal -->
      <VerificacionToken v-if="showVerificationModal" @verified="handleVerificationSuccess" @close="showVerificationModal = false" />

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <!-- Sidebar Tabs -->
        <div class="lg:col-span-3 space-y-2">
          <button 
            v-for="tab in tabs" 
            :key="tab.id"
            @click="activeTab = tab.id"
            :class="[
              'w-full flex items-center gap-3 px-5 py-4 rounded-2xl font-bold text-sm transition-all duration-300 group',
              activeTab === tab.id 
                ? currentTheme.bg + ' text-white shadow-xl ' + currentTheme.shadow
                : 'bg-white text-slate-500 hover:bg-slate-50 border border-slate-100'
            ]"
          >
            <component 
              :is="tab.icon" 
              :size="18" 
              :class="activeTab === tab.id ? 'text-white' : 'text-slate-400 group-hover:' + currentTheme.text" 
            />
            {{ tab.name }}
            <ChevronRight 
              v-if="activeTab === tab.id" 
              :size="14" 
              class="ml-auto opacity-50" 
            />
          </button>
        </div>

        <!-- Content Area -->
        <div class="lg:col-span-9">
          <div class="bg-white rounded-[2.5rem] border border-slate-100 shadow-premium overflow-hidden min-h-[600px]">
            <!-- Tab Content: Información -->
            <div v-if="activeTab === 'informacion'" class="p-8 space-y-10">
              <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
                <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
                  <Info :size="24" />
                </div>
                <div>
                  <h2 class="text-xl font-bold text-slate-800">Información General</h2>
                  <p class="text-slate-400 text-xs font-medium uppercase tracking-widest mt-0.5">Ajustes básicos y datos fiscales</p>
                </div>
              </div>

              <!-- General Section -->
              <div class="space-y-6">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Globe :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">General</h3>
                  </div>
                  <button 
                    @click="saveInfoGeneral"
                    :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]"
                  >
                    <Save :size="14" />
                    Guardar Sección
                  </button>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre de la empresa</label>
                    <input v-model="infoGeneral.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Email para notificaciones</label>
                    <input v-model="infoGeneral.email" type="email" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Idioma de la empresa</label>
                    <select v-model="infoGeneral.idioma" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                      <option>Español</option>
                      <option>Inglés</option>
                    </select>
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Divisa</label>
                    <select v-model="infoGeneral.divisa" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                      <option>Euro (€)</option>
                      <option>Dólar ($)</option>
                    </select>
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">País</label>
                    <input v-model="infoGeneral.pais" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Sector</label>
                    <input v-model="infoGeneral.sector" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                </div>
              </div>

              <!-- Datos Fiscales Section -->
              <div class="space-y-6 pt-6 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <CreditCard :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Datos Fiscales</h3>
                  </div>
                  <button 
                    @click="saveDatosFiscales"
                    :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]"
                  >
                    <Save :size="14" />
                    Guardar Sección
                  </button>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Razón Social</label>
                    <input v-model="datosFiscales.razonSocial" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">CIF</label>
                    <input v-model="datosFiscales.cif" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Domicilio Fiscal</label>
                    <input v-model="datosFiscales.domicilio" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Provincia</label>
                    <input v-model="datosFiscales.provincia" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Municipio</label>
                    <input v-model="datosFiscales.municipio" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Código Postal</label>
                    <input v-model="datosFiscales.cp" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">País</label>
                    <input v-model="datosFiscales.pais" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Email para facturación</label>
                    <input v-model="datosFiscales.emailFacturacion" type="email" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nº Registro Seguridad Social</label>
                    <input v-model="datosFiscales.registroSS" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Teléfono de contacto</label>
                    <input v-model="datosFiscales.telefono" type="tel" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
                  </div>
                </div>
              </div>
            </div>

            <!-- Tab Content: Permisos -->
            <div v-if="activeTab === 'permisos'" class="p-8 space-y-12">
              <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
                <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
                  <Shield :size="24" />
                </div>
                <div>
                  <h2 class="text-lg font-bold text-slate-800">Seguridad y Accesos</h2>
                  <p class="text-slate-400 text-[10px] font-bold uppercase tracking-widest mt-0.5">Configuración de roles y permisos del sistema</p>
                </div>
              </div>

              <!-- Roles y Accesos -->
              <div class="space-y-6">
                <div :class="['p-8 rounded-[2.5rem] border-2 border-dashed transition-all group relative overflow-hidden', currentTheme.lightBg, 'border-' + state.themeColor + '-200']">
                  <div class="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-6">
                    <div class="flex items-center gap-6">
                      <div :class="['w-16 h-16 bg-white rounded-3xl flex items-center justify-center shadow-lg transition-transform group-hover:scale-110', currentTheme.text]">
                        <Shield :size="32" />
                      </div>
                      <div>
                        <h4 class="text-base font-bold text-slate-800">Matriz de Permisos Inteligente</h4>
                        <p class="text-[10px] text-slate-500 mt-1 max-w-md">Define qué acciones pueden realizar los empleados, managers y administradores en cada módulo del sistema.</p>
                      </div>
                    </div>
                    <button 
                      @click="openModal('roles', 'edit')"
                      :class="['px-8 py-4 text-white font-bold rounded-2xl transition-all shadow-xl active:scale-95 flex items-center gap-3', currentTheme.bg, currentTheme.shadow]"
                    >
                      <Settings2 :size="20" />
                      Configurar Accesos
                    </button>
                  </div>
                  <!-- Decorative elements -->
                  <div :class="['absolute -right-10 -top-10 w-40 h-40 rounded-full opacity-10', currentTheme.bg]"></div>
                  <div :class="['absolute -left-10 -bottom-10 w-32 h-32 rounded-full opacity-10', currentTheme.bg]"></div>
                </div>
              </div>
            </div>

            <!-- Tab Content: Automatizaciones -->
            <AdminAutomatizaciones v-if="activeTab === 'automatizaciones'" />
            
            <!-- Tab Content: Empresa -->
            <div v-if="activeTab === 'empresa'" class="p-8 space-y-12">
              <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
                <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
                  <Building2 :size="24" />
                </div>
                <div>
                  <h2 class="text-xl font-bold text-slate-800">Gestión de Estructura</h2>
                  <p class="text-slate-400 text-xs font-medium uppercase tracking-widest mt-0.5">Centros, departamentos y puestos</p>
                </div>
              </div>

              <!-- Centros de Trabajo -->
              <div class="space-y-6">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <MapPin :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Centros de Trabajo</h3>
                  </div>
                  <button 
                    @click="openModal('centro', 'add')"
                    :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]"
                  >
                    <Plus :size="14" />
                    Añadir Centro
                  </button>
                </div>
                
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="centro in centrosTrabajo" :key="centro.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex flex-col md:flex-row md:items-center justify-between gap-4 group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <MapPin :size="18" />
                      </div>
                      <div>
                        <div class="flex items-center gap-2">
                          <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest">{{ centro.codigo }}</span>
                          <h4 class="font-bold text-slate-800">{{ centro.nombre }}</h4>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">{{ centro.direccion }}, {{ centro.municipio }} ({{ centro.provincia }}) - {{ centro.cp }}, {{ centro.pais }}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('centro', 'edit', centro)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Departamentos -->
              <div class="space-y-6 pt-8 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Layers :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Departamentos</h3>
                  </div>
                  <button 
                    @click="openModal('departamento', 'add')"
                    :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]"
                  >
                    <Plus :size="14" />
                    Añadir Departamento
                  </button>
                </div>
                
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="dep in departamentos" :key="dep.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex flex-col md:flex-row md:items-center justify-between gap-4 group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <Layers :size="18" />
                      </div>
                      <div>
                        <div class="flex items-center gap-2">
                          <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest">{{ dep.codigo }}</span>
                          <h4 class="font-bold text-slate-800">{{ dep.nombre }}</h4>
                          <span v-if="dep.principal" class="px-2 py-0.5 bg-emerald-100 text-emerald-700 text-[8px] font-bold rounded uppercase tracking-widest">Principal</span>
                        </div>
                        <p v-if="!dep.principal" class="text-xs text-slate-500 mt-0.5">
                          Pertenece a: {{ departamentos.find(d => d.id === dep.depPrincipalId)?.nombre }}
                        </p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('departamento', 'edit', dep)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Puestos -->
              <div class="space-y-6 pt-8 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Briefcase :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Puestos</h3>
                  </div>
                  <button 
                    @click="openModal('puesto', 'add')"
                    :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]"
                  >
                    <Plus :size="14" />
                    Añadir Puesto
                  </button>
                </div>
                
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="puesto in puestos" :key="puesto.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex flex-col md:flex-row md:items-center justify-between gap-4 group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <Briefcase :size="18" />
                      </div>
                      <div>
                        <div class="flex items-center gap-2">
                          <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest">{{ puesto.codigo }}</span>
                          <h4 class="font-bold text-slate-800">{{ puesto.nombre }}</h4>
                          <span v-if="puesto.manager" class="px-2 py-0.5 bg-amber-100 text-amber-700 text-[8px] font-bold rounded uppercase tracking-widest">Manager</span>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">
                          Departamento: {{ departamentos.find(d => d.id === puesto.departamentoId)?.nombre }}
                        </p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('puesto', 'edit', puesto)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Tab Content: Horarios -->
            <div v-if="activeTab === 'horarios'" class="p-8 space-y-12">
              <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
                <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
                  <Clock :size="24" />
                </div>
                <div>
                  <h2 class="text-xl font-bold text-slate-800">Gestión de Horarios</h2>
                  <p class="text-slate-400 text-xs font-medium uppercase tracking-widest mt-0.5">Turnos, descansos y tipos de fichaje</p>
                </div>
              </div>

              <!-- Horarios Section -->
              <div class="space-y-6">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Clock :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Horarios (Fijos y Flexibles)</h3>
                  </div>
                  <button @click="openModal('horario', 'add')" :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]">
                    <Plus :size="14" /> Añadir Horario
                  </button>
                </div>
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="h in horarios" :key="h.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex items-center justify-between group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <Clock :size="18" />
                      </div>
                      <div>
                        <div class="flex items-center gap-2">
                          <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest">{{ h.codigo }}</span>
                          <h4 class="font-bold text-slate-800">{{ h.nombre }}</h4>
                          <span :class="['px-2 py-0.5 text-[8px] font-bold rounded uppercase tracking-widest', h.tipo === 'Fijo' ? 'bg-blue-100 text-blue-700' : 'bg-purple-100 text-purple-700']">{{ h.tipo }}</span>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">{{ h.horas }}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('horario', 'edit', h)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Turnos Section -->
              <div class="space-y-6 pt-8 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Layers :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Turnos</h3>
                  </div>
                  <button @click="openModal('turno', 'add')" :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]">
                    <Plus :size="14" /> Añadir Turno
                  </button>
                </div>
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="t in turnos" :key="t.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex items-center justify-between group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <Layers :size="18" />
                      </div>
                      <div>
                        <div class="flex items-center gap-2">
                          <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest">{{ t.codigo }}</span>
                          <h4 class="font-bold text-slate-800">{{ t.nombre }}</h4>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">{{ t.horario }}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('turno', 'edit', t)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Descansos Section -->
              <div class="space-y-6 pt-8 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Coffee :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Descansos</h3>
                  </div>
                  <button @click="openModal('descanso', 'add')" :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]">
                    <Plus :size="14" /> Añadir Descanso
                  </button>
                </div>
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="d in descansos" :key="d.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex items-center justify-between group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <Coffee :size="18" />
                      </div>
                      <div>
                        <div class="flex items-center gap-2">
                          <h4 class="font-bold text-slate-800">{{ d.nombre }}</h4>
                          <span v-if="d.obligatorio" class="px-2 py-0.5 bg-amber-100 text-amber-700 text-[8px] font-bold rounded uppercase tracking-widest">Obligatorio</span>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">Duración: {{ d.duracion }}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('descanso', 'edit', d)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Tipo de Fichajes Section -->
              <div class="space-y-6 pt-8 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Smartphone :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Tipo de Fichajes</h3>
                  </div>
                  <button @click="openModal('fichaje', 'add')" :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]">
                    <Plus :size="14" /> Añadir Tipo
                  </button>
                </div>
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="f in tiposFichaje" :key="f.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex items-center justify-between group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <Smartphone :size="18" />
                      </div>
                      <div>
                        <h4 class="font-bold text-slate-800">{{ f.nombre }}</h4>
                        <p class="text-xs text-slate-500 mt-0.5">Estado: <span :class="f.activo ? 'text-emerald-600' : 'text-slate-400'">{{ f.activo ? 'Habilitado' : 'Deshabilitado' }}</span></p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('fichaje', 'edit', f)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Tab Content: Calendarios -->
            <div v-if="activeTab === 'calendarios'" class="p-8 space-y-12">
              <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
                <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
                  <CalendarIcon :size="24" />
                </div>
                <div>
                  <h2 class="text-xl font-bold text-slate-800">Calendarios Laborales</h2>
                  <p class="text-slate-400 text-xs font-medium uppercase tracking-widest mt-0.5">Festivos, vacaciones y ausencias</p>
                </div>
              </div>

              <!-- Festivos Section -->
              <div class="space-y-6">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <CalendarIcon :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Festivos</h3>
                  </div>
                  <button @click="openModal('festivo', 'add')" :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]">
                    <Plus :size="14" /> Añadir Festivo
                  </button>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div v-for="f in festivos" :key="f.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex items-center justify-between group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <CalendarIcon :size="18" />
                      </div>
                      <div>
                        <h4 class="font-bold text-slate-800">{{ f.nombre }}</h4>
                        <p class="text-xs text-slate-500 mt-0.5">{{ f.fecha }} ({{ f.tipo }})</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('festivo', 'edit', f)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Tipo de Vacaciones Section -->
              <div class="space-y-6 pt-8 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <Umbrella :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Tipo de Vacaciones</h3>
                  </div>
                  <button @click="openModal('vacaciones', 'add')" :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]">
                    <Plus :size="14" /> Añadir Tipo
                  </button>
                </div>
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="v in tiposVacaciones" :key="v.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex items-center justify-between group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <Umbrella :size="18" />
                      </div>
                      <div>
                        <h4 class="font-bold text-slate-800">{{ v.nombre }}</h4>
                        <p class="text-xs text-slate-500 mt-0.5">{{ v.dias }} días al año (Devengo: {{ v.devengo }})</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('vacaciones', 'edit', v)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Tipos de Ausencia Section -->
              <div class="space-y-6 pt-8 border-t border-slate-50">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2 text-slate-800">
                    <AlertCircle :size="18" :class="currentTheme.text" />
                    <h3 class="font-bold text-sm uppercase tracking-wider">Tipos de Ausencia</h3>
                  </div>
                  <button @click="openModal('ausencia', 'add')" :class="['px-4 py-2 text-white text-[10px] font-bold uppercase tracking-widest rounded-xl transition-all flex items-center gap-2 shadow-sm', currentTheme.bg]">
                    <Plus :size="14" /> Añadir Ausencia
                  </button>
                </div>
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="a in tiposAusencia" :key="a.id" class="p-5 bg-slate-50 rounded-2xl border border-slate-100 flex items-center justify-between group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-4">
                      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center text-slate-400 shadow-sm">
                        <AlertCircle :size="18" />
                      </div>
                      <div>
                        <h4 class="font-bold text-slate-800">{{ a.nombre }}</h4>
                        <p class="text-xs text-slate-500 mt-0.5">Justificante: {{ a.requiereJustificante ? 'Obligatorio' : 'No requerido' }}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2">
                      <button @click="openModal('ausencia', 'edit', a)" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-all">
                        <Edit2 :size="16" />
                      </button>
                      <button class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-all">
                        <Trash2 :size="16" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Tab Content: Automatizaciones -->
            <div v-if="activeTab === 'automatizaciones'" class="p-8 space-y-12">
              <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
                <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
                  <Zap :size="24" />
                </div>
                <div>
                  <h2 class="text-xl font-bold text-slate-800">Flujos de Trabajo Inteligentes</h2>
                  <p class="text-slate-400 text-xs font-medium uppercase tracking-widest mt-0.5">Automatiza procesos y ahorra tiempo</p>
                </div>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div v-for="auto in automatizaciones" :key="auto.id" class="p-6 bg-slate-50 rounded-[2rem] border border-slate-100 space-y-4 group hover:bg-white hover:shadow-xl transition-all cursor-pointer">
                  <div class="flex items-center justify-between">
                    <div :class="['w-12 h-12 bg-white rounded-2xl flex items-center justify-center shadow-sm group-hover:scale-110 transition-transform', auto.color]">
                      <component :is="auto.icono" :size="24" />
                    </div>
                    <div class="relative inline-flex items-center cursor-pointer">
                      <input type="checkbox" class="sr-only peer" checked>
                      <div :class="['w-10 h-5 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[\'\'] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all', 'peer-checked:' + currentTheme.bg]"></div>
                    </div>
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-800">{{ auto.nombre }}</h4>
                    <p class="text-xs text-slate-500 mt-1 leading-relaxed">{{ auto.descripcion }}</p>
                  </div>
                  <div class="pt-2 flex items-center gap-2 text-[10px] font-bold text-slate-400 uppercase tracking-widest">
                    <Settings2 :size="12" />
                    Configurar parámetros
                  </div>
                </div>
              </div>

              <div class="p-8 bg-gradient-to-br from-slate-800 to-slate-900 rounded-[2.5rem] text-white overflow-hidden relative">
                <div class="relative z-10 space-y-4 max-w-md">
                  <h3 class="text-2xl font-bold leading-tight">¿Tienes una idea para una nueva automatización?</h3>
                  <p class="text-slate-400 text-sm">Nuestro motor de IA puede crear flujos personalizados basados en tus necesidades específicas.</p>
                  <button :class="['px-6 py-3 rounded-2xl font-bold text-sm transition-all active:scale-95', currentTheme.bg]">
                    Solicitar Automatización IA
                  </button>
                </div>
                <Zap :size="200" class="absolute -right-10 -bottom-10 text-white/5 rotate-12" />
              </div>
            </div>

            <!-- Tab Content: Dispositivos -->
            <div v-if="activeTab === 'dispositivos'" class="p-8 space-y-12">
              <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
                <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
                  <Smartphone :size="24" />
                </div>
                <div>
                  <h2 class="text-xl font-bold text-slate-800">Dispositivos y Conexiones</h2>
                  <p class="text-slate-400 text-xs font-medium uppercase tracking-widest mt-0.5">Control de sesiones y terminales</p>
                </div>
              </div>

              <div class="space-y-6">
                <div class="flex items-center gap-2 text-slate-800">
                  <Monitor :size="18" :class="currentTheme.text" />
                  <h3 class="font-bold text-sm uppercase tracking-wider">Sesiones Activas</h3>
                </div>
                
                <div class="grid grid-cols-1 gap-4">
                  <div v-for="disp in dispositivos" :key="disp.id" class="p-6 bg-slate-50 rounded-3xl border border-slate-100 flex flex-col md:flex-row md:items-center justify-between gap-6 group hover:bg-white hover:shadow-md transition-all">
                    <div class="flex items-center gap-5">
                      <div :class="['w-14 h-14 bg-white rounded-2xl flex items-center justify-center shadow-sm transition-colors', disp.activo ? currentTheme.text : 'text-slate-300']">
                        <component :is="disp.icono" :size="28" />
                      </div>
                      <div>
                        <div class="flex items-center gap-3">
                          <h4 class="font-bold text-slate-800 text-lg">{{ disp.nombre }}</h4>
                          <span v-if="disp.id === 1" class="px-2 py-0.5 bg-blue-100 text-blue-700 text-[8px] font-bold rounded uppercase tracking-widest">Este dispositivo</span>
                        </div>
                        <div class="flex flex-wrap items-center gap-x-4 gap-y-1 mt-1">
                          <p class="text-xs text-slate-500 flex items-center gap-1.5">
                            <span class="w-1.5 h-1.5 rounded-full" :class="disp.activo ? 'bg-emerald-500' : 'bg-slate-300'"></span>
                            {{ disp.terminal }}
                          </p>
                          <p class="text-xs text-slate-400 font-medium">IP: {{ disp.ip }}</p>
                          <p class="text-xs text-slate-400 font-medium">Última conexión: {{ disp.ultimaConexion }}</p>
                        </div>
                      </div>
                    </div>
                    <button 
                      v-if="disp.activo"
                      class="px-5 py-2.5 text-rose-600 font-bold text-xs uppercase tracking-widest bg-rose-50 hover:bg-rose-100 rounded-xl transition-all flex items-center gap-2"
                    >
                      <LogOut :size="14" />
                      Cerrar Sesión
                    </button>
                    <button 
                      v-else
                      class="px-5 py-2.5 text-slate-400 font-bold text-xs uppercase tracking-widest bg-slate-100 rounded-xl cursor-not-allowed"
                    >
                      Desconectado
                    </button>
                  </div>
                </div>
              </div>

              <div class="p-8 bg-slate-50 rounded-[2.5rem] border border-dashed border-slate-200 flex flex-col items-center text-center space-y-4">
                <div class="w-16 h-16 bg-white rounded-full flex items-center justify-center text-slate-300 shadow-sm">
                  <Plus :size="32" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-800">Vincular nuevo terminal</h4>
                  <p class="text-xs text-slate-500 mt-1 max-w-xs">Escanea el código QR desde el nuevo dispositivo para autorizar el acceso a la plataforma.</p>
                </div>
                <button :class="['px-6 py-2.5 text-white font-bold text-xs uppercase tracking-widest rounded-xl transition-all', currentTheme.bg]">
                  Generar Código QR
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Modal for Management -->
    <div v-if="showModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
      <div class="bg-white w-full max-w-2xl rounded-[2.5rem] shadow-2xl overflow-hidden animate-in fade-in zoom-in duration-300">
        <div class="p-8 border-b border-slate-50 flex items-center justify-between">
          <div class="flex items-center gap-4">
            <div :class="['p-3 rounded-2xl', currentTheme.lightBg, currentTheme.text]">
              <MapPin v-if="modalType === 'centro'" :size="24" />
              <Layers v-else-if="modalType === 'departamento' || modalType === 'turno'" :size="24" />
              <Briefcase v-else-if="modalType === 'puesto'" :size="24" />
              <Clock v-else-if="modalType === 'horario'" :size="24" />
              <Coffee v-else-if="modalType === 'descanso'" :size="24" />
              <Smartphone v-else-if="modalType === 'fichaje'" :size="24" />
              <CalendarIcon v-else-if="modalType === 'festivo'" :size="24" />
              <Umbrella v-else-if="modalType === 'vacaciones'" :size="24" />
              <AlertCircle v-else-if="modalType === 'ausencia'" :size="24" />
              <Shield v-else-if="modalType === 'roles'" :size="24" />
              <Zap v-else :size="24" />
            </div>
            <div>
              <h3 class="text-xl font-bold text-slate-800">
                {{ modalMode === 'add' ? 'Añadir' : 'Editar' }} 
                {{ 
                  modalType === 'centro' ? 'Centro de Trabajo' : 
                  modalType === 'departamento' ? 'Departamento' : 
                  modalType === 'puesto' ? 'Puesto' :
                  modalType === 'horario' ? 'Horario' :
                  modalType === 'turno' ? 'Turno' :
                  modalType === 'descanso' ? 'Descanso' :
                  modalType === 'fichaje' ? 'Tipo de Fichaje' :
                  modalType === 'festivo' ? 'Festivo' :
                  modalType === 'vacaciones' ? 'Tipo de Vacaciones' :
                  modalType === 'ausencia' ? 'Tipo de Ausencia' :
                  modalType === 'roles' ? 'Roles y Accesos' :
                  'Automatización'
                }}
              </h3>
              <p class="text-slate-400 text-[10px] font-bold uppercase tracking-widest mt-0.5">Completa los campos requeridos</p>
            </div>
          </div>
          <button @click="closeModal" class="p-2 hover:bg-slate-50 rounded-xl transition-colors text-slate-400">
            <Plus :size="24" class="rotate-45" />
          </button>
        </div>

        <div class="p-8 max-h-[60vh] overflow-y-auto">
          <!-- Centro Form -->
          <div v-if="modalType === 'centro'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Código</label>
              <input v-model="selectedItem.codigo" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="md:col-span-2 space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Dirección</label>
              <input v-model="selectedItem.direccion" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Municipio</label>
              <input v-model="selectedItem.municipio" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Provincia</label>
              <input v-model="selectedItem.provincia" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Código Postal</label>
              <input v-model="selectedItem.cp" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">País</label>
              <input v-model="selectedItem.pais" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
          </div>

          <!-- Departamento Form -->
          <div v-else-if="modalType === 'departamento'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Código</label>
              <input v-model="selectedItem.codigo" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Principal</label>
              <select v-model="selectedItem.principal" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option :value="true">Sí</option>
                <option :value="false">No</option>
              </select>
            </div>
            <div v-if="!selectedItem.principal" class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Departamento Principal</label>
              <select v-model="selectedItem.depPrincipalId" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option v-for="d in departamentos.filter(d => d.principal)" :key="d.id" :value="d.id">{{ d.nombre }}</option>
              </select>
            </div>
          </div>

          <!-- Puesto Form -->
          <div v-else-if="modalType === 'puesto'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Código</label>
              <input v-model="selectedItem.codigo" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Departamento</label>
              <select v-model="selectedItem.departamentoId" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option v-for="d in departamentos" :key="d.id" :value="d.id">{{ d.nombre }}</option>
              </select>
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Manager</label>
              <select v-model="selectedItem.manager" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option :value="true">Sí</option>
                <option :value="false">No</option>
              </select>
            </div>
          </div>

          <!-- Horario Form -->
          <div v-else-if="modalType === 'horario'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Código</label>
              <input v-model="selectedItem.codigo" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Tipo</label>
              <select v-model="selectedItem.tipo" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option value="Fijo">Fijo</option>
                <option value="Flexible">Flexible</option>
              </select>
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Horas Semanales</label>
              <input v-model="selectedItem.horas" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
          </div>

          <!-- Turno Form -->
          <div v-else-if="modalType === 'turno'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Código</label>
              <input v-model="selectedItem.codigo" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="md:col-span-2 space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Horario (Ej: 08:00 - 16:00)</label>
              <input v-model="selectedItem.horario" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
          </div>

          <!-- Festivo Form -->
          <div v-else-if="modalType === 'festivo'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre del Festivo</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Fecha</label>
              <input v-model="selectedItem.fecha" type="date" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Tipo</label>
              <select v-model="selectedItem.tipo" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option value="Nacional">Nacional</option>
                <option value="Regional">Regional</option>
                <option value="Local">Local</option>
              </select>
            </div>
          </div>

          <!-- Descanso Form -->
          <div v-else-if="modalType === 'descanso'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre del Descanso</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Duración (Ej: 15 min)</label>
              <input v-model="selectedItem.duracion" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Obligatorio</label>
              <select v-model="selectedItem.obligatorio" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option :value="true">Sí</option>
                <option :value="false">No</option>
              </select>
            </div>
          </div>

          <!-- Tipo Fichaje Form -->
          <div v-else-if="modalType === 'fichaje'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre del Método</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Estado</label>
              <select v-model="selectedItem.activo" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option :value="true">Habilitado</option>
                <option :value="false">Deshabilitado</option>
              </select>
            </div>
          </div>

          <!-- Vacaciones Form -->
          <div v-else-if="modalType === 'vacaciones'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre del Tipo</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Días Anuales</label>
              <input v-model="selectedItem.dias" type="number" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Tipo de Devengo</label>
              <select v-model="selectedItem.devengo" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option value="Anual">Anual</option>
                <option value="Mensual">Mensual</option>
              </select>
            </div>
          </div>

          <!-- Ausencia Form -->
          <div v-else-if="modalType === 'ausencia'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Nombre de la Ausencia</label>
              <input v-model="selectedItem.nombre" type="text" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium" />
            </div>
            <div class="space-y-2">
              <label class="text-[10px] font-bold text-slate-400 uppercase tracking-widest ml-1">Requiere Justificante</label>
              <select v-model="selectedItem.requiereJustificante" class="w-full px-5 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all text-slate-700 font-medium appearance-none">
                <option :value="true">Sí</option>
                <option :value="false">No</option>
              </select>
            </div>
          </div>

          <!-- Roles and Permissions Form -->
          <div v-else-if="modalType === 'roles'" class="space-y-8">
            <div class="flex p-1 bg-slate-100 rounded-2xl">
              <button 
                v-for="role in (['empleado', 'rrhh', 'admin'] as const)" 
                :key="role"
                @click="activeRoleTab = role"
                :class="[
                  'flex-1 py-2.5 rounded-xl text-[10px] font-bold uppercase tracking-widest transition-all',
                  activeRoleTab === role ? 'bg-white text-slate-800 shadow-sm' : 'text-slate-500 hover:text-slate-700'
                ]"
              >
                {{ role }}
              </button>
            </div>

            <div class="space-y-4">
              <div v-for="(value, key) in rolesPermissions[activeRoleTab]" :key="key" class="flex items-center justify-between p-4 bg-slate-50 rounded-2xl border border-slate-100 group hover:bg-white transition-all">
                <div class="flex items-center gap-3">
                  <div :class="['w-8 h-8 rounded-lg flex items-center justify-center', currentTheme.lightBg, currentTheme.text]">
                    <Lock :size="14" />
                  </div>
                  <span class="text-xs font-semibold text-slate-600 capitalize tracking-tight">{{ String(key).replace(/([A-Z])/g, ' $1').trim() }}</span>
                </div>
                <div class="relative inline-flex items-center cursor-pointer">
                  <input type="checkbox" v-model="(rolesPermissions[activeRoleTab] as any)[key]" class="sr-only peer">
                  <div :class="['w-11 h-6 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[\'\'] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all', 'peer-checked:' + currentTheme.bg]"></div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="p-8 bg-slate-50 flex items-center justify-end gap-4">
          <button @click="closeModal" class="px-6 py-2.5 text-slate-500 font-bold text-sm hover:bg-slate-100 rounded-2xl transition-all">
            Cancelar
          </button>
          <button 
            @click="closeModal"
            :class="['px-8 py-2.5 text-white font-bold text-sm rounded-2xl transition-all shadow-lg active:scale-95', currentTheme.bg, currentTheme.shadow]"
          >
            {{ modalMode === 'add' ? 'Crear' : 'Guardar' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Custom select styling */
select {
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 24 24' stroke='%2394a3b8' stroke-width='2'%3E%3Cpath stroke-linecap='round' stroke-linejoin='round' d='M19 9l-7 7-7-7'%3E%3C/path%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 1.25rem center;
  background-size: 1rem;
}
</style>
