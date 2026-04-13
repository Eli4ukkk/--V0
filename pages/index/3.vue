<template>
	<view id="page-container" style="padding: 10rpx; padding-bottom: 200rpx;">
		
		<view class="cu-bar" :style="{paddingTop: statusBarHeight + 'px'}">
			<text class="action" style="font-weight: bold; font-size: 1.3rem;">用<text style="border-bottom: 6rpx solid #FF734C;">户晒</text>单</text>
		</view>
		
		<view class="flex margin-top-sm" style="width: 100%; height: 100px; overflow-x: auto;">
			<view class="flex" style="padding: 10rpx; height: 100%; flex-shrink: 0;" v-for="(item, index) in List" :key="index">
				<image class="" :src="item.url" mode="aspectFit" style="height: 80px; width: 100px;"></image>
			</view>
		</view>
		
		<view class="align-start flex">
			<view class="left flex-sub" style="padding: 5rpx;">
			    <view v-for="(item, index) in PictrueList_left" :key="index">
			        <image :src="item.url" mode="widthFix" style="width: 100%; margin-bottom: 10rpx; border-radius: 10rpx;"></image>
			    </view>
			</view>
			<view class="right flex-sub" style="padding: 5rpx;">
			    <view v-for="(item, index) in PictrueList_right" :key="index">
			        <image :src="item.url" mode="widthFix" style="width: 100%; margin-bottom: 10rpx; border-radius: 10rpx;"></image>
			    </view>
			</view>
		</view>
		<u-back-top :scrollTop="scrollTop"></u-back-top>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				statusBarHeight: 0,
				scrollTop: 0,
				
				// 核心计算参数
				windowHeight: 0, // 屏幕可视高度
				pageHeight: 0,   // 页面当前总高度
				isLoading: false,// 状态锁：防止重复加载
				threshold: 150,  // 距离底部150px时触发加载，避免用户触底等待
				
				List: [
					{ url: '/static/huaxian/1.png' }, { url: '/static/huaxian/2.png' },
					{ url: '/static/huaxian/3.png' }, { url: '/static/huaxian/4.png' }
				],
				urls: [
					{ url: '/static/huaxian/5.png' }, { url: '/static/huaxian/6.png' }
				],
				PictrueList_left: [],
				PictrueList_right: []
			}
		},
		
		onLoad() {
			this.getSystemParams();
			this.triggerLoadMore();
		},
		
		onPageScroll(e) {
			this.scrollTop = e.scrollTop;
			
			// 防御性判断：如果没有在加载中，且页面高度已成功获取
			if (!this.isLoading && this.pageHeight > 0) {
				// 核心判定公式：滚动高度 + 屏幕高度 >= 页面总高度 - 阈值
				if (this.scrollTop + this.windowHeight >= this.pageHeight - this.threshold) {
					console.log("达到高度阈值，触发加载新图片！");
					this.triggerLoadMore();
				}
			}
		},
		
		methods: {
			getSystemParams() {
				const systemInfo = uni.getSystemInfoSync();
				this.statusBarHeight = systemInfo.statusBarHeight;
				this.windowHeight = systemInfo.windowHeight;
			},
			
			triggerLoadMore() {
				// 立即上锁
				this.isLoading = true; 
				
				for (let i = 0; i < 4; i++) {
					this.loadMoreData();
				}
				
				// 关键步骤：数据变更后更新页面高度
				this.$nextTick(() => {
					// 致命点：必须预留时间给图片渲染，否则拿到的高度是错的。
					// 最佳实践应监听所有新增图片的 @load 事件，此处做 setTimeout 兜底方案。
					setTimeout(() => {
						this.updatePageHeight();
					}, 500); 
				});
			},
			
			loadMoreData() {
				let randomLeft = Math.floor(Math.random() * 2);
				let randomRight = Math.floor(Math.random() * 2);
				this.PictrueList_left.push(this.urls[randomLeft]);
				this.PictrueList_right.push(this.urls[randomRight]);
			},
			
			updatePageHeight() {
				const query = uni.createSelectorQuery().in(this);
				query.select('#page-container').boundingClientRect(data => {
					if (data) {
						this.pageHeight = data.height;
					}
					// 解除状态锁，允许下一次触发
					this.isLoading = false; 
				}).exec();
			},
			
			goTo(url) {
			    uni.switchTab({
			        url: url
			    });
			}
		}
	}
</script>

<style>
	.custom-navbar-bottom {
		position: fixed;
		bottom: 0;
		left: 0;
		width: 100%;
		background-color: #F7F9FA;
		z-index: 999;
	}
</style>