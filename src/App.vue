<script setup lang="ts">
import { onLaunch, onShow, onHide } from "@dcloudio/uni-app";
onLaunch(() => {
  console.log("App Launch");
  // #ifdef MP-WEIXIN
  if (uni.canIUse("getUpdateManager")) {
    const updateManager = uni.getUpdateManager();

    // 等待新版下载完成，再由用户确认重启，避免丢失未保存的内容。
    updateManager.onUpdateReady(() => {
      uni.showModal({
        title: "更新提示",
        content: "新版本已准备好，是否立即重启？未保存的内容可能丢失。",
        confirmText: "立即更新",
        cancelText: "稍后",
        success(res) {
          if (res.confirm) {
            updateManager.applyUpdate();
          }
        },
      });
    });

    updateManager.onUpdateFailed(() => {
      uni.showModal({
        title: "更新失败",
        content: "新版本下载失败，请检查网络后重新打开小程序。",
        showCancel: false,
      });
    });
  }
  // #endif
});
onShow(() => {
  console.log("App Show");
});
onHide(() => {
  console.log("App Hide");
});
</script>
<style>
	view {
		padding: 0;
		margin: 0;
		box-sizing: border-box;
	}
	uni-page-body {
		height: 100%;
	}
	.page-wrapper {
		height: 100vh;
		background-color: #f0f0f0;
	}
	.page-title {
		width: 100%;
		height: 80rpx;
		font-size: 32rpx;
		line-height: 80rpx;
		font-weight: 500;
		border-bottom: 1rpx solid #eee;
		text-align: center;
		background-color: #fff;
	}
	
	
	.gradient-bg {
		background: linear-gradient(45deg, #ffc107, deeppink, #9c27b0);
		animation: hueRotate 10s infinite alternate;
	}
	@keyframes hueRotate {
		100% {
			filter: hue-rotate(360deg);
		}
	}
</style>
