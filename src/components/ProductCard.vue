<template>
  <article class="card">
    <!-- LIKE -->
    <button class="like" type="button" @click.stop="$emit('toggle-fav')" title="Saralangan">
      <Heart class="ic" :size="18" :fill="isFav ? 'currentColor' : 'none'" />
    </button>

    <!-- IMG -->
    <div class="imgWrap">
      <img class="img" :src="item.image" :alt="item.title" loading="lazy" />
    </div>

    <!-- PRICES -->
    <div class="prices">
      <div class="priceNow">
        {{ money(item.price) }}
        <span class="cur">UZS</span>
      </div>

      <div class="priceOld" v-if="item.oldPrice">
        <span class="oldNum">{{ money(item.oldPrice) }}</span>
        <span class="cur old">UZS</span>
      </div>
    </div>

    <!-- TITLE -->
    <h3 class="title" :title="item.title">
      {{ item.title }}
    </h3>

    <!-- RATING -->
    <div class="rating" v-if="item.rating">
      <span class="star">★</span>
      <span class="r">{{ item.rating }}</span>
      <span class="c" v-if="item.reviews">({{ item.reviews }} sharhlar)</span>
    </div>

    <!-- ACTIONS -->
    <div class="actions">
      <!-- PRODUCTS/FAVORITES: Sotib olish -->
      <button
        v-if="mode !== 'cart'"
        class="buy"
        type="button"
        @click.stop="$emit('add-cart')"
      >
        <ShoppingBag class="icWhite" :size="18" />
        Sotib olish
        <span v-if="qty > 0" class="pill">x{{ qty }}</span>
      </button>

      <!-- CART: qty controls + remove -->
      <div v-else class="cartControls">
        <button class="mini" type="button" @click.stop="$emit('dec-cart')" title="-">
          <Minus class="ic" :size="18" />
        </button>

        <div class="qty">{{ qty }}</div>

        <button class="mini" type="button" @click.stop="$emit('inc-cart')" title="+">
          <Plus class="ic" :size="18" />
        </button>

        <button class="trash" type="button" @click.stop="$emit('remove-cart')" title="O‘chirish">
          <Trash2 class="ic" :size="18" />
        </button>
      </div>
    </div>
  </article>
</template>

<script setup>
import { Heart, ShoppingBag, Plus, Minus, Trash2 } from "lucide-vue-next";

defineProps({
  item: { type: Object, required: true },
  mode: { type: String, default: "products" }, // products | favorites | cart
  isFav: { type: Boolean, default: false },
  qty: { type: Number, default: 0 },
});

defineEmits(["toggle-fav", "add-cart", "inc-cart", "dec-cart", "remove-cart"]);

function money(v) {
  if (v === null || v === undefined) return "";
  const n = Number(v);
  if (Number.isNaN(n)) return String(v);
  return n.toLocaleString("ru-RU");
}
</script>

<style scoped>
.card{
  position: relative;
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
  overflow: hidden;
  display:flex;
  flex-direction: column;
}

/* icon style topbar-ga yaqin */
.ic{
  stroke-width: 1.8;
  color: rgba(15,23,42,.72);
}
.icWhite{
  stroke-width: 1.8;
  color: #fff;
}

/* like */
.like{
  position:absolute;
  top:10px;
  right:10px;
  width:36px;
  height:36px;
  border-radius: 999px;
  border: 1px solid rgba(15,23,42,.10);
  background: rgba(255,255,255,.95);
  backdrop-filter: blur(8px);
  display:flex;
  align-items:center;
  justify-content:center;
  cursor:pointer;
}
.like:hover{ background: rgba(107,53,255,.08); }
.like:hover .ic{ color:#6b35ff; }

.imgWrap{
  width:100%;
  aspect-ratio: 1 / 1;
  overflow:hidden;
  background:#f2f4f7;
}
.img{
  width:100%;
  height:100%;
  display:block;
  object-fit: cover;
  object-position:center;
}

/* body paddings */
.prices, .title, .rating, .actions{ padding: 0 14px; }

.prices{ padding-top: 12px; }
.priceNow{
  font-size: 20px;
  font-weight: 900;
  color: #6b35ff;
  display:flex;
  align-items: baseline;
  gap: 8px;
}
.cur{
  font-size: 12px;
  font-weight: 900;
  color: rgba(15,23,42,.55);
}
.priceOld{
  margin-top: 4px;
  font-weight: 800;
  color: rgba(15,23,42,.50);
  display:flex;
  align-items: baseline;
  gap: 8px;
}
.oldNum{
  text-decoration: line-through;   /* ✅ chiziq faqat raqamda */
}
.cur.old{
  text-decoration: none;          /* ✅ UZS chiziqsiz */
}

.title{
  margin: 10px 0 10px;
  font-size: 13px;
  font-weight: 850;
  color: rgba(15,23,42,.92);

  display:-webkit-box;
  -webkit-box-orient: vertical;
  overflow:hidden;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  min-height: 38px;
}

.rating{
  display:flex;
  align-items:center;
  gap:8px;
  color: rgba(15,23,42,.75);
  font-weight: 700;
  margin-bottom: 12px;
}
.star{ color:#ffb800; }

.actions{
  padding-bottom: 14px;
}

/* buy */
.buy{
  width: 100%;
  border: none;
  border-radius: 12px;
  padding: 10px 12px;
  font-size: 14px;
  font-weight: 900;
  cursor: pointer;
  background: #6b35ff;
  color: #fff;
  display:flex;
  align-items:center;
  justify-content:center;
  gap: 10px;
}
.buy:hover{ filter: brightness(0.97); }
.buy:active{ transform: translateY(1px); }

.pill{
  margin-left: 4px;
  background: rgba(255,255,255,.16);
  border: 1px solid rgba(255,255,255,.22);
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 900;
}

/* cart controls */
.cartControls{
  display:flex;
  align-items:center;
  gap: 10px;
}
.mini{
  width: 40px;
  height: 40px;
  border-radius: 12px;
  border: 1px solid rgba(15,23,42,.10);
  background: #fff;
  cursor:pointer;
  display:flex;
  align-items:center;
  justify-content:center;
}
.mini:hover{ background: rgba(107,53,255,.08); }
.mini:hover .ic{ color:#6b35ff; }

.qty{
  min-width: 36px;
  text-align:center;
  font-weight: 950;
  color: rgba(15,23,42,.86);
}

.trash{
  margin-left: auto;
  width: 44px;
  height: 40px;
  border-radius: 12px;
  border: 1px solid rgba(15,23,42,.10);
  background: #fff;
  cursor:pointer;
  display:flex;
  align-items:center;
  justify-content:center;
}
.trash:hover{ background: rgba(239,68,68,.10); }
.trash:hover .ic{ color: rgba(239,68,68,.95); }
</style>
