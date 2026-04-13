<template>
	<view class="">
		
		<view class="bg-white fixed flex align-center " :style="{paddingTop: statusBarHeight + 'px'}" style="z-index: 9; padding-bottom: 10px; position: fixed; width: 100%;">
			<text class="text-black text-xxl padding-left-sm" style="font-weight: bold;">购物车</text>
			<view class="cuIcon-location margin-left-sm round" style="background-color: #F2F2F2; padding: 5px 10px;">请选择配送地区</view>
		</view>
		<view class="" style="width: 100%;" :style="{height: statusBarHeight + 40 + 'px'}"></view>
		
		<view class="" style="width: 100%; height: 100px; border: 1px solid black;"></view>
		
		<view class="margin-left-sm">
			<text class="text-black margin text-lg" style="display: block;">超值加购</text>
			<view class="flex" style="overflow-x: auto;">
				<view class="flex" style="" v-for="(item, index) in List_1" :key="index">
					<view class="bg-white margin-right-sm" style="border-radius: 20rpx;">
						<image class="" :src="item.url" mode="widthFix" style="width: 100px; display: block; border-radius: 20rpx 20rpx 0 0;"></image>
						<view class="text-sm padding-left-xs padding-right-xs text-black" style="width: 100px; height: 40px;">
							{{item.content}}
						</view>
						<view class="flex align-center justify-between padding-left-xs padding-right-xs" style="height: 20px; width: 100px;  border-radius: 0 0 20rpx 20rpx;">
							<text class="text-price" style="color: #FF6663;">{{item.price}}</text>
							<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 15px;"></image>
						</view>
					</view>
				</view>
			</view>
		</view>
		
		<view class="margin-left-sm">
			<text class="text-black margin text-lg" style="display: block;">购买该商品的还购买了</text>
			<view class="flex" style="overflow-x: auto;">
				<view class="flex" style="" v-for="(item, index) in List_2" :key="index">
					<view class="bg-white margin-right-sm" style="border-radius: 20rpx;">
						<image class="" :src="item.url" mode="widthFix" style="width: 100px; display: block; border-radius: 20rpx 20rpx 0 0;"></image>
						<view class="text-sm padding-left-xs padding-right-xs text-black" style="width: 100px; height: 40px;">
							{{item.content}}
						</view>
						<view class="flex align-center justify-between padding-left-xs padding-right-xs" style="height: 20px; width: 100px;  border-radius: 0 0 20rpx 20rpx;">
							<text class="text-price" style="color: #FF6663;">{{item.price}}</text>
							<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 15px;"></image>
						</view>
					</view>
				</view>
			</view>
		</view>
		
	</view>
</template>

<script>
export default {
	data() {
		return {
			statusBarHeight: 0,
			
			cartItems: [], // 购物车商品列表
			
			List_1: [
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				}
			],
			List_2: [
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				},
				{
					url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
					content: '德芙心语98克铁盒或109克礼盒',
					price: '68',
				}
			]
		}
	},
	onLoad() {
		this.getStatusBarHeight();
	},
	onShow() {
		// 每次显示页面时检查购物车状态
		this.loadCartData()
		this.checkCartStatus()
	},
	methods: {
		getStatusBarHeight() {
			// 获取设备
			const systemInfo = uni.getSystemInfoSync();
			// 解析设备高度
			const statusBarHeight = systemInfo.statusBarHeight;
			// 打印
			console.log('状态栏高度：', statusBarHeight);
			this.statusBarHeight = statusBarHeight;
		},
		// 加载购物车数据
		loadCartData() {
			this.cartItems = uni.getStorageSync('cartItems') || []
		},
		// 检查购物车状态
		checkCartStatus() {
			// 如果购物车为空，跳转回4.vue页面
			if (this.cartItems.length === 0) {
				uni.redirectTo({
					url: '/pages/index/4'
				})
			}
		}
	}
}
</script>

<style>
</style>