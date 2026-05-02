<template>
	<view class="bg-white">

		<view class="" :style="{paddingTop: statusBarHeight + 'px'}"></view>
		<view class="cu-bar">
			<view class="action cuIcon-back" @click="toBack"></view>
			<view class="content">
				<text class="text-cut">{{ pageConfig.title }}</text>
			</view>
		</view>

		<view class="margin-bottom-xl flex justify-center" style="width: 100%;"
			@click="handleJump(companyIntro.bannerLink)">
			<image :src="companyIntro.bannerUrl" mode="widthFix"></image>
		</view>
		<view class="flex justify-center" v-for="(paragraph, index) in companyIntro.paragraphs" :key="'intro-'+index">
			<rich-text class="margin" style="display: block; width: 100%;" :nodes="paragraph"></rich-text>
		</view>

		<view v-if="videoConfig && videoConfig.src" class="padding flex justify-center" style="width: 100%; height: 210px;">
			<video style="width: 100%; height: 100%;" :src="videoConfig.src" :poster="videoConfig.poster"
				object-fit="cover">
			</video>
		</view>

		<view class="flex justify-center">
			<view class="solid-top"></view>
			<view class="margin text-sm" style="display: block;">
				<rich-text style="display: inline;" :nodes="videoConfig.content"></rich-text>
			</view>
		</view>

		<swiper @change="handleMedalSwiperChange" :duration="300" :circular="true" style="height: 350px;">
			<swiper-item v-for="(item, index) in medalList" :key="'medal-'+index" @click="handleMedalClick(index)">
				<view class="margin swiper-item flex justify-center">
					<image :src="item.url" mode="widthFix" style="width: 100%;"></image>
				</view>

			</swiper-item>
		</swiper>
		<view class="margin-bottom flex justify-center" style="min-height: 50px;">
			<rich-text v-if="medalList.length > 0" :nodes="medalList[currentMedalIndex].content"
				class="text-center text-black" style="width: 100%;">
			</rich-text>
		</view>

		<view class="margin bg-gray" style="background-color: white;">
			<view class="padding-top-xl">
				<view class="text-xxl text-black flex justify-center">{{ coreStrengths.title }}</view>
				<view class="text-black flex justify-center">{{ coreStrengths.enTitle }}</view>
			</view>
			
			<!-- 核心优势 -->
			<view v-for="(adv, index) in coreStrengths.list" :key="adv.id" :id="adv.id"
				class="margin-bottom padding bg-gray radius"
				:class="[adv.align === 'left' ? 'slide-left' : 'slide-right', {'slide-visible': isShow[adv.id]}]"
				@click="handleCoreStrengthClick(index)"
				style="background-color: white;">

				<view style="background-color: white;" :class="adv.align === 'left' ? 'margin-left-xl' : 'margin-right-xl'">
					<text  class="text-sl" :class="adv.align === 'right' ? 'text-right' : ''"
						style="background-color: white; display: block; color: #FF734C;">{{ adv.num }}</text>
					<image :src="adv.icon" mode="widthFix"></image>
					<rich-text :nodes="adv.content" class="text-black" style="background-color: white; display: block;"></rich-text>
				</view>
			</view>
		</view>

		<view class="margin bg-white">
			<view class="">
				<view class="text-xxl text-black flex justify-center">{{ cooperation.title }}</view>
				<view class="text-black flex justify-center">{{ cooperation.enTitle }}</view>

				<view class="margin-top-xl flex justify-center" @click="handleJump(cooperation.link)">
					<image :src="cooperation.imgUrl" mode="widthFix"></image>
				</view>
				<view class="text-black margin text-sm">
					{{ cooperation.desc }}
				</view>
			</view>
		</view>

		<view class="">
			<view class="text-xxl text-black flex justify-center">{{ culture.title }}</view>
			<view class="text-black flex justify-center">{{ culture.enTitle }}</view>

			<view class="margin">
				<view class="margin-top-xl">
					<view v-for="(item, index) in culture.list" :key="'culture-'+index" class="flex align-center"
						:class="{'justify-end': item.reverse}" @click="handleCultureClick(index)">

						<block v-if="!item.reverse">
							<image :src="item.icon" mode="widthFix" style="width: 80px;"></image>
							<text>{{ item.text }}</text>
						</block>

						<block v-else>
							<text class="margin-right-sm">{{ item.text }}</text>
							<image :src="item.icon" mode="widthFix" style="width: 80px;"></image>
						</block>
					</view>
				</view>
			</view>
		</view>

		<view class="margin">
			<view class="text-xxl text-black flex justify-center">{{ environment.title }}</view>
			<view class="text-black flex justify-center">{{ environment.enTitle }}</view>

			<view class="u-demo-block">
				<u-swiper :list="environment.images" keyName="url" previousMargin="30" nextMargin="30" circular
					:autoplay="false" radius="0" bgColor="#ffffff" @click="handleEnvClick"></u-swiper>
			</view>

			<view class="margin-top-xl flex text-black justify-center" v-for="(desc, index) in environment.descLines"
				:key="'env-desc-'+index" :class="{'margin-top-xl': index === 0}">
				<text style="display: block;">{{ desc }}</text>
			</view>
		</view>

		<view class="">
			<view class="text-xxl text-black flex justify-center">{{ history.title }}</view>
			<view class="text-black flex justify-center">{{ history.enTitle }}</view>
			<view class="flex justify-center margin-top" @click="handleJump(history.link)">
				<image :src="history.imgUrl" mode="widthFix"></image>
			</view>
		</view>

		<view class="flex justify-center margin-top" @click="handleJump(pageConfig.bottomBannerLink)">
			<image :src="pageConfig.bottomBanner" mode="widthFix"></image>
		</view>

		<view style="height: 20px;"></view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				statusBarHeight: 0,
				pageConfig: {
					title: '关于我们',
					bottomBanner: '',
					bottomBannerLink: ''
				}, // 默认值
				companyIntro: {
					bannerUrl: '',
					bannerLink: '',
					paragraphs: []
				},
				videoConfig: {
					src: '',
					poster: ''
				},
				honorParagraphs: [],
				medalList: [
					// url
					// content

					// url
					// content
				],
				currentMedalIndex: 0,
				commonList: [],
				/**
				 * 
				commonList: {
					[
						title:
						entitle:
						desc: 可空
						link: 可空
						type: // 关联
						item:[
							
						]
					]
				}
				 */
				coreStrengths: {
					title: '',
					enTitle: '',
					list: []
				},
				isShow: {
					adv1: false,
					adv2: false,
					adv3: false,
					adv4: false,
					adv5: false
				},
				observers: [], // 监听
				cooperation: {
					title: '',
					enTitle: '',
					imgUrl: '',
					desc: '',
					link: ''
				},
				culture: {
					title: '',
					enTitle: '',
					list: []
				},
				environment: {
					title: '',
					enTitle: '',
					images: [],
					descLines: []
				},
				history: {
					title: '',
					enTitle: '',
					imgUrl: '',
					link: ''
				}
			};
		},
		onLoad() {
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
			this.getAdvancedData();
		},
		
		onUnload() {
			// 页面销毁时，断开所有监听
			this.observers.forEach(observer => observer.disconnect());
		},
		methods: {
			handleMedalSwiperChange(e) {
				// e.detail.current 就是当前滑块的索引
				this.currentMedalIndex = e.detail.current;
			},
			//
			getAdvancedData() {
				uni.request({
					url: 'http://fastudy.cc/api/advanced/index',
					method: 'GET',
					success: (res) => {
						if (res.data && res.data.code === 1) {
							// console.log('原始完整返回：', JSON.stringify(res.data)); // 用 JSON.stringify 避免某些控制台只显示 Object 字样
							if (res.data && res.data.code === 1) {
								const d = res.data.data;
								// 1. 页面配置
								this.pageConfig = (d.pageconfig && d.pageconfig[0]) || {
									title: '关于我们'
								};
								// 公司信息
								if (d.companyintro && d.companyintro[0]) {
									const introData = d.companyintro[0];
									this.companyIntro = {
										bannerUrl: introData.bannerUrl,
										bannerLink: introData.bannerLink,
										// 【关键修改】后端已经是数组了，直接赋值！不要再加 []
										paragraphs: introData.paragraphs
									};
								}
								// 视频
								this.videoConfig = d.videoconfig || {
									src: '',
									poster: '',
									content: ''
								};

								// 荣誉
								this.medalList = d.medallist;
								
								this.commonList = d.commonlist || [];
								this.coreStrengths = d.corestrengths || {
									title: '',
									enTitle: '',
									list: []
								};
								this.cooperation = d.cooperation || {
									title: '',
									enTitle: '',
									imgUrl: '',
									desc: '',
									link: ''
								};
								this.culture = d.culture || {
									title: '',
									enTitle: '',
									list: []
								};
								this.environment = d.environment || {
									title: '',
									enTitle: '',
									images: [],
									descLines: []
								};
								this.history = d.history || {
									title: '',
									enTitle: '',
									imgUrl: '',
									link: ''
								};

							}
							// this.cooperation = d.cooperation;
							// this.history = d.history;

							// // 4. 奖牌轮播
							// this.medalList = d.medalList;

							// // 5. 核心优势（关键：赋值后 DOM 变化，需要重新监听滚动动画）
							// this.coreStrengths.title = d.coreStrengths.title;
							// this.coreStrengths.enTitle = d.coreStrengths.enTitle;
							// this.coreStrengths.list = d.coreStrengths.list;

							// // 6. 企业文化
							// this.culture.title = d.culture.title;
							// this.culture.enTitle = d.culture.enTitle;
							// this.culture.list = d.culture.list;

							// // 7. 公司环境
							// this.environment.title = d.environment.title;
							// this.environment.enTitle = d.environment.enTitle;
							// this.environment.images = d.environment.images;
							// this.environment.descLines = d.environment.descLines;

							// 8. 重新初始化滚动监听（DOM 已更新）
							this.$nextTick(() => {
								// 清空旧监听
								this.observers.forEach(obs => obs.disconnect());
								this.observers = [];

								// 重新初始化 isShow
								this.isShow = {};
								this.coreStrengths.list.forEach(item => {
									this.$set(this.isShow, item.id, false);
									this.observeElement(item.id);
								});


								// 重新监听
								this.coreStrengths.list.forEach(item => {
									this.observeElement(item.id);
								});
							});
						}
					},
					fail: (err) => {
						console.log('关于我们接口请求失败', err);
					}
				});
			},



			handleEnvClick(index) {
				const link = this.environment.images[index].link;
				this.handleJump(link);
			},

			handleHonorClick(index) {
				const link = this.honorParagraphs[index].link;
				this.handleJump(link);
			},

			handleMedalClick(index) {
				const link = this.medalList[index].link;
				this.handleJump(link);
			},

			handleCoreStrengthClick(index) {
				const link = this.coreStrengths.list[index].link;
				this.handleJump(link);
			},

			handleCultureClick(index) {
				const link = this.culture.list[index].link;
				this.handleJump(link);
			},

			handleJump(link) {

				if (!link || link === '#') {
					return;
				}

				uni.navigateTo({
					url: link
				});
			},

			observeElement(id) {
				const observer = uni.createIntersectionObserver(this);
				observer.relativeToViewport({
					bottom: -50
				}).observe('#' + id, (res) => {
					if (res.intersectionRatio > 0) {
						this.$set(this.isShow, id, true);
						observer.disconnect();
					}
				});
				this.observers.push(observer);
			},


			toBack() {
				this.$emit('close-popup');
			}
		},
	};
</script>

<style>
	.slide-left {
		opacity: 0;
		transform: translateX(-150rpx);
		transition: all 0.8s ease-out;
	}

	.slide-right {
		opacity: 0;
		transform: translateX(150rpx);
		transition: all 0.8s ease-out;
	}

	.slide-visible {
		opacity: 1 !important;
		transform: translateX(0) !important;
	}
</style>