<template>
	<view v-if="isValid" class="bg-white radius margin-top-sm j" style="padding: 10px;">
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
</template>

<script>
	export default {
		name: 'Assistant',
		props: {
			assistantInfo: {
				type: Object
			},
		},
		computed: {
			isValid() {
				if(this.assistantInfo) {
					return true;
				}
				return false;
			}
		},
		methods: {
			
		}
	}
</script>

<style>
</style>