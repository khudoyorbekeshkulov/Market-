<template>
  <header class="topbar">
    <div class="inner">
      <!-- LEFT: logo + name -->
      <div class="brand" @click="emit('home')">
        <div class="logo">{{ logoLetter }}</div>
        <div class="name">{{ company }}</div>
      </div>

      <!-- CATALOG BUTTON -->
      <button class="catalogBtn" type="button" @click.stop="emit('toggle-catalog')">
        <LayoutGrid class="ic" :size="18" />
        Katalog
      </button>

      <!-- SEARCH -->
      <div class="search">
        <input
          class="searchInput"
          :value="search"
          @input="emit('update-search', $event.target.value)"
          placeholder="Mahsulotlar va turkumlar izlash"
        />
        <button class="searchBtn" type="button" title="Izlash">
          <Search class="ic" :size="18" />
        </button>
      </div>

      <!-- RIGHT ACTIONS -->
      <nav class="right">
        <button class="navBtn" type="button" @click="emit('go-login')">
          <User class="ic" :size="18" />
          <span>Kirish</span>
        </button>

        <button class="navBtn" type="button" @click="emit('go-favorites')">
          <Heart class="ic" :size="18" />
          <span>Saralangan</span>
        </button>

        <button class="navBtn" type="button" @click="emit('go-cart')">
          <ShoppingBag class="ic" :size="18" />
          <span>Savat</span>
        </button>
      </nav>
    </div>

    <!-- CATALOG DROPDOWN -->
    <div v-if="catalogOpen" class="catalogLayer" @mousedown.stop>
      <div class="backdrop" @click="emit('close-catalog')"></div>

      <div class="catalogPanel" role="dialog" aria-label="Katalog">
        <div class="catHeader">
          <div class="catTitle">Katalog</div>
          <button class="closeBtn" type="button" @click="emit('close-catalog')">
            <X class="ic" :size="18" />
          </button>
        </div>

        <div class="catBody">
          <aside class="catLeft">
            <button
              v-for="c in categories"
              :key="c.key"
              class="catItem"
              :class="{ active: activeCategory === c.key }"
              type="button"
              @click="emit('set-category', c.key)"
            >
              <span class="dot"></span>
              <span class="txt">{{ c.title }}</span>
              <ChevronRight class="chev" :size="18" />
            </button>

            <div class="catBottom">
              <button
                class="supportBtn"
                type="button"
                :class="{ active: activeCategory === 'support' }"
                @click="emit('set-category', 'support')"
              >
                <span class="dot"></span>
                Support
              </button>
            </div>
          </aside>

          <section class="catRight">
            <div class="crumbs">
              <span class="crumbMain">{{ activeTitle }}</span>
            </div>

            <div class="subgrid">
              <div v-for="(col, idx) in activeSubs" :key="idx" class="subcol">
                <div class="subhead">{{ col.head }}</div>
                <a
                  v-for="link in col.items"
                  :key="link"
                  href="#"
                  class="sublink"
                  @click.prevent="emit('close-catalog')"
                >
                  {{ link }}
                </a>
              </div>
            </div>
          </section>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { computed } from "vue";
import {
  Search,
  User,
  Heart,
  ShoppingBag,
  LayoutGrid,
  X,
  ChevronRight,
} from "lucide-vue-next";

const props = defineProps({
  company: { type: String, default: "ReSecond" },
  catalogOpen: { type: Boolean, default: false },
  activeCategory: { type: String, default: "all" },
  search: { type: String, default: "" },
});

const emit = defineEmits([
  "toggle-catalog",
  "close-catalog",
  "set-category",
  "update-search",
  "go-login",
  "go-favorites",
  "go-cart",
  "home",
]);

const categories = [
  { key: "all", title: "Barcha mahsulotlar" },
  { key: "plastik", title: "Plastik mahsulotlar" },
  { key: "rezina", title: "Rezina mahsulotlar" },
  { key: "boshqa", title: "Boshqa mahsulotlar" },
];

const logoLetter = computed(() =>
  (props.company?.trim()?.[0] || "L").toUpperCase()
);

const activeTitle = computed(() => {
  if (props.activeCategory === "support") return "Support";
  const found = categories.find((c) => c.key === props.activeCategory);
  return found?.title || "Barcha mahsulotlar";
});

const subsMap = {
  all: [
    { head: "Top bo‘limlar", items: ["Yangilar", "Chegirmalar", "Top sotuvlar", "Trend"] },
    { head: "Tavsiyalar", items: ["Uy-ro‘zg‘or", "Maishiy", "Elektronika", "Kiyim"] },
    { head: "Yordam", items: ["Yetkazish", "To‘lov", "Qaytarish", "FAQ"] },
  ],
  plastik: [
    { head: "Plastik idishlar", items: ["Chelak", "Idish", "Quti", "Banka"] },
    { head: "Oshxona", items: ["Patnis", "Lag‘an", "Kosa", "Tarelka"] },
    { head: "Saqlash", items: ["Organizer", "Konteyner", "Qopqoq", "Box"] },
  ],
  rezina: [
    { head: "Rezina", items: ["Qo‘lqop", "Shlang", "Prokladka", "Kauchuk"] },
    { head: "Avto", items: ["G‘ildirak", "Rezina gilam", "Muhr", "Kamar"] },
    { head: "Boshqa", items: ["Tasmalari", "Qoplama", "G‘ilof", "Detallar"] },
  ],
  boshqa: [
    { head: "Boshqa", items: ["Aksessuar", "Mayda buyumlar", "Sovg‘a", "Xo‘jalik"] },
    { head: "Mashhur", items: ["Top 10", "Eng arzon", "Premium", "Tavsiyalar"] },
    { head: "Yordam", items: ["Support", "Bog‘lanish", "Yetkazish", "FAQ"] },
  ],
  support: [
    { head: "Aloqa", items: ["Telegram", "Telefon", "Email", "Manzil"] },
    { head: "Xizmatlar", items: ["Yetkazish", "Qaytarish", "Kafolat", "To‘lov"] },
    { head: "Savol-javob", items: ["FAQ", "Shikoyat", "Taklif", "Status"] },
  ],
};

const activeSubs = computed(() => subsMap[props.activeCategory] || subsMap.all);
</script>

<style scoped>
.topbar {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(15, 23, 42, 0.08);
}

.inner {
  max-width: 1300px; /* ✅ ikki tomonga “chuzildi” */
  margin: 0 auto;
  padding: 12px 18px; /* biroz kengroq */
  display: flex;
  align-items: center;
  gap: 14px;
}

/* qolgan style’laring o‘sha-o‘sha */
.brand{display:flex;align-items:center;gap:10px;cursor:pointer;user-select:none;min-width:210px;}
.logo{width:44px;height:44px;border-radius:999px;display:flex;align-items:center;justify-content:center;font-weight:900;color:#fff;background:radial-gradient(circle at 30% 30%, #7c6cff, #5b3df5);box-shadow:0 10px 22px rgba(91, 61, 245, 0.18);}
.name{font-size:28px;font-weight:900;letter-spacing:-0.6px;color:#5b3df5;}
.ic{stroke-width:1.8;color:rgba(15,23,42,.72);}
.catalogBtn{display:flex;align-items:center;gap:10px;padding:10px 14px;border-radius:12px;border:1px solid rgba(91,61,245,.20);background:rgba(91,61,245,.08);color:#5b3df5;font-weight:800;cursor:pointer;}
.catalogBtn:hover{background:rgba(91,61,245,.12);}
.search{flex:1;display:flex;align-items:center;border:1px solid rgba(15,23,42,.10);background:#fff;border-radius:12px;overflow:hidden;min-width:320px;}
.searchInput{width:100%;border:0;outline:none;padding:12px 14px;font-weight:650;color:rgba(15,23,42,.88);}
.searchInput::placeholder{color:rgba(15,23,42,.45);font-weight:650;}
.searchBtn{width:48px;height:44px;border:0;cursor:pointer;background:rgba(15,23,42,.04);border-left:1px solid rgba(15,23,42,.10);}
.searchBtn:hover{background:rgba(91,61,245,.08);}
.searchBtn:hover .ic{color:#5b3df5;}
.right{display:flex;align-items:center;gap:8px;margin-left:6px;}
.navBtn{display:flex;align-items:center;gap:10px;background:transparent;border:0;padding:10px 12px;border-radius:12px;cursor:pointer;font-weight:800;color:rgba(15,23,42,.86);}
.navBtn:hover{background:rgba(91,61,245,.08);}
.navBtn:hover .ic{color:#5b3df5;}

.catalogLayer{position:fixed;inset:0;z-index:70;}
.backdrop{position:absolute;inset:0;background:rgba(2,6,23,.25);z-index:70;}
.catalogPanel{position:relative;z-index:71;max-width:1200px;margin:10px auto 0;background:#fff;border:1px solid rgba(15,23,42,.10);border-radius:16px;box-shadow:0 18px 48px rgba(2,6,23,.18);overflow:hidden;}
.catHeader{display:flex;align-items:center;justify-content:space-between;padding:12px 14px;border-bottom:1px solid rgba(15,23,42,.08);}
.catTitle{font-weight:900;color:rgba(15,23,42,.90);}
.closeBtn{width:38px;height:38px;border-radius:12px;border:1px solid rgba(15,23,42,.10);background:rgba(15,23,42,.03);cursor:pointer;display:flex;align-items:center;justify-content:center;}
.closeBtn:hover{background:rgba(91,61,245,.08);}
.closeBtn:hover .ic{color:#5b3df5;}
.catBody{display:grid;grid-template-columns:320px 1fr;min-height:360px;}
.catLeft{padding:12px;background:rgba(15,23,42,.02);border-right:1px solid rgba(15,23,42,.08);display:flex;flex-direction:column;}
.catItem{width:100%;border:1px solid rgba(15,23,42,.08);background:#fff;border-radius:14px;padding:12px 12px;display:flex;align-items:center;gap:10px;cursor:pointer;font-weight:800;color:rgba(15,23,42,.86);margin-bottom:8px;}
.catItem .dot{width:8px;height:8px;border-radius:50%;background:rgba(15,23,42,.28);}
.catItem .txt{flex:1;text-align:left;}
.catItem .chev{color:rgba(15,23,42,.35);}
.catItem:hover{border-color:rgba(91,61,245,.25);box-shadow:0 8px 18px rgba(2,6,23,.06);}
.catItem.active{background:rgba(91,61,245,.10);border-color:rgba(91,61,245,.35);color:#3c2fe6;}
.catItem.active .dot{background:#5b3df5;}
.catItem.active .chev{color:#5b3df5;}
.catBottom{margin-top:auto;padding-top:10px;border-top:1px solid rgba(15,23,42,.08);}
.supportBtn{width:100%;border:1px solid rgba(91,61,245,.25);background:rgba(91,61,245,.08);color:#5b3df5;border-radius:14px;padding:12px;cursor:pointer;font-weight:900;display:flex;align-items:center;gap:10px;}
.supportBtn .dot{width:8px;height:8px;border-radius:50%;background:#5b3df5;}
.supportBtn.active{background:rgba(91,61,245,.14);border-color:rgba(91,61,245,.35);}
.catRight{padding:16px 18px;}
.crumbs{font-weight:900;color:rgba(15,23,42,.88);margin-bottom:12px;}
.subgrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px;}
.subhead{font-weight:900;margin-bottom:10px;color:rgba(15,23,42,.90);}
.sublink{display:block;padding:6px 0;color:rgba(15,23,42,.65);font-weight:700;text-decoration:none;}
.sublink:hover{color:#5b3df5;text-decoration:underline;}

@media (max-width: 980px){
  .name{display:none;}
  .brand{min-width:auto;}
  .navBtn{padding:10px;}
  .navBtn span{display:none;}
  .catBody{grid-template-columns:1fr;}
  .subgrid{grid-template-columns:1fr;}
}
</style>
