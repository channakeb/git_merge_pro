
<script setup></script>
    <template>
  <section class="hero">
    <div class="overlay">
      <div class="content">
        <h1>BUSINESS</h1>
        <p>The tip for make your business and How to Manage the business.</p>

        <div class="buttons">
          <button class="btn contact">Contact Us</button>
          <button class="btn about">About Us</button>
        </div>

        <div class="dots">
          <span
            v-for="(dot, index) in 5"
            :key="index"
            :class="{ active: index === activeDot }"
            @click="activeDot = index"
          ></span>
        </div>
      </div>
    </div>
  </section>

  <div class="features-container">
    <div class="feature-item">
      <div class="icon">🚚</div>
      <h3>FAST DELIVERY</h3>
      <p>2 or 3 day for every Province</p>
    </div>

    <div class="feature-item">
      <div class="icon">🆓</div>
      <h3>FREE</h3>
      <p>Some of post card note books....</p>
    </div>

    <div class="feature-item">
      <div class="icon">🛡️</div>
      <h3>BEST QUALITY</h3>
      <p>Good meaning and Best quality Paper</p>
    </div>

    <div class="feature-item">
      <div class="icon">❤️</div>
      <h3>HAVE SOME CHARITY EVENT</h3>
      <p>កម្មវិធីសប្បុរស</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const activeDot = ref(4);
</script>

<style scoped>
.hero {
  height: 100vh;
  background-image: url("https://thumbs.dreamstime.com/b/open-book-library-sits-wooden-table-bookshelves-out-focus-behind-403134499.jpg");
  background-size: cover;
  background-position: center;
  position: relative;
  display: flex;
  align-items: center;
}

.overlay {
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.35);
  display: flex;
  align-items: center;
}

.content {
  color: white;
  max-width: 600px;
  margin-left: 80px;
}

h1 {
  font-size: 48px;
  margin-bottom: 10px;
}

p {
  font-size: 18px;
  margin-bottom: 30px;
}

.buttons {
  display: flex;
  gap: 15px;
  margin-bottom: 40px;
}

.btn {
  padding: 12px 28px;
  border: none;
  font-size: 16px;
  cursor: pointer;
  color: white;
  border-radius: 4px;
}

.contact {
  background-color: #1ecf84;
}

.about {
  background-color: #7b2cff;
}

.dots {
  display: flex;
  gap: 10px;
}

.dots span {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: white;
  opacity: 0.5;
  cursor: pointer;
}

.dots span.active {
  background: #1ecf84;
  opacity: 1;
}
</style>

