<script setup lang="ts">
import { ref } from 'vue';
import { Smartphone } from 'lucide-vue-next';

const emit = defineEmits(['verified', 'close']);
const token = ref('');
const error = ref('');

const verify = () => {
  if (token.value === '1111') { // Updated mock token
    emit('verified');
  } else {
    error.value = 'Token incorrecto';
  }
};
</script>

<template>
  <div class="fixed inset-0 bg-slate-900/50 flex items-center justify-center z-[100]">
    <div class="bg-white p-8 rounded-3xl shadow-2xl max-w-sm w-full space-y-6">
      <div class="flex flex-col items-center text-center space-y-2">
        <div class="p-4 bg-blue-50 text-blue-600 rounded-full">
          <Smartphone :size="32" />
        </div>
        <h2 class="text-xl font-bold text-slate-800">Verificación requerida</h2>
        <p class="text-sm text-slate-500">Introduce el código enviado a tu móvil.</p>
      </div>
      
      <input 
        v-model="token" 
        type="text" 
        placeholder="000000" 
        class="w-full px-5 py-3 text-center text-2xl tracking-widest bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-4 focus:ring-blue-500/10 focus:border-blue-200 transition-all"
      />
      
      <p v-if="error" class="text-xs text-red-500 text-center">{{ error }}</p>
      
      <div class="flex gap-3">
        <button @click="$emit('close')" class="flex-1 py-3 bg-slate-100 text-slate-600 font-bold rounded-xl hover:bg-slate-200 transition-all">Cancelar</button>
        <button @click="verify" class="flex-1 py-3 bg-blue-600 text-white font-bold rounded-xl hover:bg-blue-700 transition-all shadow-lg shadow-blue-500/20">Verificar</button>
      </div>
    </div>
  </div>
</template>
