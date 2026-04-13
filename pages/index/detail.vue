<template>
	<view class="content">
		<u-navbar placeholder @rightClick="rightClick" :autoBack="true">
			<view class="u-nav-slot" slot="center" style="width: 100%; display: flex; justify-content: center;">
				<view class="flex justify-between" style="width: 40%;">
					<text :class="{ 'active': isActive_1 }" class="goods" style="display: block;" @click="goToGoods">商品</text>
					<text :class="{ 'active': isActive_2 }" class="comment" style="display: block;" @click="goToComment">评价</text>
					<text :class="{ 'active': isActive_3 }" class="detail" style="display: block;" @click="goToDetail">详情</text>
				</view>
			</view>
		</u-navbar>
		<view class="bg-white padding-bottom-sm">
			<view class="swiper-container" style="position: relative;">
			    <swiper 
			        circular="true" 
			        :duration="300" 
			        :style="{height: SwiperHeight + 'px'}"
			        :indicator-dots="false"
			        @change="onSwiperChange"
			    >
			        <swiper-item>
			            <view class="swiper-item" style="width: 100%; height: 100%; position: relative;">
			                <video 
			                    id="myVideo"
			                    src="https://video.hua.com/9012709_49f04fef96.mp4" 
			                    object-fit="cover"
			                    style="width: 100%; height: 100%;"
			                    :controls="true"
			                    :show-center-play-btn="false" 
			                    :enable-progress-gesture="true"
			                    @play="onVideoPlay"
			                    @pause="onVideoPause"
			                    @ended="onVideoPause"
			                ></video>
			        
			                <view class="bg-white" v-if="!isVideoPlaying" @click="playVideo" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 9;">
			                    <image src="https://img01.hua.com/uploadpic/newpic/9012709.jpg" mode="aspectFill" style="width: 100%; height: 100%;"></image>
			                    <view class="flex justify-center align-center round" style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 100rpx; height: 100rpx; background-color: rgba(0, 0, 0, 0.5); padding-left: 8rpx;">
			                        <u-icon name="play-right-fill" color="#ffffff" size="40"></u-icon>
			                    </view>
			                </view>
			            </view>
			        </swiper-item>
			        
			        <swiper-item>
			            <view class="swiper-item" style="width: 100%; height: 100%;">
			                <image src="https://img01.hua.com/uploadpic/newpic/202312141552050735.jpg" mode="aspectFill" style="width: 100%; height: 100%;"></image>
			            </view>
			        </swiper-item>
			        
			        <swiper-item>
			            <view class="swiper-item" style="width: 100%; height: 100%;">
			                <image src="https://img01.hua.com/uploadpic/newpic/202312141552105503.jpg" mode="aspectFill" style="width: 100%; height: 100%;"></image>
			            </view>
			        </swiper-item>
			        
			        <swiper-item>
			            <view class="swiper-item" style="width: 100%; height: 100%;">
			                <image src="https://img01.hua.com/uploadpic/newpic/202312141552158235.jpg" mode="aspectFill" style="width: 100%; height: 100%;"></image>
			            </view>
			        </swiper-item>
			    </swiper>
			
			    <view class="text-white text-sm" v-show="!isVideoPlaying" style="position: absolute; bottom: 30rpx; right: 0; background-color: rgba(0, 0, 0, 0.4); padding: 6rpx 20rpx; border-radius: 30rpx 0 0 30rpx; z-index: 10; letter-spacing: 2rpx;">
			        {{ currentSwiperIndex + 1 }}/4
			    </view>
			</view>
			<view class="flex flex-direction-column padding-sm">
				<view class="text-price text-xxl" style="color: #FF734C;">
					<text class="" style="font-size: 1.5em; font-weight: bold; color: #FF734C;">236</text>
				</view>
				<view class="flex align-center padding-left-sm">
					<text class="text-price" style="color: #B3ABAB;">市场价<text
							style="text-decoration: line-through; color: #B3ABAB;">296</text></text>
				</view>
			</view>
			<view class="justify-between flex">
				<text class="text-xl padding-left-sm" style="font-weight: bold;">Love you</text>
				<text class="padding-right-sm">已售出2.33万件</text>
			</view>
			<view class="padding-left-sm" style="color: #888888;">
				<text>红玫瑰14枝 香槟玫瑰5枝</text>
			</view>
			<view class="padding-left-xs" style="color: #888888; display: inline-block;">
				<u-tag text="红玫瑰和香槟玫瑰的搭配" plain shape="circle" color="#FF815E" bgColor="#FFF1ED"
					borderColor="white"></u-tag>
			</view>
		</view>
		<view class="radius padding-left-xl bg-white margin-top-sm margin-left-sm margin-right-sm padding">
			<text class="" style="font-weight: bold;">送至</text>
			<text class="cuIcon-location margin-left-xl">请先选择配送地区</text>
		</view>
		<view class="bg-white radius margin-left-sm margin-right-sm">
			<view class="radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="" style="font-weight: bold;">花语</text>
				<text class="margin-left-xl">爱你不止三千遍</text>
			</view>
			<view
				class="flex flex-direction-column solid-top radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="" style="font-weight: bold;">材料</text>
				<view class="">
					<view class="flex">
						<text class="margin-left-xl">红玫瑰14枝</text>
					</view>
					<view class="flex padding-top-xs">
						<text class="margin-left-xl">香槟玫瑰枝</text>
					</view>
					<view class="flex padding-top-xs">
						<text class="margin-left-xl">橙色多头泡泡3枝(6头以上/枝)</text>
					</view>
					<view class="flex padding-top-xs">
						<text class="margin-left-xl">喷泉草2枝</text>
					</view>
					<view class="flex padding-top-xs">
						<text class="margin-left-xl">尤加利叶若干</text>
					</view>
				</view>
			</view>
			<view class="solid-top radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="" style="font-weight: bold;">配送</text>
				<text class="margin-left-xl">全国</text>
			</view>
		</view>
		<view
			class="flex justify-between radius padding-left-xl bg-white margin-top-sm margin-left-sm margin-right-sm padding">
			<text class="" style="font-weight: bold;">晒单与评价</text>
			<view class="">
				<text class="margin-left-xl">最近已有705条评价</text>
				<text class="cuIcon-right margin-left-xs"></text>
			</view>
		</view>
		<view class="solid-top padding-left-xl padding-top-sm margin-left-sm margin-right-sm bg-white">
			<view class="flex">
				<view class="flex align-center">
					<image class="round"
						src="https://img02.hua.com/uploadpic/gravatar/202603/4112075_20260327080558.png" mode="widthFix"
						style="width: 40px;"></image>
					<text class="margin-left-sm">鲁*士</text>
				</view>
			</view>
			<view class="margin-top-sm">
				<text>漂亮，送人很有面子！花朵很新鲜！</text>
			</view>
			<view class="margin-top-sm">
				<image src="" mode="widthFix" style="border: 1px solid black; width: 100px; height: 100px;"></image>
			</view>
			<view class="margin-top-sm">
				<text class="cuIcon-location"> 北京海淀区域</text>
			</view>
			<view
				class="radius solid-top flex justify-center radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="text-center" style="font-weight: bold; color: #FF734C;">查看全部评论</text>
			</view>
		</view>
		<view style="margin-top: 100rpx;"
			class="bg-white margin-left-sm margin-right-sm radius padding-bottom-sm padding-top-sm">
			<view class="flex justify-center">
				<text class="" style="font-weight: bold;">为什么选择我们</text>
			</view>
			<view class="flex margin-top-sm" style="width: 100%; flex-direction: column;">
				<view class="flex margin-bottom" style="width: 100%;">
					<view class="flex flex-sub justify-center align-center"
						style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs"
							src="https://img02.hua.com/m/pro_detail/m_details_brand_01.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">获评鲜花龙头企业</text>
					</view>
					<view class="flex flex-sub justify-center align-center"
						style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs"
							src="https://img02.hua.com/m/pro_detail/m_details_brand_02.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">品牌代言人王祉怡</text>
					</view>
					<view class="flex flex-sub justify-center align-center"
						style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs"
							src="https://img02.hua.com/m/pro_detail/m_details_brand_03.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">赛事冠军花艺师团队</text>
					</view>
				</view>
				<view class="flex" style="width: 100%;">
					<view class="flex flex-sub justify-center align-center"
						style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs"
							src="https://img02.hua.com/m/pro_detail/m_details_brand_04.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">严选花材</text>
					</view>
					<view class="flex flex-sub justify-center align-center"
						style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs"
							src="https://img02.hua.com/m/pro_detail/m_details_brand_05.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">12道严苛品控标准</text>
					</view>
					<view class="flex flex-sub justify-center align-center"
						style="width: 100%; flex-direction: column;">
						<image style="width: 50%;" class="margin-bottom-xs"
							src="https://img02.hua.com/m/pro_detail/m_details_brand_06.png" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">500万用户信赖好评</text>
					</view>
				</view>
			</view>
		</view>
		<view class="flex justify-center align-center margin-top-xl">
			<u-line color="#ccc" length="60rpx"></u-line>
			<text class="margin-lr-sm" style="color: #333; font-weight: bold;">商品详情</text>
			<u-line color="#ccc" length="60rpx"></u-line>
		</view>
		<view class="bg-white radius">
			<view class="radius bg-white margin-top-sm" style="padding: 10rpx 40rpx;">
				<text class="" style="">编号</text>
				<text class="margin-left-xl">9012709</text>
			</view>
			<view class="radius bg-white " style="padding: 10rpx 40rpx;">
				<text class="" style="">类型</text>
				<text class="margin-left-xl">鲜花</text>
			</view>
			<view class="radius bg-white flex flex-direction-column" style="padding: 10rpx 40rpx;">
				<text class="flex" style="display: block; width: 90px;">包装</text>
				<text class="margin-left-xl" style="display: block;">
					英文守护爱情防水牛皮纸红色（浪漫唯爱2张，热恋1张，白色棉纸3张，红金色欧雅纸4张，圆心网酒红2张）红色烫金丝带，缎纱丝带酒红色蝴蝶结</text>
			</view>
			<view class="radius bg-white " style="padding: 10rpx 40rpx;">
				<text class="" style="">编号</text>
				<text class="margin-left-xl">9012709</text>
			</view>
			<image src="https://img01.hua.com/uploadpic/images/by_2023121415223057.jpg" mode="widthFix"
				style="width: 100%;"></image>
			<image src="https://img01.hua.com/uploadpic/images/by_20240215155137931.jpg" mode="widthFix"
				style="width: 100%;"></image>
			<image class="margin-top-xl" src="https://img01.hua.com/uploadpic/images/by_202312141522319.jpg"
				mode="widthFix" style="width: 100%;"></image>
			<image src="https://img01.hua.com/uploadpic/images/by_20231214152231201.jpg" mode="widthFix"
				style="width: 100%;"></image>
			<image class="margin-top-xl" src="https://img01.hua.com/uploadpic/images/by_20231214152231491.jpg"
				mode="widthFix" style="width: 100%;"></image>
			<image src="https://img01.hua.com/uploadpic/images/by_20231214152231750.jpg" mode="widthFix"
				style="width: 100%"></image>
			<image src="https://img01.hua.com/uploadpic/images/by_2023121415223237.jpg" mode="widthFix"
				style="width: 100%;"></image>
			<image src="https://img01.hua.com/uploadpic/images/by_20231214152232323.jpg" mode="widthFix"
				style="width: 100%;"></image>
			<image src="https://img02.hua.com/pc/images/xianhua_cardstyle.jpg" mode="widthFix" style="width: 100%;">
			</image>
			<image src="https://img02.hua.com/m/detail/p1.jpg" mode="widthFix" style="width: 100%;"></image>
			<image src="https://img02.hua.com/m/detail/p2.jpg" mode="widthFix" style="width: 100%;"></image>
			<image src="https://img02.hua.com/m/detail/hua3.jpg" mode="widthFix" style="width: 100%;"></image>
			<image src="https://img02.hua.com/m/detail/hua4.jpg" mode="widthFix" style="width: 100%;"></image>
			<image src="https://img02.hua.com/m/detail/p5.jpg" mode="widthFix" style="width: 100%;"></image>
			<image src="https://img02.hua.com/m/detail/tishi.jpg" mode="widthFix" style="width: 100%;"></image>
		</view>
		<u-tabbar :fixed="true" :placeholder="true">
			<u-icon name="kefu-ermai" size="40"></u-icon>
			<u-icon name="shopping-cart" size="50"></u-icon>
			<view class="flex flex-sub padding-lr-sm align-center">
				<u-button text="加入购物车" color="linear-gradient(to right, #FFAD49, #FF8D13)" shape="circle" size="small"
					customStyle="margin-right: 10rpx" style="padding: 0 10px;" @click="addToCart"></u-button>
				<u-button text="立即购买" color="linear-gradient(to right, #FF724B, #FF3E14)" shape="circle" size="small"
					style="padding: 0 10px;"></u-button>
			</view>
		</u-tabbar>
		<u-back-top :scrollTop="scrollTop"></u-back-top>
		<view class="flex justify-center align-center round shadow" @click="callService" style="position: fixed; right: 30rpx; top: 180rpx; width: 70rpx; height: 70rpx; background-color: rgba(255, 255, 255, 0.85); z-index: 999;">
		    <u-icon name="phone" color="#333" size="24"></u-icon>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				statusbarHeight: 0,
				curIndex: 0,
				isActive_1: false,
				isActive_2: false,
				isActive_3: false,
				
				SwiperHeight: 0,
				scrollTop: 0,
				
				currentSwiperIndex: 0,
				isVideoPlaying: false,
				videoContext: null
			}
		},
		onLoad() {
			this.getSwiperHeight();
			this.getStatusBarHeght();
			this.updata();
		},
		onReady() {
			this.videoContext = uni.createVideoContext('myVideo', this);
		},
		onPageScroll(e) {
			this.scrollTop = e.scrollTop;
		},
		methods: {
			getSwiperHeight() {
				const sysInfo = uni.getSystemInfoSync();
				this.SwiperHeight = sysInfo.windowWidth;
				console.log('宽度', this.SwiperHeight);
			},
			// === 下面是补齐的方法 ===
			// 监听轮播图滑动
			onSwiperChange(e) {
				this.currentSwiperIndex = e.detail.current;
				// 如果滑到后面的图片时视频还在播放，就强制暂停并恢复假封面
				if (this.currentSwiperIndex !== 0 && this.isVideoPlaying) {
					this.videoContext.pause();
					this.isVideoPlaying = false;
				}
			},
			// 点击假封面播放视频
			playVideo() {
				this.isVideoPlaying = true;
				if (this.videoContext) {
					this.videoContext.play();
				}
			},
			// 视频开始播放回调
			onVideoPlay() {
				this.isVideoPlaying = true;
			},
			// 视频暂停/结束回调
			onVideoPause() {
				this.isVideoPlaying = false;
			},
			
			getStatusBarHeght() {
				const sysInfo = uni.getSystemInfoSync();
				this.statusbarHeight = sysInfo.statusBarHeight;
				console.log('高度', this.statusbarHeight);
			},
			goToGoods() {
				const query = uni.createSelectorQuery().in(this);
				query.select('.goods').boundingClientRect(data => {
					this.curIndex = 0;
					this.updata();
					uni.pageScrollTo({
						scrollTop: data.top - 100,
						duration: 300
					});
				}).exec();
			},
			goToComment() {
				const query = uni.createSelectorQuery().in(this);
				query.select('.comment').boundingClientRect(data => {
					this.curIndex = 1;
					this.updata();
					uni.pageScrollTo({
						scrollTop: data.top - this.statusbarHeight + 850,
						duration: 300
					});
				}).exec();
			},
			goToDetail() {
				const query = uni.createSelectorQuery().in(this);
				query.select('.detail').boundingClientRect(data => {
					this.curIndex = 2;
					this.updata();
					uni.pageScrollTo({
						scrollTop: data.top - this.statusbarHeight + 1450,
						duration: 300
					});
				}).exec();
			},
			updata() {
				if(this.curIndex === 0) {
					this.isActive_1 = true;
					this.isActive_2 = false;
					this.isActive_3 = false;
				}
				else if(this.curIndex === 1) {
					this.isActive_1 = false;
					this.isActive_2 = true;
					this.isActive_3 = false;
				}
				else {
					this.isActive_1 = false;
					this.isActive_2 = false;
					this.isActive_3 = true;
				}
			},
		}
	}
</script>

<style>
	.active {
		font-weight: bold;
	}
</style>