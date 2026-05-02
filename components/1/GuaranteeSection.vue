<template>
	<view style="margin-top: 100rpx;"
		v-if="guaranteeSection && guaranteeSection.list && guaranteeSection.list.length > 0">
		<view class="flex justify-center">
			<text class="text-xxl" style="font-weight: bold;">{{ guaranteeSection.title }}</text>
		</view>
		<view class="flex margin-top-sm" style="width: 100%; flex-direction: column;">
			<view class="flex margin-bottom" style="width: 100%;">
				<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;"
					v-for="(item, index) in topRow" :key="index" @click="handleJump(item.link)">
					<image style="width: 50%;" class="margin-bottom-xs" :src="item.icon_image" mode="widthFix"></image>
					<text class="text-sm text-center" style="display: block;">{{ item.title }}</text>
				</view>
			</view>
			<view class="flex" style="width: 100%;">
				<view class="flex flex-sub justify-center align-center" style="width: 100%; flex-direction: column;"
					v-for="(item, index) in bottomRow" :key="index" @click="handleJump(item.link)">
					<image style="width: 50%;" class="margin-bottom-xs" :src="item.icon_image" mode="widthFix"></image>
					<text class="text-sm text-center" style="display: block;">{{ item.title }}</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'GuaranteeSection',
		props: {
			guaranteeSection: {
				type: Object
			}
		},
		computed: {
			validList() {
				return (this.guaranteeSection.list || []).filter(item => item && item.icon_image);
			},
			topRow() {
				return this.validList.slice(0, 3);
			},
			bottomRow() {
				return this.validList.slice(3, 6);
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