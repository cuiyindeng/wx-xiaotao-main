<template>
  <div id="app">
    <keep-alive :include="include">
      <router-view />
    </keep-alive>
  </div>
</template>
<script>
export default {
  data() {
    return {
      include: ['Home', 'myShoppingList', 'snackShopList', 'express'],
    }
  },
}
</script>
<style scoped>
#app {
  min-width: 350px;
  min-height: 550px;
}
</style>
