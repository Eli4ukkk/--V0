<template>
	<view class="margin-top-sm" style="width: 100%;"
		v-if="productSection && (validLeft.length > 0 || validRight.length > 0)">
		<view class="flex justify-center padding">
			<text style="font-weight: bold;" class="text-xxl">{{ productSection.title }}</text>
		</view>
		<view class="flex align-start">

			<view class="flex-sub margin-right-sm">
				<view style="background-color: white; margin-bottom: 20rpx; border-radius: 20rpx;" class="pic"
					v-for="(item, index) in validLeft" :key="index" @click="handleJump(item.link)">
					<image style="border-radius: 10px; width: 100%;" :src="item.image" mode="widthFix"></image>
					<view class="padding-xs">
						<text class="margin-bottom-xs" style="display: block;">{{ item.title }}</text>
						<view class="flex margin-bottom-sxs">
							<u-tag :text="item.tag" plain shape="circle" color="#FF734C" borderColor="#FF734C"
								style="align-self: flex-start; width: fit-content;"></u-tag>
						</view>
						<text class="margin-bottom-xs text-sm"
							style="display: block; color: #8B8B8B;">{{ item.desc }}</text>
						<view class="flex flex-direction-column justify-between">
							<text class="text-price" style="color: #FF734C; font-weight: bold;">{{ item.price }}</text>
							<text class="text-xs"
								style="color: #8B8B8B;">{{ productSection.salesPrefix }}{{ item.sales }}{{ productSection.salesSuffix }}</text>
							<image v-if="item.buyBtn_image" :src="item.buyBtn_image" mode="widthFix" style="width: 10%;"></image>
						</view>
					</view>
				</view>
			</view>

			<view class="flex-sub">
				<view style="background-color: white; margin-bottom: 20rpx; border-radius: 20rpx;" class="pic"
					v-for="(item, index) in validRight" :key="index" @click="handleJump(item.link)">
					<image style="border-radius: 10px; width: 100%;" :src="item.image" mode="widthFix"></image>
					<view class="padding-xs">
						<text class="margin-bottom-xs" style="display: block;">{{ item.title }}</text>
						<view class="flex margin-bottom-sxs">
							<u-tag :text="item.tag" plain shape="circle" color="#FF734C" borderColor="#FF734C"
								style="align-self: flex-start; width: fit-content;"></u-tag>
						</view>
						<text class="margin-bottom-xs text-sm"
							style="display: block; color: #8B8B8B;">{{ item.desc }}</text>
						<view class="flex flex-direction-column justify-between">
							<text class="text-price" style="color: #FF734C; font-weight: bold;">{{ item.price }}</text>
							<text class="text-xs"
								style="color: #8B8B8B;">{{ productSection.salesPrefix }}{{ item.sales }}{{ productSection.salesSuffix }}</text>
							<image v-if="item.buyBtn_image" :src="item.buyBtn_image" mode="widthFix" style="width: 10%;"></image>
						</view>
					</view>
				</view>
			</view>

		</view>
	</view>
</template>

<script>
	export default {
		name: 'ProductGrid',
		props: {
			productSection: {
				type: Object
			}
		},
		computed: {
			validLeft() {
				return (this.productSection.leftList || []).filter(item => item && item.image);
			},
			validRight() {
				return (this.productSection.rightList || []).filter(item => item && item.image);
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