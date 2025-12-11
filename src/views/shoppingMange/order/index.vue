<template>
  <div>
    <div class="search_warp">
      <van-search
        class="search"
        v-model="searchValue"
        background="#fff"
        clearable
        shape="round"
        placeholder="请输入搜索关键词"
      />
      <van-button class="search_btn" round @click="searchConfirm"
        >搜索</van-button
      >
    </div>
    <tabs
      :tab-list="tabsList"
      :sticky="true"
      tabsIndexName="tabActiveOrderPeopleOrder"
      @changeTab="changeTab"
    >
      <van-list
        v-model="loading"
        :finished="finished"
        finished-text="哼，我也是有底线的~"
        :immediate-check="false"
        :offset="0"
        @load="onLoadData"
      >
        <!-- 订单类型(1零食2美妆3数码4外卖5食堂6站点快递[代取]7站点快递[寄出]8二手商品9领跑者订单) -->
        <div v-if="orderList.length > 0" class="shopping_warp">
          <div v-for="item in orderList" :key="item.shopId">
            <!-- 商品和外卖 -->
            <shop-order
              :item="item"
              source="manage"
              @toOrderDetails="toOrderDetails"
              @deleteOrder="deleteOrder"
            />
          </div>
        </div>
        <van-empty v-else description="您还没有此类订单哦~" />
      </van-list>
    </tabs>
  </div>
</template>
<script>
import { getData, upData } from '@/api/api.js'

import Tabs from '@/components/common/Tabs.vue'

import ShopOrder from '@/components/orderList/ShopOrder.vue'

export default {
  components: {
    Tabs,
    ShopOrder,
  },
  data() {
    return {
      loading: false,
      finished: false,
      pageIndex: 0,
      // 1零食2外卖3美妆4数码
      shopManageId: Number(window.sessionStorage.getItem('shopManageId')),
      shopId: Number(window.sessionStorage.getItem('shopId'))
        ? Number(window.sessionStorage.getItem('shopId'))
        : 0,
      tabIndex: Number(sessionStorage.getItem('tabActiveOrderPeopleOrder'))
        ? Number(sessionStorage.getItem('tabActiveOrderPeopleOrder'))
        : 0,
      searchValue: '',
      tabsList: [
        {
          title: '全部单',
        },
        {
          title: '待受理',
        },
        {
          title: '已受理',
        },
        {
          title: '配送中',
        },
        {
          title: '已完成',
        },
        {
          title: '被撤销',
        },
      ],
      orderList: [],
    }
  },
  created() {
    this.getUserOrder(this.tabIndex)
  },
  methods: {
    // 获取订单
    async getUserOrder(tabIndex) {
      // oState=0待受理，已受理1，配送中2，已完成3,被退款4不传为全部
      const data = {
        pageIndex: this.pageIndex,
        pageLimit: 10,
        shopId: this.shopId,
      }
      if (tabIndex !== 0) {
        data.oState = tabIndex - 1
      }
      const res = await getData('/order/info/user/all', data, {
        showLoading: true,
      })
      this.loading = false
      console.log(res)
      if (res.code === '4x10003') {
        this.finished = true
      }
      if (res.code === '0') {
        this.orderList.push(...res.data.orderInfoVo)
        if (this.shopManageId === 3 || this.shopManageId === 4) {
          this.orderList.forEach((e) => {
            // 取出商品所选的规格和属性
            e.shopOrderType.shopOrderProductVo.forEach((c) => {
              let shopType = ''
              if (c.orderProductProertyValues.length > 0) {
                c.orderProductProertyValues.forEach((p) => {
                  shopType += p.propertyValue + ';'
                })
              }
              if (Object.keys(c.orderProductSpecification).length > 0) {
                shopType += propertyValue
              }
              c.shopType = shopType
            })
          })
        }
        this.pageIndex += 1
        if (this.pageIndex * 10 >= res.data.number) {
          this.finished = true
        }
        return false
      }
      this.$handleCode.handleCode(res)
    },
    // 删除订单
    async deleteOrder(cOrderSn) {
      if (this.tabIndex !== 4 || this.tabIndex !== 5) {
        return this.$toast.fail('该订单还在执行中不能删除！')
      }
      const res = await upData(
        '/order/info/user/delete',
        { cOrderSn },
        { showLoading: true }
      )
      console.log(res)
      if (res.code === '0') {
        this.orderList = []
        this.pageIndex = 0
        this.finished = false
        this.getUserOrder(this.tabIndex)
        return false
      }
      this.$handleCode.handleCode(res)
    },
    searchConfirm() {},
    toOrderDetails(cOrderSn) {
      this.$router.push('/orderDetailsOfManage?cOrderSn=' + cOrderSn)
    },
    changeTab(index) {
      console.log(index)
      this.tabIndex = index
      this.orderList = []
      this.pageIndex = 0
      // this.searchPageIndex = 1
      this.finished = false
      // this.isSearch = false
      // this.searchValue = ''
      this.getUserOrder(this.tabIndex)
    },
    // 上拉加载数据
    onLoadData() {
      // 解决点击tab会重复发送请求
      if (this.orderList.length > 0) {
        this.getUserOrder(this.tabIndex)
      }
    },
  },
}
</script>
<style lang="less" scoped>
.search_warp {
  display: flex;
  padding: 0 1rem;
  background-color: #fff;
  align-items: center;
  .search {
    width: 80%;
    height: 3.5rem;
    margin-right: 1rem;
    .van-cell {
      height: 2rem;
    }
    .van-search__content {
      border: 2px solid @themeColor;
    }
  }
  .search_btn {
    width: 5rem;
    height: 2rem;
    background-color: @themeColor;
    color: #fff;
  }
}
.shopping_warp {
  padding: 1rem;
  margin-bottom: 5rem;
}
</style>
