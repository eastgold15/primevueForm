<template>
  <div>
    <div>{{ model }}</div>
    <Button @click="handleClick">切换</Button>
  </div>
</template>

<script lang="ts" setup>
import { defineModel, watch } from 'vue';

const model = defineModel();

const emit = defineEmits(['input']);

// 模拟用户“输入”行为：比如点击改变值
function handleClick() {
  emit('input', { target: { value: '1111111' } });
}
</script>
