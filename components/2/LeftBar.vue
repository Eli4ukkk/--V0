<template>
	<scroll-view scroll-y="true" class="bg-white" style="height: 100%; width: 180rpx; flex-shrink: 0;">
		<view v-if="item.text" class="right-bar" v-for="(item, index) in leftMenu" :key="index"
			:class="{ 'active': curIndex === index }" @click="handleMenuClick(index, item.link)">
			<text>{{ item.text }}</text>
		</view>
	</scroll-view>
</template>

<script>
	export default {
		name: 'LeftBar',
		props: {
			leftMenu: {
				type: Array,
				default: () => []
			}
		},
		data() {
			return {
				curIndex: 0,
			}
		},
		methods: {
			handleMenuClick(index, link) {
				this.curIndex = index;
				this.$emit('update-index', index);
				this.handleJump(link);
			},
			handleJump(link) {
				if (!link || link === '#') {
					return;
				}

				uni.navigateTo({
					url: link,
				});
			},
		}
	}
</script>

<style>
	.right-bar {
		text-align: center;
		color: black;
		padding: 30rpx 0;
		border-left: 6rpx solid transparent;
	}

	.right-bar.active {
		color: #FF734C;
		font-weight: bold;
		border-left: 6rpx solid #FF734C;
	}
</style>