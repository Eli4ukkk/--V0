<template>
	<view class="top-bar-box">
		<view class="top-bar-content" :style="{paddingTop: statusBarHeight + 'px'}">
			<slot></slot>
		</view>
	</view>
</template>

<script>
	export default {
		data() { return { statusBarHeight: 0 } },
		mounted() { this.getStatusBarHeight(); },
		methods: {
			getStatusBarHeight() {
				this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
			}
		}
	}
</script>

<style>
.top-bar-box {
	position: fixed; /* 核心：固定定位 */
	top: 0;
	left: 0;
	width: 100%;
	z-index: 999; /* 确保在最上层 */
	background-color: #FFFFFF; /* 必须有背景色，否则滚动时内容会透出来 */
}
</style>