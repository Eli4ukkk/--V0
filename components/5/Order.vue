<template>
	<view v-if="isValid" class="margin-top-sm">
		<view  class="flex justify-between bg-white radius align-center" style="padding: 10px;" @click="handleJump(orderInfo.link)">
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
</template>

<script>
	export default {
		name: 'Order',
		props: {
			orderInfo: {
				type: Object
			},
		},
		computed: {
			isValid() {
				if (this.orderInfo && typeof this.orderInfo === 'object' && Object.keys(this.orderInfo).length > 0) {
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