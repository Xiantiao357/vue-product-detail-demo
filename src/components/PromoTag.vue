<template>
  <div class="promo-tag">
    <span class="discount-tag">{{ discount }}</span>
    <span class="promo-text">{{ promoText }}</span>
  </div>
</template>

<script setup>
defineProps({
  discount: {
    type: String,
    required: true
  },
  promoText: {
    type: String,
    required: true
  }
})
</script>

<style scoped>
.promo-tag {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.discount-tag {
  display: inline-block;
  padding: 6px 12px;
  background: linear-gradient(135deg, #ff4d4f, #ff7875);
  color: #fff;
  font-size: 14px;
  font-weight: bold;
  border-radius: 4px;
}

.promo-text {
  font-size: 14px;
  color: #666;
}
</style>
