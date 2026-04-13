<template>
<view class="" style="height: 1000px">
	<view class="bg-white" :style="{ position: 'fixed', top: 0, width: '100%', zIndex: 999 }">
		<view :style="{ height: statusBarHeight + 'px' }"></view>
		<view class="cu-bar bg-white">
			<view class="action cuIcon-service" style="font-size: 2em;"></view>
			<view class="content">
				<image src="https://img02.hua.com/m/2021_img/m_home_logo.png?aa1a" mode="widthFix" style="width: 130px;"></image>
			</view>
		</view>
	</view>
	<view :style="{ height: (statusBarHeight + 50) + 'px' }"></view>
	<view class="padding">
		<swiper :indicator-dots="true" :circular="true" :autoplay="true" :interval="3000" :duration="1000">
			<swiper-item v-for="(item, index) in Carousel_List" :key="index" class="flex justify-center">
				<image class="radius" :src="item.url" mode="widthFix" style="width: 100%; height: 100px;"></image>
			</swiper-item>
		</swiper>
		<view class="company-info flex justify-between margin-top-sm">
			<view class="flex">
				<u--image src='https://img02.hua.com/m/icon/iconfont-grid.png' width="15px" height="15px">
				</u--image>
				<text class="text-sm">认证龙头企业</text>
			</view>
			<view class="flex">
				<u--image src='https://img02.hua.com/m/icon/iconfont-brand.png' width="15px" height="15px">
				</u--image>
				<text class="text-sm">21年品牌</text>
			</view>
			<view class="flex">
				<u--image src='https://img02.hua.com/m/icon/iconfont-3hour.png' width="15px" height="15px">
				</u--image>
				<text class="text-sm">1-3小时送花</text>
			</view>
			<view class="flex">
				<u--image src='https://img02.hua.com/m/icon/iconfont-thumb.png' width="15px" height="15px">
				</u--image>
				<text class="text-sm">最近 <text style="text-decoration: underline;">{{ LikeNum }}</text> 好评</text>
			</view>
		</view>
		<view class="flex justify-center margin-top-xl" style="width: 100%;">
			<image src="/static/shouye-1.png" mode="widthFix" style="width: 100%;"></image>
		</view>
		<view class="margin-top-xl bg-white" style="border-radius: 20rpx;">
			<view class="flex">
				<!-- 鲜花 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/flowers1.png" mode="widthFix"
						style="width: 100%;"></image>
					<view class="text-sm text-bold">鲜花</view>
				</view>
				<!-- 蛋糕 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/cake1.png" mode="widthFix"
						style="width: 100%;"></image>
					<view class="text-sm text-bold">蛋糕</view>
				</view>
				<!-- 永生花 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/forever1.png" mode="widthFix"
						style="width: 100%;"></image>
					<view class="text-sm text-bold">永生花</view>
				</view>
				<!-- 礼品 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/gifts1.png" mode="widthFix"
						style="width: 100%;"></image>
					<view class="text-sm text-bold">礼品</view>
				</view>
				<!-- 巧克力 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/chocolate1.png" mode="widthFix"
						style="width: 100%;"></image>
					<view class="text-sm text-bold">巧克力</view>
				</view>
			</view>

			<!-- 第二行 -->
			<view class="flex">
				<!-- 生日祝福 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/srzf2.png?v122" mode="widthFix"
						style="width: 50%;"></image>
					<view class="text-xs">生日祝福</view>
				</view>
				<!-- 表白求婚 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/bbqh2.png?v122" mode="widthFix"
						style="width: 50%;"></image>
					<view class="text-xs">表白求婚</view>
				</view>
				<!-- 商务开业 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/swky2.png?v132" mode="widthFix"
						style="width: 50%;"></image>
					<view class="text-xs">商务开业</view>
				</view>
				<!-- 周年纪念 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/znjn2.png?v122" mode="widthFix"
						style="width: 50%;"></image>
					<view class="text-xs">周年纪念</view>
				</view>
				<!-- 企业团购 -->
				<view class="basis-xs padding text-center">
					<image src="https://img02.hua.com//chanpintupian/2022shouye/qytg2.png?v111" mode="widthFix"
						style="width: 50%;"></image>
					<view class="text-xs">企业团购</view>
				</view>
			</view>
		</view>
		<view class="flex flex-direction-column margin-top-sm">
			<view class="flex-sub">
				<image style="width: 100%; display: block;" src="https://img02.hua.com/m/2024_img/songlianren.png" mode="widthFix"></image>
			</view>
			<view class="flex-sub flex-direction-row padding-left-xs">
				<view class="flex-sub">
					<image style="width: 100%; display: block;" src="https://img02.hua.com/m/2024_img/songzhangbei.png" mode="widthFix"></image>
				</view>
				<view class="flex-sub margin-top-xs">
					<image style="width: 100%; display: block;" src="https://img02.hua.com/m/2024_img/songpengyou.png" mode="widthFix"></image>
				</view>
			</view>
		</view>
		<view class="margin-top-sm">
			<u-row>
				<u-col span="3">
					<image id="refImage" src="https://img02.hua.com/m/2024_img/rexiao.png" mode="widthFix" style="width: 100%; display: block;" @load="onImageLoad"></image>
				</u-col>
				<u-col span="3">
					<image src="https://img02.hua.com/m/2024_img/tejiazhuanq.png" mode="widthFix" style="width: 100%; display: block;"></image>
				</u-col>
				<u-col span="3">
				    <swiper :circular="true" :autoplay="true" :interval="3000" :duration="1000" 
				            :style="{ height: (hgt > 0 ? hgt : 100) + 'px'}" 
				            style="overflow: hidden;">
				        <swiper-item v-for="(item, index) in New_List" :key="index">
				            <image :src="item.url" mode="aspectFill" style="width: 100%; height: 100%; display: block;"></image>
				        </swiper-item>
				    </swiper>
				</u-col>
				<u-col span="3">
					<image src="https://img02.hua.com/m/2024_img/desineeeeeeeeeer.png" mode="widthFix" style="width: 100%; display: block;"></image>
				</u-col>
			</u-row>
		</view>
		<view class="margin-top-sm" style="width: 100%;">
			<view class="flex justify-center padding">
				<text style="font-weight: bold;" class="text-xxl">送恋人/爱情鲜花</text>
			</view>
			<view class="flex align-start">
				<view class="flex-sub margin-right-sm">
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Love you·红玫瑰14枝 香槟玫瑰5枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012467.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Love you·红玫瑰14枝 香槟玫瑰5枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012616.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Love you·红玫瑰14枝 香槟玫瑰5枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012676.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Love you·红玫瑰14枝 香槟玫瑰5枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
				</view>
				<view class="flex-sub">
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012846.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Best for You·粉玫瑰11枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Love you·红玫瑰14枝 香槟玫瑰5枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Love you·红玫瑰14枝 香槟玫瑰5枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
					<view class="pic">
						<image style="border-radius: 10px; width: 100%;" src="https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg" mode="widthFix"></image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">Love you·红玫瑰14枝 香槟玫瑰5枝</text>
							<view class="flex margin-bottom-sxs">
								<u-tag text="2026年热销" plain shape="circle" color="#FF734C" borderColor="#FF734C" style="align-self: flex-start; width: fit-content;"></u-tag>
							</view>
							<text class="margin-bottom-xs text-sm" style="display: block; color: #8B8B8B;">红玫瑰和香槟玫瑰的搭配</text>
							<view class="flex flex-direction-column justify-between">
								<text class="text-price" style="color: #FF734C; font-weight: bold;">236</text>
								<text class="text-xs" style="color: #8B8B8B;">已销售2.3万件</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix" style="width: 10%;"></image>
							</view>
						</view>
					</view>
				</view>
			</view>
		</view>
		<view class="flex justify-center margin-top-sm">
			<text style="display: block; line-height: 1.5;">查看更多</text>
		</view>
		<view style="margin-top: 100rpx;">
			<view class="flex justify-center">
				<text class="text-xxl" style="font-weight: bold;">花礼网6大保障</text>
			</view>
			<view class="flex margin-top-sm" style="width: 100%; flex-direction: column;">
				<view class="flex margin-bottom" style="width: 100%;">
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs" src="https://img02.hua.com/m/pro_detail/m_details_brand_01.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">获评鲜花龙头企业</text>
					</view>
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs" src="https://img02.hua.com/m/pro_detail/m_details_brand_02.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">品牌代言人王祉怡</text>
					</view>
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs" src="https://img02.hua.com/m/pro_detail/m_details_brand_03.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">赛事冠军花艺师团队</text>
					</view>
				</view>
				<view class="flex" style="width: 100%;">
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs" src="https://img02.hua.com/m/pro_detail/m_details_brand_04.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">严选花材</text>
					</view>
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs" src="https://img02.hua.com/m/pro_detail/m_details_brand_05.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">12道严苛品控标准</text>
					</view>
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs" src="https://img02.hua.com/m/pro_detail/m_details_brand_06.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">500万用户信赖好评</text>
					</view>
				</view>
			</view>
		</view>
		<view class="margin-top">
			<u-button type="primary" shape="circle" text="进一步了解我们" color="#FF663E" style="font-weight: bold;"></u-button>
		</view>
		<view style="height: calc(70px + env(safe-area-inset-bottom)); width: 100%;"></view>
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

				Carousel_List: [{
						url: 'https://img02.hua.com/uploadpic/banner/daiyanren_m.png'
					},
					{
						url: 'https://img02.hua.com/slider/23_birthday_m.jpg'
					}
				],

				LikeNum: 1000,
				
				New_List: [
					{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x3.png' },
					{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x2.png' },
					{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x4.png' },
					{ url: 'https://img02.hua.com/m/2024_img/xinpin@3x1.png' }
				],
				
				hgt : 0,
				
				scrollTop: 0,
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
					// 加上 50ms 的延时，确保微信小程序/App的视图层已经完成了图片渲染和高度撑开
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
			goTo(url) {
			    uni.switchTab({
			        url: url
			    });
			},
			onPageScroll(e) {
				this.scrollTop = e.scrollTop;
			},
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
</style>