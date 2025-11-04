<template>
  <div class="app-container">
    <Header />
    <Article />
    <Footer />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Article from './components/Article.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    Header,
    Article,
    Footer
  }
}
</script>

<style>
body {
  margin: 0;
  padding: 0;
  font-family: 'Roboto', Arial, sans-serif;
  background-color: #f5f5f5;
}

.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
</style>
