<template>
  <div class="home-page">
    <main class="home-main">
      <SubnetCalculator />
    </main>
  </div>
</template>

<script>
import SubnetCalculator from '../components/SubnetCalculator/SubnetCalculator.vue'

export default {
  name: 'HomePage',
  components: {
    SubnetCalculator
  }
}
</script>

<style scoped>
.home-page {
  min-height: 100vh;
  padding: 40px 20px;
  max-width: 1000px;
  margin: 0 auto;
}

.home-header {
  text-align: center;
  margin-bottom: 48px;
}

.home-title {
  font-size: 36px;
  font-weight: 700;
  color: #333;
  margin: 0 0 16px 0;
}

.home-description {
  font-size: 18px;
  color: #666;
  margin: 0;
  line-height: 1.5;
}

.home-main {
  display: flex;
  justify-content: center;
}

@media (max-width: 768px) {
  .home-page {
    padding: 20px 16px;
  }
  
  .home-title {
    font-size: 28px;
  }
  
  .home-description {
    font-size: 16px;
  }
}
</style>