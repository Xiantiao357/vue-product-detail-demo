<template>
  <div class="product-detail">
    <h1>商品详情页</h1>
    
    <div class="product-card">
      <div class="product-image">
        <img src="https://via.placeholder.com/300x300?text=商品图片" alt="商品图片" />
      </div>
      
      <div class="product-info">
        <h2 class="product-title">Apple iPhone 15 Pro Max 256GB</h2>
        <p class="product-price">
          <span class="current-price">¥8999</span>
          <span class="original-price">¥9999</span>
        </p>
        
        <!-- 促销标签组件 -->
        <PromoTag 
          :discount="promoData.discount" 
          :promoText="promoData.promoText" 
        />
        
        <!-- 倒计时组件 -->
        <Countdown :endTime="promoData.endTime" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import PromoTag from '../components/PromoTag.vue'
import Countdown from '../components/Countdown.vue'

// 定义促销数据
const promoData = reactive({
  discount: '8.5折',
  promoText: '限时特惠，满500减100',
  endTime: new Date(Date.now() + 2 * 60 * 60 * 1000).toISOString() // 2小时后结束
})
</script>

<style scoped>
.product-detail {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
}

.product-card {
  display: flex;
  gap: 30px;
  padding: 24px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
}

.product-image img {
  width: 300px;
  height: 300px;
  border-radius: 8px;
}

.product-info {
  flex: 1;
}

.product-title {
  font-size: 24px;
  margin: 0 0 16px 0;
  color: #333;
}

.product-price {
  margin-bottom: 20px;
}

.current-price {
  font-size: 28px;
  color: #ff4d4f;
  font-weight: bold;
  margin-right: 12px;
}

.original-price {
  font-size: 18px;
  color: #999;
  text-decoration: line-through;
}
</style>
