<script setup>
import { ref } from 'vue';

const props = defineProps({
tier: Object
});

const isFavourite = ref(false);
const toggleFavourite = () => {
isFavourite.value = !isFavourite.value;
};
</script>


<template>
    
  <div class="ticket-card" :class="{ featured: tier.featured }">
    <div class="top-row">
      <h2>{{ tier.name }}</h2>

      <button class="fav-btn" @click="toggleFavourite">
        <span :class="{ active: isFavourite }"></span>
      </button>
    </div>

    <p class="price">R{{ tier.price }}</p>
    <p class="desc">{{ tier.description }}</p>

    <ul class="benefits">
      <li v-for="(item, index) in tier.benefits" :key="index">
        ✔ {{ item }}
      </li>
    </ul>
  </div>
</template>


<style scoped>

.ticket-card {
  background: #fff;
  padding: 1.6rem;
  border-radius: 15px;
  border: 1px solid #ddd;
  transition: 0.3s ease;
}
.ticket-card.featured {
  border: 2px solid #ff9900;
  background: #fff8e6;
  box-shadow: 0 0 15px rgba(255, 153, 0, 0.5);
}
.top-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.fav-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.5rem;
}
.fav-btn span.active {
  color: red;
}
.price {
  font-size: 1.9rem;
  font-weight: bold;
  margin: 0.5rem 0;
}
.desc {
  color: #555;
  margin-bottom: 0.8rem;
}
.benefits {
  padding-left: 1rem;
}

.ticket-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.ticket-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.15);
}

.ticket-image {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 1rem;
}


</style>
