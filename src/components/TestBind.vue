<template>
  <div>
    <div>model:{{ value }}</div>
    <Button @click="handleClick">切换</Button>
  </div>
</template>

<script setup lang="ts">
// 1. 声明 props
const props = defineProps<{
  value?: string;
  onInput?: (event: { target: { value: string } }) => void;
  onBlur?: () => void;
}>();

console.log(props);

function handleClick() {
  // 3. 更新 v-model
  props.onInput?.({
    target: { value: '111' },
  });
}
</script>
