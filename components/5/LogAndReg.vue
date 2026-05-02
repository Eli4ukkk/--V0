<template>
	<view class="" v-if="isValid">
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
	</view>
</template>

<script>
	import PersonSetting from '@/components/PersonSetting/personalSetting.vue'
	export default {
		components: {
			PersonSetting
			
		},
		name: 'LogAndReg',
		
		props: {
			userInfo: {
				type: Object,
			}
		},
		computed: {
			isValid() {
				if (this.userInfo && typeof this.userInfo === 'object' && Object.keys(this.userInfo).length > 0) {
					return true;
				}
				return false;
			}
		},
		data() {
			return {
				statusBarHeight: 0,
				sysWidth: 0,
				show: false
			}
		},
		mounted() {
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
			this.sysWidth = uni.getSystemInfoSync().windowWidth;
		},
		methods: {
			handleJump(link) {

				uni.navigateTo({
					url: link
				});
			}
		}
	}
</script>

<style>
</style>