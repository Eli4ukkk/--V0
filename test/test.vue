<template>
	<view class="">
		<image-mosaic :images="imgList" :max-count="4" />
	</view>
</template>

<script>
	import ImageMosaic from '@/components/ImageMosaic/ImageMosaic.vue';
	export default {
		name: 'Test',
		components: {
			ImageMosaic
		},
		data() {
			return {
				imgList: [
					'https://img.zcool.cn/community/01e5c55c8b9a86ac725794d0e7d1.jpg@1280w_1l_2o_100sh.jpg',
					'https://img.zcool.cn/community/01e5c55c8b9a86ac725794d0e7d1.jpg@1280w_1l_2o_100sh.jpg',
					'https://img.zcool.cn/community/01e5c55c8b9a86ac725794d0e7d1.jpg@1280w_1l_2o_100sh.jpg',
					'https://img.zcool.cn/community/01e5c55c8b9a86ac725794d0e7d1.jpg@1280w_1l_2o_100sh.jpg',
					'https://img.zcool.cn/community/01e5c55c8b9a86ac725794d0e7d1.jpg@1280w_1l_2o_100sh.jpg'
				]
			}
		}
	}
</script>

<style>
</style>