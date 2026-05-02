<template>
	<view>
		<view class="flex align-center justify-center" style="height: 300px; width: 100%; flex-direction: column;">
			<image :src="pageConfig.empty.imageUrl" mode="widthFix" style="width: 50%;"></image>
			<text class="text-black" style="letter-spacing: 5rpx; margin-top: 50rpx;">{{ pageConfig.empty.tips }}</text>
			<view class="margin-top-sm cu-btn round lg text-white text-xl"
				style="background-color: #FF734C; padding: 0px 50rpx;">
				{{ pageConfig.empty.loginBtnText }}
			</view>
		</view>

		<view class="margin-top-sm padding" style="width: 100%;">
			<view class="flex">
				<text class="text-xl margin-bottom-sm">{{ pageConfig.empty.recommendTitle }}</text>
			</view>
			<view class="flex align-start">
				<view class="flex-sub margin-right-sm">
					<view class="pic bg-white margin-bottom-sm" style="border-radius: 10px; overflow: hidden;"
						v-for="(item, index) in recommendLeft" :key="index" @click="$emit('jump', item.link)">
						<image v-if="item.url" style="width: 100%; display: block;" :src="item.url" mode="widthFix">
						</image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">{{ item.title }}</text>
							<text class="text-price" style="color: black; font-weight: bold;">{{ item.price }}</text>
						</view>
					</view>
				</view>
				<view class="flex-sub">
					<view class="pic bg-white margin-bottom-sm" style="border-radius: 10px; overflow: hidden;"
						v-for="(item, index) in recommendRight" :key="index" @click="$emit('jump', item.link)">
						<image v-if="item.url" style="width: 100%; display: block;" :src="item.url" mode="widthFix">
						</image>
						<view class="padding-xs">
							<text class="margin-bottom-xs" style="display: block;">{{ item.title }}</text>
							<text class="text-price" style="color: black; font-weight: bold;">{{ item.price }}</text>
						</view>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		props: {
			pageConfig: Object,
			recommendLeft: Array,
			recommendRight: Array
		}
	}
</script>