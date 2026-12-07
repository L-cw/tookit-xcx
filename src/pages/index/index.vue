<script setup lang="ts">
import ToolListItem from './components/ToolListItem.vue';

interface ToolItem {
  id: string;
  title: string;
  desc: string;
  url: string;
  icon: string;
}

interface ToolCategory {
  id: string;
  name: string;
  tools: ToolItem[];
}

// Keep category ownership in data while presenting one unified list.
const categories: ToolCategory[] = [
  {
    id: 'tools',
    name: '实用工具',
    tools: [
      {
        id: 'search-miniapp',
        title: '小程序名字查询',
        desc: '通过 AppId 查询',
        url: '/pages/tools/search-miniapp-name',
        icon: '/static/index/tool.png'
      }
    ]
  },
  {
    id: 'others',
    name: '其他',
    tools: []
  }
];

const tools = categories.flatMap(category => category.tools);

function navigateToTool(url: string) {
  uni.navigateTo({ url });
}

if (typeof uni.showShareMenu === 'function') {
  uni.showShareMenu();
}
</script>

<template>
  <view class="page-wrapper">
    <view class="home-header">
      <button class="feedback-button" open-type="contact">建议&反馈</button>
    </view>

    <scroll-view scroll-y class="scroll-view" :enhanced="true" :show-scrollbar="false">
      <view class="tool-list">
        <ToolListItem
          v-for="tool in tools"
          :key="tool.id"
          :tool="tool"
          @select="navigateToTool"
        />
        <view class="tool-card coming-soon-card">
          <image class="tool-icon" src="/static/index/tool.png" mode="aspectFit" />
          <text class="coming-soon-text">更多工具，敬请期待...</text>
        </view>
      </view>
    </scroll-view>
  </view>
</template>

<style scoped lang="scss">
.page-wrapper {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: #f1f1f1;
}

.home-header {
  display: flex;
  flex: 0 0 auto;
  justify-content: flex-end;
  align-items: center;
  min-height: 76rpx;
  padding: 4rpx 24rpx 12rpx;
  box-sizing: border-box;
  background: #f1f1f1;
}

.feedback-button {
  height: 56rpx;
  margin: 0;
  padding: 0 20rpx;
  border: 1rpx solid #d9e7e0;
  border-radius: 28rpx;
  background: #ffffff;
  color: #27875e;
  font-size: 24rpx;
  line-height: 54rpx;
}

.feedback-button::after {
  border: 0;
}

.scroll-view {
  flex: 1;
  min-height: 0;
  padding: 8rpx 24rpx 32rpx;
  box-sizing: border-box;
}

.tool-list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.tool-card {
  display: flex;
  align-items: center;
  min-height: 132rpx;
  padding: 24rpx 30rpx;
  border-radius: 24rpx;
  box-sizing: border-box;
  background: #ffffff;
}

.tool-icon {
  flex: 0 0 72rpx;
  width: 72rpx;
  height: 72rpx;
  margin-right: 30rpx;
}

.coming-soon-text {
  color: #737373;
  font-size: 30rpx;
  font-weight: 600;
}
</style>
