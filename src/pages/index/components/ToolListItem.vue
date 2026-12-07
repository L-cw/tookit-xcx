<script setup lang="ts">
interface ToolItem {
  id: string;
  title: string;
  desc: string;
  url: string;
  icon: string;
}

defineProps<{
  tool: ToolItem;
}>();

const emit = defineEmits<{
  select: [url: string];
}>();
</script>

<template>
  <view class="tool-card" @click="emit('select', tool.url)">
    <image class="tool-icon" :src="tool.icon" mode="aspectFit" />
    <view class="tool-copy">
      <text class="tool-title">{{ tool.title }}</text>
      <text class="tool-description">{{ tool.desc }}</text>
    </view>
  </view>
</template>

<style scoped lang="scss">
.tool-card {
  display: flex;
  align-items: center;
  min-height: 132rpx;
  padding: 24rpx 30rpx;
  border-radius: 24rpx;
  box-sizing: border-box;
  background: #ffffff;
}

.tool-card:active {
  background: #fafafa;
}

.tool-icon {
  flex: 0 0 72rpx;
  width: 72rpx;
  height: 72rpx;
  margin-right: 30rpx;
}

.tool-copy {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-width: 0;
}

.tool-title {
  overflow: hidden;
  color: #111111;
  font-size: 32rpx;
  font-weight: 600;
  line-height: 1.4;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.tool-description {
  margin-top: 4rpx;
  overflow: hidden;
  color: #6f6f6f;
  font-size: 26rpx;
  line-height: 1.4;
  text-overflow: ellipsis;
  white-space: nowrap;
}
</style>
