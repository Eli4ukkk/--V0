<template>
	<view>
		<swiper v-if="validCarousel.length > 0" :indicator-dots="true" :circular="true" :autoplay="true"
			:interval="3000" :duration="1000">
			<swiper-item v-for="(item, index) in validCarousel" :key="index" class="flex justify-center"
				@click="handleJump(item.link)">
				<image class="radius" :src="item.image" mode="widthFix" style="width: 100%; height: 100px;"></image>
			</swiper-item>
		</swiper>

		<view class="company-info flex justify-between margin-top-sm" v-if="bottomInfo && bottomInfo.length > 0">
			
			<view class="flex" v-for="(item, index) in bottomInfo" :key="index" @click="handleJump(item.jump_link)">
				<image :src="item.image" style="width: 15px; height: 15px;"></image>
				
				<text class="text-sm" v-if="item.display_type === 1">{{ item.content_total }}</text>
				
				<text class="text-sm" v-if="item.display_type === 2">
					{{ item.content_left }} 
					<text style="text-decoration: underline;">{{ likeNum }}</text>
					{{ item.content_right }}
				</text>
			</view>
			
		</view>
	</view>
</template>

<script>
	export default {
		name: 'CarouselBanner',
		props: {
			carouselList: {
				type: Array
			},
			bottomInfo: {
				type: Array // ⚠️ 注意这里：将 Object 改为 Array
			},
			likeNum: {
				type: Number
			}
		},
		computed: {
			validCarousel() {
				return this.carouselList.filter(item => item && item.image);
			}
		},
		methods: {
			handleJump(link) {
				if (link && link !== '#') uni.navigateTo({
					url: link
				});
			}
		}
	}
</script>