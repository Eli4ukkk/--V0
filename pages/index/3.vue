<template>
	<view id="page-container" style="padding: 10rpx; padding-bottom: 200rpx;">
		
		<view class="cu-bar" :style="{ paddingTop: scrollState.statusBarHeight + 'px' }">
			<text class="action" style="font-weight: bold; font-size: 1.3rem;">
				{{ pageConfig.title.prefix }}
				<text :style="{ borderBottom: pageConfig.title.underlineWidth + ' solid ' + pageConfig.title.highlightColor }">
					{{ pageConfig.title.highlight }}
				</text>
				{{ pageConfig.title.suffix }}
			</text>
		</view>
		
		<view class="flex margin-top-sm" style="width: 100%; height: 100px; overflow-x: auto;">
			<view class="flex" style="padding: 10rpx; height: 100%; flex-shrink: 0;" v-for="(item, index) in headerImages" :key="index">
				<image class="" :src="item.url" mode="aspectFit" style="height: 80px; width: 100px;"></image>
			</view>
		</view>
		
		<view class="align-start flex">
			<view class="left flex-sub" style="padding: 5rpx;">
			    <view v-for="(item, index) in pictureListLeft" :key="index">
			        <image :src="item.url" mode="widthFix" style="width: 100%; margin-bottom: 10rpx; border-radius: 10rpx;"></image>
			    </view>
			</view>
			<view class="right flex-sub" style="padding: 5rpx;">
			    <view v-for="(item, index) in pictureListRight" :key="index">
			        <image :src="item.url" mode="widthFix" style="width: 100%; margin-bottom: 10rpx; border-radius: 10rpx;"></image>
			    </view>
			</view>
		</view>
		
		<u-back-top :scrollTop="scrollState.scrollTop"></u-back-top>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				// --- 页面静态配置 ---
				pageConfig: {
					title: {
						prefix: '用',                 // 标题前缀
						highlight: '户晒',            // 高亮文字
						suffix: '单',                 // 标题后缀
						highlightColor: '#FF734C',    // 高亮下划线颜色
						underlineWidth: '6rpx'        // 高亮下划线粗细
					}
				},
				
				// --- 系统与滚动状态 (高内聚) ---
				scrollState: {
					statusBarHeight: 0, // 顶部状态栏高度
					scrollTop: 0,       // 页面滚动距离
					windowHeight: 0,    // 屏幕可视高度
					pageHeight: 0,      // 页面当前总高度
					isLoading: false,   // 状态锁：防止重复加载
					threshold: 150      // 触底加载阈值(px)，距离底部150px时触发加载
				},
				
				// --- 视图展示数据 ---
				headerImages: [         // 顶部横向滚动图片池
					{ url: '/static/huaxian/1.png' }, 
					{ url: '/static/huaxian/2.png' },
					{ url: '/static/huaxian/3.png' }, 
					{ url: '/static/huaxian/4.png' }
				],
				
				// 接后端api
				mockImages: [           // 瀑布流备选图片池 (原 urls)
					{ url: '/static/huaxian/5.png' }, 
					{ url: '/static/huaxian/6.png' }
				],
				
				// --- 瀑布流渲染数据 ---
				pictureListLeft: [],    // 左列图片 (修复原名 PictrueList_left)
				pictureListRight: []    // 右列图片 (修复原名 PictrueList_right)
			}
		},
		
		onLoad() {
			this.getSystemParams();
			this.triggerLoadMore();
		},
		
		onPageScroll(e) {
			this.scrollState.scrollTop = e.scrollTop;
			
			// 防御性判断：如果没有在加载中，且页面高度已成功获取
			if (!this.scrollState.isLoading && this.scrollState.pageHeight > 0) {
				// 核心判定公式：滚动高度 + 屏幕高度 >= 页面总高度 - 阈值
				if (this.scrollState.scrollTop + this.scrollState.windowHeight >= this.scrollState.pageHeight - this.scrollState.threshold) {
					console.log("达到高度阈值，触发加载新图片！");
					this.triggerLoadMore();
				}
			}
		},
		
		methods: {
			getSystemParams() {
				const systemInfo = uni.getSystemInfoSync();
				this.scrollState.statusBarHeight = systemInfo.statusBarHeight;
				this.scrollState.windowHeight = systemInfo.windowHeight;
			},
			
			triggerLoadMore() {
				// 立即上锁
				this.scrollState.isLoading = true; 
				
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
				// 动态获取图片池长度，避免硬编码 2，提升扩展性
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
					// 解除状态锁，允许下一次触发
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