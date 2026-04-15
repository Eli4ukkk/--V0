<template>
	<view class="page-container">

		<view class="custom-nav-box">
			<view :style="{ height: statusBarHeight + 'px' }"></view>
			<view class="cu-bar bg-white">
				<view class="action" click="goBack">
					<text class="cuIcon-back text-black" @click="back"></text>
				</view>
				<view class="content text-bold" @click="handleJump(pageConfig.navLink)">
					{{ pageConfig.navTitle }}
				</view>
			</view>
		</view>

		<view :style="{ height: 'calc(' + statusBarHeight + 'px + 100rpx)' }"></view>

		<view class="main-card">
			<view class="tabs flex">
				<view class="tab-item flex-sub" :class="left ? 'active' : 'inactive'" @click="left = true; handleJump(pageConfig.tabs.birthdayLink)">
					<text :class="left ? 'text-bold text-black' : 'text-gray'">{{ pageConfig.tabs.birthday }}</text>
				</view>
				<view class="tab-item flex-sub" :class="!left ? 'active' : 'inactive'" @click="left = false; handleJump(pageConfig.tabs.anniversaryLink)">
					<text :class="!left ? 'text-bold text-black' : 'text-gray'">{{ pageConfig.tabs.anniversary }}</text>
				</view>
			</view>

			<view class="form-content">
				
				<view class="form-item" v-if="!left">
					<view class="label">{{ pageConfig.form.name.label }}</view>
					<input class="input-box" :placeholder="pageConfig.form.name.placeholder" placeholder-class="placeholder-style" />
					<text class="text-orange" style="color: #FF5A1F; font-size: 28rpx;" @click="handleJump(pageConfig.form.name.link)">
						{{ pageConfig.form.name.actionText }}
					</text>
				</view>

				<view class="form-item">
					<view class="label">{{ pageConfig.form.personName.label }}</view>
					<input class="input-box" :placeholder="pageConfig.form.personName.placeholder" placeholder-class="placeholder-style" />
				</view>

				<view class="form-item" v-if="left">
					<view class="label">{{ pageConfig.form.gender.label }}</view>
					<radio-group class="radio-group">
						<label class="radio-label" v-for="(item, index) in pageConfig.form.gender.options" :key="index" :style="index > 0 ? 'margin-left: 40rpx;' : ''">
							<radio :value="item.value" color="#FF5A1F" style="transform:scale(0.8)" /><text>{{ item.text }}</text>
						</label>
					</radio-group>
				</view>

				<view class="form-item" @click="showDatePicker = true">
					<view class="label">{{ left ? pageConfig.form.date.birthdayLabel : pageConfig.form.date.anniversaryLabel }}</view>
					<view class="picker-value" :class="{'has-value': birthday}">{{ birthday || pageConfig.form.date.placeholder }}</view>
					<text class="cuIcon-right text-gray"></text>
				</view>

				<view class="form-item" @click="showReminderPicker = true">
					<view class="label">{{ pageConfig.form.reminder.label }}</view>
					<view class="picker-value" :class="{'has-value': selectedRemindersText !== pageConfig.form.reminder.placeholder}">
						{{ selectedRemindersText }}
					</view>
					<text class="cuIcon-right text-gray"></text>
				</view>

				<view class="form-item">
					<view class="label">{{ pageConfig.form.method.label }}</view>
					<view class="picker-value" :class="{'has-value': selectedMethodText !== pageConfig.form.method.placeholder}"
						@click="showMethodPicker = true">
						{{ selectedMethodText }}
					</view>
					<text class="cuIcon-right text-gray"></text>
				</view>

				<view class="form-item no-border" v-if="left">
					<view class="label">{{ pageConfig.form.remark.label }}</view>
					<textarea class="textarea-box" :placeholder="pageConfig.form.remark.placeholder" placeholder-class="placeholder-style"
						auto-height />
				</view>
			</view>
		</view>

		<view class="btn-box">
			<button class="save-btn" @click="handleJump(pageConfig.saveBtnLink)">{{ pageConfig.saveBtnText }}</button>
		</view>

		<u-popup :show="showDatePicker" @close="showDatePicker = false" mode="bottom" :round="20">
			<view class="custom-popup-container">
				<view class="popup-header date-header">
					<view class="header-left">
						<view class="type-tab" :class="{ 'active': isGregorian }" @click="isGregorian = true">{{ pageConfig.popups.date.tabs[0] }}</view>
						<view class="type-tab" :class="{ 'active': !isGregorian }" @click="isGregorian = false">{{ pageConfig.popups.date.tabs[1] }}</view>
					</view>
					<view class="header-right">
						<text class="year-text">{{ pageConfig.popups.date.yearText }}</text>
						<switch :checked="showYear" @change="showYear = $event.detail.value" color="#07C160"
							style="transform:scale(0.7); margin-top: -4rpx;"></switch>
						<view class="close-icon-box" @click="showDatePicker = false">
							<text class="cuIcon-close"></text>
						</view>
					</view>
				</view>

				<picker-view :value="pickerValue" @change="bindPickerChange" class="picker-view"
					indicator-style="height: 100rpx;">
					<picker-view-column v-if="showYear">
						<view class="picker-item" v-for="(item, index) in years" :key="index">{{item}}{{ pageConfig.popups.date.units[0] }}</view>
					</picker-view-column>
					<picker-view-column>
						<view class="picker-item" v-for="(item, index) in months" :key="index">{{item}}{{ pageConfig.popups.date.units[1] }}</view>
					</picker-view-column>
					<picker-view-column>
						<view class="picker-item" v-for="(item, index) in days" :key="index">{{item}}{{ pageConfig.popups.date.units[2] }}</view>
					</picker-view-column>
				</picker-view>

				<view class="popup-footer">
					<button class="confirm-btn" @click="confirmDate">{{ pageConfig.popups.date.confirmBtn }}</button>
				</view>
			</view>
		</u-popup>

		<u-popup :show="showReminderPicker" @close="showReminderPicker = false" mode="bottom" :round="20">
			<view class="custom-popup-container">
				<view class="popup-header">
					<view class="header-title">
						<text class="main-title">{{ pageConfig.popups.reminder.title }}</text>
						<text class="sub-title">{{ pageConfig.popups.reminder.subtitle }}</text>
					</view>
					<view class="close-icon-box" @click="showReminderPicker = false">
						<text class="cuIcon-close"></text>
					</view>
				</view>

				<view class="options-grid">
					<view class="option-btn" v-for="(item, index) in reminderOptions" :key="index"
						:class="{ 'active': item.checked, 'half-width': item.value !== 'none' }"
						@click="toggleReminderOption(index)">
						<text v-if="item.checked" class="cuIcon-roundcheckfill check-icon"></text>
						<text>{{ item.label }}</text>
					</view>
				</view>

				<view class="popup-footer">
					<button class="confirm-btn" @click="confirmReminderSelection">{{ pageConfig.popups.reminder.confirmBtn }}</button>
				</view>
			</view>
		</u-popup>

		<u-popup :show="showMethodPicker" @close="showMethodPicker = false" mode="bottom" :round="20">
			<view class="custom-popup-container">
				<view class="popup-header">
					<view class="header-title">
						<text class="main-title">{{ pageConfig.popups.method.title }}</text>
						<text class="sub-title">{{ pageConfig.popups.method.subtitle }}</text>
					</view>
					<view class="close-icon-box" @click="showMethodPicker = false">
						<text class="cuIcon-close"></text>
					</view>
				</view>

				<view class="options-list">
					<view class="method-btn" v-for="(item, index) in methodOptions" :key="index"
						:class="{ 'active': item.checked }" @click="toggleMethodOption(index)">
						<text v-if="item.checked" class="cuIcon-roundcheckfill check-icon"></text>
						<text>{{ item.label }}</text>
					</view>
				</view>

				<view class="tip-text">{{ pageConfig.popups.method.tip }}</view>

				<view class="popup-footer">
					<button class="confirm-btn" @click="confirmMethodSelection">{{ pageConfig.popups.method.confirmBtn }}</button>
				</view>
			</view>
		</u-popup>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				// --- 系统及页面基础状态 ---
				statusBarHeight: 0,
				left: true, // true 生日提醒，false 纪念日提醒

				// --- 静态页面文案配置中心 (补全 link) ---
				pageConfig: {
					navTitle: '生日纪念日提醒',
					navLink: '#', // 新增
					tabs: {
						birthday: '生日提醒',
						birthdayLink: '#', // 新增
						anniversary: '纪念日提醒',
						anniversaryLink: '#' // 新增
					},
					form: {
						name: { label: '名称', placeholder: '请输入纪念日名称', actionText: '选择', link: '#' }, // 新增 link
						personName: { label: '姓名', placeholder: '请输入姓名' },
						gender: {
							label: '性别',
							options: [
								{ value: 'man', text: '男' },
								{ value: 'woman', text: '女' }
							]
						},
						date: { birthdayLabel: '生日', anniversaryLabel: '纪念日', placeholder: '请选择日期' },
						reminder: { label: '提醒日期', placeholder: '请选择提醒日期' },
						method: { label: '提醒方式', placeholder: '请选择提醒方式' },
						remark: { label: '备注', placeholder: '预定餐厅，购买礼物等' }
					},
					saveBtnText: '保存',
					saveBtnLink: '#', // 新增
					popups: {
						date: { tabs: ['公历', '农历'], yearText: '年份', units: ['年', '月', '日'], confirmBtn: '确定' },
						reminder: { title: '提醒日期', subtitle: '支持多选', confirmBtn: '确定' },
						method: { title: '提醒方式', subtitle: '支持多选', tip: '如需更改手机或邮箱，请在账号和绑定更新', confirmBtn: '确定' }
					}
				},

				/* === 日期选择器状态 === */
				showDatePicker: false,
				isGregorian: true,
				showYear: true,
				years: [],
				months: [],
				days: [],
				pickerValue: [0, 0, 0],
				birthday: '',

				/* === 提醒日期状态 === */
				showReminderPicker: false,
				selectedRemindersText: '当天', 
				reminderOptions: [
					{ label: '当天', value: 'today', checked: true },
					{ label: '提前一天', value: '1day', checked: false },
					{ label: '提前三天', value: '3days', checked: false },
					{ label: '提前一周', value: '1week', checked: false },
					{ label: '不提醒', value: 'none', checked: false }
				],

				/* === 提醒方式状态 === */
				showMethodPicker: false,
				selectedMethodText: '请选择提醒方式', 
				methodOptions: [
					{ label: '短信提醒15359548667', value: 'sms', checked: false },
					{ label: '微信公众号提醒', value: 'wechat', checked: false }
				]
			}
		},
		onLoad() {
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
			this.selectedMethodText = this.pageConfig.form.method.placeholder;
			this.initDateData();
		},
		methods: {
			back() {
				uni.navigateBack();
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

			/* ================= 日期选择器方法 ================= */
			initDateData() {
				const date = new Date();
				for (let i = 1900; i <= date.getFullYear() + 10; i++) {
					this.years.push(i);
				}
				for (let i = 1; i <= 12; i++) {
					this.months.push(i < 10 ? '0' + i : i);
				}
				for (let i = 1; i <= 31; i++) {
					this.days.push(i < 10 ? '0' + i : i);
				}
				// 默认选中 2026年 4月 13日
				const defaultYearIndex = this.years.indexOf(2026) !== -1 ? this.years.indexOf(2026) : this.years.length - 11;
				this.pickerValue = [defaultYearIndex, 3, 12];
			},
			bindPickerChange(e) {
				const val = e.detail.value;
				this.pickerValue = val;
				let year = this.showYear ? this.years[val[0]] : new Date().getFullYear();
				let month = parseInt(this.months[val[1]]);
				let dayCount = new Date(year, month, 0).getDate();

				let newDays = [];
				for (let i = 1; i <= dayCount; i++) {
					newDays.push(i < 10 ? '0' + i : i);
				}
				this.days = newDays;
				if (val[2] >= dayCount) {
					this.$set(this.pickerValue, 2, dayCount - 1);
				}
			},
			confirmDate() {
				let year = this.showYear ? this.years[this.pickerValue[0]] + this.pageConfig.popups.date.units[0] : '';
				let month = this.months[this.pickerValue[1]] + this.pageConfig.popups.date.units[1];
				let day = this.days[this.pickerValue[2]] + this.pageConfig.popups.date.units[2];
				this.birthday = `${year}${month}${day}`;
				this.showDatePicker = false;
			},

			/* ================= 提醒日期方法 ================= */
			toggleReminderOption(index) {
				let currentItem = this.reminderOptions[index];
				if (currentItem.value === 'none') {
					if (!currentItem.checked) {
						this.reminderOptions.forEach(item => item.checked = false);
						currentItem.checked = true;
					} else {
						currentItem.checked = false;
					}
				} else {
					currentItem.checked = !currentItem.checked;
					if (currentItem.checked) {
						let noneOption = this.reminderOptions.find(item => item.value === 'none');
						if (noneOption) noneOption.checked = false;
					}
				}
			},
			confirmReminderSelection() {
				let selectedItems = this.reminderOptions.filter(item => item.checked);
				this.selectedRemindersText = selectedItems.length === 0 ? this.pageConfig.form.reminder.placeholder : selectedItems.map(item => item.label)
					.join(', ');
				this.showReminderPicker = false;
			},

			/* ================= 提醒方式方法 ================= */
			toggleMethodOption(index) {
				this.methodOptions[index].checked = !this.methodOptions[index].checked;
			},
			confirmMethodSelection() {
				let selectedItems = this.methodOptions.filter(item => item.checked);
				this.selectedMethodText = selectedItems.length === 0 ? this.pageConfig.form.method.placeholder : selectedItems.map(item => item.label)
					.join(', ');
				this.showMethodPicker = false;
			},

			goBack() {
				uni.navigateBack({
					delta: 1 
				})
			}
		}
	}
</script>

<style lang="scss">
    /* 样式部分保持原样 */
	.page-container {
		min-height: 100vh;
		background-color: #F1F2F6;
	}

	.fixed-header {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		z-index: 99;
	}

	.main-card {
		margin: 30rpx 25rpx;
		background-color: #FFFFFF;
		border-radius: 20rpx;
		overflow: hidden;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.05);
	}

	.tabs {
		height: 100rpx;
		line-height: 100rpx;
		text-align: center;
		background-color: #E6E6E6;
	}

	.tab-item {
		font-size: 32rpx;
		transition: all 0.3s;
	}

	.tab-item.active {
		background-color: #FFFFFF;
		border-radius: 20rpx 20rpx 0 0;
	}

	.tab-item.inactive {
		background-color: #E6E6E6;
	}

	.form-content {
		padding: 20rpx 40rpx;
	}

	.form-item {
		display: flex;
		align-items: center;
		padding: 35rpx 0;
		border-bottom: 1rpx solid #F5F5F5;

		.label {
			width: 160rpx;
			font-size: 30rpx;
			font-weight: bold;
			color: #333;
		}

		.input-box,
		.picker-value {
			flex: 1;
			font-size: 28rpx;
			color: #333;
		}

		.picker-value {
			color: #CCCCCC;

			&.has-value {
				color: #333333;
			}
		}

		.radio-group {
			flex: 1;
			display: flex;
			align-items: center;

			.radio-label {
				display: flex;
				align-items: center;
				font-size: 28rpx;
			}
		}

		.textarea-box {
			flex: 1;
			font-size: 28rpx;
			padding-top: 5rpx;
		}
	}

	.no-border {
		border-bottom: none !important;
	}

	.placeholder-style {
		color: #CCCCCC;
	}

	.btn-box {
		margin-top: 60rpx;
		padding: 0 40rpx;
		padding-bottom: 60rpx;
	}

	.save-btn {
		background-color: #FF5A1F;
		color: white;
		height: 90rpx;
		line-height: 90rpx;
		border-radius: 45rpx;
		font-size: 32rpx;
		border: none;

		&::after {
			border: none;
		}
	}

	.custom-popup-container {
		background-color: #FFFFFF;
		border-radius: 20rpx 20rpx 0 0;
		padding-bottom: env(safe-area-inset-bottom);

		.popup-header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			padding: 40rpx 40rpx 30rpx;

			.header-title {
				display: flex;
				align-items: baseline;

				.main-title {
					font-size: 34rpx;
					font-weight: bold;
					color: #333;
					margin-right: 20rpx;
				}

				.sub-title {
					font-size: 26rpx;
					color: #999;
				}
			}

			.close-icon-box {
				width: 44rpx;
				height: 44rpx;
				background-color: #EAEAEA;
				border-radius: 50%;
				display: flex;
				align-items: center; justify-content: center;

				.cuIcon-close {
					font-size: 24rpx;
					color: #FFFFFF;
				}
			}
		}

		.popup-footer {
			padding: 20rpx 40rpx 40rpx;

			.confirm-btn {
				background-color: #FF5A1F;
				color: #FFFFFF;
				border-radius: 45rpx;
				height: 90rpx;
				line-height: 90rpx;
				font-size: 32rpx;
				font-weight: bold;

				&::after {
					border: none;
				}
			}
		}
	}

	.date-header {
		padding-top: 30rpx !important;
		padding-bottom: 10rpx !important;
		border-bottom: 1rpx solid #F5F5F5;

		.header-left {
			display: flex;
			align-items: center;

			.type-tab {
				font-size: 32rpx;
				color: #999;
				margin-right: 40rpx;
				padding-bottom: 16rpx;
				position: relative;

				&.active {
					color: #333;
					font-weight: bold;

					&::after {
						content: '';
						position: absolute;
						bottom: 0;
						left: 10%;
						width: 80%;
						height: 4rpx;
						background-color: #FF5A1F;
						border-radius: 4rpx;
					}
				}
			}
		}

		.header-right {
			display: flex;
			align-items: center;

			.year-text {
				font-size: 28rpx;
				color: #666;
				margin-right: 5rpx;
			}

			.close-icon-box {
				background-color: #E5E5E5;
				margin-left: 20rpx;
			}
		}
	}

	.picker-view {
		width: 100%;
		height: 400rpx;
		margin-top: 20rpx;

		.picker-item {
			line-height: 100rpx;
			text-align: center;
			font-size: 32rpx;
			color: #333;
		}
	}

	.options-grid {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		padding: 0 40rpx 20rpx;

		.option-btn {
			height: 80rpx;
			border-radius: 40rpx;
			background-color: #F6F7F9;
			color: #333;
			font-size: 28rpx;
			display: flex;
			align-items: center;
			justify-content: center;
			margin-bottom: 24rpx;
			transition: all 0.2s;

			&.half-width {
				width: 47%;
			}

			&:not(.half-width) {
				width: 47%;
			}

			&.active {
				background-color: #FEF0EA;
				color: #FF5A1F;
				font-weight: bold;
			}

			.check-icon {
				margin-right: 10rpx;
				font-size: 32rpx;
				color: #FF5A1F;
			}
		}
	}

	.options-list {
		padding: 0 40rpx;

		.method-btn {
			width: 100%;
			height: 90rpx;
			border-radius: 45rpx;
			background-color: #F6F7F9;
			color: #333;
			font-size: 28rpx;
			display: flex;
			align-items: center;
			justify-content: center;
			margin-bottom: 24rpx;
			transition: all 0.2s;

			&.active {
				background-color: #FEF0EA;
				color: #FF5A1F;
				font-weight: bold;
			}

			.check-icon {
				margin-right: 12rpx;
				font-size: 32rpx;
				color: #FF5A1F;
			}
		}
	}

	.tip-text {
		text-align: center;
		font-size: 24rpx;
		color: #B2B2B2;
		margin-top: 10rpx;
		margin-bottom: 20rpx;
	}

	.custom-nav-box {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		z-index: 999;
		background-color: #FFFFFF;
	}
</style>