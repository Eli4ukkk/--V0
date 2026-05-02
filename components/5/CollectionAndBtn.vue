<template>
	<view class="">
		<view v-if="isValid_1" class="cu-list grid col-4 bg-white radius margin-top-sm" style="padding: 20px;">
			<view class="flex" style="flex-direction: column;" v-for="(item, index) in assetList" :key="index" @click="handleJump(item.link)">
				<text class="text-xxl text-black" style="font-weight: bold;">{{ item.count }}</text>
				<text class="text-black">{{ item.label }}</text>
			</view>
		</view>
		
		<view v-if="isValid_2" class="cu-list grid col-4 bg-white radius padding-tb-sm no-border">
			<view class="cu-item flex flex-direction align-center justify-center" 
				v-for="(item, index) in serviceList" :key="index"
				:class="{'margin-bottom': index < 4}"
				@click="handleJump(item.link)">
				
				<view style="position: relative;">
					<image :src="item.icon" mode="aspectFit" style="width: 55rpx; height: 55rpx;"></image>
				</view>
				<text class="text-sm margin-top-sm text-black">{{ item.text }}</text>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'CollectionAndBtn',
		props: {
			assetList: {
				type: Object
			},
			serviceList: {
				type: Object
			}
		},
		computed: {
			isValid_1() {
				if(this.assetList) {
					return true;
				}
				return false;
			},
			isValid_2() {
				if(this.serviceList) {
					return true;
				}
				return false;
			}
		},
		methods: {
			handleJump(link) {
				uni.navigateTo({
					url: link
				});
			},
		}
	}
</script>

<style>
</style>