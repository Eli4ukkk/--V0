<template>
	<view class="page-bg component-overlay">

		<view class="bg-white" :style="{ paddingTop: statusBarHeight + 'px' }"></view>
		<view class="cu-bar bg-white">
			<view class="action cuIcon-back" @click="$emit('closing')"></view>
			<view class="content text-bold" @click="handleJump(pageConfig.navLink)">{{ pageConfig.navTitle }}</view>
		</view>

		<view class="flex flex-direction align-center bg-white padding-tb-xl"
			@click="changeAvatar(); handleJump(pageConfig.avatarLink)">
			<image class="round" :src="currentAvatar" mode="aspectFill" style="width: 140rpx; height: 140rpx;"></image>
			<view class="text-gray text-sm margin-top-sm" style="letter-spacing: 2rpx;">{{ pageConfig.avatarHint }}
			</view>
		</view>

		<view class="margin-top-sm bg-white">

			<view v-for="(item, index) in pageConfig.menuList" :key="item.id"
				class="flex justify-between align-center padding" :class="{ 'solid-bottom': item.hasBottomBorder }"
				@click="openPopup(item.action); handleJump(item.link)">
				<view class="text-black text-df text-bold">{{ item.label }}</view>
				<view class="flex align-center">
					<text class="margin-right-xs"
						:class="userInfo[item.valueKey] === item.emptyText ? 'text-orange' : 'text-black'">
						{{ userInfo[item.valueKey] }}
					</text>
					<text class="cuIcon-right text-gray"></text>
				</view>
			</view>

			<u-popup :show="popupState.show_name" @close="close" mode="right">
				<view :style="{width: sysWidth + 'px', height: '100vh', backgroundColor: '#fff'}">
					<view :style="{ paddingTop: statusBarHeight + 'px' }"></view>
					<view class="cu-bar">
						<view class="action cuIcon-back" @click="popupState.show_name = false"></view>
						<view class="content">{{ pageConfig.popups.name.title }}</view>
					</view>
					<view class="padding margin-top-sm">
						<input maxlength="12" v-model="formModels.name" class="solid-bottom text-df" type="text"
							:placeholder="pageConfig.popups.name.placeholder"
							style="height: 90rpx; line-height: 90rpx; padding: 0 10rpx;" />
						<view class="margin-top-sm flex justify-between text-gray text-sm padding-lr-xs">
							<text>{{ pageConfig.popups.name.tips }}</text>
							<text>{{ num }}/12</text>
						</view>
						<view class="margin-top-xl">
							<u-button @click="confirmName(); handleJump(pageConfig.popups.name.btnLink)"
								color="linear-gradient(to right, #FF724B, #FF3D12)" shape="circle"
								:text="pageConfig.popups.name.btnText"></u-button>
						</view>
					</view>
				</view>
			</u-popup>

			<u-popup :show="popupState.show_phone" @close="close" mode="right">
				<view :style="{width: sysWidth + 'px', height: '100vh', backgroundColor: '#fff'}">
					<view :style="{ paddingTop: statusBarHeight + 'px' }"></view>
					<view class="cu-bar">
						<view class="action cuIcon-back" @click="popupState.show_phone = false"></view>
						<view class="content">{{ pageConfig.popups.phone.title }}</view>
					</view>
				</view>
			</u-popup>

			<u-popup :show="popupState.show_email" @close="close" mode="right">
				<view :style="{width: sysWidth + 'px', height: '100vh', backgroundColor: '#fff'}">
					<view :style="{ paddingTop: statusBarHeight + 'px' }"></view>
					<view class="cu-bar">
						<view class="action cuIcon-back" @click="popupState.show_email = false"></view>
						<view class="content">{{ pageConfig.popups.email.title }}</view>
					</view>
					<view class="padding">
						<view class="margin-top">
							<view class="text-black text-df margin-bottom-sm">{{ pageConfig.popups.email.fieldEmail }}
							</view>
							<view class="solid-bottom">
								<input type="text" :placeholder="pageConfig.popups.email.placeholderEmail"
									placeholder-class="text-gray"
									style="font-size: 28rpx; height: 80rpx; line-height: 80rpx;" />
							</view>
						</view>
						<view class="margin-top-lg">
							<view class="text-black text-df margin-bottom-sm">{{ pageConfig.popups.email.fieldCode }}
							</view>
							<view class="flex align-center justify-between solid-bottom">
								<input class="flex-sub" type="text"
									:placeholder="pageConfig.popups.email.placeholderCode" placeholder-class="text-gray"
									style="font-size: 28rpx; height: 80rpx; line-height: 80rpx;" />
								<text
									style="color: #FF5E3A; font-size: 28rpx;">{{ pageConfig.popups.email.codeBtn }}</text>
							</view>
						</view>
						<view class="margin-top-xl padding-top">
							<u-button @click="handleJump(pageConfig.popups.email.nextBtnLink)" color="#FF5E3A"
								shape="circle" :text="pageConfig.popups.email.nextBtn"></u-button>
						</view>
					</view>
				</view>
			</u-popup>

			<u-popup :show="popupState.show_sex" mode="center" round="10"
				:overlayStyle="{backgroundColor: 'rgba(0,0,0,0)'}" @close="popupState.show_sex = false">
				<view
					style="width: 450rpx; background-color: #fff; border-radius: 20rpx; overflow: hidden; box-shadow: 0 0 30rpx rgba(0,0,0,0.15);">
					<view v-for="(item, index) in pageConfig.popups.sex.options" :key="index"
						class="text-center text-lg text-black" :class="{'solid-bottom': index === 0}"
						style="height: 110rpx; line-height: 110rpx;" @click="selectSex(item)">
						{{ item }}
					</view>
				</view>
			</u-popup>

			<u-datetime-picker :show="popupState.show_birthday" v-model="currentDate" mode="date"
				:title="pageConfig.popups.birthday.title" confirmColor="#FF5E3A" :minDate="minDate" :maxDate="maxDate"
				@confirm="confirmBirthday" @cancel="popupState.show_birthday = false"
				@close="popupState.show_birthday = false">
			</u-datetime-picker>

		</view>
	</view>
</template>

<script>
	export default {
		name: 'PersonalSetting',
		props: {
			currentAvatar: {
				type: String,
				default: ''
			}
		},
		data() {
			return {
				statusBarHeight: 0,
				sysWidth: null,
				
				pageConfig: {
					navTitle: '个人资料',
					navLink: '#',
					avatarHint: '点击修改头像',
					avatarLink: '#',
					menuList: [{
							id: 'name',
							label: '姓名',
							valueKey: 'username',
							emptyText: '请填写',
							action: 'show_name',
							hasBottomBorder: true,
							link: '#'
						},
						{
							id: 'phone',
							label: '手机',
							valueKey: 'phonenumber',
							emptyText: '',
							action: 'show_phone',
							hasBottomBorder: true,
							link: '#'
						},
						{
							id: 'email',
							label: '邮箱',
							valueKey: 'email',
							emptyText: '请绑定',
							action: 'show_email',
							hasBottomBorder: true,
							link: '#'
						},
						{
							id: 'sex',
							label: '性别',
							valueKey: 'sex',
							emptyText: '请选择',
							action: 'show_sex',
							hasBottomBorder: true,
							link: '#'
						},
						{
							id: 'birthday',
							label: '生日',
							valueKey: 'birthday',
							emptyText: '请选择',
							action: 'show_birthday',
							hasBottomBorder: false,
							link: '#'
						}
					],
					popups: {
						name: {
							title: '修改姓名',
							placeholder: '请填写你的姓名',
							tips: '2-12个字符，可由中英文，数字，"-"，"_" 组成',
							btnText: '确定',
							btnLink: '#'
						},
						phone: {
							title: '账号验证'
						},
						email: {
							title: '绑定新邮箱',
							fieldEmail: '邮箱',
							placeholderEmail: '请输入邮箱',
							fieldCode: '验证码',
							placeholderCode: '请输入验证码',
							codeBtn: '获取验证码',
							nextBtn: '下一步',
							nextBtnLink: '#'
						},
						sex: {
							options: ['男', '女']
						},
						birthday: {
							title: '选择生日'
						}
					}
				},

				userInfo: {
					username: '请填写',
					phonenumber: '15359548667',
					email: '请绑定',
					sex: '请选择',
					birthday: '1988-01-01',
				},

				popupState: {
					show_name: false,
					show_phone: false,
					show_email: false,
					show_sex: false,
					show_birthday: false,
				},

				formModels: {
					name: ''
				},
				num: 0,

				currentDate: Number(new Date('1988-01-01')),
				minDate: new Date('1900-01-01').getTime(),
				maxDate: Number(new Date()),
			}
		},

		mounted() {
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
			this.getSysWidth();
		},

		watch: {
			'formModels.name'(newVal) {
				this.num = newVal ? newVal.length : 0;
			},
			'popupState.show_name'(newVal) {
				const emptyText = this.pageConfig.menuList.find(item => item.id === 'name').emptyText;
				if (newVal && this.userInfo.username !== emptyText) {
					this.formModels.name = this.userInfo.username;
				} else if (newVal) {
					this.formModels.name = '';
				}
			}
		},

		methods: {
			getSysWidth() {
				const systemInfo = uni.getSystemInfoSync();
				this.sysWidth = systemInfo.windowWidth;
			},

			handleJump(link) {

				if (!link || link === '#') {
					return;
				}
				
				uni.navigateTo({
					url: link,
				});
			},

			openPopup(actionKey) {
				this.popupState[actionKey] = true;
			},
			confirmName() {
				this.userInfo.username = this.formModels.name;
				this.popupState.show_name = false;
			},
			changeAvatar() {
				uni.chooseImage({
					count: 1,
					success: (res) => {
						this.$emit('updateAvatar', res.tempFilePaths[0]);
					}
				});
			},
			selectSex(gender) {
				this.userInfo.sex = gender;
				this.popupState.show_sex = false;
			},
			confirmBirthday(e) {
				const date = new Date(e.value);
				const year = date.getFullYear();
				const month = String(date.getMonth() + 1).padStart(2, '0');
				const day = String(date.getDate()).padStart(2, '0');

				this.userInfo.birthday = `${year}-${month}-${day}`;
				this.popupState.show_birthday = false;
			},
			close() {}
		}
	}
</script>

<style>
	.component-overlay {
		position: fixed;
		top: 0;
		left: 0;
		width: 100vw;
		height: 100vh;
		z-index: 999;
		overflow-y: auto;
	}
	.page-bg {
		background-color: #F8F8F8;
	}
	.text-orange {
		color: #FF5E3A;
	}
</style>