<template>
	<scroll-view scroll-y="true" class="padding-sm"
		style="height: 100%; width: 100%; display: block; box-sizing: border-box;">

		<view class="head" v-if="Head && Head[curIndex]" @click="$emit('nav', Head[curIndex].link)">
			<image :src="Head[curIndex].image" mode="widthFix" style="width: 100%; border-radius: 15rpx;"
				class="margin-bottom-sm"></image>
		</view>

		<view class="body bg-white" style="border-radius: 15rpx; width: 100%;" v-if="Body && Body[curIndex]">
			<view v-for="(item, index) in Body[curIndex]" :key="index"
				style="width: 100%; padding: 10rpx; box-sizing: border-box;">

				<view class="flex justify-between align-center" style="padding: 0 10rpx; color: black;">
					<text style="font-weight: bold;">{{item.title.left}}</text>
					<text v-if="item.title.right" class="cuIcon-upstage text-sm"
						style="color: black;">{{item.title.right}}</text>
				</view>

				<view style="display: flex; flex-wrap: wrap; width: 100%;" class="margin-top-sm">
					<view v-for="(item_, index_) in item.content" :key="index_" @click="$emit('nav', item_.link)"
						style="width: 33.33%; padding: 10rpx; box-sizing: border-box; display: flex; flex-direction: column; align-items: center;">
						<image :src="item_.url" mode="aspectFill"
							style="width: 110rpx; height: 110rpx; border-radius: 50%; background-color: #f1f1f1;">
						</image>
						<text class="text-xs margin-top-xs text-center text-cut"
							style="width: 100%;">{{ item_.text }}</text>
					</view>
				</view>
			</view>
		</view>

		<view style="height: 100rpx;"></view>
	</scroll-view>
</template>

<script>
	export default {
		name: 'RightContent',
		props: {
			Head: Array,
			Body: Array,
			curIndex: Number
		}
	}
</script>