<template>
	<view class="" style="height: 1000px">
		<TopNavBar :info="TopNavBar" :statusBarHeight="statusBarHeight" />

		<view :style="{ height: (statusBarHeight + 50) + 'px' }"></view>
		<view class="padding">

			<CarouselBanner :carouselList="Carousel_List" :bottomInfo="CarouselBottom" :likeNum="LikeNum" />

			<view v-if="HomeBanner && HomeBanner.img" class="flex justify-center margin-top-xl" style="width: 100%;"
				@click="jumpTo(HomeBanner.link)">
				<image :src="HomeBanner.img" mode="widthFix" style="width: 100%;"></image>
			</view>

			<CategoryMenu :row1="CategoryRow1" :row2="CategoryRow2" />

			<image-mosaic v-if="SceneAds && SceneAds.length > 0" class="margin-top-sm" :images="SceneAds"
				:max-count="3" />

			<GridAds :gridAds="GridAds" />

			<ProductGrid :productSection="ProductSection" />

			<view class="flex justify-center margin-top-sm" v-if="ViewMoreText" @click="jumpTo(ViewMoreLink)">
				<text style="display: block; line-height: 1.5; color: black;">{{ ViewMoreText }}</text>
			</view>

			<GuaranteeSection :guaranteeSection="GuaranteeSection" />

			<view class="margin-top" v-if="BottomButtonText">
				<u-button type="primary" shape="circle" :text="BottomButtonText" color="#FF663E"
					style="font-weight: bold;" @click="open"></u-button>

				<u-popup mode="right" :show="show" @close="close" @open="open">
					<view style="width: 100vw; height: 100vh; overflow-y: auto; background-color: #ffffff;">
						<Advance @close-popup="close"></Advance>
					</view>
				</u-popup>
			</view>

			<view style="height: calc(70px + env(safe-area-inset-bottom)); width: 100%;"></view>
		</view>
		<u-back-top :scrollTop="scrollTop"></u-back-top>
	</view>
</template>

<script>
	import TopNavBar from '@/components/1/TopNavBar.vue';
	import CarouselBanner from '@/components/1/CarouselBanner.vue';
	import CategoryMenu from '@/components/1/CategoryMenu.vue';
	import GridAds from '@/components/1/GridAds.vue';
	import ProductGrid from '@/components/1/ProductGrid.vue';
	import GuaranteeSection from '@/components/1/GuaranteeSection.vue';
	import ImageMosaic from '../../components/ImageMosaic/ImageMosaic.vue';
	import Advance from './advance.vue';

	export default {
		components: {
			TopNavBar,
			CarouselBanner,
			CategoryMenu,
			GridAds,
			ProductGrid,
			GuaranteeSection,
			ImageMosaic,
			Advance
		},

		data() {
			return {
				statusBarHeight: 0,
				scrollTop: 0,
				show: false,

				// 这些全部改成空值，等接口返回后再填入
				LikeNum: 0,
				ViewMoreText: '',
				ViewMoreLink: '#',
				BottomButtonText: '',
				TopNavBar: {},
				Carousel_List: [],
				CarouselBottom: {},
				HomeBanner: {},
				CategoryRow1: [],
				CategoryRow2: [],
				SceneAds: [],
				GridAds: {},
				ProductSection: {},
				GuaranteeSection: {},
			};
		},

		// onLoad 是 uni-app 的页面生命周期，页面加载时自动执行
		// 注意：它和 vue 的 mounted 是同级的，写在 data() 和 methods 外面
		onLoad() {

			// uni.getSystemInfoSync() 获取系统信息（同步方法，立即返回结果）
			// 这里取状态栏高度，用于顶部导航栏适配刘海屏
			const sys = uni.getSystemInfoSync();
			this.statusBarHeight = sys.statusBarHeight;

			// 页面加载后立即请求首页数据
			this.loadHomeData();
		},

		methods: {

			/**
			 * loadHomeData：请求后端首页接口，把数据填入 data()
			 *
			 * uni.request() 是 uni-app 内置的网络请求方法
			 * 相当于浏览器里的 fetch，但兼容小程序/app/h5 三端
			 */
			loadHomeData() {
				uni.request({

					// 把这里换成你电脑的局域网 ip，不能用 localhost
					// 因为小程序运行在模拟器/真机上，localhost 指的是手机本身而不是你的电脑
					// 查局域网 ip 的方法：cmd 输入 ipconfig，找 ipv4 地址，比如 192.168.1.5
					url: 'http://fastudy.cc/api/home/index',

					method: 'get',

					// success 回调：请求成功时执行
					// 注意这里用箭头函数 () => {}，这样 this 才能正确指向 vue 实例
					// 如果用普通 function(){}，this 会指向错误的对象，赋值就失效了
					success: (res) => {
						if (res.data && res.data.code === 0) {
							const d = res.data.data;
							console.log(d);

							// 把接口数据逐一赋值给 data() 里的变量
							// vue 检测到变量变化后会自动重新渲染对应的组件
							this.LikeNum = d.likeNum;
							this.ViewMoreText = d.viewMoreText;
							this.ViewMoreLink = d.viewMoreLink;
							this.BottomButtonText = d.bottomBtnText;
							this.TopNavBar = d.topNavBar;
							this.HomeBanner = d.homeBanner;
							this.Carousel_List = d.carouselList;
							this.CarouselBottom = d.carouselBottom;
							this.CategoryRow1 = d.categoryRow1;
							this.CategoryRow2 = d.categoryRow2;
							this.GridAds = d.gridAds;
							this.ProductSection = d.productSection;
							this.GuaranteeSection = d.guaranteeSection;
						}
					},

					// fail 回调：网络不通或后端挂了时执行
					fail: (err) => {
						console.log('首页接口请求失败', err);
					}
				});
			},


			jumpTo(link) {
				if (link && link !== '#') {
					uni.navigateTo({
						url: link
					});
				}
			},

			open() {
				this.show = true;
			},
			close() {
				this.show = false;
			}
		}
	};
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