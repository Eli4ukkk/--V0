<template>
	<view class="">
		<TopBar></TopBar>
	</view>
</template>

<script>
	import ImageMosaic from '@/components/ImageMosaic/ImageMosaic.vue';
	import TopCarousel from '@/components/3/TopCarousel.vue';
	import LeftBar from '@/components/2/LeftBar.vue';
	import RightContent from '@/components/2/RightContent.vue';
	import TopBar from '@/components/4/TopBar.vue';
	
	export default {
		name: 'Test',
		components: {
			ImageMosaic,
			TopCarousel,
			LeftBar,
			RightContent,
			TopBar
		},
		data() {
			return {
				
			}
		},
		onLoad() {
			
		}
	}
</script>

<style>
</style>