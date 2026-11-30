<template>
  <div class="text-xs md:text-header-window">
    <div class="flex text-xxs md:text-xs w-full items-center justify-center md:justify-start ml-px flex-wrap gap-4 md:min-w-80 md:ml-1">
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/nextjs.svg" alt="icon nextjs" class="w-9 h-9" />
        <p class="font-bold mt-px">Next.js 16</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/react.svg" alt="icon react" class="w-9 h-9" />
        <p class="font-bold mt-px">React 19</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/typescript.svg" alt="icon typescript" class="w-9 h-9" />
        <p class="font-bold mt-px">TypeScript</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/tailwind.svg" alt="icon tailwind" class="w-9 h-9" />
        <p class="font-bold mt-px">Tailwind</p>
      </div>
    </div>
    <h3 class="mt-5 mb-2">Kontekst</h3>
    <p>
      <strong>Korhan Coffee</strong> Bakıda fəaliyyət göstərən specialty qəhvə brendi üçün hazırlanmış müasir, dinamik və üçdilli (AZ / EN / RU) veb-platformadır. Layihənin əsas məqsədi markanın premium estetikasını rəqəmsal mühitə daşımaq, qonaqlara həm əsas veb-sayt, həm də masaüstü/mobil QR menyu üzərindən sürətli və rahat təcrübə təqdim etməkdir.
    </p>
    <p class="mt-2">
      Platforma vizual cəhətdən zəngin və interaktiv şəkildə qurulub: Framer Motion əsaslı axıcı keçidlər, Dark və Light rejim dəstəyi (next-themes), kursor işıqlanma effekti, fon üçün kafe lounge musiqi pleyeri və HTML5 Canvas üzərində işləyən 3D tərzli dekonstruksiya olunmuş inqrediyent ardıcıllığı modalı sayta fərqli bir atmosfer qatır.
    </p>
    <p class="mt-2">
      Eyni zamanda layihə praktiki müştəri ehtiyaclarını da əhatə edir. İstifadəçilər kateqoriyalar və dad profilləri üzrə menyunu filtrdən keçirə, canlı axtarış apara, Wolt çatdırılma bölməsindən yararlana, filialların (Whitestone Towers və Xəzər Residence) real-vaxt açıq/bağlı statusunu, Wi-Fi məlumatlarını və Google Maps / Waze naviqasiya keçidlərini birbaşa görə bilirlər.
    </p>
    <h3 class="mt-5 mb-2">Əsas Xüsusiyyətlər</h3>
    <ul class="list-disc ml-3">
      <li><strong>3 Dilli Dəstək (AZ / EN / RU):</strong> Bütün interfeys, menyu məhsulları, tərkiblər və filial məlumatları üç dildə tam lokallaşdırılıb.</li>
      <li><strong>Dark &amp; Light Rejim:</strong> next-themes vasitəsilə mövzular arasında hamar keçid və seçimin yadda saxlanılması.</li>
      <li><strong>İnteraktiv Menyu (/menu) və Canlı Axtarış:</strong> Kateqoriya və dad profilinə görə filtrləmə, mobil tətbiq axıcılığında QR menyu görünüşü.</li>
      <li><strong>3D Dekonstruksiya Olunmuş İnqrediyent Modalı:</strong> Məhsulların hazırlanma və tərkib ardıcıllığını kadr-kadr interaktiv (HTML5 Canvas) şəkildə izləmək imkanı.</li>
      <li><strong>Filiallar və Real-Vaxt Statusu:</strong> Saatlıq iş rejiminə əsasən canlı açıq/bağlı indikatoru, Google Maps / Waze keçidləri və 1 kliklə Wi-Fi şifrəsi kopyalama.</li>
      <li><strong>Atmosferik Əlavələr və SEO:</strong> Kafe lounge audio pleyeri, Wolt çatdırılma bölməsi, müştəri rəyləri, dinamik sitemap.ts / robots.ts və OpenGraph SEO konfiqurasiyası.</li>
    </ul>
  </div>
  <a
    rel="noopener"
    href="https://korhan-coffee.vercel.app/"
    target="_blank"
    class="absolute bottom-2 right-1 md:right-6 h-6 text-xxs border border-twilight-blue bg-button-submit rounded-sm leading-loose px-3 hover:shadow-button-submit-hover cursor-pointer active:bg-button-clicked flex items-center justify-center"
  >
    <img src="/img/icons/projects/tools/web.svg" alt="Vebsayta keç" class="w-3 h-3 mr-0.5" />
    Vebsayta keç
  </a>
</template>

<script setup>
const ProjectName = 'Korhan Coffee'
</script>
