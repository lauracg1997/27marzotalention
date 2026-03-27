<script setup lang="ts">
import { ref } from 'vue';
import { ExternalLink, Phone, Mail, Globe } from 'lucide-vue-next';

const iaServices = ref([
  { id: 1, nombre: 'Talention AI', web: 'https://talention.ai', telefono: '+34 900 123 456', email: 'contacto@talention.ai' },
  { id: 2, nombre: 'HR-Bot Solutions', web: 'https://hrbot.solutions', telefono: '+34 910 987 654', email: 'info@hrbot.solutions' },
  { id: 3, nombre: 'SmartRecruit AI', web: 'https://smartrecruit.ai', telefono: '+34 930 555 123', email: 'hello@smartrecruit.ai' }
]);
</script>

<template>
  <div class="p-8 space-y-8">
    <div class="flex items-center gap-4 pb-6 border-b border-slate-50">
      <div class="p-3 rounded-2xl bg-blue-50 text-blue-600">
        <Zap :size="24" />
      </div>
      <div>
        <h2 class="text-lg font-bold text-slate-800">Automatizaciones IA</h2>
        <p class="text-slate-400 text-[10px] font-bold uppercase tracking-widest mt-0.5">Servicios de IA disponibles en el mercado</p>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div v-for="service in iaServices" :key="service.id" class="p-6 bg-white border border-slate-100 rounded-3xl shadow-sm hover:shadow-md transition-all space-y-4">
        <h3 class="font-bold text-slate-800">{{ service.nombre }}</h3>
        <a :href="service.web" target="_blank" class="flex items-center gap-2 text-blue-600 text-sm hover:underline">
          <Globe :size="16" />
          {{ service.web }}
          <ExternalLink :size="12" />
        </a>
        <div class="space-y-2 text-xs text-slate-500">
          <p class="flex items-center gap-2"><Phone :size="14" /> {{ service.telefono }}</p>
          <p class="flex items-center gap-2"><Mail :size="14" /> {{ service.email }}</p>
        </div>
      </div>
    </div>
  </div>
</template>
