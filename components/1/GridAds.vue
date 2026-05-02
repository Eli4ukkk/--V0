<template>
	<view class="margin-top-sm" v-if="gridAds">
		
		<u-row gutter="16" class="margin-bottom-sm">
			<u-col span="6" v-if="gridAds.topLeft && gridAds.topLeft.img" @click="handleJump(gridAds.topLeft.link)">
				<image :src="gridAds.topLeft.img" mode="widthFix" style="width: 100%; display: block; border-radius: 12rpx;"></image>
			</u-col>
			
			<u-col span="6">
				<view class="right-col-inner">
					<image v-if="gridAds.topRightUp && gridAds.topRightUp.img" :src="gridAds.topRightUp.img" mode="widthFix" style="width: 100%; display: block; margin-bottom: 12rpx; border-radius: 12rpx;" @click="handleJump(gridAds.topRightUp.link)"></image>
					
					<image v-if="gridAds.topRightDown && gridAds.topRightDown.img" :src="gridAds.topRightDown.img" mode="widthFix" style="width: 100%; display: block; border-radius: 12rpx;" @click="handleJump(gridAds.topRightDown.link)"></image>
				</view>
			</u-col>
		</u-row>

		<u-row gutter="0" class="no-gap">
			<u-col span="3" v-if="gridAds.bottom1 && gridAds.bottom1.img" @click="handleJump(gridAds.bottom1.link)">
				<image id="refImage" :src="gridAds.bottom1.img" mode="widthFix" style="width: 100%; display: block;" @load="onImageLoad"></image>
			</u-col>

			<u-col span="3" v-if="gridAds.bottom2 && gridAds.bottom2.img" @click="handleJump(gridAds.bottom2.link)">
				<image :src="gridAds.bottom2.img" mode="widthFix" style="width: 100%; display: block;"></image>
			</u-col>

			<u-col span="3" v-if="validCarousel.length > 0">
				<swiper :circular="true" :autoplay="true" :interval="3000" :duration="1000"
					:style="{ height: (hgt > 0 ? hgt : 100) + 'px'}" style="overflow: hidden;">
					<swiper-item v-for="(item, index) in validCarousel" :key="index" @click="handleJump(item.link)">
						<image :src="item.img" mode="aspectFill" style="width: 100%; height: 100%; display: block;"></image>
					</swiper-item>
				</swiper>
			</u-col>

			<u-col span="3" v-if="gridAds.bottom4 && gridAds.bottom4.img" @click="handleJump(gridAds.bottom4.link)">
				<image :src="gridAds.bottom4.img" mode="widthFix" style="width: 100%; display: block;"></image>
			</u-col>
		</u-row>
	</view>
</template>

<script>
	export default {
		name: 'GridAds',
		props: {
			gridAds: {
				type: Object,
				default: () => ({})
			}
		},
		data() {
			return {
				hgt: 0
			};
		},
		computed: {
			validCarousel() {
				// 防御性读取轮播图数组
				return (this.gridAds && this.gridAds.carouselList) ? this.gridAds.carouselList : [];
			}
		},
		methods: {
			onImageLoad() {
				this.$nextTick(() => {
					setTimeout(() => {
						const query = uni.createSelectorQuery().in(this);
						query.select('#refImage').boundingClientRect(data => {
							if (data && data.height) this.hgt = data.height;
						}).exec();
					}, 50);
				});
			},
			handleJump(link) {
				if (link && link !== '#') {
					uni.navigateTo({ url: link });
				}
			}
		}
	}
</script>

<style lang="scss" scoped>

</style>