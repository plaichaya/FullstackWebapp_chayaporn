<template>
  
  <div class="container">
    <h1>My Gallery</h1>
    <div class="card-grid">
      <div class="card" v-for="item in items" :key="item.id">
        <img :src="item.image" alt="Thumbnail" />
        <div class="card-body">
          <h2>{{ item.title }}</h2>
          <p>{{ item.description }}</p>
        </div>
      </div>
    </div>
  </div>
  
</template>


<script setup>
import { ref } from 'vue';

const username = ref(localStorage.getItem('username'));
const items = [
  {
    id: 1,
    title: 'Beautiful Sunset',
    description: 'A stunning view of the sunset at the beach.',
    image: 'https://static.vecteezy.com/system/resources/previews/036/758/082/non_2x/ai-generated-beautiful-sunset-on-the-beach-sea-waves-and-splashes-photo.jpg',
  },
  {
    id: 2,
    title: 'Mountain Peak',
    description: 'Snowy mountains touching the sky.',
    image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ27QWfoF1Zxd-FZYMVtWysCXOT0-r_Dl132g&s',
  },
  {
    id: 3,
    title: 'Forest Trail',
    description: 'Walkway through a dense forest.',
    image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRiGPqbh2yiBUpcssXROqMTpnOd1JPd27QR7A&s',
  },
  {
    id: 4,
    title: 'City Night Lights',
    description: 'Skyline glowing at night.',
    image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSlxALQbMenhLg0ilE0h62pADhMBneg6vaZpQ&s',
  },
  {
    id: 5,
    title: 'Ocean Waves',
    description: 'Waves crashing onto the shore.',
    image: 'https://images.newscientist.com/wp-content/uploads/2020/09/16181027/credit_mohamed-khaki-eyeem-getty-images_web.jpg?crop=16:9,smart&width=1200&height=675&upscale=true',
  },
  {
    id: 6,
    title: 'Desert Dunes',
    description: 'Golden sands and hot sun.',
    image: 'https://cdn.britannica.com/42/150942-050-242D5D33/Sand-dunes-Sahara-desert.jpg',
  },
];
</script>

<style scoped>
/* ฟอนต์สมัยใหม่และกล่องจัดระเบียบ */
* {
  font-family: 'Segoe UI', 'Roboto', 'Helvetica Neue', sans-serif;
  box-sizing: border-box;
}

/* พื้นหลัง container แบบ gradient สดใส */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3rem 2rem;
  background: linear-gradient(to bottom right, #e0f7fa, #fce4ec);
  border-radius: 18px;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.1);
}

/* หัวเรื่องใหญ่ */
h1 {
  text-align: center;
  margin-bottom: 3rem;
  font-size: 2.8rem;
  font-weight: 700;
  color: #6a1b9a;
  letter-spacing: 1.5px;
  position: relative;
}

h1::after {
  content: '';
  width: 70px;
  height: 4px;
  background: #ff4081;
  display: block;
  margin: 12px auto 0;
  border-radius: 2px;
}

/* แสดงการ์ดแบบ grid */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 36px;
}

/* การ์ดเดี่ยว */
.card {
  background: linear-gradient(145deg, #ffffff, #f3e5f5);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 24px rgba(117, 117, 117, 0.15);
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
}

.card:hover {
  transform: translateY(-6px) scale(1.015);
  box-shadow: 0 18px 36px rgba(103, 58, 183, 0.3);
}

/* รูปภาพในการ์ด */
.card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  transition: transform 0.3s ease, opacity 0.3s ease;
  border-bottom: 1px solid #e1bee7;
}

.card img:hover {
  opacity: 0.95;
  transform: scale(1.03);
}

/* ตัวเนื้อหาในการ์ด */
.card-body {
  padding: 1.25rem 1rem 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

/* ชื่อหัวข้อ */
.card-body h2 {
  font-size: 1.4rem;
  margin-bottom: 0.6rem;
  color: #7b1fa2;
  font-weight: 600;
}

/* คำอธิบาย */
.card-body p {
  font-size: 0.95rem;
  color: #5f6368;
  line-height: 1.6;
}
</style>
