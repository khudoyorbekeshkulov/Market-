<template>
  <section class="grid">
    <ProductCard
      v-for="p in items"
      :key="p.id || p.title"
      :item="p"
      :mode="mode"
      :is-fav="favoritesSet?.has(p.id)"
      :qty="cartMap?.get(p.id) || p.qty || 0"
      @toggle-fav="$emit('toggle-fav', p.id)"
      @add-cart="$emit('add-cart', p.id)"
      @inc-cart="$emit('inc-cart', p.id)"
      @dec-cart="$emit('dec-cart', p.id)"
      @remove-cart="$emit('remove-cart', p.id)"
    />
  </section>
</template>

<script setup>
import ProductCard from "./ProductCard.vue";

defineProps({
  mode: { type: String, default: "products" }, // products | favorites | cart
  items: { type: Array, default: () => [] },
  favoritesSet: { type: Object, default: null },
  cartMap: { type: Object, default: null },
});

defineEmits([
  "toggle-fav",
  "add-cart",
  "inc-cart",
  "dec-cart",
  "remove-cart",
]);
</script>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 16px;              /* cardlar orasi */
  align-items: start;
}
</style>
