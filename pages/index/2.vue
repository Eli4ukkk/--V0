<template>
	<view class="" style="height: 100vh; display: flex; flex-direction: column;">
		
		<view class="bg-white flex justify-between align-center padding-tb-xs" :style="{paddingTop: (stautsBarHeight + 40) + 'px'}">
			<view class="flex align-center flex-sub round bg-gray margin-left" style="height: 64rpx; padding-left: 20rpx;">
				<text class="cuIcon-search text-gray" style="font-size: 32rpx;"></text>
				<swiper class="margin-left-sm flex-sub"
					:autoplay="true" 
					:interval="3000" 
					:duration="500"
					:vertical="true"
					:circular="true"
					style="height: 64rpx;">
					<swiper-item><view style="line-height: 64rpx; color: #666;">向日葵</view></swiper-item>
					<swiper-item><view style="line-height: 64rpx; color: #666;">满天星</view></swiper-item>
					<swiper-item><view style="line-height: 64rpx; color: #666;">鲜花</view></swiper-item>
					<swiper-item><view style="line-height: 64rpx; color: #666;">玫瑰</view></swiper-item>
					<swiper-item><view style="line-height: 64rpx; color: #666;">郁金香</view></swiper-item>
				</swiper>
			</view>
			<view class="flex align-center justify-center" style="width: 140rpx;">
				<u-button text="搜索" shape="circle" color="#FF734C" customStyle="width: 110rpx; height: 56rpx;"></u-button>
			</view>
		</view>

		<view class="flex" style="width: 100%; flex: 1; overflow: hidden;">
			
			<scroll-view scroll-y="true" class="bg-white" style="height: 100%; width: calc(100%/4.5);">
				<view 
					class="right-bar" 
					v-for="(item, index) in leftMenu" 
					:key="index"
					:class="curIndex === index ? 'active' : ''"
					@click="change(index)">
					<text>{{ item }}</text>
				</view>
			</scroll-view>

			<scroll-view scroll-y="true" class="margin" style="height: 100%; flex: 1; box-sizing: border-box;">
				
				<view class="head">
					<image :src="Head[curIndex].url" mode="widthFix"
					style="width: 100%; border-radius: 15rpx;"
					class="margin-bottom-sm"></image>
				</view>
				
				<view class="body bg-white" style="border-radius: 15rpx; width: 100%;">
					<view class="" v-for="(item, index) in Body[curIndex]" :key="index"
					style="width: 100%; padding: 10rpx; box-sizing: border-box;">
						 <!-- title -->
						 <view class="flex justify-between align-center" style="padding: 0 20rpx; color: black;">
						 	<text style="display: block; margin-bottom: 20rpx;">{{item.title.left}}</text>
							<text v-if="item.title.right" class="cuIcon-upstage text-sm" style="display: block; margin-bottom: 20rpx;">{{item.title.right}}</text>
						 </view>
						 <!-- content -->
						 <view style="display: flex; flex-wrap: wrap; width: 100%;">
							<view class="" v-for="(item_, index_) in item.content" :key="index_"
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
				stautsBarHeight: 0,
				
				leftMenu: ['热门分类', '鲜花', '蛋糕', '永生花', '特色礼品', '礼篮', '绿植花卉'],
				
				// 初始化
				curIndex: 0,
				
				Head: [
					{ url: 'https://img02.hua.com/m/category/Classification/hot.png' },
					{ url: 'https://img02.hua.com/uploadpic/banner/koubeiiiiiiiiii.png' },
					{ url: 'https://img02.hua.com/uploadpic/banner/cake.jpg' },
					{ url: 'https://img02.hua.com/uploadpic/banner/preserved_flowerV1.png' },
					{ url: 'https://img02.hua.com/uploadpic/banner/gift%202.jpg' },
					{ url: 'https://img02.hua.com/m/category/Classification/hamper.png' },
					{ url: 'https://img02.hua.com/m/category/Classification/plants.png?v' }
				],
				
				Body: [
					// 0
					[
						{
							title: { left: '', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E6%81%8B%E4%BA%BA%E9%B2%9C%E8%8A%B1.jpg', text: '送恋人鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E9%95%BF%E8%BE%88%E9%B2%9C%E8%8A%B1.jpg', text: '送长辈鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%94%9F%E6%97%A5%E9%B2%9C%E8%8A%B1.jpg', text: '生日鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%A4%BC%E7%9B%92%E9%B2%9C%E8%8A%B1.jpg', text: '礼盒鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%B0%B8%E7%94%9F%E8%8A%B1.jpg', text: '永生花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E8%9B%8B%E7%B3%95.jpg', text: '蛋糕'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%85%83%E7%A5%96%E8%9B%8B%E7%B3%95.jpg', text: '元祖蛋糕'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%87%91%E7%AE%94%E8%8A%B1.jpg', text: '金箔花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%A6%96%E9%A5%B0.jpg', text: '首饰'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%B7%A7%E5%85%8B%E5%8A%9B.jpg', text: '巧克力'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%88%9B%E6%84%8F%E7%A4%BC%E5%93%81.jpg', text: '创意礼品'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E4%BC%81%E4%B8%9A%E5%9B%A2%E8%B4%AD.jpg', text: '企业团购'},
								
							],
						}
					],
					// 1
					[
						{
							title: { left: '对象', right: '鲜花排行榜' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_use_All.png', text: '全部'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E5%A5%B3%E5%8F%8B%E9%B2%9C%E8%8A%B1.jpg', text: '送女友鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/fenlei_guimi.jpg', text: '送闺蜜鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E7%94%B7%E6%80%A7%E9%B2%9C%E8%8A%B1.jpg', text: '送男性鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E9%95%BF%E8%BE%88%E9%B2%9C%E8%8A%B1.jpg', text: '送长辈鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E6%9C%8B%E5%8F%8B%E9%B2%9C%E8%8A%B1.jpg', text: '送朋友鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%80%81%E8%80%81%E5%B8%88%E9%B2%9C%E8%8A%B1.jpg', text: '送老师鲜花'}
							],
						},
						{
							title: { left: '场合', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%88%B1%E6%83%85%E9%B2%9C%E8%8A%B1.jpg', text: '爱情鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%94%9F%E6%97%A5%E9%B2%9C%E8%8A%B1.jpg', text: '生日鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/gravatar/biaobaiqiuhun.jpg', text: '表白求婚'},
								{ url: 'https://img02.hua.com/uploadpic/gravatar/zhounianjinian.jpg', text: '周年纪念'},
								{ url: 'https://img02.hua.com/uploadpic/banner/fenlei_zhushou.jpg', text: '祝寿鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%8E%A2%E6%9C%9B%E6%85%B0%E9%97%AE.jpg', text: '探望慰问'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%95%86%E5%8A%A1%E9%B2%9C%E8%8A%B1.jpg', text: '商务鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%A5%9D%E7%A6%8F%E5%BA%86%E8%B4%BA.jpg', text: '祝福庆贺'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%A9%9A%E5%BA%86%E9%B2%9C%E8%8A%B1.jpg', text: '婚庆鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%81%93%E6%AD%89%E9%B2%9C%E8%8A%B1.jpg', text: '道歉鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%93%80%E6%80%9D%E9%B2%9C%E8%8A%B1.jpg', text: '哀思鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%B8%AF%E6%BE%B3%E5%8F%B0%E9%B2%9C%E8%8A%B1.jpg', text: '港澳台鲜花'}
							],
						},
						{
							title: { left: '类别', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/gravatar/baobaotong.jpg', text: '鲜花抱抱桶'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E8%8A%B1%E6%9D%9F.jpg', text: '花束'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E8%8A%B1%E7%9B%92.jpg', text: '花盒'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%A1%8C%E9%9D%A2%E8%8A%B1%E7%AF%AE.jpg', text: '桌面花篮'},
								{ url: 'https://img02.hua.com/uploadpic/banner/shuangyuzuo260309.jpg', text: '星座鲜花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%9E%9C%E7%AF%AE.jpg', text: '果篮'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%BC%80%E4%B8%9A%E8%8A%B1%E7%AF%AE.jpg', text: '开业花篮'}
							],
						},
						{
							title: { left: '花材', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%8E%AB%E7%91%B0.jpg', text: '玫瑰'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%BA%B7%E4%B9%83%E9%A6%A8.jpg', text: '康乃馨'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E5%90%91%E6%97%A5%E8%91%B5.jpg', text: '向日葵'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%99%BE%E5%90%88.jpg', text: '百合'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E7%BB%A3%E7%90%83.jpg', text: '绣球'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%83%81%E9%87%91%E9%A6%99.jpg', text: '郁金香'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E6%89%B6%E9%83%8E_%E5%A4%AA%E9%98%B3%E8%8A%B1.jpg', text: '扶郎/太阳花'},
								{ url: 'https://img02.hua.com/uploadpic/banner/%E9%A9%AC%E8%B9%84%E8%8E%B2.jpg', text: '马蹄莲'}
							],
						},
						{
							title: { left: '玫瑰颜色', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Red.png?v', text: '红玫瑰'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Pink.png?v', text: '粉玫瑰'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_White.png?v', text: '白玫瑰'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Purple.png?v', text: '紫玫瑰'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Yellow.png?v', text: '光玫瑰'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_colour_Champagne.png?v', text: '香槟玫瑰'}
							],
						}
					],
					// 2
					[
						{
							title: { left: '品牌', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_brand_All.png', text: ''},
								{ url: 'https://img01.hua.com/uploadpic/itembrand/by_20201209183903747.jpg', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/falanccakea.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_xfxb.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_cakeboss.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_beDream.png?v1', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_waffleboy.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_pantry.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_mcake.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_balibeitian.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_micamika.png', text: ''},
								{ url: 'https://img01.hua.com/uploadpic/itembrand/by_20251113110411599.png', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/sijiliuianl.png', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/little.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_cake_all.png', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/yoursweet.jpg', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/144.80baidi.png', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logotwo/8bc3ee8f258dd75462db81ae6e96942.jpg', text: ''}
							],
						}
					],
					// 3
					[
						{
							title: { left: '对象', right: '鲜花排行榜' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_flowers_use_All.png', text: '全部'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_use_Girlfriend.png', text: '送女友'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_use_Boyfriend.png', text: '送男性'},
								{ url: 'https://img02.hua.com/uploadpic/logo/fflower_songzhangbei.png', text: '送长辈'},
								{ url: 'https://img02.hua.com/uploadpic/logo/fflower_songpengyou.png', text: '送朋友'}
							],
						},
						{
							title: { left: '分类', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/logo/fflower_jingdianhuahe.png', text: '经典花盒'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_sort_Special.png', text: '特色永生花'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_ppf_sort_GiantRose.png', text: '巨型玫瑰'}
							],
						},
					],
					// 4
					[
						{
							title: { left: '品牌', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_brand_SWAROVSKI.png', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logo/m_category_gift_brand_skg.png', text: ''},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_brand_Dior.png', text: ''},
								{ url: 'https://img02.hua.com/uploadpic/logo/m_category_gift_brand_warmpaca.png', text: ''}
							],
						},
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songnvyou.png', text: '送女友'},
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songnanxing.png', text: '送男性'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Elder.png', text: '送长辈'},
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songpengyou.png', text: '送朋友'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Customer.png', text: '送客户'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Teacher.png', text: '送老师'},
								{ url: 'https://img02.hua.com/uploadpic/logo/teselipin_songxiaohai.png', text: '送小孩'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_use_Leader.png', text: '送领导'}
							],
						},
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_Musicbox.png', text: '音乐盒'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_Goldfoilflower.png', text: '金箔花'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_3DCrystal.png', text: '3D水晶内雕'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_JewelryBeauty.png', text: '首饰/美妆'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_Chocolates.png', text: '巧克力'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_dolls.png', text: '公仔/睡枕'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_gift_sort_OrnamentsOthers.png', text: '摆件/其它'}
							],
						}
					],
					// 5
					[
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Hamper.png', text: '礼篮'}
							],
						},
					],
					// 6
					[
						{
							title: { left: '对象', right: '' },
							content: [
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Plants_Green.png', text: '绿色植物'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Plants_Potted.png', text: '盆栽花卉'},
								{ url: 'https://img02.hua.com/m/category/Classification/m_category_Plants_Succulent.png', text: '多肉盆栽'}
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
				this.stautsBarHeight = sysInfo.statusBarHeight;
				console.log('statusBarHeight: ', sysInfo.statusBarHeight);
			},
			change(curIndex_) {
				this.curIndex = curIndex_;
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