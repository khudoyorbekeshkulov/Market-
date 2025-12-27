<template>
  <!-- overlay -->
  <div class="overlay" @click.self="$emit('close')">
    <div class="mega">
      <!-- LEFT -->
      <aside class="left">
        <button
          v-for="c in categories"
          :key="c.key"
          class="cat"
          :class="{ active: c.key === activeCategory }"
          @mouseenter="$emit('set-category', c.key)"
        >
          {{ c.title }}
          <span class="arrow">›</span>
        </button>
      </aside>

      <!-- RIGHT -->
      <section class="right">
        <h3 class="title">{{ activeTitle }}</h3>

        <div class="cols">
          <div class="col" v-for="(col, i) in rightColumns" :key="i">
            <div class="colTitle">{{ col.title }}</div>
            <a
              v-for="(item, j) in col.items"
              :key="j"
              href="#"
              class="link"
              @click.prevent
            >
              {{ item }}
            </a>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

defineProps({
  activeCategory: String,
});
defineEmits(["close", "set-category"]);

const categories = [
  { key: "plastik", title: "Plastik mahsulotlar" },
  { key: "rezina", title: "Rezina mahsulotlar" },
  { key: "boshqa", title: "Boshqa mahsulotlar" },
];

const activeTitle = computed(
  () => categories.find(c => c.key === activeCategory)?.title
);

const rightColumns = computed(() => {
  if (activeCategory === "plastik") {
    return [
      { title: "Idishlar", items: ["Chelak", "Quti", "Idish"] },
      { title: "Oshxona", items: ["Likop", "Lagan", "Krujka"] },
      { title: "Uy-ro‘zg‘or", items: ["Savat", "Organayzer"] },
    ];
  }
  if (activeCategory === "rezina") {
    return [
      { title: "Avto", items: ["Gilam", "Shlang"] },
      { title: "Uy", items: ["Qo‘lqop", "Taglik"] },
    ];
  }
  return [
    { title: "Turli", items: ["Qop", "Skotch"] },
  ];
});
</script>

<style scoped>
/* dark background */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.25);
  z-index: 50;
}

/* main mega panel */
.mega {
  position: fixed;
  top: 72px; /* TOPBAR BALANDLIGI */
  left: 0;
  width: 100%;
  background: #fff;
  display: grid;
  grid-template-columns: 300px 1fr;
  min-height: 420px;
  box-shadow: 0 20px 50px rgba(0,0,0,.15);
}

/* LEFT */
.left {
  border-right: 1px solid rgba(0,0,0,.08);
  padding: 16px;
  background: #fafafa;
}
.cat {
  width: 100%;
  padding: 12px 14px;
  border-radius: 10px;
  border: none;
  background: transparent;
  text-align: left;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
}
.cat.active {
  background: rgba(124,58,237,.12);
  color: #7c3aed;
}
.arrow {
  opacity: .5;
}

/* RIGHT */
.right {
  padding: 24px;
}
.title {
  margin: 0 0 16px;
  font-size: 20px;
  font-weight: 900;
}
.cols {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 24px;
}
.colTitle {
  font-weight: 800;
  margin-bottom: 10px;
}
.link {
  display: block;
  padding: 6px 0;
  color: rgba(0,0,0,.7);
  text-decoration: none;
}
.link:hover {
  color: #7c3aed;
}
</style>
