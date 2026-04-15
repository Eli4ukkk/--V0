<template>
	<view style="padding: 10px;">
		
		<view class="cu-bar flex align-center justify-start" @click="show = true; handleJump(userInfo.link)"
			:style="{paddingTop: statusBarHeight + 'px'}">
			<image :src="userInfo.avatarUrl" mode="aspectFill" class="round" style="height: 100rpx; width: 100rpx;">
			</image>
			<text class="action margin-left-sm" style="color: black;">{{ userInfo.loginText }}</text>
		</view>

		<u-popup :show="show" @close="close" mode="right">
			<view :style="{width: sysWidth  + 'px'}">
				<person-setting :currentAvatar="userInfo.avatarUrl" @closing="show=false"
					@updateAvatar="handleUpdateAvatar"></person-setting>
			</view>
		</u-popup>
		
		<view class="margin-top-sm">
			<view class="flex justify-between bg-white radius align-center" style="padding: 10px;" @click="handleJump(orderInfo.link)">
				<text class="text-xl text-black" style="font-weight: bold;">{{ orderInfo.title }}</text>
				<text>{{ orderInfo.viewAllText }}</text>
			</view>
			
			<view class="flex solid-top bg-white radius padding-bottom-sm padding-top-sm">
				<view class="flex-sub" v-for="(item, index) in orderInfo.statusList" :key="index" @click="handleJump(item.link)">
					<view class="flex justify-center">
						<image :src="item.icon" mode="widthFix" style="width: 30%;"></image>
					</view>
					<view class="flex justify-center">
						<text>{{ item.text }}</text>
					</view>
				</view>
			</view>
		</view>
		
		<view class="margin-top-sm radius" style="position: relative; width: 100%; overflow: hidden;"
			@click="handleJump(reminderBanner.link)">
			<image :src="reminderBanner.bgUrl" mode="widthFix" style="width: 100%; display: block;"></image>

			<view class="flex flex-direction justify-center" style="position: absolute; top: 0; bottom: 0; left: 40rpx; z-index: 1;">
				<text class="text-white text-bold text-lg">{{ reminderBanner.title }}</text>
				<text class="text-white text-bold text-xl margin-top-xs">{{ reminderBanner.subtitle }}</text>
				<view class="margin-top-sm">
					<text class="bg-white round text-sm" style="padding: 8rpx 24rpx; color: #666;">{{ reminderBanner.btnText }}</text>
				</view>
			</view>
		</view>
		
		<view class="cu-list grid col-4 bg-white radius margin-top-sm" style="padding: 20px;">
			<view class="flex" style="flex-direction: column;" v-for="(item, index) in assetList" :key="index" @click="handleJump(item.link)">
				<text class="text-xxl text-black" style="font-weight: bold;">{{ item.count }}</text>
				<text class="text-black">{{ item.label }}</text>
			</view>
		</view>
		
		<view class="cu-list grid col-4 bg-white radius padding-tb-sm no-border">
			<view class="cu-item flex flex-direction align-center justify-center" 
				v-for="(item, index) in serviceList" :key="index"
				:class="{'margin-bottom': index < 4}"
				@click="handleJump(item.link)">
				
				<view style="position: relative;">
					<image :src="item.icon" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
				</view>
				<text class="text-sm margin-top-sm text-black">{{ item.text }}</text>
			</view>
		</view>
		
		<view class="bg-white radius margin-top-sm j" style="padding: 10px;">
			<view class="flex justify-between padding-bottom-sm align-center">
				<view class="flex align-center">
					<image style="height: 30px; width: 30px;" :src="assistantInfo.avatarUrl" mode="widthFix" class="round bg-white"></image>
					<text class="flex" style="margin-left: 5rpx;">{{ assistantInfo.name }}</text>
				</view>
				<view class="cu-btn xl round" style="background-color: #FFECE4; color: #FF6B45; font-weight: bold;" @click="handleJump(assistantInfo.link)">
					{{ assistantInfo.btnText }}
				</view>
			</view>
			<view class="radius" style="background-color: #F1F3F7; padding: 8px 16px;">
				<text class="text-sm text-black" style="line-height: 1.5;">{{ assistantInfo.greeting }}</text>
			</view>
		</view>
		
	</view>
</template>

<script>
	import PersonSetting from '@/components/PersonSetting/personalSetting.vue'
	
	export default {
		components: {
			PersonSetting
		},
		data() {
			return {
				// --- 1. 系统/页面状态 ---
				statusBarHeight: 0,
				sysWidth: 0,
				show: false, 

				// --- 2. 视图渲染数据提取 ---
				
				// 用户基础信息 (新增 link)
				userInfo: {
					avatarUrl: 'https://img02.hua.com/wxmp/hua/def_user_header.png',
					loginText: '登录/注册>'
				},
				
				// 订单面板数据 (新增外部及内部的 link)
				orderInfo: {
					title: '我的订单',
					viewAllText: '全部订单 >',
					link: '#', 
					statusList: [
						{ icon: 'https://img02.hua.com/m/2021_img/myinfo_pendingpay_vip.png', text: '待付款', link: '#' },
						{ icon: 'https://img02.hua.com/m/2021_img/myinfo_distribution_vip.png', text: '进行中', link: '#' },
						{ icon: 'https://img02.hua.com/m/2021_img/myinfo_evaluation_vip.png', text: '评价有礼', link: '#' }
					]
				},
				
				// 纪念日 Banner 配置 (将原来的 goToTarget 路径转移到 link 字段)
				reminderBanner: {
					bgUrl: 'https://img02.hua.com/m/images/remind_bg.png',
					title: '生日，纪念日',
					subtitle: '重要日子老记不住怎么办？',
					btnText: '点击添加第一个重要的日子！',
					link: '/pages/index/information' 
				},
				
				// 资产统计列表 (新增 link)
				assetList: [
					{ count: '0', label: '积分', link: '#' },
					{ count: '0', label: '优惠券', link: '#' }, 
					{ count: '0', label: '收藏', link: '#' },
					{ count: '0', label: '足迹', link: '#' }
				],
				
				// 常用服务配置 (新增 link)
				serviceList: [
					{ icon: 'https://img02.hua.com/m/2021_img/icon_address.png', text: '地址管理', link: '#' },
					{ icon: 'https://img02.hua.com/m/2021_img/icon_balance.png', text: '余额/充值', link: '#' },
					{ icon: 'https://img02.hua.com/m/2021_img/icon_gifcard.png', text: '礼品卡', link: '#' },
					{ icon: 'https://img02.hua.com/m/2021_img/icon_service.png', text: '客服与帮助', link: '#' },
					{ icon: 'https://img02.hua.com/m/2021_img/icon_about.png', text: '关于花礼', link: '#' },
					{ icon: 'https://img02.hua.com/m/2021_img/icon_setting.png', text: '设置', link: '#' }
				],
				
				// 专属助理名片 (新增 link)
				assistantInfo: {
					avatarUrl: 'https://img02.hua.com/chanpintupian/2022qiyeweixin/wxmp-touxiang.png',
					name: '喜棠@花礼网',
					btnText: '加我微信',
					greeting: 'Hi~我是您的专属助理，帮您跟踪订单，有需求时，1对1帮您走绿色通道处理',
					link: '#' 
				}
			}
		},
		onLoad() {
			this.getStatusBarHeight();
			this.getSysWidth();
		},
		onPullDownRefresh() {
			console.log('触发了下拉刷新！');
			setTimeout(() => {
				uni.stopPullDownRefresh();
			}, 1500);
		},
		methods: {
			getStatusBarHeight() {
				const systemInfo = uni.getSystemInfoSync();
				this.statusBarHeight = systemInfo.statusBarHeight;
			},
			getSysWidth() {
				const systemInfo = uni.getSystemInfoSync();
				this.sysWidth = systemInfo.windowWidth;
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

			goBack() {
				uni.navigateBack({
					delta: 1 
				})
			},

			// --- 设置侧边栏弹窗 ---
			open() {
			},
			close() {
				this.show = false
			},
			handleUpdateAvatar(url) {
				this.userInfo.avatarUrl = url;
			}
		}
	}
</script>

<style>
	.all {
		background: linear-gradient(to bottom right, #dfe4ef, white);
	}

	.custom-navbar-bottom {
		position: fixed;
		bottom: 0;
		left: 0;
		width: 100%;
		background-color: #F7F9FA;
		z-index: 999;
	}

	.text-container {
		position: absolute;
		left: 40rpx;
		top: 50%;
		transform: translateY(-50%);
		color: #333;
		pointer-events: none;
	}

	.text-bold {
		font-weight: bold;
	}

	.text-lg {
		font-size: 32rpx;
	}

	.text-sm {
		font-size: 24rpx;
		color: #666;
	}
</style>