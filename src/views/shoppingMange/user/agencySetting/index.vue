<template>
  <div>
    <!-- 顶部返回 -->
    <nav-bar title="代理配置" is-arrow isBackUp />
    <van-cell
      title="添加店铺代理人"
      is-link
      to="/shoppingMange/user/shopManage/agencySetting/addAgency"
    />
  </div>
</template>
<script>
import NavBar from '@/components/common/NavBar.vue'

export default {
  components: {
    NavBar,
  },
  data() {
    return {}
  },
  methods: {},
}
</script>
<style lang="less" scoped>
.van-cell__title {
  font-size: 0.9rem;
}
.van-cell__title {
  font-size: 0.9rem;
}
</style>