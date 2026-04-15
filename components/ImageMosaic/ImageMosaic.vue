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
			// 接收图片数组 (支持纯字符串数组 或 对象数组)
			images: {
				type: Array,
				default: () => []
			},
			// 扩展参数：最大显示数量（防止传入 5 张时没有对应样式）
			maxCount: {
				type: Number,
				default: 4
			}
		},
		computed: {
			// 拦截处理，最多只渲染 maxCount 张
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

<style scoped>
	/* 基础容器使用 Grid 布局 */
	.mosaic-container {
		display: grid;
		gap: 10rpx; /* 图片之间的间距，可提取为 prop */
		width: 100%;
	}

	/* 所有图片基础样式 */
	.mosaic-img {
		width: 100%;
		height: 100%;
		border-radius: 12rpx; /* 圆角，可提取为 prop */
		background-color: #f5f5f5; /* 骨架占位色 */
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