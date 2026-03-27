<script setup lang="ts">
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { useAppState, UserRole } from '@/store/appState';
import { Lock, Mail, Eye, EyeOff, Loader2, AlertCircle } from 'lucide-vue-next';
import Modal from '@/components/common/Modal.vue';
import Logo from '@/components/common/Logo.vue';

const router = useRouter();
const { setRole } = useAppState();
const isLoading = ref(false);
const showPassword = ref(false);
const isErrorModalOpen = ref(false);
const isPasswordRecoveryModalOpen = ref(false);
const error = ref('');

const credentials = ref({
  email: '',
  password: ''
});

const handleLogin = () => {
  error.value = '';
  isLoading.value = true;

  // Lógica de autenticación para la demo
  setTimeout(() => {
    const { email, password } = credentials.value;
    
    if (password !== 'pass123') {
      error.value = 'Contraseña incorrecta. Intente con "pass123"';
      isErrorModalOpen.value = true;
      isLoading.value = false;
      return;
    }

    if (email === 'empleado@talentionhr.com' || email === 'empleado@open2time.com') {
      setRole(UserRole.EMPLOYEE);
    } else if (email === 'rrhh@talentionhr.com' || email === 'rrhh@open2time.com') {
      setRole(UserRole.HR);
    } else if (email === 'admin@talentionhr.com' || email === 'admin@open2time.com') {
      setRole(UserRole.ADMIN);
    } else {
      error.value = 'Usuario no reconocido.';
      isErrorModalOpen.value = true;
      isLoading.value = false;
      return;
    }

    router.push({ name: 'dashboard' });
    isLoading.value = false;
  }, 1200);
};
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-900 via-blue-700 to-blue-500 flex items-center justify-center p-6 font-sans">
    <div class="w-full max-w-[440px] space-y-10">
      <!-- Brand Header -->
      <div class="text-center space-y-6 flex flex-col items-center">
        <div class="bg-white/10 p-4 rounded-3xl backdrop-blur-sm">
          <Logo size="lg" :showText="false" class="text-white" />
        </div>
        <div class="space-y-1">
          <h1 class="text-3xl font-bold text-white tracking-tight">talention<span class="text-blue-200">HR</span></h1>
          <p class="text-sm text-blue-100 font-medium">Gestión inteligente de capital humano</p>
        </div>
      </div>

      <!-- Login Form -->
      <div class="bg-white p-10 rounded-[32px] shadow-[0_20px_50px_rgba(0,0,0,0.1)]">
        <form @submit.prevent="handleLogin" class="space-y-6">
          <div class="space-y-2">
            <label class="text-[11px] font-bold text-slate-400 uppercase tracking-widest ml-1">Email Corporativo</label>
            <div class="relative group">
              <Mail class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-300 group-focus-within:text-blue-500 transition-colors" :size="18" />
              <input 
                v-model="credentials.email"
                type="email" 
                required
                placeholder="usuario@talentionhr.com"
                class="w-full pl-12 pr-4 py-3.5 bg-slate-50 border border-slate-100 rounded-2xl text-sm outline-none focus:bg-white focus:ring-2 focus:ring-blue-500/10 focus:border-blue-500 transition-all"
              />
            </div>
          </div>

          <div class="space-y-2">
            <div class="flex items-center justify-between px-1">
              <label class="text-[11px] font-bold text-slate-400 uppercase tracking-widest">Contraseña</label>
              <button type="button" @click="isPasswordRecoveryModalOpen = true" class="text-[11px] font-bold text-blue-600 hover:text-blue-700">¿Olvidaste la clave?</button>
            </div>
            <div class="relative group">
              <Lock class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-300 group-focus-within:text-blue-500 transition-colors" :size="18" />
              <input 
                v-model="credentials.password"
                :type="showPassword ? 'text' : 'password'" 
                required
                placeholder="••••••••"
                class="w-full pl-12 pr-12 py-3.5 bg-slate-50 border border-slate-100 rounded-2xl text-sm outline-none focus:bg-white focus:ring-2 focus:ring-blue-500/10 focus:border-blue-500 transition-all"
              />
              <button 
                type="button"
                @click="showPassword = !showPassword"
                class="absolute right-4 top-1/2 -translate-y-1/2 text-slate-300 hover:text-slate-500 transition-colors"
              >
                <Eye v-if="!showPassword" :size="18" />
                <EyeOff v-else :size="18" />
              </button>
            </div>
          </div>

          <button 
            type="submit"
            :disabled="isLoading"
            class="w-full py-4 bg-blue-600 text-white rounded-2xl font-bold text-sm shadow-xl shadow-blue-200 hover:bg-blue-700 active:scale-[0.98] transition-all flex items-center justify-center gap-2 disabled:opacity-70"
          >
            <template v-if="isLoading">
              <Loader2 class="animate-spin" :size="20" />
              <span>Verificando...</span>
            </template>
            <template v-else>
              <span>Iniciar sesión</span>
            </template>
          </button>
        </form>
      </div>

      <p class="text-center text-[11px] text-white/70 font-medium">
        &copy; 2026 TalentionHR Systems. Todos los derechos reservados.
      </p>
    </div>
    
    <!-- Error Modal -->
    <Modal :show="isErrorModalOpen" title="Usuario no reconocido" @close="isErrorModalOpen = false">
      <div class="space-y-4 text-center">
        <div class="flex items-center justify-center text-rose-500">
          <AlertCircle :size="48" />
        </div>
        <p class="text-sm text-slate-600">{{ error }}</p>
        <button @click="isErrorModalOpen = false" class="w-full py-3 bg-slate-900 text-white rounded-xl font-bold text-sm hover:bg-slate-800 transition-all">
          Volver a intentar
        </button>
      </div>
    </Modal>

    <!-- Password Recovery Modal -->
    <Modal :show="isPasswordRecoveryModalOpen" title="Recuperar contraseña" @close="isPasswordRecoveryModalOpen = false">
      <div class="space-y-4 text-center">
        <p class="text-sm text-slate-600">Introduce tu correo electrónico para recibir instrucciones de recuperación.</p>
        <input 
          type="email" 
          placeholder="usuario@talentionhr.com"
          class="w-full px-4 py-3 bg-slate-50 border border-slate-100 rounded-xl text-sm outline-none focus:bg-white focus:ring-2 focus:ring-blue-500/10 focus:border-blue-500 transition-all"
        />
        <button @click="isPasswordRecoveryModalOpen = false" class="w-full py-3 bg-blue-600 text-white rounded-xl font-bold text-sm hover:bg-blue-700 transition-all">
          Enviar instrucciones
        </button>
      </div>
    </Modal>
  </div>
</template>
