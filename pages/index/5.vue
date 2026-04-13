<template>
	<view style="padding: 10px;">
		<view class="cu-bar flex align-center justify-start" :style="{paddingTop: (statusBarHeight + 40)+ 'px'}">
			<image src="https://img02.hua.com/wxmp/hua/def_user_header.png" mode="aspectFill" class="round"
				style="height: 100rpx; width: 100rpx;"></image>
			<text class="action margin-left-sm" style="color: black;">登录/注册></text>
		</view>
		<view class="margin-top-sm">
			<view class="flex justify-between bg-white radius align-center" style="padding: 10px;">
				<text class="text-xl text-black" style="font-weight: bold;">我的订单</text>
				<text>全部订单 ></text>
			</view>
			<view class="flex solid-top bg-white radius padding-bottom-sm padding-top-sm">
				<view class="flex-sub">
					<view class="flex justify-center">
						<image src="https://img02.hua.com/m/2021_img/myinfo_pendingpay_vip.png" mode="widthFix"
							style="width: 30%;"></image>
					</view>
					<view class="flex justify-center">
						<text>待付款</text>
					</view>
				</view>
				<view class="flex-sub">
					<view class="flex justify-center">
						<image src="https://img02.hua.com/m/2021_img/myinfo_distribution_vip.png" mode="widthFix"
							style="width: 30%;"></image>
					</view>
					<view class="flex justify-center">
						<text>进行中</text>
					</view>
				</view>
				<view class="flex-sub">
					<view class="flex justify-center">
						<image src="https://img02.hua.com/m/2021_img/myinfo_evaluation_vip.png" mode="widthFix"
							style="width:30%;"></image>
					</view>
					<view class="flex justify-center">
						<text>评价有礼</text>
					</view>
				</view>
			</view>
		</view>
		<view class="margin-top-sm radius" style="position: relative; width: 100%; overflow: hidden;">
			<image src="https://img02.hua.com/m/images/remind_bg.png" mode="widthFix"
				style="width: 100%; display: block;"></image>
				
			<view class="flex flex-direction justify-center" style="position: absolute; top: 0; bottom: 0; left: 40rpx; z-index: 1;">
				<text class="text-white text-bold text-lg">生日，纪念日</text>
				<text class="text-white text-bold text-xl margin-top-xs">重要日子老记不住怎么办？</text>
				<view class="margin-top-sm">
					<text class="bg-white round text-sm" style="padding: 8rpx 24rpx; color: #666;">点击添加第一个重要的日子！</text>
				</view>
			</view>
		</view>
		<view class="cu-list grid col-4 bg-white radius margin-top-sm" style="padding: 20px;">
			<view class="flex" style="flex-direction: column;">
				<text class="text-xxl text-black" style="font-weight: bold;">0</text>
				<text class="text-black">积分</text>
			</view>
			<view class="flex" style="flex-direction: column;">
				<text class="text-xxl text-black" style="font-weight: bold;">0</text>
				<text class="text-black">优惠卷</text>
			</view>
			<view class="flex" style="flex-direction: column;">
				<text class="text-xxl text-black" style="font-weight: bold;">0</text>
				<text class="text-black">收藏</text>
			</view>
			<view class="flex" style="flex-direction: column;">
				<text class="text-xxl text-black" style="font-weight: bold;">0</text>
				<text class="text-black">足迹</text>
			</view>
		</view>
		<view class="cu-list grid col-4 bg-white radius padding-tb-sm no-border">
					
					<view class="cu-item flex flex-direction align-center justify-center margin-bottom">
						<image src="https://img02.hua.com/m/2021_img/icon_address.png" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
						<text class="text-sm margin-top-sm text-black">地址管理</text>
					</view>
					
					<view class="cu-item flex flex-direction align-center justify-center margin-bottom">
						<view style="position: relative;">
							<image src="https://img02.hua.com/m/2021_img/icon_balance.png" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
						</view>
						<text class="text-sm margin-top-sm text-black">余额/充值</text>
					</view>
					
					<view class="cu-item flex flex-direction align-center justify-center margin-bottom">
						<image src="https://img02.hua.com/m/2021_img/icon_gifcard.png" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
						<text class="text-sm margin-top-sm text-black">礼品卡</text>
					</view>
					
					<view class="cu-item flex flex-direction align-center justify-center margin-bottom">
						<image src="https://img02.hua.com/m/2021_img/icon_service.png" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
						<text class="text-sm margin-top-sm text-black">客服与帮助</text>
					</view>
					
					<view class="cu-item flex flex-direction align-center justify-center">
						<image src="https://img02.hua.com/m/2021_img/icon_about.png" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
						<text class="text-sm margin-top-sm text-black">关于花礼</text>
					</view>
					
					<view class="cu-item flex flex-direction align-center justify-center">
						<image src="https://img02.hua.com/m/2021_img/icon_setting.png" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
						<text class="text-sm margin-top-sm text-black">设置</text>
					</view>
					
				</view>
		<view class="bg-white radius margin-top-sm j" style="padding: 10px;">
			<view class="flex justify-between padding-bottom-sm align-center">
				<view class="flex align-center">
					<image style="height: 30px; width: 30px;"
						src="	https://img02.hua.com/chanpintupian/2022qiyeweixin/wxmp-touxiang.png" mode="widthFix"
						class="round bg-white"></image>
					<text class="flex" style="margin-left: 5rpx;">喜棠@花礼网</text>
				</view>
				<view class="cu-btn xl round" style="background-color: #FFECE4; color: #FF6B45; font-weight: bold;">加我微信
				</view>
			</view>
			<view class="radius" style="background-color: #F1F3F7; padding: 8px 16px;">
				<text class="text-sm text-black" style="line-height: 1.5;">Hi~我是您的专属助理，帮您跟踪订单，有需求时，1对1帮您走绿色通道处理</text>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				statusBarHeight: 0
			}
		},
		onLoad() {
			this.getStatusBarHeight();
		},
		onPullDownRefresh() {
			console.log('触发了下拉刷新！');
			setTimeout(() => {
				uni.stopPullDownRefresh();
			}, 1500);
		},
		methods: {
			getStatusBarHeight() {
				const systemInfo = uni.getSystemInfoSync();
				this.statusBarHeight = systemInfo.statusBarHeight;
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
	.all {
		background: linear-gradient(to bottom right, #dfe4ef, white);
	}

	.custom-navbar-bottom {
		position: fixed;
		bottom: 0;
		left: 0;
		width: 100%;
		background-color: #F7F9FA;
		z-index: 999;
	}
	/* 文字容器的样式 */
	.text-container {
	    position: absolute; /* 绝对定位 */
	    left: 40rpx;        /* 距离左边距离 */
	    top: 50%;           /* 居中对齐处理 */
	    transform: translateY(-50%); /* 垂直居中修正 */
	    color: #333;        /* 根据背景图颜色调整文字颜色 */
	    pointer-events: none; /* 确保文字不会阻碍图片的点击事件 */
	}
	
	.text-bold {
	    font-weight: bold;
	}
	
	.text-lg {
	    font-size: 32rpx;
	}
	
	.text-sm {
	    font-size: 24rpx;
	    color: #666;
	}
</style>