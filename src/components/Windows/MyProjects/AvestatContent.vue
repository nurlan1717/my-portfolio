<template>
  <div class="text-xs md:text-header-window">
    <div class="flex text-xxs md:text-xs w-full items-center justify-center md:justify-start ml-px flex-wrap gap-4 md:min-w-80 md:ml-1">
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/react.svg" alt="icon react" class="w-9 h-9" />
        <p class="font-bold mt-px">React</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/react.svg" alt="icon react native" class="w-9 h-9" />
        <p class="font-bold mt-px">React Native</p>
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
    </div>
    <h3 class="mt-5 mb-2">Kontekst</h3>
    <p>Avestat — Azərbaycanda xidmət sifarişləri və peşəkar ustaların/mütəxəssislərin tapılması üçün nəzərdə tutulmuş xidmət marketplace platformasıdır.</p>
    <p class="mt-2">Avestat.com layihəsində həm veb, həm də mobil platformaların (React Native) inkişafı və arxitekturası həyata keçirilmişdir.</p>
    <p class="mt-2">İstifadəçilər üçün optimallaşdırılmış, sürətli və yüksək keyfiyyətli xidmət təcrübəsi təmin edir.</p>
    <h3 class="mt-5 mb-2">Əsas Xüsusiyyətlər</h3>
    <ul class="list-disc ml-3">
      <li>Xidmət marketplace və sifariş idarəetmə sistemi</li>
      <li>Veb və mobil (iOS / Android) platformaların vahid arxitekturası</li>
      <li>Usta və müştəri profilləri, reytinq və rəy sistemi</li>
      <li>Axtarış, filtrasiya və geolocation üzrə xidmət təklifləri</li>
      <li>Real-time sifariş statusları və bildirişlər</li>
      <li>Yüksək performanslı və responsiv istifadəçi interfeysi</li>
    </ul>
  </div>
  <a
    rel="noopener"
    href="https://avestat.com/"
    target="_blank"
    class="absolute bottom-2 right-1 md:right-6 h-6 text-xxs border border-twilight-blue bg-button-submit rounded-sm leading-loose px-3 hover:shadow-button-submit-hover cursor-pointer active:bg-button-clicked flex items-center justify-center"
  >
    <img src="/img/icons/projects/tools/web.svg" alt="Vebsayta keç" class="w-3 h-3 mr-0.5"/>
    Vebsayta keç
  </a>
</template>

<script setup>
import { ref } from 'vue'

const ProjectName = 'Avestat'
</script>
