<template>
	<view class="margin-top-xl bg-white" style="border-radius: 20rpx;"
		v-if="validRow1.length > 0 || validRow2.length > 0">

		<view class="flex" v-if="validRow1.length > 0">
			<view style="flex-basis: 20%; width: 0;" class="padding text-center" v-for="(item, index) in validRow1"
				:key="index" @click="handleJump(item.link)">
				<image :src="item.image" mode="widthFix" style="width: 100%;"></image>
				<view class="text-sm text-bold" style="white-space: nowrap;">{{ item.name }}</view>
			</view>
		</view>

		<view class="flex" v-if="validRow2.length > 0">
			<view style="flex-basis: 20%; width: 0;" class="padding text-center" v-for="(item, index) in validRow2"
				:key="index" @click="handleJump(item.link)">
				<image :src="item.image" mode="widthFix" style="width: 50%;"></image>
				<view class="text-xs" style="white-space: nowrap;">{{ item.name }}</view>
			</view>
		</view>

	</view>
</template>

<script>
	export default {
		name: 'CategoryMenu',
		props: {
			row1: {
				type: Array
			},
			row2: {
				type: Array
			}
		},
		computed: {
			validRow1() {
				return this.row1.filter(item => item && item.image);
			},
			validRow2() {
				return this.row2.filter(item => item && item.image);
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