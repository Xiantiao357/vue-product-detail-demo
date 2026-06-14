<template>
  <div class="countdown">
    <template v-if="!isEnded">
      <span class="countdown-label">活动倒计时：</span>
      <span class="countdown-time">
        {{ hours }}:{{ minutes }}:{{ seconds }}
      </span>
    </template>
    <template v-else>
      <span class="ended">活动已结束</span>
    </template>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  endTime: {
    type: String,
    required: true
  }
})

const now = ref(Date.now())
let timer = null

const remaining = computed(() => {
  const end = new Date(props.endTime).getTime()
  const diff = end - now.value
  return diff > 0 ? diff : 0
})

const isEnded = computed(() => remaining.value === 0)

const hours = computed(() => 
  String(Math.floor(remaining.value / (1000 * 60 * 60))).padStart(2, '0')
)

const minutes = computed(() =>
  String(Math.floor((remaining.value % (1000 * 60 * 60)) / (1000 * 60))).padStart(2, '0')
)

const seconds = computed(() =>
  String(Math.floor((remaining.value % (1000 * 60)) / 1000)).padStart(2, '0')
)

onMounted(() => {
  timer = setInterval(() => {
    now.value = Date.now()
  }, 1000)
})

onUnmounted(() => {
  clearInterval(timer)
})
</script>

<style scoped>
.countdown {
  padding: 12px 16px;
  background: #fff7e6;
  border: 1px solid #ffd591;
  border-radius: 6px;
}

.countdown-label {
  color: #d48806;
  font-size: 14px;
}

.countdown-time {
  font-size: 20px;
  font-weight: bold;
  color: #d48806;
  font-family: monospace;
}

.ended {
  color: #999;
  font-size: 16px;
}
</style>
