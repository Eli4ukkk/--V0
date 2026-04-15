<template>
	<view class="" style="height: 100vh; display: flex; flex-direction: column;">
		
		<view class="bg-white flex justify-between align-center padding-tb-xs" :style="{paddingTop: (statusBarHeight + 40) + 'px'}">
			<view class="flex align-center flex-sub round bg-gray margin-left" style="height: 64rpx; padding-left: 20rpx;">
				<text class="cuIcon-search text-gray" style="font-size: 32rpx;"></text>
				<swiper class="margin-left-sm flex-sub"
					:autoplay="true" 
					:interval="3000" 
					:duration="500"
					:vertical="true"
					:circular="true"
					style="height: 64rpx;">
					<swiper-item v-for="(keyword, index) in searchConfig.keywords" :key="index" @click="handleJump(keyword.link)">
						<view style="line-height: 64rpx; color: #666;">{{ keyword.text }}</view>
					</swiper-item>
				</swiper>
			</view>
			<view class="flex align-center justify-center" style="width: 140rpx;">
				<view @click="handleJump(searchConfig.link)">
					<u-button 
						:text="searchConfig.btnText" 
						shape="circle" 
						:color="searchConfig.themeColor" 
						customStyle="width: 110rpx; height: 56rpx; pointer-events: none;">
					</u-button>
				</view>
			</view>
		</view>

		<view class="flex" style="width: 100%; flex: 1; overflow: hidden;">
			
			<scroll-view scroll-y="true" class="bg-white" style="height: 100%; width: calc(100%/4.5);">
				<view 
					class="right-bar" 
					v-for="(item, index) in leftMenu" 
					:key="index"
					:class="{ 'active': curIndex === index }"
					@click="change(index); handleJump(item.link)">
					<text>{{ item.text }}</text>
				</view>
			</scroll-view>

			<scroll-view scroll-y="true" class="margin" style="height: 100%; flex: 1; box-sizing: border-box;">
				
				<view class="head" @click="handleJump(Head[curIndex].link)">
					<image :src="Head[curIndex].url" mode="widthFix"
					style="width: 100%; border-radius: 15rpx;"
					class="margin-bottom-sm"></image>
				</view>
				
				<view class="body bg-white" style="border-radius: 15rpx; width: 100%;">
					<view class="" v-for="(item, index) in Body[curIndex]" :key="index"
					style="width: 100%; padding: 10rpx; box-sizing: border-box;">
						 <view class="flex justify-between align-center" style="padding: 0 20rpx; color: black;">
						 	<text style="display: block; margin-bottom: 20rpx;">{{item.title.left}}</text>
							<text v-if="item.title.right" class="cuIcon-upstage text-sm" style="display: block; margin-bottom: 20rpx;">{{item.title.right}}</text>
						 </view>
						 <view style="display: flex; flex-wrap: wrap; width: 100%;">
							<view class="" v-for="(item_, index_) in item.content" :key="index_"
							@click="handleJump(item_.link)"
							style="width: 33.33%; padding: 10rpx; box-sizing: border-box; display: flex; flex-direction: column; align-items: center;">
								<image :src="item_.url" mode="widthFix" 
									style="width: 120rpx; height: 120rpx; border-radius: 50%; background-color: #eee; display: block;">
								</image>
								<text class="text-sm margin-top-xs text-center text-cut" style="width: 100%;">
									{{ item_.text }}
								</text>
							</view>
						</view>
					</view>
				</view>
				<view class="" style="height: 100px;"></view>
			</scroll-view>
		</view>
		<u-back-top :scrollTop="scrollTop"></u-back-top>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				// --- 页面状态配置 ---
				statusBarHeight: 0, 
				curIndex: 0,        
				scrollTop: 0,       

				// --- 搜索区数据 (全部加上 link) ---
				searchConfig: {
					keywords: [
						{ text: '向日葵'}, 
						{ text: '满天星'}, 
						{ text: '鲜花'}, 
						{ text: '玫瑰'}, 
						{ text: '郁金香'}
					], 
					btnText: '搜索',          
					themeColor: '#FF734C',
					link: '#' // 搜索按钮预留跳转链接
				},
				
				// --- 分类页面静态数据 (全部改造为对象并加上 link) ---
				leftMenu: [
					{ text: '热门分类'}, 
					{ text: '鲜花'}, 
					{ text: '蛋糕'}, 
					{ text: '永生花'}, 
					{ text: '特色礼品'}, 
					{ text: '礼篮'}, 
					{ text: '绿植花卉'}
				], 
				
				// 右侧顶部 Banner 数据 (全部加上 link)
				Head: [
					{ url: 'https://img02.hua.com/m/category/Classification/hot.png', link: '#' },
					{ url: 'https://img02.hua.com/uploadpic/banner/koubeiiiiiiiiii.png', link: '#' },
					{ url: 'https://img02.hua.com/uploadpic/banner/cake.jpg', link: '#' },
					{ url: 'https://img02.hua.com/uploadpic/banner/preserved_flowerV1.png', link: '#' },
					{ url: 'https://img02.hua.com/uploadpic/banner/gift%202.jpg', link: '#' },
					{ url: 'https://img02.hua.com/m/category/Classification/hamper.png', link: '#' },
					{ url: 'https://img02.hua.com/m/category/Classification/plants.png?v', link: '#' }
				],
				
				// 右侧主体分类数据 (深层内容全部加上 link)
				Body: [
					// 0. 热门分类
					[
						{
							title: { left: '', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E6%81%8B%E4%BA%BA%E9%B2%9C%E8%8A%B1.jpg', text: '送恋人鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E9%95%BF%E8%BE%88%E9%B2%9C%E8%8A%B1.jpg', text: '送长辈鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%94%9F%E6%97%A5%E9%B2%9C%E8%8A%B1.jpg', text: '生日鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%A4%BC%E7%9B%92%E9%B2%9C%E8%8A%B1.jpg', text: '礼盒鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%B0%B8%E7%94%9F%E8%8A%B1.jpg', text: '永生花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E8%9B%8B%E7%B3%95.jpg', text: '蛋糕', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%85%83%E7%A5%96%E8%9B%8B%E7%B3%95.jpg', text: '元祖蛋糕', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%87%91%E7%AE%94%E8%8A%B1.jpg', text: '金箔花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%A6%96%E9%A5%B0.jpg', text: '首饰', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%B7%A7%E5%85%8B%E5%8A%9B.jpg', text: '巧克力', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%88%9B%E6%84%8F%E7%A4%BC%E5%93%81.jpg', text: '创意礼品', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E4%BC%81%E4%B8%9A%E5%9B%A2%E8%B4%AD.jpg', text: '企业团购', link: '#'},
							],
						}
					],
					// 1. 鲜花
					[
						{
							title: { left: '对象', right: '鲜花排行榜' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_use_All.png', text: '全部', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E5%A5%B3%E5%8F%8B%E9%B2%9C%E8%8A%B1.jpg', text: '送女友鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/fenlei_guimi.jpg', text: '送闺蜜鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E7%94%B7%E6%80%A7%E9%B2%9C%E8%8A%B1.jpg', text: '送男性鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E9%95%BF%E8%BE%88%E9%B2%9C%E8%8A%B1.jpg', text: '送长辈鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E6%9C%8B%E5%8F%8B%E9%B2%9C%E8%8A%B1.jpg', text: '送朋友鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E8%80%81%E5%B8%88%E9%B2%9C%E8%8A%B1.jpg', text: '送老师鲜花', link: '#'}
							],
						},
						{
							title: { left: '场合', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%88%B1%E6%83%85%E9%B2%9C%E8%8A%B1.jpg', text: '爱情鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%94%9F%E6%97%A5%E9%B2%9C%E8%8A%B1.jpg', text: '生日鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/gravatar/biaobaiqiuhun.jpg', text: '表白求婚', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/gravatar/zhounianjinian.jpg', text: '周年纪念', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/fenlei_zhushou.jpg', text: '祝寿鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%8E%A2%E6%9C%9B%E6%85%B0%E9%97%AE.jpg', text: '探望慰问', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%95%86%E5%8A%A1%E9%B2%9C%E8%8A%B1.jpg', text: '商务鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%A5%9D%E7%A6%8F%E5%BA%86%E8%B4%BA.jpg', text: '祝福庆贺', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%A9%9A%E5%BA%86%E9%B2%9C%E8%8A%B1.jpg', text: '婚庆鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%81%93%E6%AD%89%E9%B2%9C%E8%8A%B1.jpg', text: '道歉鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%93%80%E6%80%9D%E9%B2%9C%E8%8A%B1.jpg', text: '哀思鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%B8%AF%E6%BE%B3%E5%8F%B0%E9%B2%9C%E8%8A%B1.jpg', text: '港澳台鲜花', link: '#'}
							],
						},
						{
							title: { left: '类别', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/gravatar/baobaotong.jpg', text: '鲜花抱抱桶', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E8%8A%B1%E6%9D%9F.jpg', text: '花束', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E8%8A%B1%E7%9B%92.jpg', text: '花盒', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%A1%8C%E9%9D%A2%E8%8A%B1%E7%AF%AE.jpg', text: '桌面花篮', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/shuangyuzuo260309.jpg', text: '星座鲜花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%9E%9C%E7%AF%AE.jpg', text: '果篮', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%BC%80%E4%B8%9A%E8%8A%B1%E7%AF%AE.jpg', text: '开业花篮', link: '#'}
							],
						},
						{
							title: { left: '花材', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%8E%AB%E7%91%B0.jpg', text: '玫瑰', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%BA%B7%E4%B9%83%E9%A6%A8.jpg', text: '康乃馨', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%90%91%E6%97%A5%E8%91%B5.jpg', text: '向日葵', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%99%BE%E5%90%88.jpg', text: '百合', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%BB%A3%E7%90%83.jpg', text: '绣球', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%83%81%E9%87%91%E9%A6%99.jpg', text: '郁金香', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%89%B6%E9%83%8E_%E5%A4%AA%E9%98%B3%E8%8A%B1.jpg', text: '扶郎/太阳花', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%A9%AC%E8%B9%84%E8%8E%B2.jpg', text: '马蹄莲', link: '#'}
							],
						},
						{
							title: { left: '玫瑰颜色', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Red.png?v', text: '红玫瑰', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Pink.png?v', text: '粉玫瑰', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_White.png?v', text: '白玫瑰', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Purple.png?v', text: '紫玫瑰', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Yellow.png?v', text: '光玫瑰', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Champagne.png?v', text: '香槟玫瑰', link: '#'}
							],
						}
					],
					// 2. 蛋糕
					[
						{
							title: { left: '品牌', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_brand_All.png', text: '', link: '#'},
								{ url: 'https://img01.hua.com/uploadpic/itembrand/by_20201209183903747.jpg', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/falanccakea.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_xfxb.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_cakeboss.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_beDream.png?v1', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_waffleboy.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_pantry.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_mcake.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_balibeitian.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_micamika.png', text: '', link: '#'},
								{ url: 'https://img01.hua.com/uploadpic/itembrand/by_20251113110411599.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/sijiliuianl.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/little.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_all.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/yoursweet.jpg', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/144.80baidi.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/8bc3ee8f258dd75462db81ae6e96942.jpg', text: '', link: '#'}
							],
						}
					],
					// 3. 永生花
					[
						{
							title: { left: '对象', right: '鲜花排行榜' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_use_All.png', text: '全部', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_use_Girlfriend.png', text: '送女友', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_use_Boyfriend.png', text: '送男性', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logo/fflower_songzhangbei.png', text: '送长辈', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logo/fflower_songpengyou.png', text: '送朋友', link: '#'}
							],
						},
						{
							title: { left: '分类', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/logo/fflower_jingdianhuahe.png', text: '经典花盒', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_sort_Special.png', text: '特色永生花', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_sort_GiantRose.png', text: '巨型玫瑰', link: '#'}
							],
						},
					],
					// 4. 特色礼品
					[
						{
							title: { left: '品牌', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_brand_SWAROVSKI.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logo/m_category_gift_brand_skg.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_brand_Dior.png', text: '', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logo/m_category_gift_brand_warmpaca.png', text: '', link: '#'}
							],
						},
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songnvyou.png', text: '送女友', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songnanxing.png', text: '送男性', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Elder.png', text: '送长辈', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songpengyou.png', text: '送朋友', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Customer.png', text: '送客户', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Teacher.png', text: '送老师', link: '#'},
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songxiaohai.png', text: '送小孩', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Leader.png', text: '送领导', link: '#'}
							],
						},
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_Musicbox.png', text: '音乐盒', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_Goldfoilflower.png', text: '金箔花', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_3DCrystal.png', text: '3D水晶内雕', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_JewelryBeauty.png', text: '首饰/美妆', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_Chocolates.png', text: '巧克力', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_dolls.png', text: '公仔/睡枕', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_OrnamentsOthers.png', text: '摆件/其它', link: '#'}
							],
						}
					],
					// 5. 礼篮
					[
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Hamper.png', text: '礼篮', link: '#'}
							],
						},
					],
					// 6. 绿植花卉
					[
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Plants_Green.png', text: '绿色植物', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Plants_Potted.png', text: '盆栽花卉', link: '#'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Plants_Succulent.png', text: '多肉盆栽', link: '#'}
							],
						},
					],
				]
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
				const sysInfo = uni.getSystemInfoSync();
				this.statusBarHeight = sysInfo.statusBarHeight;
				console.log('statusBarHeight: ', sysInfo.statusBarHeight);
			},
			change(curIndex_) {
				this.curIndex = curIndex_;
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
			// 保留原本的 goTo 作为备用
			goTo(url) {
			    uni.switchTab({
			        url: url
			    });
			}
		}
	}
</script>

<style>
	.right-bar {
		text-align: center;
		color: black;
		padding: 30rpx 0;
		border-left: 6rpx solid transparent;
	}
	.right-bar.active {
		color: #FF734C;
		font-weight: bold;
		border-left: 6rpx solid #FF734C;
	}
</style>