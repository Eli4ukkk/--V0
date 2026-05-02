<template>
	<view>
		<view class="margin-sm bg-white" style="background-color: white; border-radius: 20rpx;">
			<view class="margin-top-sm margin-bottom-sm" v-for="(item, index) in cartItems" :key="index">
				<view class="flex" style="height: 120px; position: relative;">
					<u-checkbox-group class="margin-left-sm">
						<u-checkbox shape="circle" :checked="item.checked" activeColor="#FF734C"
							@change="$emit('select-item', item)"></u-checkbox>
					</u-checkbox-group>

					<view
						style="width: 100px; height: 120px; margin-left: 30px; display: flex; align-items: center; justify-content: center;"
						@click="$emit('jump', item.link)">
						<image :src="item.url" mode="aspectFill"
							style="width: 100px; height: 100px; border-radius: 20rpx; display: block; flex-shrink: 0;">
						</image>
					</view>

					<view class="flex" style="flex-direction: column; justify-content: space-between; margin: 20rpx;">
						<view><text>{{item.content}}</text></view>
						<view><text class="text-price" style="color: #FF734C;">{{item.price}}</text></view>
					</view>

					<view style="position: absolute; right: 20rpx; bottom: 20rpx;">
						<u-number-box v-model="item.count" :min="1">
							<view slot="minus" class="minus" @tap.stop="$emit('minus', {item, index})">
								<u-icon :name="item.count > 1 ? 'minus' : 'trash'" size="12"></u-icon>
							</view>
							<text slot="input" style="text-align: center;" class="input">{{item.count}}</text>
							<view slot="plus" class="plus" @tap.stop="$emit('plus', item)">
								<u-icon name="plus" size="12"></u-icon>
							</view>
						</u-number-box>
					</view>
				</view>
			</view>
		</view>

		<view class="margin-left-sm margin-top">
			<text class="text-black margin text-lg" style="display: block;">{{ pageConfig.cart.addonTitle }}</text>
			<view class="flex" style="overflow-x: auto;">
				<view class="flex" v-for="(item, index) in list1" :key="index">
					<view v-if="item.url" class="bg-white margin-right-sm" style="border-radius: 20rpx;"
						@click="$emit('jump', item.link)">
						<image :src="item.url" mode="aspectFill"
							style="width: 100px; height: 100px; border-radius: 20rpx; display: block;"></image>
						<view class="text-cut text-sm padding-left-xs padding-right-xs text-black"
							style="width: 100px; height: 40px;">{{item.content}}</view>
						<view class="flex align-center justify-between padding-left-xs padding-right-xs"
							style="height: 20px; width: 100px;">
							<text class="text-price" style="color: #FF6663;">{{item.price}}</text>
							<image :src="pageConfig.cart.buyIconUrl" mode="widthFix" style="width: 15px;"
								@click.stop="$emit('add-to-cart', item)"></image>
						</view>
					</view>
				</view>
			</view>
		</view>

		<view class="margin-left-sm margin-top" style="padding-bottom: 200px;">
			<text class="text-black margin text-lg" style="display: block;">{{ pageConfig.cart.alsoBoughtTitle }}</text>
			<view class="flex" style="overflow-x: auto;">
				<view class="flex" v-for="(item, index) in list2" :key="index">
					<view v-if="item.url" class="bg-white margin-right-sm" style="border-radius: 20rpx;"
						@click="$emit('jump', item.link)">
						<image :src="item.url" mode="aspectFill"
							style="width: 100px; height: 100px; border-radius: 20rpx; display: block;"></image>
						<view class="text-cut text-sm padding-left-xs padding-right-xs text-black"
							style="width: 100px; height: 40px;">{{item.content}}</view>
						<view class="flex align-center justify-between padding-left-xs padding-right-xs"
							style="height: 20px; width: 100px;">
							<text class="text-price" style="color: #FF6663;">{{item.price}}</text>
							<image :src="pageConfig.cart.buyIconUrl" mode="widthFix" style="width: 15px;"
								@click.stop="$emit('add-to-cart', item)"></image>
						</view>
					</view>
				</view>
			</view>
		</view>

		<view class="cu-bar bg-white foot flex justify-between align-center padding-lr shadow cart-footer-fixed">
			<u-checkbox-group class="margin-left-sm">
				<u-checkbox shape="circle" :checked="isSelectedAll" activeColor="#FF734C" label="全选"
					@change="$emit('toggle-select', $event)"></u-checkbox>
			</u-checkbox-group>
			<view class="flex align-center">
				<text class="text-black text-lg">{{ pageConfig.cart.totalText }}</text>
				<text class="text-price text-orange text-xxl margin-left-xs"
					style="font-weight: bold;">{{totalMoney}}</text>
				<view class="margin-left-sm">
					<u-button shape="circle" color="#EB5739" :text="pageConfig.cart.checkoutBtnText"
						customStyle="width: 200rpx; height: 70rpx;"></u-button>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		props: {
			cartItems: Array,
			list1: Array,
			list2: Array,
			pageConfig: Object,
			totalMoney: [Number, String],
			isSelectedAll: Boolean
		}
	}
</script>

<style>
	.minus,
	.plus {
		border: 1px solid black;
		padding: 5rpx;
	}

	.minus {
		border-radius:
			20rpx 0 0 20rpx;
	}

	.plus {
		border-radius: 0 20rpx 20rpx 0;
	}

	.input {
		border-top: 1px solid black;
		border-bottom: 1px solid black;
		width: 20px;
		height: 16px;
	}

	.cart-footer-fixed {
		bottom: var(--window-bottom) !important;
		z-index: 9999 !important;
	}
</style>