<template>
  <aside class="sb">
    <div class="menu">
      <button
        v-for="item in items"
        :key="item.key"
        class="it"
        :class="{ active: active === item.key }"
        @click="$emit('change', item.key)"
      >
        <span class="dot"></span>
        {{ item.title }}
      </button>
    </div>

    <div class="bottom">
      <button
        class="it support"
        :class="{ active: active === 'support' }"
        @click="$emit('change', 'support')"
      >
        <span class="dot"></span>
        Support
      </button>
    </div>
  </aside>
</template>

<script setup>
defineProps({
  active: { type: String, default: "catalog" },
});
defineEmits(["change"]);

const items = [
  { key: "catalog", title: "Mahsulot katalogi" },
  { key: "plastik", title: "Plastik mahsulotlar" },
  { key: "rezina", title: "Rezina mahsulotlar" },
  { key: "boshqa", title: "Boshqa mahsulotlar" },
];
</script>

<style scoped>
.sb {
  background: #fff;
  border: 1px solid rgba(15, 23, 42, 0.08);
  border-radius: 18px;
  box-shadow: 0 10px 25px rgba(15, 23, 42, 0.08);
  padding: 14px;
  display: flex;
  flex-direction: column;
  min-height: calc(100vh - 92px);
}

.menu {
  display: grid;
  gap: 8px;
}

.bottom {
  margin-top: auto;
  padding-top: 12px;
  border-top: 1px solid rgba(15, 23, 42, 0.08);
}

.it {
  text-align: left;
  border: 1px solid rgba(15, 23, 42, 0.08);
  background: rgba(15, 23, 42, 0.02);
  padding: 12px 12px;
  border-radius: 14px;
  cursor: pointer;
  font-weight: 650;
  color: rgba(15, 23, 42, 0.88);
  display: flex;
  align-items: center;
  gap: 10px;
}

.it .dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(15, 23, 42, 0.28);
}

.it.active {
  background: rgba(15, 23, 42, 0.92);
  color: #fff;
}

.it.active .dot {
  background: #fff;
}
</style>
