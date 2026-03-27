<script setup lang="ts">
import { ref, computed } from 'vue';
import { 
  Search,
  Filter,
  Plus,
  History,
  LayoutDashboard,
  Download,
  ChevronRight,
  ChevronLeft,
  X,
  Clock,
  Calendar,
  User,
  ArrowUpRight,
  ArrowDownRight,
  MoreHorizontal,
  CheckCircle2,
  AlertCircle,
  Coins,
  Palmtree,
  Info
} from 'lucide-vue-next';
import { Motion } from '@motionone/vue';
import Card from '@/components/common/Card.vue';

// View state
const currentView = ref<'dashboard' | 'history'>('dashboard');
const searchQuery = ref('');
const selectedDept = ref('Todos');
const isRegisterModalOpen = ref(false);

// Mock Data: Departments
const departments = ['Todos', 'IT', 'RRHH', 'Ventas', 'Marketing', 'Operaciones'];

// Mock Data: Employees
const employees = ref([
  {
    id: 1,
    name: 'Juan Pérez',
    avatar: 'https://picsum.photos/seed/juan/100/100',
    position: 'Senior Product Designer',
    dept: 'IT',
    balance: 12.5,
    compensationPref: 'days' // 'money' or 'days'
  },
  {
    id: 2,
    name: 'María García',
    avatar: 'https://picsum.photos/seed/maria/100/100',
    position: 'HR Manager',
    dept: 'RRHH',
    balance: -2.0,
    compensationPref: 'money'
  },
  {
    id: 3,
    name: 'Carlos Rodríguez',
    avatar: 'https://picsum.photos/seed/carlos/100/100',
    position: 'Backend Developer',
    dept: 'IT',
    balance: 0,
    compensationPref: 'days'
  },
  {
    id: 4,
    name: 'Ana Martínez',
    avatar: 'https://picsum.photos/seed/ana/100/100',
    position: 'Sales Executive',
    dept: 'Ventas',
    balance: 8.75,
    compensationPref: 'money'
  },
  {
    id: 5,
    name: 'Laura López',
    avatar: 'https://picsum.photos/seed/laura/100/100',
    position: 'Marketing Specialist',
    dept: 'Marketing',
    balance: 4.5,
    compensationPref: 'days'
  },
  {
    id: 6,
    name: 'David Ruiz',
    avatar: 'https://picsum.photos/seed/david/100/100',
    position: 'DevOps Engineer',
    dept: 'IT',
    balance: 15.0,
    compensationPref: 'days'
  }
]);

// Mock Data: Movements (History)
const movements = ref([
  {
    id: 1,
    date: '2026-03-26',
    employee: 'Juan Pérez',
    type: 'entry',
    hours: 2.5,
    compensation: 'days',
    concept: 'Exceso de jornada - Lanzamiento v2',
    status: 'validated'
  },
  {
    id: 2,
    date: '2026-03-25',
    employee: 'Ana Martínez',
    type: 'entry',
    hours: 4.0,
    compensation: 'money',
    concept: 'Evento fin de semana',
    status: 'validated'
  },
  {
    id: 3,
    date: '2026-03-24',
    employee: 'María García',
    type: 'exit',
    hours: 2.0,
    compensation: 'money',
    concept: 'Compensación económica nómina marzo',
    status: 'validated'
  },
  {
    id: 4,
    date: '2026-03-22',
    employee: 'David Ruiz',
    type: 'entry',
    hours: 3.5,
    compensation: 'days',
    concept: 'Guardia fin de semana',
    status: 'validated'
  },
  {
    id: 5,
    date: '2026-03-20',
    employee: 'Laura López',
    type: 'exit',
    hours: 4.0,
    compensation: 'days',
    concept: 'Tarde libre compensada',
    status: 'validated'
  }
]);

// Filtered Employees
const filteredEmployees = computed(() => {
  return employees.value.filter(emp => {
    const matchesSearch = emp.name.toLowerCase().includes(searchQuery.value.toLowerCase());
    const matchesDept = selectedDept.value === 'Todos' || emp.dept === selectedDept.value;
    return matchesSearch && matchesDept;
  });
});

// History Filters
const historyFilterEmployee = ref('Todos');
const historyFilterType = ref('all');
const historyFilterComp = ref('all');
const historyDateFrom = ref('');
const historyDateTo = ref('');
const currentPage = ref(1);
const itemsPerPage = 20;

const filteredMovements = computed(() => {
  let result = movements.value.filter(move => {
    const matchesEmployee = historyFilterEmployee.value === 'Todos' || move.employee === historyFilterEmployee.value;
    const matchesType = historyFilterType.value === 'all' || move.type === historyFilterType.value;
    const matchesComp = historyFilterComp.value === 'all' || move.compensation === historyFilterComp.value;
    
    let matchesDate = true;
    if (historyDateFrom.value) {
      matchesDate = matchesDate && move.date >= historyDateFrom.value;
    }
    if (historyDateTo.value) {
      matchesDate = matchesDate && move.date <= historyDateTo.value;
    }
    
    return matchesEmployee && matchesType && matchesComp && matchesDate;
  });

  // Sort by date descending
  return result.sort((a, b) => new Date(b.date).getTime() - new Date(a.date).getTime());
});

const paginatedMovements = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  const end = start + itemsPerPage;
  return filteredMovements.value.slice(start, end);
});

const totalPages = computed(() => Math.ceil(filteredMovements.value.length / itemsPerPage) || 1);

// Summary Stats for History
const historyStats = computed(() => {
  const totalAcc = filteredMovements.value
    .filter(m => m.type === 'entry')
    .reduce((acc, m) => acc + m.hours, 0);
  const totalComp = filteredMovements.value
    .filter(m => m.type === 'exit')
    .reduce((acc, m) => acc + m.hours, 0);
  return {
    totalAcc,
    totalComp,
    net: totalAcc - totalComp
  };
});

// Form for new movement
const isRedeemModalOpen = ref(false);
const newMovement = ref({
  employeeId: '',
  type: 'entry',
  hours: 0,
  minutes: 0,
  date: new Date().toISOString().split('T')[0],
  concept: '',
  compensation: 'days'
});

const redeemForm = ref({
  employeeId: '',
  hours: 0,
  minutes: 0,
  date: new Date().toISOString().split('T')[0],
  compensation: 'days',
  concept: 'Canje de horas acumuladas'
});

const formatHours = (hours: number) => {
  const absHours = Math.abs(hours);
  const h = Math.floor(absHours);
  const m = Math.round((absHours - h) * 60);
  const sign = hours > 0 ? '+' : (hours < 0 ? '-' : '');
  return `${sign}${h}h ${m > 0 ? m + 'min' : '00min'}`;
};

const getBalanceColor = (balance: number) => {
  if (balance > 0) return 'text-emerald-600 bg-emerald-50 border-emerald-100';
  if (balance < 0) return 'text-rose-600 bg-rose-50 border-rose-100';
  return 'text-slate-500 bg-slate-50 border-slate-100';
};

const openHistoryForEmployee = (employeeName: string) => {
  historyFilterEmployee.value = employeeName;
  currentView.value = 'history';
  currentPage.value = 1;
};

const handleRegister = () => {
  // Simulate saving
  const emp = employees.value.find(e => e.id === Number(newMovement.value.employeeId));
  if (emp) {
    const totalHours = newMovement.value.hours + (newMovement.value.minutes / 60);
    movements.value.unshift({
      id: Date.now(),
      date: newMovement.value.date,
      employee: emp.name,
      type: newMovement.value.type as 'entry' | 'exit',
      hours: totalHours,
      compensation: newMovement.value.compensation,
      concept: newMovement.value.concept,
      status: 'validated'
    });
    
    // Update balance
    if (newMovement.value.type === 'entry') {
      emp.balance += totalHours;
    } else {
      emp.balance -= totalHours;
    }
  }
  isRegisterModalOpen.value = false;
  // Reset form
  newMovement.value = {
    employeeId: '',
    type: 'entry',
    hours: 0,
    minutes: 0,
    date: new Date().toISOString().split('T')[0],
    concept: '',
    compensation: 'days'
  };
};

const handleRedeem = () => {
  const emp = employees.value.find(e => e.id === Number(redeemForm.value.employeeId));
  if (emp) {
    const totalHours = redeemForm.value.hours + (redeemForm.value.minutes / 60);
    movements.value.unshift({
      id: Date.now(),
      date: redeemForm.value.date,
      employee: emp.name,
      type: 'exit',
      hours: totalHours,
      compensation: redeemForm.value.compensation,
      concept: redeemForm.value.concept,
      status: 'validated'
    });
    
    emp.balance -= totalHours;
  }
  isRedeemModalOpen.value = false;
  redeemForm.value = {
    employeeId: '',
    hours: 0,
    minutes: 0,
    date: new Date().toISOString().split('T')[0],
    compensation: 'days',
    concept: 'Canje de horas acumuladas'
  };
};

const exportCSV = () => {
  const headers = ['Fecha', 'Empleado', 'Tipo', 'Horas', 'Compensación', 'Concepto'];
  const rows = filteredMovements.value.map(m => [
    m.date,
    m.employee,
    m.type === 'entry' ? 'Entrada' : 'Salida',
    m.hours.toFixed(2),
    m.compensation === 'days' ? 'Días libres' : 'Económica',
    m.concept
  ]);
  
  const csvContent = "data:text/csv;charset=utf-8," 
    + headers.join(",") + "\n" 
    + rows.map(e => e.join(",")).join("\n");
    
  const encodedUri = encodeURI(csvContent);
  const link = document.createElement("a");
  link.setAttribute("href", encodedUri);
  link.setAttribute("download", "bolsa_horas_reporte.csv");
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
};

</script>

<template>
  <div class="p-6 max-w-7xl mx-auto space-y-8">
    <!-- View Switcher & Header -->
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
      <div class="flex items-center gap-4">
        <div class="p-3 bg-indigo-600 rounded-2xl text-white shadow-lg shadow-indigo-200">
          <Clock :size="24" />
        </div>
        <div>
          <h1 class="text-2xl font-bold text-slate-900">Bolsa de Horas</h1>
          <p class="text-sm text-slate-500 font-medium">Gestión administrativa de tiempo extra y compensaciones</p>
        </div>
      </div>

      <div class="flex items-center bg-white p-1 rounded-2xl border border-slate-100 shadow-sm self-start md:self-center">
        <button 
          @click="currentView = 'dashboard'"
          :class="['flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-bold transition-all', currentView === 'dashboard' ? 'bg-indigo-50 text-indigo-700 shadow-sm' : 'text-slate-500 hover:bg-slate-50']"
        >
          <LayoutDashboard :size="16" />
          Dashboard
        </button>
        <button 
          @click="currentView = 'history'"
          :class="['flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-bold transition-all', currentView === 'history' ? 'bg-indigo-50 text-indigo-700 shadow-sm' : 'text-slate-500 hover:bg-slate-50']"
        >
          <History :size="16" />
          Historial y Reportes
        </button>
      </div>
    </div>

    <!-- VISTA 1: DASHBOARD -->
    <template v-if="currentView === 'dashboard'">
      <!-- Filters & Search -->
      <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
        <div class="md:col-span-2 relative">
          <Search class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" :size="18" />
          <input 
            v-model="searchQuery"
            type="text" 
            placeholder="Buscar empleado por nombre..." 
            class="w-full pl-11 pr-4 py-3 bg-white border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 transition-all shadow-sm"
          />
        </div>
        <div class="relative">
          <Filter class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" :size="18" />
          <select 
            v-model="selectedDept"
            class="w-full pl-11 pr-4 py-3 bg-white border border-slate-100 rounded-2xl text-sm appearance-none focus:outline-none focus:ring-2 focus:ring-indigo-500/20 transition-all shadow-sm"
          >
            <option v-for="dept in departments" :key="dept" :value="dept">{{ dept }}</option>
          </select>
        </div>
        <div class="flex gap-3">
          <button 
            @click="isRedeemModalOpen = true"
            class="flex items-center justify-center gap-2 px-6 py-3 bg-white border border-slate-200 text-slate-700 rounded-2xl font-bold text-sm hover:bg-slate-50 transition-all shadow-sm"
          >
            <Palmtree :size="18" class="text-emerald-500" />
            Canjear horas
          </button>
          <button 
            @click="isRegisterModalOpen = true"
            class="flex items-center justify-center gap-2 px-6 py-3 bg-indigo-600 text-white rounded-2xl font-bold text-sm hover:bg-indigo-700 transition-all shadow-lg shadow-indigo-100"
          >
            <Plus :size="18" />
            Registrar horas
          </button>
        </div>
      </div>

      <!-- Employee Cards Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <Motion 
          v-for="(emp, index) in filteredEmployees" 
          :key="emp.id"
          :initial="{ opacity: 0, y: 20 }"
          :animate="{ opacity: 1, y: 0 }"
          :transition="{ delay: index * 0.05 }"
        >
          <Card variant="white" class="group hover:shadow-xl hover:shadow-indigo-50/50 transition-all duration-300 border-slate-100">
            <div class="flex items-start justify-between mb-6">
              <div class="flex items-center gap-4">
                <img :src="emp.avatar" class="w-12 h-12 rounded-2xl object-cover border-2 border-slate-50 shadow-sm" />
                <div>
                  <h3 class="font-bold text-slate-900 leading-tight">{{ emp.name }}</h3>
                  <p class="text-[11px] text-slate-400 font-bold uppercase tracking-wider mt-0.5">{{ emp.position }}</p>
                </div>
              </div>
              <div class="flex gap-1">
                <span v-if="emp.compensationPref === 'money'" class="p-1.5 bg-amber-50 text-amber-600 rounded-lg" title="Preferencia: Económica">
                  <Coins :size="14" />
                </span>
                <span v-else class="p-1.5 bg-emerald-50 text-emerald-600 rounded-lg" title="Preferencia: Días libres">
                  <Palmtree :size="14" />
                </span>
              </div>
            </div>

            <div class="flex items-end justify-between">
              <div>
                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest block mb-1">Saldo Actual</span>
                <div 
                  :class="['inline-flex items-center px-3 py-1.5 rounded-xl text-lg font-bold border shadow-sm', getBalanceColor(emp.balance)]"
                >
                  {{ formatHours(emp.balance) }}
                </div>
              </div>
              <button 
                @click="openHistoryForEmployee(emp.name)"
                class="flex items-center gap-1.5 text-xs font-bold text-indigo-600 hover:text-indigo-800 transition-colors group/btn"
              >
                Ver historial
                <ChevronRight :size="14" class="group-hover/btn:translate-x-0.5 transition-transform" />
              </button>
            </div>
          </Card>
        </Motion>
      </div>
    </template>

    <!-- VISTA 2: HISTORIAL Y REPORTES -->
    <template v-else>
      <!-- History Filters -->
      <div class="bg-white p-6 rounded-3xl border border-slate-100 shadow-sm space-y-6">
        <div class="flex items-center gap-2 text-slate-900 font-bold">
          <Filter :size="18" class="text-indigo-600" />
          <h2>Filtros de Búsqueda</h2>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
          <div class="space-y-1.5">
            <label class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Empleado</label>
            <select v-model="historyFilterEmployee" class="w-full p-2.5 bg-slate-50 border border-slate-100 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20">
              <option value="Todos">Todos los empleados</option>
              <option v-for="emp in employees" :key="emp.id" :value="emp.name">{{ emp.name }}</option>
            </select>
          </div>
          <div class="space-y-1.5">
            <label class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Tipo de Movimiento</label>
            <select v-model="historyFilterType" class="w-full p-2.5 bg-slate-50 border border-slate-100 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20">
              <option value="all">Todos</option>
              <option value="entry">Entradas (+)</option>
              <option value="exit">Salidas (-)</option>
            </select>
          </div>
          <div class="space-y-1.5">
            <label class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Compensación</label>
            <select v-model="historyFilterComp" class="w-full p-2.5 bg-slate-50 border border-slate-100 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20">
              <option value="all">Todas</option>
              <option value="money">Económica</option>
              <option value="days">Días libres</option>
            </select>
          </div>
          <div class="space-y-1.5">
            <label class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Rango de Fechas</label>
            <div class="flex gap-2">
              <input v-model="historyDateFrom" type="date" class="w-full p-2.5 bg-slate-50 border border-slate-100 rounded-xl text-[11px] focus:outline-none focus:ring-2 focus:ring-indigo-500/20" />
              <input v-model="historyDateTo" type="date" class="w-full p-2.5 bg-slate-50 border border-slate-100 rounded-xl text-[11px] focus:outline-none focus:ring-2 focus:ring-indigo-500/20" />
            </div>
          </div>
        </div>
      </div>

      <!-- Summary Stats -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <Card variant="white" class="border-slate-100">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-1">Total Acumulado</p>
              <h4 class="text-2xl font-bold text-emerald-600">{{ formatHours(historyStats.totalAcc) }}</h4>
            </div>
            <div class="p-3 bg-emerald-50 text-emerald-600 rounded-2xl">
              <ArrowUpRight :size="24" />
            </div>
          </div>
        </Card>
        <Card variant="white" class="border-slate-100">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-1">Total Compensado</p>
              <h4 class="text-2xl font-bold text-rose-600">{{ formatHours(-historyStats.totalComp) }}</h4>
            </div>
            <div class="p-3 bg-rose-50 text-rose-600 rounded-2xl">
              <ArrowDownRight :size="24" />
            </div>
          </div>
        </Card>
        <Card variant="white" class="border-slate-100">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-1">Saldo Neto Período</p>
              <h4 :class="['text-2xl font-bold', historyStats.net >= 0 ? 'text-indigo-600' : 'text-rose-600']">
                {{ formatHours(historyStats.net) }}
              </h4>
            </div>
            <div class="p-3 bg-indigo-50 text-indigo-600 rounded-2xl">
              <Clock :size="24" />
            </div>
          </div>
        </Card>
      </div>

      <!-- Movements Table -->
      <div class="bg-white rounded-3xl border border-slate-100 shadow-sm overflow-hidden">
        <div class="p-6 border-b border-slate-50 flex items-center justify-between">
          <h3 class="font-bold text-slate-900">Listado de Movimientos</h3>
          <button 
            @click="exportCSV"
            class="flex items-center gap-2 px-4 py-2 bg-slate-900 text-white rounded-xl text-xs font-bold hover:bg-slate-800 transition-all"
          >
            <Download :size="14" />
            Exportar CSV
          </button>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-50/50">
                <th class="px-6 py-4 text-[10px] font-bold text-slate-400 uppercase tracking-wider">Fecha</th>
                <th class="px-6 py-4 text-[10px] font-bold text-slate-400 uppercase tracking-wider">Empleado</th>
                <th class="px-6 py-4 text-[10px] font-bold text-slate-400 uppercase tracking-wider">Tipo</th>
                <th class="px-6 py-4 text-[10px] font-bold text-slate-400 uppercase tracking-wider text-right">Horas</th>
                <th class="px-6 py-4 text-[10px] font-bold text-slate-400 uppercase tracking-wider">Compensación</th>
                <th class="px-6 py-4 text-[10px] font-bold text-slate-400 uppercase tracking-wider">Concepto</th>
                <th class="px-6 py-4 text-[10px] font-bold text-slate-400 uppercase tracking-wider text-center">Acciones</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-50">
              <tr v-for="move in paginatedMovements" :key="move.id" class="hover:bg-slate-50/50 transition-colors">
                <td class="px-6 py-4">
                  <span class="text-sm font-medium text-slate-600">{{ move.date }}</span>
                </td>
                <td class="px-6 py-4">
                  <span class="text-sm font-bold text-slate-900">{{ move.employee }}</span>
                </td>
                <td class="px-6 py-4">
                  <span 
                    :class="['px-2 py-1 rounded-lg text-[10px] font-bold uppercase tracking-wider', move.type === 'entry' ? 'bg-emerald-50 text-emerald-700' : 'bg-rose-50 text-rose-700']"
                  >
                    {{ move.type === 'entry' ? 'Entrada' : 'Salida' }}
                  </span>
                </td>
                <td class="px-6 py-4 text-right">
                  <span :class="['text-sm font-bold', move.type === 'entry' ? 'text-emerald-600' : 'text-rose-600']">
                    {{ move.type === 'entry' ? '+' : '-' }}{{ move.hours.toFixed(2) }}h
                  </span>
                </td>
                <td class="px-6 py-4">
                  <div class="flex items-center gap-2">
                    <Coins v-if="move.compensation === 'money'" :size="14" class="text-amber-500" />
                    <Palmtree v-else :size="14" class="text-emerald-500" />
                    <span class="text-sm text-slate-600">{{ move.compensation === 'money' ? 'Económica' : 'Días libres' }}</span>
                  </div>
                </td>
                <td class="px-6 py-4">
                  <span class="text-sm text-slate-500 italic">{{ move.concept }}</span>
                </td>
                <td class="px-6 py-4 text-center">
                  <button class="p-2 text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 rounded-xl transition-all">
                    <MoreHorizontal :size="18" />
                  </button>
                </td>
              </tr>
              <tr v-if="paginatedMovements.length === 0">
                <td colspan="7" class="px-6 py-12 text-center">
                  <div class="flex flex-col items-center gap-2 text-slate-400">
                    <Info :size="32" />
                    <p class="text-sm font-medium">No se han encontrado movimientos con los filtros seleccionados</p>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <!-- Pagination -->
        <div class="p-4 bg-slate-50/50 border-t border-slate-50 flex items-center justify-between">
          <span class="text-xs text-slate-500 font-medium">
            Mostrando {{ paginatedMovements.length }} de {{ filteredMovements.length }} registros
          </span>
          <div class="flex items-center gap-4">
            <span class="text-xs text-slate-400 font-bold uppercase tracking-widest">Página {{ currentPage }} de {{ totalPages }}</span>
            <div class="flex gap-2">
              <button 
                @click="currentPage--"
                :disabled="currentPage === 1"
                class="p-2 bg-white border border-slate-200 rounded-xl text-slate-600 hover:bg-slate-50 disabled:opacity-30 disabled:cursor-not-allowed transition-all"
              >
                <ChevronLeft :size="16" />
              </button>
              <button 
                @click="currentPage++"
                :disabled="currentPage === totalPages"
                class="p-2 bg-white border border-slate-200 rounded-xl text-slate-600 hover:bg-slate-50 disabled:opacity-30 disabled:cursor-not-allowed transition-all"
              >
                <ChevronRight :size="16" />
              </button>
            </div>
          </div>
        </div>
      </div>
    </template>

    <!-- MODAL: CANJEAR HORAS -->
    <div v-if="isRedeemModalOpen" class="fixed inset-0 z-[300] flex items-center justify-center p-4 bg-slate-900/40 backdrop-blur-sm">
      <Motion 
        :initial="{ opacity: 0, scale: 0.95 }"
        :animate="{ opacity: 1, scale: 1 }"
        class="bg-white rounded-[2.5rem] w-full max-w-xl overflow-hidden shadow-2xl border border-slate-100"
      >
        <div class="p-8 border-b border-slate-50 flex items-center justify-between bg-emerald-50/30">
          <div class="flex items-center gap-3">
            <div class="p-2.5 bg-emerald-600 rounded-2xl text-white">
              <Palmtree :size="20" />
            </div>
            <h3 class="text-xl font-bold text-slate-900">Canjear horas acumuladas</h3>
          </div>
          <button @click="isRedeemModalOpen = false" class="p-2 hover:bg-slate-200 rounded-full transition-colors">
            <X :size="20" class="text-slate-400" />
          </button>
        </div>

        <div class="p-8 space-y-6">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="md:col-span-2 space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Empleado</label>
              <div class="relative">
                <User class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" :size="18" />
                <select 
                  v-model="redeemForm.employeeId"
                  class="w-full pl-11 pr-4 py-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/20 transition-all"
                >
                  <option value="" disabled>Selecciona un empleado...</option>
                  <option v-for="emp in employees" :key="emp.id" :value="emp.id">
                    {{ emp.name }} (Saldo: {{ formatHours(emp.balance) }})
                  </option>
                </select>
              </div>
            </div>

            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Fecha de canje</label>
              <div class="relative">
                <Calendar class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" :size="18" />
                <input 
                  v-model="redeemForm.date"
                  type="date" 
                  class="w-full pl-11 pr-4 py-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/20 transition-all"
                />
              </div>
            </div>

            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Tipo de compensación</label>
              <div class="flex p-1 bg-slate-100 rounded-2xl">
                <button 
                  @click="redeemForm.compensation = 'money'"
                  :class="['flex-1 py-2 text-xs font-bold rounded-xl transition-all', redeemForm.compensation === 'money' ? 'bg-white text-amber-600 shadow-sm' : 'text-slate-500']"
                >
                  Económica
                </button>
                <button 
                  @click="redeemForm.compensation = 'days'"
                  :class="['flex-1 py-2 text-xs font-bold rounded-xl transition-all', redeemForm.compensation === 'days' ? 'bg-white text-emerald-600 shadow-sm' : 'text-slate-500']"
                >
                  Días libres
                </button>
              </div>
            </div>

            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Horas a canjear</label>
              <input 
                v-model.number="redeemForm.hours"
                type="number" 
                min="0"
                class="w-full p-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/20 transition-all"
              />
            </div>

            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Minutos</label>
              <input 
                v-model.number="redeemForm.minutes"
                type="number" 
                min="0"
                max="59"
                class="w-full p-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/20 transition-all"
              />
            </div>

            <div class="md:col-span-2 space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Concepto</label>
              <textarea 
                v-model="redeemForm.concept"
                rows="2"
                class="w-full p-4 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/20 transition-all"
              ></textarea>
            </div>
          </div>
        </div>

        <div class="p-8 bg-slate-50 flex gap-4">
          <button 
            @click="isRedeemModalOpen = false"
            class="flex-1 py-4 bg-white border border-slate-200 text-slate-700 rounded-2xl font-bold text-sm hover:bg-slate-100 transition-all"
          >
            Cancelar
          </button>
          <button 
            @click="handleRedeem"
            class="flex-1 py-4 bg-emerald-600 text-white rounded-2xl font-bold text-sm hover:bg-emerald-700 transition-all shadow-lg shadow-emerald-100"
          >
            Confirmar Canje
          </button>
        </div>
      </Motion>
    </div>
    <div v-if="isRegisterModalOpen" class="fixed inset-0 z-[300] flex items-center justify-center p-4 bg-slate-900/40 backdrop-blur-sm">
      <Motion 
        :initial="{ opacity: 0, scale: 0.95 }"
        :animate="{ opacity: 1, scale: 1 }"
        class="bg-white rounded-[2.5rem] w-full max-w-xl overflow-hidden shadow-2xl border border-slate-100"
      >
        <div class="p-8 border-b border-slate-50 flex items-center justify-between bg-slate-50/50">
          <div class="flex items-center gap-3">
            <div class="p-2.5 bg-indigo-600 rounded-2xl text-white">
              <Plus :size="20" />
            </div>
            <h3 class="text-xl font-bold text-slate-900">Registrar movimiento de horas</h3>
          </div>
          <button @click="isRegisterModalOpen = false" class="p-2 hover:bg-slate-200 rounded-full transition-colors">
            <X :size="20" class="text-slate-400" />
          </button>
        </div>

        <div class="p-8 space-y-6">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <!-- Empleado -->
            <div class="md:col-span-2 space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Empleado</label>
              <div class="relative">
                <User class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" :size="18" />
                <select 
                  v-model="newMovement.employeeId"
                  class="w-full pl-11 pr-4 py-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 transition-all"
                >
                  <option value="" disabled>Selecciona un empleado...</option>
                  <option v-for="emp in employees" :key="emp.id" :value="emp.id">{{ emp.name }}</option>
                </select>
              </div>
            </div>

            <!-- Tipo de Movimiento -->
            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Tipo de movimiento</label>
              <div class="flex p-1 bg-slate-100 rounded-2xl">
                <button 
                  @click="newMovement.type = 'entry'"
                  :class="['flex-1 py-2 text-xs font-bold rounded-xl transition-all', newMovement.type === 'entry' ? 'bg-white text-emerald-600 shadow-sm' : 'text-slate-500']"
                >
                  Entrada (+)
                </button>
                <button 
                  @click="newMovement.type = 'exit'"
                  :class="['flex-1 py-2 text-xs font-bold rounded-xl transition-all', newMovement.type === 'exit' ? 'bg-white text-rose-600 shadow-sm' : 'text-slate-500']"
                >
                  Salida (-)
                </button>
              </div>
            </div>

            <!-- Fecha -->
            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Fecha</label>
              <div class="relative">
                <Calendar class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" :size="18" />
                <input 
                  v-model="newMovement.date"
                  type="date" 
                  class="w-full pl-11 pr-4 py-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 transition-all"
                />
              </div>
            </div>

            <!-- Cantidad de Horas -->
            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Horas</label>
              <input 
                v-model.number="newMovement.hours"
                type="number" 
                min="0"
                class="w-full p-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 transition-all"
                placeholder="0"
              />
            </div>

            <!-- Cantidad de Minutos -->
            <div class="space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Minutos</label>
              <input 
                v-model.number="newMovement.minutes"
                type="number" 
                min="0"
                max="59"
                class="w-full p-3 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 transition-all"
                placeholder="0"
              />
            </div>

            <!-- Tipo de Compensación -->
            <div class="md:col-span-2 space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Tipo de compensación asociada</label>
              <div class="grid grid-cols-2 gap-3">
                <button 
                  @click="newMovement.compensation = 'money'"
                  :class="['flex items-center justify-center gap-2 p-3 rounded-2xl border-2 transition-all font-bold text-sm', newMovement.compensation === 'money' ? 'bg-amber-50 border-amber-500 text-amber-700' : 'bg-white border-slate-100 text-slate-400 hover:border-slate-200']"
                >
                  <Coins :size="18" />
                  Económica
                </button>
                <button 
                  @click="newMovement.compensation = 'days'"
                  :class="['flex items-center justify-center gap-2 p-3 rounded-2xl border-2 transition-all font-bold text-sm', newMovement.compensation === 'days' ? 'bg-emerald-50 border-emerald-500 text-emerald-700' : 'bg-white border-slate-100 text-slate-400 hover:border-slate-200']"
                >
                  <Palmtree :size="18" />
                  Días libres
                </button>
              </div>
            </div>

            <!-- Motivo -->
            <div class="md:col-span-2 space-y-2">
              <label class="text-xs font-bold text-slate-500 uppercase tracking-wider">Motivo / Concepto</label>
              <textarea 
                v-model="newMovement.concept"
                rows="3"
                class="w-full p-4 bg-slate-50 border border-slate-100 rounded-2xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 transition-all"
                placeholder="Describe el motivo del movimiento..."
              ></textarea>
            </div>
          </div>
        </div>

        <div class="p-8 bg-slate-50 flex gap-4">
          <button 
            @click="isRegisterModalOpen = false"
            class="flex-1 py-4 bg-white border border-slate-200 text-slate-700 rounded-2xl font-bold text-sm hover:bg-slate-100 transition-all"
          >
            Cancelar
          </button>
          <button 
            @click="handleRegister"
            class="flex-1 py-4 bg-indigo-600 text-white rounded-2xl font-bold text-sm hover:bg-indigo-700 transition-all shadow-lg shadow-indigo-100"
          >
            Guardar movimiento
          </button>
        </div>
      </Motion>
    </div>
  </div>
</template>

<style scoped>
/* Custom select styling */
select {
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
}
</style>
