<template>
  <div>
    <div>{{ value }}</div>
    <Button @click="handleClick">切换</Button>
  </div>
</template>

<script lang="ts" setup>
import { defineModel, watch } from 'vue';
// 1. 声明 props
const props = defineProps<{
  value?: string; // ← 必须叫 modelValue
}>();

const emit = defineEmits(['input']);

// 模拟用户“输入”行为：比如点击改变值
function handleClick() {
  emit('input', { target: { value: '1111111' } });
}
</script>
