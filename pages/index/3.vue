<template>
	<view id="page-container" style="padding: 10rpx; padding-bottom: 200rpx;">

		<view class="cu-bar" :style="{ paddingTop: scrollState.statusBarHeight + 'px' }">
			<text class="action" style="font-weight: bold; font-size: 1.3rem;">
				{{ pageConfig.prefix }}
				<text
					:style="{ borderBottom: pageConfig.underlineWidth + ' solid ' + pageConfig.highlightColor }">
					{{ pageConfig.highlight }}
				</text>
				{{ pageConfig.suffix }}
			</text>
		</view>

		<TopCarousel :headerImages="imageList"></TopCarousel>

		<view class="align-start flex">
			<view class="left flex-sub" style="padding: 5rpx;">
				    <view v-for="(item, index) in pictureListLeft" :key="index">
					        <image :src="item.url" mode="widthFix"
						style="width: 100%; margin-bottom: 10rpx; border-radius: 10rpx;"></image>
					    </view>
			</view>
			<view class="right flex-sub" style="padding: 5rpx;">
				    <view v-for="(item, index) in pictureListRight" :key="index">
					        <image :src="item.url" mode="widthFix"
						style="width: 100%; margin-bottom: 10rpx; border-radius: 10rpx;"></image>
					    </view>
			</view>
		</view>

		<u-back-top :scrollTop="scrollState.scrollTop"></u-back-top>
	</view>
</template>

<script>
	import TopCarousel from '@/components/3/TopCarousel.vue';

	export default {
		components: {
			TopCarousel
		},
		data() {

			return {

				// --- 配置 ---
				pageConfig: {
					// title: {
					// 	prefix: '用', // 标题前缀
					// 	highlight: '户晒', // 高亮文字
					// 	suffix: '单', // 标题后缀
					// 	highlightColor: '#FF734C', // 高亮下划线颜色
					// 	underlineWidth: '6rpx' // 高亮下划线粗细
					// }
				},

				// --- 系统与滚动状态  ---
				scrollState: {
					statusBarHeight: 0, // 顶部状态栏高度
					scrollTop: 0, // 页面滚动距离
					windowHeight: 0, // 屏幕可视高度
					pageHeight: 0, // 页面当前总高度
					isLoading: false, // 状态锁：防止重复加载
					threshold: 150 // 触底加载阈值(px)，距离底部150px时触发加载
				},

				imageList: [],

				// 接后端api
				mockImages: [],

				pictureListLeft: [], // 左列图片
				pictureListRight: [] // 右列图片 
			}
		},

		onLoad() {
			this.getSystemParams();
			this.getDiscoveryData(); // 替换原来的直接 triggerLoadMore
		},

		onPageScroll(e) {
			this.scrollState.scrollTop = e.scrollTop;
			if (!this.scrollState.isLoading && this.scrollState.pageHeight > 0) {
				if (this.scrollState.scrollTop + this.scrollState.windowHeight >= this.scrollState.pageHeight - this
					.scrollState.threshold) {
					this.triggerLoadMore();
				}
			}
		},

		methods: {
			// 新增：请求发现页聚合接口
			getDiscoveryData() {
				uni.request({
					url: 'http://fastudy.cc/api/discovery/index',
					method: 'GET',
					success: (res) => {
						const d = res.data.data;

						// 1. 标题配置（修复层级绑定错误）
						this.pageConfig = d.titleConfig || {};

						// 2. 顶部卡片
						this.imageList = d.headerCards || [];

						// 3. 瀑布流图片池
						this.mockImages = d.posts || [];

						// 4. 开始加载到左右列（增加判断，防止 mockImages 为空时去加载）
						if (this.mockImages.length > 0) {
							this.triggerLoadMore();
						}
					},
					fail: (err) => {
						console.log('发现页接口请求失败', err);
					}
				});
			},

			getSystemParams() {
				const systemInfo = uni.getSystemInfoSync();
				this.scrollState.statusBarHeight = systemInfo.statusBarHeight;
				this.scrollState.windowHeight = systemInfo.windowHeight;
			},

			triggerLoadMore() {
				this.scrollState.isLoading = true;

				for (let i = 0; i < 4; i++) {
					this.loadMoreData();
				}

				this.$nextTick(() => {
					setTimeout(() => {
						this.updatePageHeight();
					}, 500);
				});
			},

			loadMoreData() {
				const poolLength = this.mockImages.length;
				let randomLeft = Math.floor(Math.random() * poolLength);
				let randomRight = Math.floor(Math.random() * poolLength);

				this.pictureListLeft.push(this.mockImages[randomLeft]);
				this.pictureListRight.push(this.mockImages[randomRight]);
			},

			updatePageHeight() {
				const query = uni.createSelectorQuery().in(this);
				query.select('#page-container').boundingClientRect(data => {
					if (data) {
						this.scrollState.pageHeight = data.height;
					}
					this.scrollState.isLoading = false;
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