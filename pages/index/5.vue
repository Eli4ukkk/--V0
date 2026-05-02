<template>
	<view style="padding: 10px;">

		<!-- 可以加参数 userInfo (Object) 详细看组件5/LogAndReg-->
		<LogAndReg :userInfo="userInfo"></LogAndReg>

		<Order :orderInfo="orderInfo"></Order>

		<Adv :reminderBanner="reminderBanner"></Adv>

		<CollectionAndBtn :assetList="assetList" :serviceList="serviceList">
		</CollectionAndBtn>

		<Assistant :assistantInfo="assistantInfo"></Assistant>

	</view>
</template>

<script>
	import LogAndReg from '@/components/5/LogAndReg.vue'
	import Order from '@/components/5/Order.vue'
	import Adv from '@/components/5/Adv.vue'
	import CollectionAndBtn from '../../components/5/CollectionAndBtn.vue'
	import Assistant from '@/components/5/Assistant.vue'

	export default {
		components: {
			LogAndReg,
			Order,
			Adv,
			CollectionAndBtn,
			Assistant
		},

		onLoad() {
			this.getMineData();
		},

		data() {
			return {
				// 用户基础信息
				userInfo: {
					// avatarUrl: 'https://img02.hua.com/wxmp/hua/def_user_header.png',
					// loginText: '登录/注册>'
				},

				// 订单面板数据
				orderInfo: {
					title: '我的订单',
					viewAllText: '全部订单 >',
					link: '#',
					statusList: [{
							icon: 'https://img02.hua.com/m/2021_img/myinfo_pendingpay_vip.png',
							text: '待付款',
							link: '#'
						},
						{
							icon: 'https://img02.hua.com/m/2021_img/myinfo_distribution_vip.png',
							text: '进行中',
							link: '#'
						},
						{
							icon: 'https://img02.hua.com/m/2021_img/myinfo_evaluation_vip.png',
							text: '评价有礼',
							link: '#'
						}
					]
				},

				// 纪念日 Banner 配置
				reminderBanner: {
					bgUrl: 'https://img02.hua.com/m/images/remind_bg.png',
					title: '生日，纪念日',
					subtitle: '重要日子老记不住怎么办？',
					btnText: '点击添加第一个重要的日子！',
					link: '/pages/index/information'
				},

				// 资产统计列表 
				assetList: [{
						count: '0',
						label: '积分',
						link: '#'
					},
					{
						count: '0',
						label: '优惠券',
						link: '#'
					},
					{
						count: '0',
						label: '收藏',
						link: '#'
					},
					{
						count: '0',
						label: '足迹',
						link: '#'
					}
				],

				// 常用服务配置
				serviceList: [{
						icon: 'https://img02.hua.com/m/2021_img/icon_address.png',
						text: '地址管理',
						link: '#'
					},
					{
						icon: 'https://img02.hua.com/m/2021_img/icon_balance.png',
						text: '余额/充值',
						link: '#'
					},
					{
						icon: 'https://img02.hua.com/m/2021_img/icon_gifcard.png',
						text: '礼品卡',
						link: '#'
					},
					{
						icon: 'https://img02.hua.com/m/2021_img/icon_service.png',
						text: '客服与帮助',
						link: '#'
					},
					{
						icon: 'https://img02.hua.com/m/2021_img/icon_about.png',
						text: '关于花礼',
						link: '#'
					},
					{
						icon: 'https://img02.hua.com/m/2021_img/icon_setting.png',
						text: '设置',
						link: '#'
					}
				],

				// 专属助理名片
				assistantInfo: {
					avatarUrl: 'https://img02.hua.com/chanpintupian/2022qiyeweixin/wxmp-touxiang.png',
					name: '喜棠@花礼网',
					btnText: '加我微信',
					greeting: 'Hi~我是您的专属助理，帮您跟踪订单，有需求时，1对1帮您走绿色通道处理',
					link: '#'
				}
			}
		},
		methods: {
			getMineData() {
				uni.request({
					url: 'http://fastudy.cc/api/mine/index',
					method: 'GET',
					success: (res) => {
						if (res.data && res.data.code === 1) {
							const d = res.data.data;

							// 直接解构赋值，数据结构 100% 对齐
							this.userInfo = d.userInfo;
							this.orderInfo = d.orderInfo;
							this.reminderBanner = d.reminderBanner;
							this.assetList = d.assetList;
							this.serviceList = d.serviceList;
							this.assistantInfo = d.assistantInfo;
						}
					},
					fail: (err) => {
						console.log('我的页面接口请求失败', err);
					}
				});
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