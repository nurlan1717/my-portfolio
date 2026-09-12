<template>
  <div class="text-xs md:text-header-window">
    <div class="flex text-xxs md:text-xs w-full items-center justify-center md:justify-start ml-px flex-wrap gap-4 md:min-w-80 md:ml-1">
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/nextjs.svg" alt="icon nextjs" class="w-9 h-9" />
        <p class="font-bold mt-px">Next.js</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/react.svg" alt="icon react" class="w-9 h-9" />
        <p class="font-bold mt-px">React</p>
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
    <p>AzMİU Mexanika və İnformasiya Texnologiyaları (MİT) fakültəsinin rəsmi elektron tələbə qeydiyyatı və tədris idarəetmə portalıdır.</p>
    <p class="mt-2">Fakültəyə yeni qəbul olmuş tələbələrin şəxsi məlumat bazasına daxil edilməsi və qeydiyyat prosesinin tam elektronlaşdırılması üçün hazırlanmışdır.</p>
    <p class="mt-2">İntuitiv 6 mərhələli qeydiyyat anketi, FİN kod və sənəd yoxlanışı və onlayn müraciət statusunu izləmə imkanı təqdim edir.</p>
    <h3 class="mt-5 mb-2">Əsas Xüsusiyyətlər</h3>
    <ul class="list-disc ml-3">
      <li>6 addımlı interaktiv tələbə qeydiyyat sistemi (Şəxsi, Əlaqə, Ünvan, Təhsil, Fakültə, Yoxlama)</li>
      <li>FİN kod və şəxsi məlumatların avtomatik formatlaşdırılması və validasiyası</li>
      <li>Müraciət statusunu anlıq yoxlama ("Status Yoxla") modulu</li>
      <li>Dekanlıq və tələbə icması əlaqə inteqrasiyası</li>
      <li>Fakültə və ixtisas qruplarının strukturlaşdırılmış seçimi</li>
      <li>Müasir UI/UX və mobil qurğular üçün adaptiv dizayn</li>
    </ul>
    <div class="w-full flex items-center flex-col mt-5">
      <img src="/img/projects/azmiumit/azmiumit.png" alt="AzMIU MIT Faculty Registration Portal screenshot" class="w-full rounded border" />
    </div>
  </div>
  <a
    rel="noopener"
    href="https://www.azmiumit.app/"
    target="_blank"
    class="absolute bottom-2 right-1 md:right-6 h-6 text-xxs border border-twilight-blue bg-button-submit rounded-sm leading-loose px-3 hover:shadow-button-submit-hover cursor-pointer active:bg-button-clicked flex items-center justify-center"
  >
    <img src="/img/icons/projects/tools/web.svg" alt="Vebsayta keç" class="w-3 h-3 mr-0.5"/>
    Vebsayta keç
  </a>
</template>

<script setup>
import { ref } from 'vue'

const ProjectName = 'AzMİU MİT Qeydiyyat'
</script>
