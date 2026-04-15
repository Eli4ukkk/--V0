<template>
	<view class="bg-white">

		<view class="" :style="{paddingTop: statusBarHeight + 'px'}"></view>
		<view class="cu-bar">
			<view class="action cuIcon-back" @click="toBack"></view>
			<view class="content">
				<text class="text-cut">{{ pageConfig.title }}</text>
			</view>
		</view>

		<view class="margin-bottom-xl flex justify-center" style="width: 100%;" @click="handleJump(companyIntro.bannerLink)">
			<image :src="companyIntro.bannerUrl" mode="widthFix"></image>
		</view>
		<view class="flex justify-center" v-for="(paragraph, index) in companyIntro.paragraphs" :key="'intro-'+index">
			<text class="margin" style="display: block;">{{ paragraph }}</text>
		</view>

		<view class="padding flex justify-center" style="width: 100%; height: 210px;">
			<video style="width: 100%; height: 100%;" 
				:src="videoConfig.src"
				:poster="videoConfig.poster" 
				object-fit="cover">
			</video>
		</view>

		<view class="flex justify-center">
			<view class="solid-top"></view>
			<view class="margin text-sm" style="display: block;">
				<view v-for="(item, index) in honorParagraphs" :key="'honor-'+index"
					  style="display: inline;"
					  @click="handleHonorClick(index)">
					<text :style="{ fontWeight: item.bold ? 'bold' : 'normal' }">{{ item.text }}</text>
				</view>
			</view>
		</view>

		<swiper :duration="300" style="height: 350px;">
			<swiper-item v-for="(item, index) in medalList" :key="'medal-'+index" @click="handleMedalClick(index)">
				<view class="margin swiper-item flex justify-center">
					<image :src="item.url" mode="widthFix" style="width: 100%;"></image>
				</view>
				<view class="text-center text-black margin-top-sm" style="">
					{{ item.content }}
				</view>
			</swiper-item>
		</swiper>

		<view class="margin bg-gray">
			<view class="padding-top-xl">
				<view class="text-xxl text-black flex justify-center">{{ coreStrengths.title }}</view>
				<view class="text-black flex justify-center">{{ coreStrengths.enTitle }}</view>
			</view>

			<view v-for="(adv, index) in coreStrengths.list" :key="adv.id" :id="adv.id"
				class="margin-bottom padding bg-gray radius"
				:class="[adv.align === 'left' ? 'slide-left' : 'slide-right', {'slide-visible': isShow[adv.id]}]"
				@click="handleCoreStrengthClick(index)">

				<view :class="adv.align === 'left' ? 'margin-left-xl' : 'margin-right-xl'">
					<text class="text-sl" :class="adv.align === 'right' ? 'text-right' : ''" style="display: block; color: #FF734C;">{{ adv.num }}</text>
					<image :src="adv.icon" mode="widthFix"></image>
					<text class="text-xl text-black" style="display: block; font-weight: bold;">{{ adv.title }}</text>
					<text class="text-black" style="display: block;">{{ adv.desc }}</text>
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
					<view v-for="(item, index) in culture.list" :key="'culture-'+index"
						  class="flex align-center" :class="{'justify-end': item.reverse}"
						  @click="handleCultureClick(index)">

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
				<u-swiper :list="environment.images" keyName="url" previousMargin="30" nextMargin="30" circular :autoplay="false" radius="0" bgColor="#ffffff" @click="handleEnvClick"></u-swiper>
			</view>
			
			<view class="margin-top-xl flex text-black justify-center" v-for="(desc, index) in environment.descLines" :key="'env-desc-'+index" :class="{'margin-top-xl': index === 0}">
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
	</view>
</template>

<script>
	export default {
		data() {
			return {
				// --- 系统状态 ---
				statusBarHeight: 0,

				// --- 1. 页面全局配置 ---
				pageConfig: {
					title: '关于花礼物网',
					bottomBanner: 'https://img02.hua.com/m/images/aboutus/huali_bottom_banner.png',
					bottomBannerLink: '#' // 新增
				},

				// --- 2. 公司简介 ---
				companyIntro: {
					bannerUrl: 'https://img02.hua.com/m/images/aboutus/about_head_banner1.png',
					bannerLink: '#', // 新增
					paragraphs: [
						'花礼网Hua.com（原中国鲜花礼品网），国内领先的鲜花行业品牌服务商，隶属于深圳市百易信息技术有限公司。2005年8月正式上线，以“花心思，只为你”为品牌理念，已为千万用户提供优质鲜花礼品配送服务。全国连锁2000多个城市（直辖市、省会、地级市及县城）1-3小时送花上门，并可指定日期和时间范围配送，让心意准时到达。',
						'2025年2月，女子羽毛球领军人物-世界冠军王祉怡成为花礼网品牌形象代言人，冠军之选，品质为证，品牌与服务品质持续升级，花礼网致力于成为中国最受尊重的鲜花礼品服务商，让普通人的重要时刻，爱都不缺席!'
					]
				},

				// --- 3. 视频配置 ---
				videoConfig: {
					src: 'https://video.hua.com/publicity_video_2020_m.mp4?v2',
					poster: 'https://img02.hua.com/m/about_us/publicity_video_img.jpg',
					link: '#' // 新增
				},

				// --- 4. 荣誉段落配置 (均新增 link) ---
				honorParagraphs: [
					{ text: '2013-2016三次获得行业殊荣：中国电子商务协会评定为', bold: false},
					{ text: '鲜花礼品行业龙头企业', bold: true},
					{ text: '；2016年11月被认定为', bold: false},
					{ text: '国家高新技术企业', bold: true},
					{ text: '；2018年被授予世界电子商务大会“', bold: false},
					{ text: '电子商务最具品牌价值奖', bold: true}
				],

				// --- 5. 奖牌轮播列表 (均新增 link) ---
				medalList: [
					{ url: 'https://img02.hua.com/m/images/aboutus/medal20.png', content: '获得“增值电商业务经营许可证”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal202003.png', content: '荣获电子商务世界杂志“最喜爱网站TOP100”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal01.png', content: '认证成为“中国电子商务协会会员”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal02.png', content: '荣获电子商务世界杂志“最喜爱网站TOP100”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal03.png', content: '荣获中国网上零售年会“诚信品牌100强”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal04.png', content: '荣获中国电子商务颁发的“百佳购物网站”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal05.png', content: '荣获电子商务世界杂志“最喜爱网站TOP100”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal06.png', content: '认证成为“中国花卉协会会员”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal07.png', content: '认证成为“中国花卉协会会员”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal08.png', content: '荣获电子商务协会颁发“鲜花礼品行业龙头奖”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal09.png', content: '再次获得“国家高新技术企业”认证'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal10.png', content: '荣获电子商务协会颁发“最具品牌价值奖”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal11.png', content: '荣获电子商务协会颁发“最具影响力奖”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal12.png', content: '授权成为“中国电子商务行业联盟副理事长单位”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal13.png', content: '认证成为“高新技术企业”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal14.png', content: '荣获电子商务协会颁发“鲜花礼品行业龙头奖”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal15.png', content: '授予成为“可信网站单位”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal16.png', content: '荣获电子商务协会颁发“鲜花礼品行业龙头企业”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal17.png', content: '认证成为“中国电子商务诚信示范企业”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal18.png', content: '荣获中国电子商务颁发的“金种子”奖'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal19.png', content: '荣获中国网上零售年会“最佳用户体验奖”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal20.png', content: '荣获中国网上零售年会“诚信品牌100强”'},
					{ url: 'https://img02.hua.com/m/images/aboutus/medal202003.png', content: '荣获中国电子商务颁发的“百佳购物网站”'},
				],

				// --- 6. 核心优势数据 (均新增 link) ---
				coreStrengths: {
					title: '核心优势',
					enTitle: 'CORE STRENGTHS',
					list: [
						{ id: 'adv1', num: '01', align: 'left', icon: 'https://img02.hua.com/m/images/aboutus/group_point1.png', title: '12道品控标准+送前实拍', desc: '行业内率先研发并实施12道严苛品控标准：从花材采购、制作、成品、配送、售后全程覆盖，将产品及服务标准化。'},
						{ id: 'adv2', num: '02', align: 'right', icon: 'https://img02.hua.com/m/images/aboutus/group_point2.png', title: '实力花艺团队', desc: '国内领先的原创花艺：中国花艺博览会赛事冠军花艺师打造团队，坚持原创设计，创作花款迄今已畅销千万束。'},
						{ id: 'adv3', num: '03', align: 'left', icon: 'https://img02.hua.com/m/images/aboutus/group_point3.png', title: '1-3小时极速送花', desc: '门店覆盖全国2000+城市，由当地门店新鲜制作，专人专车送货上门，最快1小时送达，快人一步！'},
						{ id: 'adv4', num: '04', align: 'right', icon: 'https://img02.hua.com/m/images/aboutus/group_point4.png', title: '大规模客服团队', desc: '建设一支较其他电商更大规模的客服团队，将常规客服升级为售前订花顾问、售中专人跟单、售后快速响应的一站式管家客服模式。'},
						{ id: 'adv5', num: '05', align: 'left', icon: 'https://img02.hua.com/m/images/aboutus/group_point5.png', title: '不只鲜花·跨界音乐微电影', desc: '联合GIMC打造“勇敢爱”系列原创微电影、赞助《不要音乐》大型音乐旅行节目，全网播放超5000万次。'}
					]
				},
				// 记录元素是否可见的动画状态
				isShow: { adv1: false, adv2: false, adv3: false, adv4: false, adv5: false },
				observers: [], 

				// --- 7. 企业合作数据 (新增 link) ---
				cooperation: {
					title: '企业合作',
					enTitle: 'BUSINESS COOPERATION',
					imgUrl: '//img02.hua.com/images/qiyetuangou/logo_all_m.png',
					desc: '花礼网为众多知名企业提供鲜花礼品定制服务，满足企业员工关怀、客情维护等需求。以上为合作的部分企业（排名不分先后）',
				},

				// --- 8. 企业文化数据 (均新增 link) ---
				culture: {
					title: '企业文化',
					enTitle: 'CORPORATE CULTURE',
					list: [
						{ icon: '//img02.hua.com/pc/pimg/aboutus/m_culture-yj.png', text: '成为最受尊敬的鲜花礼品互联网平台', reverse: false, link: '#' },
						{ icon: '//img02.hua.com/pc/pimg/aboutus/m_culture-sm.png', text: '提升国人幸福感', reverse: true, link: '#' }, 
						{ icon: '//img02.hua.com/pc/pimg/aboutus/m_culture-jzg.png', text: '务实、进取、创新', reverse: false, link: '#' }
					]
				},

				// --- 9. 公司环境数据 (将纯字符串数组改写为对象数组以支持 link) ---
				environment: {
					title: '公司环境',
					enTitle: 'COMPANY ENVIRONMENT',
					images: [ 
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p10.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p1.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p2.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p3.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p4.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p5.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p6.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p7.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p8.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p9.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p10.png", link: '#' },
						{ url: "//img02.hua.com/pc/pimg/aboutus/company_p1.png", link: '#' }
					],
					descLines: [
						'我们相信优秀的平台环境可以吸引同样优秀的人才',
						'欢迎加入我们hr@hua.com'
					]
				},

				// --- 10. 发展历程数据 (新增 link) ---
				history: {
					title: '发展历程',
					enTitle: 'COMPANY HISTORY',
					imgUrl: 'https://img02.hua.com/m/about_us//development_2020.jpg?v6',
				}

			};
		},
		onLoad() {
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
		},
		onReady() {
			// 动态循环挂载交叉观察器
			this.coreStrengths.list.forEach(item => {
				this.observeElement(item.id);
			});
		},
		onUnload() {
			// 页面销毁时，断开所有监听，防止内存泄漏
			this.observers.forEach(observer => observer.disconnect());
		},
		methods: {
			// --- 新增：环境轮播图被点击的代理回调 ---
			handleEnvClick(index) {
				const link = this.environment.images[index].link;
				this.handleJump(link);
			},

			// --- 新增：荣誉段落点击处理 ---
			handleHonorClick(index) {
				const link = this.honorParagraphs[index].link;
				this.handleJump(link);
			},

			// --- 新增：奖牌点击处理 ---
			handleMedalClick(index) {
				const link = this.medalList[index].link;
				this.handleJump(link);
			},

			// --- 新增：核心优势点击处理 ---
			handleCoreStrengthClick(index) {
				const link = this.coreStrengths.list[index].link;
				this.handleJump(link);
			},

			// --- 新增：文化点击处理 ---
			handleCultureClick(index) {
				const link = this.culture.list[index].link;
				this.handleJump(link);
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

			// 核心监听方法
			observeElement(id) {
				const observer = uni.createIntersectionObserver(this);
				// relativeToViewport({bottom: -50}) 表示元素进入屏幕底部 50px 时触发
				observer.relativeToViewport({ bottom: -50 }).observe('#' + id, (res) => {
					if (res.intersectionRatio > 0) {
						this.isShow[id] = true;
						observer.disconnect(); // 触发后解绑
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

<style scoped>
	/* 初始状态：从左侧偏移并透明 */
	.slide-left {
		opacity: 0;
		transform: translateX(-150rpx);
		transition: all 0.8s ease-out;
	}

	/* 初始状态：从右侧偏移并透明 */
	.slide-right {
		opacity: 0;
		transform: translateX(150rpx);
		transition: all 0.8s ease-out;
	}

	/* 触发后的状态：回到原位，完全不透明 */
	.slide-visible {
		opacity: 1 !important;
		transform: translateX(0) !important;
	}
</style>