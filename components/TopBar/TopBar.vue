<template>
	<view class="top-bar-box">
		<view class="top-bar-content" :style="{paddingTop: statusBarHeight + 'px'}">
			<slot></slot>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				statusBarHeight: 0
			}
		},
		mounted() {
			this.getStatusBarHeight();
		},
		methods: {
			getStatusBarHeight() {
				this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
			}
		}
	}
</script>

<style>
	.top-bar-box {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		z-index: 999;
		background-color: #FFFFFF;
	}
</style>