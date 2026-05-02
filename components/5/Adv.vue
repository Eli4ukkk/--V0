<template>
	<view v-if="isValid" class="margin-top-sm radius" style="position: relative; width: 100%; overflow: hidden;"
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
</template>

<script>
	export default {
		name: 'Adv',
		props: {
			reminderBanner: {
				type: Object
			}
		},
		computed: {
			isValid() {
				if(this.reminderBanner && 
				typeof(this.reminderBanner) === 'object'&&
				this.reminderBanner.bgUrl
				
				) {
					return true;
				}
				return false;
			} 
		},
		methods: {
			handleJump(link) {
				uni.navigateTo({
					url: link
				});
			},
		}
	}
</script>

<style>
</style>