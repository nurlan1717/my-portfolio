<template>
  <div class="text-xs md:text-header-window">
    <div class="flex text-xxs md:text-xs w-full items-center justify-center md:justify-start ml-px flex-wrap gap-4 md:min-w-80 md:ml-1">
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/nextjs.svg" alt="icon nextjs" class="w-9 h-9" />
        <p class="font-bold mt-px">Next.js 15</p>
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
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/shadcn.svg" alt="icon shadcn" class="w-9 h-9" />
        <p class="font-bold mt-px">shadcn/ui</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/prisma.svg" alt="icon prisma" class="w-9 h-9" />
        <p class="font-bold mt-px">Prisma</p>
      </div>
      <div class="flex flex-col items-center flex-wrap">
        <img src="/img/icons/projects/tools/postgresql.svg" alt="icon postgresql" class="w-9 h-9" />
        <p class="font-bold mt-px">PostgreSQL</p>
      </div>
    </div>
    <h3 class="mt-5 mb-2">Kontekst</h3>
    <p>
      Azərbaycanın ənənəvi ikinci əl (P2P) bazarlarında alıcılar gizli qüsurlar və saxta məhsullardan çəkinir, satıcılar isə sonsuz qiymət sövdələşmələri və vaxt aparan görüşlərlə üzləşirlər.
      <strong>Kheyirli</strong> bu etibar problemini aradan qaldırmaq üçün Bakı və Sumqayıt üzrə sertifikatlaşdırılmış Tərəfdaş Məntəqələrə (Partner Locations) əsaslanan tam idarə olunan rekommers modeli təqdim edir.
    </p>
    <p class="mt-2">
      Platformada satıcılar məhsulları birbaşa dərc etmirlər; əvəzində məhsullar fiziki olaraq təhvil verilir, inspektorlar tərəfindən yoxlanılır, dərəcələndirilir və standartlaşdırılmış fotoşəkillərlə satışa çıxarılır. Məhsul siyahıya alındıqdan sonra 48 saatlıq dinamik qiymət kəşfi (Dutch-auction) mexanizmi işə düşür: qiymət satıcının başlanğıc qiymətindən minimum döşəmə qiymətinə (floor price) qədər tədricən enir.
    </p>
    <p class="mt-2">
      Bu yanaşma həm alıcıya məhsulun real vəziyyətinə və şəffaf qiymətə tam güvənməyə, həm də satıcıya zəmanətli geri qaytarma və avtomatlaşdırılmış ödəniş hesablaşması ilə problemsiz satış etməyə imkan verir.
    </p>
    <h3 class="mt-5 mb-2">Əsas Xüsusiyyətlər</h3>
    <ul class="list-disc ml-3">
      <li><strong>Sıfır Birbaşa Elan və Fiziki Ekspertiza:</strong> Satıcıların məhsulları QR izləmə və tərəfdaş məntəqə qəbulu (intake) prosesi ilə inspektor yoxlanışından keçir, yalnız təsdiqlənmiş məhsullar satışa çıxarılır.</li>
      <li><strong>48 Saatlıq Dinamik Qiymət Enişi:</strong> Məhsulun qiyməti 48 saat ərzində başlanğıc qiymətdən satıcının təyin etdiyi minimum həddə qədər avtomatik şəkildə azalır.</li>
      <li><strong>Ani Alış və 10 Dəqiqəlik Təklif Rezervasiyası:</strong> Alıcılar cari qiymətlə dərhal sifariş verə və ya məcburi təklif (offer) göndərə bilərlər; qəbul olunan təkliflər rəqabətli şəraitdə 10 dəqiqəlik atomik rezervasiya kilidi ilə qorunur.</li>
      <li><strong>Rol Əsaslı İdarəetmə (RBAC):</strong> BUYER, SELLER, INSPECTOR və ADMIN rolları üçün ayrıca idarəetmə panelləri və server tərəfli səlahiyyət yoxlaması (Auth.js v5).</li>
      <li><strong>Maliyyə və Tranzaksiya Bütövlüyü:</strong> Qiymət və hesablaşma əməliyyatları Decimal dəqiqliyi, Prisma $transaction atomik kilidləri və Zod server validasiyası ilə qorunur.</li>
      <li><strong>Avtomatlaşdırılmış İade və Hesablaşma (Settlement):</strong> 48 saat ərzində satılmayan məhsulların satıcıya geri qaytarılması, satılan məhsullar üzrə isə komissiya çıxılmaqla ödəniş hesablaşması aparılır.</li>
    </ul>
  </div>
  <a
    rel="noopener"
    href="https://kheyirli.vercel.app"
    target="_blank"
    class="absolute bottom-2 right-1 md:right-6 h-6 text-xxs border border-twilight-blue bg-button-submit rounded-sm leading-loose px-3 hover:shadow-button-submit-hover cursor-pointer active:bg-button-clicked flex items-center justify-center"
  >
    <img src="/img/icons/projects/tools/web.svg" alt="Vebsayta keç" class="w-3 h-3 mr-0.5" />
    Vebsayta keç
  </a>
</template>

<script setup>
const ProjectName = 'Kheyirli'
</script>
