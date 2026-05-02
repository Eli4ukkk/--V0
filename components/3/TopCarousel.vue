<template>
	<view class="flex margin-top-sm" style="width: 100%; height: 100px; overflow-x: auto;">
		<view class="flex" style="padding: 10rpx; height: 100%; flex-shrink: 0;" v-for="(item, index) in headerImages"
			:key="index">
			<image v-if="item.url" class="" :src="item.url" mode="aspectFit" style="height: 80px; width: 100px;">
			</image>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'TopCarousel',
		props: {
			headerImages: {
				type: Array,
				default: () => []
			}
		},
		data() {
			return {

			}
		}
	}
</script>

<style>
</style>