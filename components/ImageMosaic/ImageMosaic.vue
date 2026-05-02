<template>
	<view class="mosaic-container" :class="'grid-' + displayImages.length">
		<image 
			v-for="(img, index) in displayImages" 
			:key="index" 
			:src="img.url || img" 
			mode="widthFix"
			class="mosaic-img"
			@click="GoTo(item.link)"
		></image>
	</view>
</template>

<script>
	export default {
		name: 'ImageMosaic',
		props: {
			images: {
				type: Array,
				default: () => []
			},
			maxCount: {
				type: Number,
				default: 4
			}
		},
		computed: {
			displayImages() {
				return this.images.slice(0, this.maxCount);
			}
		},
		methods: {
			GoTo(link) {
				 uni.navigateTo({
					url: 'link'
				})
			}
		}
	}
</script>

<style>
	.mosaic-container {
		display: grid;
		gap: 10rpx;
		width: 100%;
	}

	.mosaic-img {
		width: 100%;
		height: 100%;
		border-radius: 12rpx;
		background-color: #f5f5f5;
	}

	/* 1张图：占满单行，设置固定高度或自适应 */
	.grid-1 {
		grid-template-columns: 1fr;
	}

	/* 2张图：左右各一半 */
	.grid-2 {
		grid-template-columns: 1fr 1fr;

	}

	/* 3张图：左边1张占满高度，右边2张上下平分 */
	.grid-3 {
		grid-template-columns: 1fr 1fr;
		grid-template-rows: 1fr 1fr;

	}
	.grid-3 .mosaic-img:nth-child(1) {
		grid-row: 1/3;
	}

	/* 4张图：2x2 均分网格 */
	.grid-4 {
		grid-template-columns: 1fr 1fr;
		grid-template-rows: 1fr 1fr;

	}
</style>