<template>
	<view class="content">
		<u-navbar placeholder @rightClick="rightClick" :autoBack="true">
			<view class="u-nav-slot" slot="center" style="width: 100%; display: flex; justify-content: center;">
				<view class="flex justify-between" style="width: 40%;">
					<text 
						v-for="(tab, index) in navTabs" 
						:key="index"
						:class="[{ 'active': curIndex === index }, tab.className]" 
						style="display: block;" 
						@click="handleTabClick(index); handleJump(tab.link)"
					>
						{{ tab.name }}
					</text>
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
			        <swiper-item v-for="(item, index) in swiperMedia" :key="index">
			            <view class="swiper-item" style="width: 100%; height: 100%; position: relative;">
							<block v-if="item.type === 'video'">
								<video 
									id="myVideo"
									:src="item.url" 
									:poster="item.poster"
									object-fit="cover"
									style="width: 100%; height: 100%;"
									:controls="true"
									:show-center-play-btn="true" 
									:enable-progress-gesture="true"
									@play="onVideoPlay"
									@pause="onVideoPause"
									@ended="onVideoPause"
								></video>
							</block>
							<block v-else>
								<image :src="item.url" mode="aspectFill" style="width: 100%; height: 100%;" @click="handleJump(item.link)"></image>
							</block>
			            </view>
			        </swiper-item>
			    </swiper>
			
			    <view class="text-white text-sm" v-show="!isVideoPlaying" style="position: absolute; bottom: 30rpx; right: 0; background-color: rgba(0, 0, 0, 0.4); padding: 6rpx 20rpx; border-radius: 30rpx 0 0 30rpx; z-index: 10; letter-spacing: 2rpx;">
			        {{ currentSwiperIndex + 1 }}/{{ swiperMedia.length }}
			    </view>
			</view>
			
			<view class="flex flex-direction-column padding-sm">
				<view class="text-price text-xxl" style="color: #FF734C;">
					<text class="" style="font-size: 1.5em; font-weight: bold; color: #FF734C;">{{ productInfo.price }}</text>
				</view>
				<view class="flex align-center padding-left-sm">
					<text class="text-price" style="color: #B3ABAB;">{{ productInfo.originalPriceLabel }}<text
							style="text-decoration: line-through; color: #B3ABAB;">{{ productInfo.originalPrice }}</text></text>
				</view>
			</view>
			<view class="justify-between flex">
				<text class="text-xl padding-left-sm" style="font-weight: bold;">{{ productInfo.title }}</text>
				<text class="padding-right-sm">{{ productInfo.salesText }}</text>
			</view>
			<view class="padding-left-sm" style="color: #888888;">
				<text>{{ productInfo.description }}</text>
			</view>
			<view class="padding-left-xs" style="color: #888888; display: inline-block;">
				<u-tag :text="productInfo.tagText" plain shape="circle" color="#FF815E" bgColor="#FFF1ED"
					borderColor="white"></u-tag>
			</view>
		</view>
		
		<view class="flex align-center radius padding-left-xl bg-white margin-top-sm margin-left-sm margin-right-sm padding" @click="handleJump(deliveryInfo.link)">
			<text class="" style="font-weight: bold;">{{ deliveryInfo.label }}</text>
			<AddressPicker></AddressPicker>
		</view>
		
		<view class="bg-white radius margin-left-sm margin-right-sm">
			<view class="radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="" style="font-weight: bold;">{{ productSpecs.languageLabel }}</text>
				<text class="margin-left-xl">{{ productSpecs.languageValue }}</text>
			</view>
			<view class="flex flex-direction-column solid-top radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="" style="font-weight: bold;">{{ productSpecs.materialLabel }}</text>
				<view class="">
					<view class="flex" :class="{'padding-top-xs': index > 0}" v-for="(item, index) in productSpecs.materials" :key="index">
						<text class="margin-left-xl">{{ item }}</text>
					</view>
				</view>
			</view>
			<view class="solid-top radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="" style="font-weight: bold;">{{ productSpecs.deliveryLabel }}</text>
				<text class="margin-left-xl">{{ productSpecs.deliveryArea }}</text>
			</view>
		</view>
		
		<view class="flex justify-between radius padding-left-xl bg-white margin-top-sm margin-left-sm margin-right-sm padding" @click="handleJump(reviewData.link)">
			<text class="" style="font-weight: bold;">{{ reviewData.sectionTitle }}</text>
			<view class="">
				<text class="margin-left-xl">{{ reviewData.totalCountText }}</text>
				<text class="cuIcon-right margin-left-xs"></text>
			</view>
		</view>
		<view class="solid-top padding-left-xl padding-top-sm margin-left-sm margin-right-sm bg-white" @click="handleJump(reviewData.link)">
			<view class="flex">
				<view class="flex align-center">
					<image class="round" :src="reviewData.user.avatar" mode="widthFix" style="width: 40px;"></image>
					<text class="margin-left-sm">{{ reviewData.user.name }}</text>
				</view>
			</view>
			<view class="margin-top-sm">
				<text>{{ reviewData.user.content }}</text>
			</view>
			<view class="margin-top-sm">
				<image :src="reviewData.user.image" mode="widthFix" style="border: 1px solid black; width: 100px; height: 100px;" v-if="reviewData.user.image"></image>
			</view>
			<view class="margin-top-sm">
				<text class="cuIcon-location"> {{ reviewData.user.location }}</text>
			</view>
			<view class="radius solid-top flex justify-center radius bg-white margin-top-sm margin-left-sm margin-right-sm padding">
				<text class="text-center" style="font-weight: bold; color: #FF734C;">{{ reviewData.viewAllText }}</text>
			</view>
		</view>
		
		<view style="margin-top: 100rpx;" class="bg-white margin-left-sm margin-right-sm radius padding-bottom-sm padding-top-sm">
			<view class="flex justify-center">
				<text class="" style="font-weight: bold;">{{ brandSection.title }}</text>
			</view>
			<view class="flex margin-top-sm" style="width: 100%; flex-direction: column;">
				<view class="flex margin-bottom" style="width: 100%;">
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;" v-for="(item, index) in brandSection.advantages.slice(0,3)" :key="index" @click="handleJump(item.link)">
						<image style="width: 50%;" class="margin-bottom-xs" :src="item.icon" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">{{ item.text }}</text>
					</view>
				</view>
				<view class="flex" style="width: 100%;">
					<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;" v-for="(item, index) in brandSection.advantages.slice(3,6)" :key="index" @click="handleJump(item.link)">
						<image style="width: 50%;" class="margin-bottom-xs" :src="item.icon" mode="widthFix"></image>
						<text class="text-sm text-center" style="display: block;">{{ item.text }}</text>
					</view>
				</view>
			</view>
		</view>
		
		<view class="flex justify-center align-center margin-top-xl">
			<u-line color="#ccc" length="60rpx"></u-line>
			<text class="margin-lr-sm" style="color: #333; font-weight: bold;">{{ detailSection.title }}</text>
			<u-line color="#ccc" length="60rpx"></u-line>
		</view>
		<view class="bg-white radius">
			<view class="radius bg-white margin-top-sm" style="padding: 10rpx 40rpx;">
				<text class="" style="">{{ detailSection.idLabel }}</text>
				<text class="margin-left-xl">{{ detailSection.idValue }}</text>
			</view>
			<view class="radius bg-white " style="padding: 10rpx 40rpx;">
				<text class="" style="">{{ detailSection.typeLabel }}</text>
				<text class="margin-left-xl">{{ detailSection.typeValue }}</text>
			</view>
			<view class="radius bg-white flex flex-direction-column" style="padding: 10rpx 40rpx;">
				<text class="flex" style="display: block; width: 90px;">{{ detailSection.packageLabel }}</text>
				<text class="margin-left-xl" style="display: block;">{{ detailSection.packageValue }}</text>
			</view>
			<view class="radius bg-white " style="padding: 10rpx 40rpx;">
				<text class="" style="">{{ detailSection.idLabel }}</text>
				<text class="margin-left-xl">{{ detailSection.idValue }}</text>
			</view>
			
			<image
				v-for="(img, index) in detailSection.images"
				:key="index"
				:src="img.url"
				mode="widthFix"
				style="width: 100%;"
				:class="img.customClass"
				@click="handleJump(img.link)"
			></image>
		</view>
		
		<u-tabbar :fixed="true" :placeholder="true">
			<view style="display: flex; align-items: center; justify-content: center; width: 50px;" @click="handleJump(bottomBar.serviceLink)">
				<u-icon :name="bottomBar.serviceIcon" size="40"></u-icon>
			</view>
			<view style="display: flex; align-items: center; justify-content: center; width: 50px;" @click="handleJump(bottomBar.cartLink)">
				<u-icon :name="bottomBar.cartIcon" size="50"></u-icon>
			</view>
			<view class="flex flex-sub padding-lr-sm align-center">
				<u-button 
					:text="bottomBar.addCartText" 
					:color="bottomBar.addCartColor" 
					shape="circle" size="small"
					customStyle="margin-right: 10rpx" style="padding: 0 10px;" 
					@click="addToCart(); handleJump(bottomBar.addCartLink)"
				></u-button>
				<u-button 
					:text="bottomBar.buyNowText" 
					:color="bottomBar.buyNowColor" 
					shape="circle" size="small"
					style="padding: 0 10px;"
					@click="handleJump(bottomBar.buyNowLink)"
				></u-button>
			</view>
		</u-tabbar>
		
		<u-back-top :scrollTop="scrollTop"></u-back-top>
		
		<view class="flex justify-center align-center round shadow" @click="callService(); handleJump(floatBtn.link)" style="position: fixed; right: 30rpx; top: 180rpx; width: 70rpx; height: 70rpx; background-color: rgba(255, 255, 255, 0.85); z-index: 999;">
		    <u-icon :name="floatBtn.icon" :color="floatBtn.color" :size="floatBtn.size"></u-icon>
		</view>
	</view>
</template>

<script>
	import AddressPicker from '../../components/AddressPicker/AddressPicker.vue';
	
	export default {
		components: {
			AddressPicker
		},
		data() {
			return {
				// --- 核心系统状态 ---
				statusBarHeight: 0,
				SwiperHeight: 0,
				scrollTop: 0,
				curIndex: 0,
				currentSwiperIndex: 0,
				isVideoPlaying: false,
				videoContext: null,
				
				// --- 1. 导航锚点配置 ---
				navTabs: [
					{ name: '商品', className: 'goods', offset: -100, useStatusBar: false},
					{ name: '评价', className: 'comment', offset: 850, useStatusBar: true},
					{ name: '详情', className: 'detail', offset: 1450, useStatusBar: true}
				],
				
				// --- 2. 媒体轮播配置 ---
				swiperMedia: [
					{ 
						type: 'video', 
						url: 'https://video.hua.com/9012709_49f04fef96.mp4', 
						poster: 'https://img01.hua.com/uploadpic/newpic/9012709.jpg',
						link: '#'
					},
					{ type: 'image', url: 'https://img01.hua.com/uploadpic/newpic/202312141552050735.jpg'},
					{ type: 'image', url: 'https://img01.hua.com/uploadpic/newpic/202312141552105503.jpg'},
					{ type: 'image', url: 'https://img01.hua.com/uploadpic/newpic/202312141552158235.jpg'}
				],
				
				// --- 3. 商品基础信息 ---
				productInfo: {
					price: '236',
					originalPriceLabel: '市场价',
					originalPrice: '296',
					title: 'Love you',
					salesText: '已售出2.33万件',
					description: '红玫瑰14枝 香槟玫瑰5枝',
					tagText: '红玫瑰和香槟玫瑰的搭配',
					link: '#' 
				},
				
				// --- 4. 配送与规格参数 ---
				deliveryInfo: {
					label: '送至',
					placeholder: '请先选择配送地区',
					link: '#'
				},
				productSpecs: {
					languageLabel: '花语',
					languageValue: '爱你不止三千遍',
					materialLabel: '材料',
					materials: [
						'红玫瑰14枝',
						'香槟玫瑰枝',
						'橙色多头泡泡3枝(6头以上/枝)',
						'喷泉草2枝',
						'尤加利叶若干'
					],
					deliveryLabel: '配送',
					deliveryArea: '全国',
					link: '#'
				},
				
				// --- 5. 评价预览块 ---
				reviewData: {
					sectionTitle: '晒单与评价',
					totalCountText: '最近已有705条评价',
					viewAllText: '查看全部评论',
					link: '#', 
					user: {
						avatar: 'https://img02.hua.com/uploadpic/gravatar/202603/4112075_20260327080558.png',
						name: '鲁*士',
						content: '漂亮，送人很有面子！花朵很新鲜！',
						image: '', 
						location: '北京海淀区域'
					}
				},
				
				// --- 6. 品牌优势说明 ---
				brandSection: {
					title: '为什么选择我们',
					advantages: [
						{ icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_01.png', text: '获评鲜花龙头企业'},
						{ icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_02.png', text: '品牌代言人王祉怡'},
						{ icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_03.png', text: '赛事冠军花艺师团队'},
						{ icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_04.png', text: '严选花材'},
						{ icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_05.png', text: '12道严苛品控标准'},
						{ icon: 'https://img02.hua.com/m/pro_detail/m_details_brand_06.png', text: '500万用户信赖好评'}
					]
				},
				
				// --- 7. 商品详情页(长图区) ---
				detailSection: {
					title: '商品详情',
					idLabel: '编号',
					idValue: '9012709',
					typeLabel: '类型',
					typeValue: '鲜花',
					packageLabel: '包装',
					packageValue: '英文守护爱情防水牛皮纸红色（浪漫唯爱2张，热恋1张，白色棉纸3张，红金色欧雅纸4张，圆心网酒红2张）红色烫金丝带，缎纱丝带酒红色蝴蝶结',
					images: [
						{ url: 'https://img01.hua.com/uploadpic/images/by_2023121415223057.jpg', customClass: ''},
						{ url: 'https://img01.hua.com/uploadpic/images/by_20240215155137931.jpg', customClass: ''},
						{ url: 'https://img01.hua.com/uploadpic/images/by_202312141522319.jpg', customClass: 'margin-top-xl'},
						{ url: 'https://img01.hua.com/uploadpic/images/by_20231214152231201.jpg', customClass: ''},
						{ url: 'https://img01.hua.com/uploadpic/images/by_20231214152231491.jpg', customClass: 'margin-top-xl'},
						{ url: 'https://img01.hua.com/uploadpic/images/by_20231214152231750.jpg', customClass: ''},
						{ url: 'https://img01.hua.com/uploadpic/images/by_2023121415223237.jpg', customClass: ''},
						{ url: 'https://img01.hua.com/uploadpic/images/by_20231214152232323.jpg', customClass: ''},
						{ url: 'https://img02.hua.com/pc/images/xianhua_cardstyle.jpg', customClass: ''},
						{ url: 'https://img02.hua.com/m/detail/p1.jpg', customClass: ''},
						{ url: 'https://img02.hua.com/m/detail/p2.jpg', customClass: ''},
						{ url: 'https://img02.hua.com/m/detail/hua3.jpg', customClass: ''},
						{ url: 'https://img02.hua.com/m/detail/hua4.jpg', customClass: ''},
						{ url: 'https://img02.hua.com/m/detail/p5.jpg', customClass: ''},
						{ url: 'https://img02.hua.com/m/detail/tishi.jpg', customClass: ''}
					]
				},
				
				// --- 8. 底部及悬浮操作栏配置 ---
				bottomBar: {
					serviceIcon: 'kefu-ermai',
					serviceLink: '#',
					cartIcon: 'shopping-cart',
					cartLink: '#',
					addCartText: '加入购物车',
					addCartColor: 'linear-gradient(to right, #FFAD49, #FF8D13)',
					addCartLink: '#',
					buyNowText: '立即购买',
					buyNowColor: 'linear-gradient(to right, #FF724B, #FF3E14)',
					buyNowLink: '#'
				},
				floatBtn: {
					icon: 'phone',
					color: '#333',
					size: '24',
				}
			}
		},
		onLoad() {
			this.getSwiperHeight();
			this.getStatusBarHeight(); 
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
			},
			getStatusBarHeight() { 
				const sysInfo = uni.getSystemInfoSync();
				this.statusBarHeight = sysInfo.statusBarHeight;
			},
			
			// --- 新增：统一的点击检测和跳转处理函数 ---
			handleJump(link) {
				console.log('检测到点击，目标链接：', link);
				
				// 如果是 # 或者是空，拦截跳转
				if (!link || link === '#') {
					console.log('当前项未配置跳转链接，停止跳转');
					return;
				}

				// 使用 uni-app 的路由跳转进行处理
				uni.navigateTo({
					url: link,
					fail: (err) => {
						// 降级处理：如果是个 tabbar 页面，navigateTo 会报错，这时候用 switchTab
						console.log('navigateTo 失败，尝试 switchTab 跳转');
						uni.switchTab({
							url: link
						});
					}
				});
			},

			// --- 导航电梯点击 (统一收口原分散的方法) ---
			handleTabClick(index) {
				this.curIndex = index;
				const tabConfig = this.navTabs[index];
				
				const query = uni.createSelectorQuery().in(this);
				query.select(`.${tabConfig.className}`).boundingClientRect(data => {
					if(data) {
						let targetScroll = data.top + tabConfig.offset;
						if (tabConfig.useStatusBar) {
							targetScroll -= this.statusBarHeight;
						}
						uni.pageScrollTo({
							scrollTop: targetScroll,
							duration: 300
						});
					}
				}).exec();
			},

			// --- 媒体播放控制 ---
			onSwiperChange(e) {
				this.currentSwiperIndex = e.detail.current;
				if (this.currentSwiperIndex !== 0 && this.isVideoPlaying) {
					this.videoContext.pause();
					this.isVideoPlaying = false;
				}
			},
			onVideoPlay() {
				this.isVideoPlaying = true;
			},
			onVideoPause() {
				this.isVideoPlaying = false;
			},
			
			// --- 其他交互空方法保持 ---
			rightClick() {
				// Navbar slot click
			},
			addToCart() {
				// Cart add logic
				console.log('触发加入购物车');
			},
			callService() {
				// Phone service logic
				console.log('触发拨打电话');
			}
		}
	}
</script>

<style>
	.active {
		font-weight: bold;
	}
</style>