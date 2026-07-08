<template>
  <view class="page">
    <view v-if="!isConfigured" class="config-card">
      <text class="config-title">还差一个正式网址</text>
      <text class="config-text">
        请先在 mobile-app/config.js 中设置 App 要加载的 HTTPS 地址。
      </text>
    </view>
    <web-view
      v-else
      ref="webView"
      :src="webUrl"
      :webview-styles="webviewStyles"
      update-title
    />
  </view>
</template>

<script>
import { APP_WEB_URL } from '../../config';

export default {
  data() {
    return {
      webUrl: APP_WEB_URL,
      lastBackPressedAt: 0,
      webviewStyles: {
        progress: {
          color: '#1677ff',
        },
      },
    };
  },
  computed: {
    isConfigured() {
      return /^https?:\/\/(?!your-domain\.com(?:\/|$))/.test(this.webUrl);
    },
  },
  onBackPress() {
    // #ifdef APP-PLUS
    const currentWebview = this.$scope.$getAppWebview();
    const childWebview = currentWebview && currentWebview.children()[0];

    if (childWebview) {
      childWebview.canBack(({ canBack }) => {
        if (canBack) {
          childWebview.back();
          return;
        }

        const now = Date.now();
        if (now - this.lastBackPressedAt < 2000) {
          plus.runtime.quit();
          return;
        }

        this.lastBackPressedAt = now;
        uni.showToast({
          title: '再按一次退出应用',
          icon: 'none',
          duration: 1800,
        });
      });
      return true;
    }
    // #endif

    return false;
  },
};
</script>

<style>
.page {
  width: 100%;
  height: 100%;
}

.config-card {
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
  width: calc(100% - 64rpx);
  margin: 160rpx 32rpx 0;
  padding: 40rpx;
  border-radius: 24rpx;
  background: #ffffff;
  box-shadow: 0 12rpx 40rpx rgba(15, 23, 42, 0.08);
}

.config-title {
  color: #172033;
  font-size: 36rpx;
  font-weight: 600;
}

.config-text {
  color: #667085;
  font-size: 28rpx;
  line-height: 1.7;
}
</style>
