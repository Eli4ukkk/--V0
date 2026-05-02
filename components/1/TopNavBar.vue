<template>
	<view class="bg-white" :style="{ position: 'fixed', top: 0, width: '100%', zIndex: 999 }">
		<view :style="{ height: statusBarHeight + 'px' }"></view>
		<view class="cu-bar bg-white">
			<view class="action" :class="info.left ? info.left.uicon : ''" style="font-size: 2em;"
				@click="handleJump(info.left ? info.left.link : '')"></view>

			<view class="content" v-if="info.center && info.center.url" @click="handleJump(info.center.link)">
				<image :src="info.center.url" mode="widthFix" style="width: 130px;"></image>
			</view>

			<view class="action" :class="info.right ? info.right.uicon : ''"
				@click="handleJump(info.right ? info.right.link : '')"></view>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'TopNavBar',
		props: {
			info: {
				type: Object,

			},
		},
		data() {
			return {
				statusBarHeight: 0
			};
		},
		created() {
			const res = uni.getSystemInfoSync();
			this.statusBarHeight = res.statusBarHeight;
		},
		methods: {
			handleJump(link) {
				if (link && link !== '#') {
					uni.navigateTo({
						url: link,
					});
				}
			}
		}
	}
</script>

<style scoped>
	.cu-bar {
		display: flex;
		position: relative;
		align-items: center;
		min-height: 100rpx;
		justify-content: space-between;
	}
</style>