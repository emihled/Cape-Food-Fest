<script setup>
import HeaderSection from './components/HeaderSsection.vue';
import TicketCard from './components/TicketCard.vue';

const ticketTiers = [
  {
    name: "Bronze Pass",
    price: 299,
    description: "Perfect for casual food lovers looking to explore the basics.",
    featured: false,
    image: "https://images.unsplash.com/photo-1504674900247-0877df9cc836",
    benefits: [
      "Access to all food stalls",
      "General seating",
      "Live music stage"
    ]
  },
  {
    name: "Silver Pass",
    price: 499,
    description: "A balanced package with exclusive perks and fast access.",
    featured: true,
    benefits: [
      "All Bronze benefits",
      "Fast-track entry",
      "2 free drink vouchers"
    ]
  },
  {
    name: "Gold Pass",
    price: 899,
    description: "Premium experience with VIP treatment and special access.",
    featured: false,
    benefits: [
      "All Silver benefits",
      "VIP lounge access",
      "Meet the chefs session"
    ]
  },

  {
    name: "Platinum Pass",
    price: 1499,
    description: "The ultimate luxury experience for true food festival enthusiasts.",
    featured: false,
    benefits: [
      "All Gold benefits",
      "Backstage access",
      "Private chef tasting",
      "Exclusive festival merchandise"
    ]
  },
  {
    name: "Family Pack",
    price: 1299,
    description: "Bring the whole family and enjoy group access at a discounted rate.",
    featured: false,
    benefits: [
      "Valid for 4 people",
      "Kids play zone access",
      "Family picnic area",
      "1 group photo session"
    ]
  },
  {
    name: "Student Pass",
    price: 199,
    description: "Budget-friendly option for students with valid student cards.",
    featured: false,
    benefits: [
      "Access to all food stalls",
      "Student lounge seating",
      "Discounted drink vouchers"
    ]
  }

  
];

import { ref } from "vue";

const darkMode = ref(false);

const toggleTheme = () => {
  darkMode.value = !darkMode.value;
  document.body.classList.toggle("dark-mode", darkMode.value);
};

</script>


<template>
  <div class="container">
    <HeaderSection />
    <button class="theme-toggle" @click="toggleTheme">
  Theme
</button>
<button class="cta-btn">Notify Me</button>


<select v-model="sortOption" @change="sortTiers" class="sort-box">
  <option value="none">Sort tickets</option>
  <option value="low-high">Price: Low → High</option>
  <option value="high-low">Price: High → Low</option>
</select>

    <div class="grid">
      <TicketCard 
        v-for="tier in ticketTiers"
        :key="tier.name"
        :tier="tier"
      />
    </div>
  </div>
</template>


<style>
.container {
  max-width: 1100px;
  margin: auto;
  padding: 1rem;
}

.grid {
  display: grid;
  gap: 1.8rem;
  margin-top: 2rem;
}

@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

body.dark-mode {
  background: #111;
  color: #eee;
}

body.dark-mode .ticket-card {
  background: #222;
  border-color: #555;
}

body.dark-mode .ticket-card.featured {
  background: #332200;
  border-color: #ff9900;
}

.sort-box {
  margin: 1rem 0;
  padding: 0.6rem 1rem;
  font-size: 1rem;
  border-radius: 8px;
}

.cta-btn {
  width: 100%;
  margin-top: 1rem;
  padding: 0.9rem;
  background: #ff9900;
  border: none;
  font-size: 1rem;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.3s ease;
}
.cta-btn:hover {
  background: #9c7a45;
}

</style>
