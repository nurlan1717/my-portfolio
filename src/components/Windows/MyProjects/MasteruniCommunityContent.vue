<template>
  <div class="text-xs md:text-header-window">
    <div class="flex text-xxs md:text-xs w-full items-center justify-center md:justify-start ml-px flex-wrap gap-4 md:min-w-80 md:ml-1">
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/nextjs.svg" alt="icon nextjs" class="w-9 h-9" />
        <p class="font-bold mt-px">Next.js</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/typescript.svg" alt="icon typescript" class="w-9 h-9" />
        <p class="font-bold mt-px">TypeScript</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/tailwind.svg" alt="icon tailwind" class="w-9 h-9" />
        <p class="font-bold mt-px">Tailwind</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/nodejs.svg" alt="icon nodejs" class="w-9 h-9" />
        <p class="font-bold mt-px">Node.js</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/postgresql.svg" alt="icon postgresql" class="w-9 h-9" />
        <p class="font-bold mt-px">PostgreSQL</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/prisma.svg" alt="icon prisma" class="w-9 h-9" />
        <p class="font-bold mt-px">Prisma</p>
      </div>
    </div>
    <h3 class="mt-5 mb-2">Kontekst</h3>
    <p>MasterUni Community, tələbələr, abituriyentlər, müəllimlər və təhsil həvəskarları üçün nəzərdə tutulmuş müasir sosial icma və müzakirə platformasıdır.</p>
    <p class="mt-2">Platform istifadəçilərin təhsil, universitet seçimi, imtahanlar və karyera mövzularında açıq müzakirələr aparmasına, bilik və təcrübələrini bölüşməsinə imkan yaradır.</p>
    <p class="mt-2">İstifadəçi profilləri, reytinq sistemi, ixtisaslaşmış forum kateqoriyaları və real-time bildirişlərlə zənginləşdirilmişdir.</p>
    <h3 class="mt-5 mb-2">Əsas Xüsusiyyətlər</h3>
    <ul class="list-disc ml-3">
      <li>İnteraktiv tələbə forumu və müzakirə sistemi</li>
      <li>Mövzular və ixtisaslar üzrə kateqoriyalaşdırma</li>
      <li>Post, şərh və reaksiyalar mexanizmi</li>
      <li>Real-time bildirişlər və istifadəçi qarşılıqlı əlaqəsi</li>
      <li>Təhsil materialları, qeydlər və resurs paylaşımı</li>
      <li>İstifadəçi profilləri və aktivlik göstəriciləri</li>
      <li>Dark və Light rejim dəstəyi</li>
      <li>Mobil cihazlar üçün tam responsiv dizayn</li>
    </ul>
    <div class="w-full flex items-center flex-col mt-5">
      <img src="/img/projects/masteruni-community/masteruni-community.png" alt="MasterUni Community screenshot" class="w-full rounded border" />
    </div>
  </div>
  <a
    rel="noopener"
    href="https://community.masteruni.app/"
    target="_blank"
    class="absolute bottom-2 right-1 md:right-6 h-6 text-xxs border border-twilight-blue bg-button-submit rounded-sm leading-loose px-3 hover:shadow-button-submit-hover cursor-pointer active:bg-button-clicked flex items-center justify-center"
  >
    <img src="/img/icons/projects/tools/web.svg" alt="Vebsayta keç" class="w-3 h-3 mr-0.5"/>
    Vebsayta keç
  </a>
</template>

<script setup>
import { ref } from 'vue'

const ProjectName = 'MasterUni Community'
</script>
