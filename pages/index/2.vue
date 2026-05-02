<template>
	<view class="" style="height: 100vh; display: flex; flex-direction: column;">

		<view class="bg-white flex justify-between align-center padding-tb-xs"
			:style="{paddingTop: (statusBarHeight + 40) + 'px'}">
			<view class="flex align-center flex-sub round bg-gray margin-left"
				style="height: 64rpx; padding-left: 20rpx;">
				<text class="cuIcon-search text-gray" style="font-size: 32rpx;"></text>
				<swiper class="margin-left-sm flex-sub" :autoplay="true" :interval="3000" :duration="500"
					:vertical="true" :circular="true" style="height: 64rpx;">
					<swiper-item v-for="(keyword, index) in searchConfig.keywords" :key="index"
						@click="handleJump(keyword.link)">
						<view style="line-height: 64rpx; color: #666;">{{ keyword.text }}</view>
					</swiper-item>
				</swiper>
			</view>
			<view class="flex align-center justify-center" style="width: 140rpx;">
				<view @click="handleJump(searchConfig.link)">
					<u-button :text="searchConfig.btnText" shape="circle" :color="searchConfig.themeColor"
						customStyle="width: 110rpx; height: 56rpx; pointer-events: none;">
					</u-button>
				</view>
			</view>
		</view>
		<!-- 内容 -->
		<view class="flex" style="width: 100%; flex: 1; height: 0; overflow: hidden;">
			<LeftBar :leftMenu="leftMenu" @update-index="updateIndex"></LeftBar>

			<RightContent style="flex: 1; height: 100%; width: 0;" :Head="Head" :Body="Body" :curIndex="curIndex"
				@nav="handleJump">
			</RightContent>
		</view>
		<u-back-top :scrollTop="scrollTop"></u-back-top>
	</view>
</template>

<script>
	import LeftBar from '@/components/2/LeftBar.vue';
	import RightContent from '@/components/2/RightContent.vue';

	export default {
		components: {
			LeftBar,
			RightContent
		},
		data() {
			return {
				statusBarHeight: 0,
				curIndex: 0,
				scrollTop: 0,

				searchConfig: {
					keywords: [{
							text: '向日葵'
						},
						{
							text: '满天星'
						},
						{
							text: '鲜花'
						},
						{
							text: '玫瑰'
						},
						{
							text: '郁金香'
						}
					],
					btnText: '搜索',
					themeColor: '#FF734C',
					link: '#'
				},

				leftMenu: [],

				// 右侧顶部 Banner 数据 (全部加上 link)
				Head: [],

				// 右侧主体分类数据 (深层内容全部加上 link)
				Body: []
			}
		},
		onLoad() {
		    this.getStatusBarHeight();
		    this.getCategoryData(); // 请求分类页数据
		},
		methods: {
			getStatusBarHeight() {
				const sysInfo = uni.getSystemInfoSync();
				this.statusBarHeight = sysInfo.statusBarHeight;
				console.log('statusBarHeight: ', sysInfo.statusBarHeight);
			},

			handleJump(link) {
				if (!link || link === '#') {
					return;
				}

				uni.navigateTo({
				    url: link
				});
			},
			updateIndex(newIndex) {
				this.curIndex = newIndex;
			},
			// 请求分类页接口，拿到所有数据
			getCategoryData() {
			    uni.request({
			        url: 'http://fastudy.cc/api/category/index',
			        method: 'GET',
			        success: (res) => {
			            // res.data 是接口返回的完整 json
			            // res.data.data 才是 data 字段里的内容
			            const data = res.data.data;
			            this.leftMenu = data.leftMenu;
						this.Head = data.head;
						this.Body = data.body;
			        }
			    });
			},
		}
	}
</script>

<style>

</style>