<template>
	<view class="" style="height: 1000px">
		<view class="bg-white" :style="{ position: 'fixed', top: 0, width: '100%', zIndex: 999 }">
			<view :style="{ height: statusBarHeight + 'px' }"></view>
			<view class="cu-bar bg-white">
				<view class="action" :class="TopNavBar.left.uicon" style="font-size: 2em;" @click="jumpTo(TopNavBar.left.link)"></view>
				<view class="content" @click="jumpTo(TopNavBar.center.link)">
					<image :src="TopNavBar.center.url" mode="widthFix" style="width: 130px;"></image>
				</view>
				<view class="action" :class="TopNavBar.right.uicon" @click="jumpTo(TopNavBar.right.link)"></view>
			</view>
		</view>
		
		<view :style="{ height: (statusBarHeight + 50) + 'px' }"></view>
		<view class="padding">
			<swiper :indicator-dots="true" :circular="true" :autoplay="true" :interval="3000" :duration="1000">
				<swiper-item v-for="(item, index) in Carousel_List" :key="index" class="flex justify-center" @click="jumpTo(item.link)">
					<image class="radius" :src="item.url" mode="widthFix" style="width: 100%; height: 100px;"></image>
				</swiper-item>
			</swiper>
			
			<view class="company-info flex justify-between margin-top-sm">
				<view class="flex" @click="jumpTo(CarouselBottom.first.link)">
					<u--image :src='CarouselBottom.first.url' width="15px" height="15px"></u--image>
					<text class="text-sm">{{CarouselBottom.first.content.total}}</text>
				</view>
				<view class="flex" @click="jumpTo(CarouselBottom.second.link)">
					<u--image :src='CarouselBottom.second.url' width="15px" height="15px"></u--image>
					<text class="text-sm">{{CarouselBottom.second.content.total}}</text>
				</view>
				<view class="flex" @click="jumpTo(CarouselBottom.third.link)">
					<u--image :src='CarouselBottom.third.url' width="15px" height="15px"></u--image>
					<text class="text-sm">{{CarouselBottom.third.content.total}}</text>
				</view>
				<view class="flex" @click="jumpTo(CarouselBottom.fourth.link)">
					<u--image :src='CarouselBottom.fourth.url' width="15px" height="15px"></u--image>
					<text class="text-sm">{{CarouselBottom.fourth.content.left}} <text style="text-decoration: underline;">{{ LikeNum }}</text> {{CarouselBottom.fourth.content.right}}</text>
				</view>
			</view>
			
			<view class="flex justify-center margin-top-xl" style="width: 100%;" @click="jumpTo(HomeBanner.link)">
				<image :src="HomeBanner.img" mode="widthFix" style="width: 100%;"></image>
			</view>
			
			<view class="margin-top-xl bg-white" style="border-radius: 20rpx;">
				<view class="flex">
					<view class="basis-xs padding text-center" v-for="(item, index) in CategoryRow1" :key="index" @click="jumpTo(item.link)">
						<image :src="item.icon" mode="widthFix" style="width: 100%;"></image>
						<view class="text-sm text-bold">{{ item.name }}</view>
					</view>
				</view>

				<view class="flex">
					<view class="basis-xs padding text-center" v-for="(item, index) in CategoryRow2" :key="index" @click="jumpTo(item.link)">
						<image :src="item.icon" mode="widthFix" style="width: 50%;"></image>
						<view class="text-xs" style="white-space: nowrap;">{{ item.name }}</view>
					</view>
				</view>
			</view>
			
			<image-mosaic class="margin-top-sm" :images="SceneAds" :max-count="3" />
			
			<view class="margin-top-sm">
				<u-row>
					<u-col span="3" @click="jumpTo(GridAds.hot.link)">
						<image id="refImage" :src="GridAds.hot.img" mode="widthFix"
							style="width: 100%; display: block;" @load="onImageLoad"></image>
					</u-col>
					<u-col span="3" @click="jumpTo(GridAds.special.link)">
						<image :src="GridAds.special.img" mode="widthFix"
							style="width: 100%; display: block;"></image>
					</u-col>
					<u-col span="3">
						<swiper :circular="true" :autoplay="true" :interval="3000" :duration="1000"
							:style="{ height: (hgt > 0 ? hgt : 100) + 'px'}" style="overflow: hidden;">
							<swiper-item v-for="(item, index) in GridAds.New_List" :key="index" @click="jumpTo(item.link)">
								<image :src="item.url" mode="aspectFill"
									style="width: 100%; height: 100%; display: block;"></image>
							</swiper-item>
						</swiper>
					</u-col>
					<u-col span="3" @click="jumpTo(GridAds.designer.link)">
						<image :src="GridAds.designer.img" mode="widthFix"
							style="width: 100%; display: block;"></image>
					</u-col>
				</u-row>
			</view>
			
			<view class="margin-top-sm" style="width: 100%;">
				<view class="flex justify-center padding">
					<text style="font-weight: bold;" class="text-xxl">{{ ProductSection.title }}</text>
				</view>
				<view class="flex align-start">
					<view class="flex-sub margin-right-sm">
						<view class="pic" v-for="(item, index) in ProductSection.leftList" :key="index" @click="jumpTo(item.link)">
							<image style="border-radius: 10px; width: 100%;" :src="item.img" mode="widthFix"></image>
							<view class="padding-xs">
								<text class="margin-bottom-xs" style="display: block;">{{ item.title }}</text>
								<view class="flex margin-bottom-sxs">
									<u-tag :text="item.tag" plain shape="circle" color="#FF734C" borderColor="#FF734C"
										style="align-self: flex-start; width: fit-content;"></u-tag>
								</view>
								<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">{{ item.desc }}</text>
								<view class="flex flex-direction-column justify-between">
									<text class="text-price" style="color: #FF734C; font-weight: bold;">{{ item.price }}</text>
									<text class="text-xs" style="color: #8B8B8B;">{{ ProductSection.salesPrefix }}{{ item.sales }}{{ ProductSection.salesSuffix }}</text>
									<image :src="ProductSection.buyBtn" mode="widthFix" style="width: 10%;"></image>
								</view>
							</view>
						</view>
					</view>

					<view class="flex-sub">
						<view class="pic" v-for="(item, index) in ProductSection.rightList" :key="index" @click="jumpTo(item.link)">
							<image style="border-radius: 10px; width: 100%;" :src="item.img" mode="widthFix"></image>
							<view class="padding-xs">
								<text class="margin-bottom-xs" style="display: block;">{{ item.title }}</text>
								<view class="flex margin-bottom-sxs">
									<u-tag :text="item.tag" plain shape="circle" color="#FF734C" borderColor="#FF734C"
										style="align-self: flex-start; width: fit-content;"></u-tag>
								</view>
								<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">{{ item.desc }}</text>
								<view class="flex flex-direction-column justify-between">
									<text class="text-price" style="color: #FF734C; font-weight: bold;">{{ item.price }}</text>
									<text class="text-xs" style="color: #8B8B8B;">{{ ProductSection.salesPrefix }}{{ item.sales }}{{ ProductSection.salesSuffix }}</text>
									<image :src="ProductSection.buyBtn" mode="widthFix" style="width: 10%;"></image>
								</view>
							</view>
						</view>
					</view>
				</view>
			</view>
			
			<view class="flex justify-center margin-top-sm" @click="jumpTo(ViewMoreLink)">
				<text style="display: block; line-height: 1.5; color: black;">{{ ViewMoreText }}</text>
			</view>
			
			<view style="margin-top: 100rpx;">
				<view class="flex justify-center">
					<text class="text-xxl" style="font-weight: bold;">{{ GuaranteeSection.title }}</text>
				</view>
				<view class="flex margin-top-sm" style="width: 100%; flex-direction: column;">
					<view class="flex margin-bottom" style="width: 100%;">
						<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;" v-for="(item, index) in GuaranteeSection.list.slice(0, 3)" :key="index" @click="jumpTo(item.link)">
							<image style="width: 50%;" class="margin-bottom-xs" :src="item.icon" mode="widthFix"></image>
							<text class="text-sm text-center" style="display: block;">{{ item.title }}</text>
						</view>
					</view>
					<view class="flex" style="width: 100%;">
						<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;" v-for="(item, index) in GuaranteeSection.list.slice(3, 6)" :key="index" @click="jumpTo(item.link)">
							<image style="width: 50%;" class="margin-bottom-xs" :src="item.icon" mode="widthFix"></image>
							<text class="text-sm text-center" style="display: block;">{{ item.title }}</text>
						</view>
					</view>
				</view>
			</view>
			
			<view class="margin-top">
				<u-button type="primary" shape="circle" :text="BottomButtonText" color="#FF663E" style="font-weight: bold;" @click="open"></u-button>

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
	import ImageMosaic from '../../components/ImageMosaic/ImageMosaic.vue';
	import Advance from './advance.vue'
	
	export default {
		components: {
			ImageMosaic,
			Advance
		},
		data() {
			return {
				statusBarHeight: 0,
				scrollTop: 0,
				LikeNum: 1000,
				hgt: 0,
				show_bottom: false,
				show: false, 
				
				// ==================== 页面文案 & 杂项配置 ====================
				ViewMoreText: '查看更多',
				ViewMoreLink: '#', // 查看更多跳转链接
				BottomButtonText: '进一步了解我们',

				// ==================== 提取的页面 JSON 配置 ====================

				// 顶部导航栏
				TopNavBar: {
					left: { url: '', content: '', uicon: 'cuIcon-service', link: '#' }, // 顶部左侧客服图标链接
					center: { url: 'https://img02.hua.com/m/2021_img/m_home_logo.png?aa1a', content: '', uicon: '', link: '#' }, // 顶部居中Logo跳转链接
					right: { url: '', content: '', uicon: '', link: '#' } // 顶部右侧占位链接
				},

				// 轮播图列表
				Carousel_List: [
					{ url: 'https://img02.hua.com/uploadpic/banner/daiyanren_m.png', link: '#' }, // 第一张主轮播图链接
					{ url: 'https://img02.hua.com/slider/23_birthday_m.jpg', link: '#' } // 第二张主轮播图链接
				],

				// 轮播图下方的图标和文字保障说明区
				CarouselBottom: {
					first: { url: 'https://img02.hua.com/m/icon/iconfont-grid.png', content: { total: '认证龙头企业', left: '', right: '' }}, // 资质认证跳转链接
					second: { url: '', content: { total: '21年品牌', left: '', right: '' }}, // 品牌说明跳转链接
					third: { url: '', content: { total: '1-3小时送花', left: '', right: '' }}, // 配送时效说明跳转链接
					fourth: { url: 'https://img02.hua.com/m/icon/iconfont-thumb.png', content: { total: '', left: '最近', right: '好评' }} // 评价专区跳转链接
				},

				// 首页通栏大图 (字符串对象化重构)
				HomeBanner: { 
					img: '/static/shouye-1.png', 
					link: '#' // 首页中部通栏大广告跳转链接
				},

				// 金刚区：分类导航第一行
				CategoryRow1: [
					{ name: '鲜花', icon: 'https://img02.hua.com//chanpintupian/2022shouye/flowers1.png', link: '/pages/index/flower' }, // 鲜花分类频道链接
					{ name: '蛋糕', icon: 'https://img02.hua.com//chanpintupian/2022shouye/cake1.png', link: '#' }, // 蛋糕分类频道链接
					{ name: '永生花', icon: 'https://img02.hua.com//chanpintupian/2022shouye/forever1.png', link: '#' }, // 永生花分类频道链接
					{ name: '礼品', icon: 'https://img02.hua.com//chanpintupian/2022shouye/gifts1.png', link: '#' }, // 礼品分类频道链接
					{ name: '巧克力', icon: 'https://img02.hua.com//chanpintupian/2022shouye/chocolate1.png', link: '#' }, // 巧克力分类频道链接
				],

				// 金刚区：分类导航第二行
				CategoryRow2: [
					{ name: '生日祝福', icon: 'https://img02.hua.com//chanpintupian/2022shouye/srzf2.png?v122', link: '#' }, // 生日主题专区链接
					{ name: '表白求婚', icon: 'https://img02.hua.com//chanpintupian/2022shouye/bbqh2.png?v122', link: '#' }, // 爱情主题专区链接
					{ name: '商务开业', icon: 'https://img02.hua.com//chanpintupian/2022shouye/swky2.png?v132', link: '#' }, // 商务主题专区链接
					{ name: '周年纪念', icon: 'https://img02.hua.com//chanpintupian/2022shouye/znjn2.png?v122', link: '#' }, // 纪念日主题专区链接
					{ name: '企业团购', icon: 'https://img02.hua.com//chanpintupian/2022shouye/qytg2.png?v111', link: '#' } // 团购专区跳转链接
				],

				// 场景推荐位 (字符串对象化重构)
				SceneAds: [
					{url:'https://img02.hua.com/m/2024_img/songlianren.png', link:'#'},
					{url:'https://img02.hua.com/m/2024_img/songzhangbei.png', link:'#'},
					{url:'https://img02.hua.com/m/2024_img/songpengyou.png', link:'#'},
					{url:'https://img02.hua.com/m/2024_img/songpengyou.png', link:'#'}
				],

				// 四宫格广告区 (除了新品轮播)
				GridAds: {
					hot: { img: 'https://img02.hua.com/m/2024_img/rexiao.png', link: '#' }, // 热销爆款频道链接
					special: { img: 'https://img02.hua.com/m/2024_img/tejiazhuanq.png', link: '#' }, // 特价优惠频道链接
					// 轮播图
					New_List: [
						{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x3.png', link: '#' }, // 细分新品推荐图1跳转链接
						{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x2.png', link: '#' }, // 细分新品推荐图2跳转链接
						{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x4.png', link: '#' }, // 细分新品推荐图3跳转链接
						{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x1.png', link: '#' }  // 细分新品推荐图4跳转链接
					],
					designer: { img: 'https://img02.hua.com/m/2024_img/desineeeeeeeeeer.png', link: '#' } // 原创设计师频道链接
				},

				// 商品列表数据
				ProductSection: {
					title: '送恋人/爱情鲜花',
					buyBtn: 'https://img02.hua.com/m/home/img/home_buy_btn.png',
					salesPrefix: '已销售', 
					salesSuffix: '件',   
					// 左列商品
					leftList: [
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg', title: 'Love you·红玫瑰14枝 香槟玫瑰5枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }, // 商品1详情链接
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012467.jpg_220x240.jpg', title: 'Love you·红玫瑰14枝 香槟玫瑰5枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }, // 商品2详情链接
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012616.jpg_220x240.jpg', title: 'Love you·红玫瑰14枝 香槟玫瑰5枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }, // 商品3详情链接
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012676.jpg_220x240.jpg', title: 'Love you·红玫瑰14枝 香槟玫瑰5枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }  // 商品4详情链接
					],
					// 右列商品
					rightList: [
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012846.jpg_220x240.jpg', title: 'Best for You·粉玫瑰11枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }, // 商品5详情链接
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg', title: 'Love you·红玫瑰14枝 香槟玫瑰5枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }, // 商品6详情链接
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg', title: 'Love you·红玫瑰14枝 香槟玫瑰5枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }, // 商品7详情链接
						{ img: 'https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg', title: 'Love you·红玫瑰14枝 香槟玫瑰5枝', tag: '2026年热销', desc: '红玫瑰和香槟玫瑰的搭配', price: '236', sales: '2.3万', link: '/pages/index/detail' }  // 商品8详情链接
					]
				},

				// 底部保障模块数据
				GuaranteeSection: {
					title: '花礼网6大保障',
					list: [
						{ title: '获评鲜花龙头企业', icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_01.png'}, // 品牌历程或资质证书页链接
						{ title: '品牌代言人王祉怡', icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_02.png'}, // 代言人活动专区链接
						{ title: '赛事冠军花艺师团队', icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_03.png'}, // 花艺师团队介绍页链接
						{ title: '严选花材', icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_04.png'}, // 原产地花材说明链接
						{ title: '12道严苛品控标准', icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_05.png'}, // 品控细节说明链接
						{ title: '500万用户信赖好评', icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_06.png'}  // 用户真实晒单聚合页链接
					]
				}
			};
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
				const sysInfo = uni.getSystemInfoSync();
				this.statusBarHeight = sysInfo.statusBarHeight;
				console.log('状态栏高度', this.statusBarHeight);
			},
			onImageLoad() {
				this.$nextTick(() => {
					setTimeout(() => {
						const query = uni.createSelectorQuery().in(this);
						query.select('#refImage').boundingClientRect(data => {
							if (data && data.height) {
								this.hgt = data.height;
								console.log('对齐高度已获取:', this.hgt);
							}
						}).exec();
					}, 50);
				});
			},
			// 通用安全跳转方法，避免空占位符引发报错
			jumpTo(link) {
				if (link && link !== '#') {
					// 判定是 switchTab 还是 navigateTo 的逻辑可根据实际情况完善
					uni.navigateTo({
						url: link
					});
				} else {
					console.log('该模块暂未配置路由地址');
				}
			},
			goBack() {
				uni.navigateBack({
					delta: 1
				})
			},
			onPageScroll(e) {
				this.scrollTop = e.scrollTop;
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

	.pic {
		background-color: white;
		margin-bottom: 20rpx;
		border-radius: 20rpx;
	}
	.basis-xs { flex-basis: 20%; width: 0; }  
</style>