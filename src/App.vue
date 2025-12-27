<template>
  <div class="app">
    <Topbar
      company="ReSecond"
      :catalog-open="catalogOpen"
      :active-category="activeCategory"
      :search="search"
      @toggle-catalog="catalogOpen = !catalogOpen"
      @close-catalog="catalogOpen = false"
      @set-category="setCategory"
      @update-search="search = $event"
      @go-login="onLogin"
      @go-favorites="openFavorites"
      @go-cart="openCart"
      @home="goHome"
    />

    <main class="page">
      <div class="pageHead">
        <h2 class="title">{{ pageTitle }}</h2>

        <!-- Cart header actions -->
        <button
          v-if="section === 'cart' && cartCount > 0"
          class="ghostBtn"
          type="button"
          @click="clearCart"
        >
          Savatni tozalash
        </button>
      </div>

      <ProductGrid
        :mode="section"
        :items="filteredItems"
        :favorites-set="favoritesSet"
        :cart-map="cartMap"
        @toggle-fav="toggleFavorite"
        @add-cart="addToCart"
        @inc-cart="incCart"
        @dec-cart="decCart"
        @remove-cart="removeFromCart"
      />

      <p v-if="!filteredItems.length" class="empty">
        Hech narsa topilmadi.
      </p>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import Topbar from "./components/Topbar.vue";
import ProductGrid from "./components/ProductGrid.vue";
import { products } from "./data/products.js";

const search = ref("");
const catalogOpen = ref(false);

const activeCategory = ref("all"); // all | plastik | rezina | boshqa | support
const section = ref("products");   // products | favorites | cart

// favorites: Set(id)
const favoritesSet = ref(new Set());

// cart: Map(id -> qty)
const cartMap = ref(new Map());

// helpers
function normalize(str) {
  return String(str || "").toLowerCase().trim();
}

// navigation
function goHome() {
  section.value = "products";
  activeCategory.value = "all";
  catalogOpen.value = false;
}

function openFavorites() {
  section.value = "favorites";
  catalogOpen.value = false;
}

function openCart() {
  section.value = "cart";
  catalogOpen.value = false;
}

function setCategory(key) {
  activeCategory.value = key;
  section.value = "products";
  catalogOpen.value = false;
}

// actions
function toggleFavorite(productId) {
  const s = new Set(favoritesSet.value);
  if (s.has(productId)) s.delete(productId);
  else s.add(productId);
  favoritesSet.value = s;
}

function addToCart(productId) {
  const m = new Map(cartMap.value);
  const cur = m.get(productId) || 0;
  m.set(productId, cur + 1);
  cartMap.value = m;
}

function incCart(productId) {
  addToCart(productId);
}

function decCart(productId) {
  const m = new Map(cartMap.value);
  const cur = m.get(productId) || 0;
  const next = cur - 1;

  if (next <= 0) m.delete(productId);
  else m.set(productId, next);

  cartMap.value = m;
}

function removeFromCart(productId) {
  const m = new Map(cartMap.value);
  m.delete(productId);
  cartMap.value = m;
}

function clearCart() {
  cartMap.value = new Map();
}

// title
const pageTitle = computed(() => {
  if (section.value === "favorites") return "Saralanganlar";
  if (section.value === "cart") return "Savat";

  if (activeCategory.value === "all") return "Barcha mahsulotlar";
  if (activeCategory.value === "plastik") return "Plastik mahsulotlar";
  if (activeCategory.value === "rezina") return "Rezina mahsulotlar";
  if (activeCategory.value === "boshqa") return "Boshqa mahsulotlar";
  if (activeCategory.value === "support") return "Support";
  return "Barcha mahsulotlar";
});

// counts (optional)
const cartCount = computed(() => {
  let sum = 0;
  for (const q of cartMap.value.values()) sum += q;
  return sum;
});

// base list for section
const sectionItems = computed(() => {
  if (section.value === "products") return products;

  if (section.value === "favorites") {
    return products.filter((p) => favoritesSet.value.has(p.id));
  }

  // cart
  return products
    .filter((p) => cartMap.value.has(p.id))
    .map((p) => ({ ...p, qty: cartMap.value.get(p.id) }));
});

// filters
const filteredItems = computed(() => {
  const q = normalize(search.value);

  return sectionItems.value.filter((p) => {
    const searchOk = !q ? true : normalize(p.title).includes(q);

    const catOk =
      section.value !== "products"
        ? true
        : activeCategory.value === "all"
          ? true
          : p.category === activeCategory.value;

    return searchOk && catOk;
  });
});

function onLogin() {
  alert("Kirish bosildi");
}
</script>

<style>
:root {
  --bg: #f6f7fb;
  --text: rgba(17, 24, 39, 0.92);
  --muted: rgba(17, 24, 39, 0.6);
  --line: rgba(17, 24, 39, 0.10);
  --brand: #6b35ff;
  --brandSoft: rgba(107, 53, 255, 0.10);
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial;
  background: var(--bg);
  color: var(--text);
}

.app { min-height: 100vh; }

.page {
  max-width: 1240px;
  margin: 18px auto;
  padding: 0 14px 24px;
}

.pageHead{
  display:flex;
  align-items:center;
  justify-content: space-between;
  gap: 12px;
}

.title {
  margin: 14px 0 12px;
  font-size: 28px;
  letter-spacing: -0.2px;
}

.ghostBtn{
  border: 1px solid var(--line);
  background: #fff;
  color: rgba(17,24,39,.82);
  font-weight: 800;
  border-radius: 12px;
  padding: 10px 12px;
  cursor: pointer;
}
.ghostBtn:hover{ background: rgba(17,24,39,.04); }

.empty{
  margin-top: 14px;
  color: rgba(17,24,39,.55);
  font-weight: 700;
}
</style>
