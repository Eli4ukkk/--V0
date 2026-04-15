<template>
	<view class="container" style="height: 1000px;">
		<TopBar class="top-bar-box bg-white">
			<view class="flex">
				<view class="cuIcon-back margin-left-sm" style="position: absolute;" @click="goBack"></view>
				<view class="flex justify-center" style="width: 100%;">
					<view class="text-black">
						{{title}}
					</view>
				</view>
			</view>
			
			<view class="margin-top-xl margin-bottom-sm flex justify-between" style="margin-left: 70rpx; margin-right: 70rpx;">
				<view 
					v-for="item in sortTabs" 
					:key="item.id"
					class="text-black" 
					:class="{ 'isFirstActive': index_first === item.id }" 
					@click="updataFirst(item.id); handleJump(item.link)"
				>
					{{ item.name }}
					<text v-if="item.hasSortIcon" :class="isPriceAsc ? 'cuIcon-fold' : 'cuIcon-unfold'"></text>
				</view>
			</view>
			
			<view class="text-sm text-black solid-top flex justify-between padding-sm" style="">
				<view class="flex justify-between" style="width: 60%;">
					<view 
						v-for="item in quickFilters" 
						:key="item.id"
						class="radius tag" 
						:class="{ 'isSecondActive': index_second === item.id }"
						style="padding: 8rpx; background-color: #F7F9FA;" 
						@click="updataSecond(item.id); handleJump(item.link)"
					>
						{{ item.name }}
					</view>
				</view>

				<u-popup :show="show" @close="close" @open="open" mode="right">
					<view class="bg-white" style="width: 350px; height: 100vh; display: flex; flex-direction: column;">
						<scroll-view scroll-y class="flex-sub" style="height: 0; padding-top: calc(env(safe-area-inset-top) + 60px);">
							<view class="" v-for="(item, index) in classify" :key="index">
								<view class="text-lg text-black margin-left-xl margin-bottom-sm">{{item.title}}</view>
								<view class="cu-list grid col-3 no-border">
									<view class="cu-item flex" v-for="(item_, index_) in item.content" :key="index_">
										<view class="radius tag margin-lr-sm padding-tb-sm"
											:class="{ 'isSelected': index + '-' + index_ === selected}"
											style="background-color: #F7F9FA;"
											@click="SelectThis(index + '-' + index_); handleJump(item_.link)">
											{{item_.name}}
										</view>
									</view>
								</view>
							</view>
						</scroll-view>

						<view class="bg-gray flex justify-center align-center text-lg"
							style="height: calc(70rpx + env(safe-area-inset-bottom)); padding-bottom: env(safe-area-inset-bottom);"
							@click="clearSelection">
							<view class="text-black">{{ pageConfig.popupClearText }}</view>
						</view>
					</view>
				</u-popup>
				
				<view @click="show = true" class="radius" :class="{'isSelected': moreClassify !== pageConfig.defaultMoreText}"
					style="padding: 8rpx;background-color: #F7F9FA;">
					<view class="">
						{{moreClassify}}
						<text class="cuIcon-fold"></text>
					</view>
				</view>
			</view>
		</TopBar>
		
		<view class="" :style="{height: TopBarHeight+'px'}" style="width: 100%;"></view>
		
		<view class="padding-sm flex justify-between align-start">
			<view class="flex-sub" style="margin-right: 10rpx;">
				<mescroll-body @init="mescrollInit" :down="downOption" @down="downCallback" :up="upOption" @up="upCallback" @emptyclick="emptyClick">
				    <me-tabs v-model="tabIndex" :tabs="tabs" @change="tabChange"></me-tabs>
				    
				    <view class="padding-sm flex justify-between align-start">
						<view class="flex-sub" style="margin-right: 10rpx;">
							<view v-for="(item, index) in List.left" :key="index" @click="handleJump(item.link)"
								class="bg-white margin-bottom-sm radius overflow-hidden" style="box-shadow: 0 2rpx 10rpx rgba(0,0,0,0.05);">
				                <image :src="item.url" mode="widthFix" style="width: 100%; display: block;"></image>
				                
				                <view class="padding-sm">
				                    <view class="text-cut-2 text-black text-sm">{{item.content}}</view>
				                    <view class="flex justify-between align-center margin-top-sm">
				                        <view class="text-red text-lg">￥{{item.price}}</view>
				                    </view>
				                </view>
				            </view>
				        </view>
				    
						<view class="flex-sub" style="margin-left: 10rpx;">
							<view v-for="(item, index) in List.right" :key="index" @click="handleJump(item.link)"
								class="bg-white margin-bottom-sm radius overflow-hidden" style="box-shadow: 0 2rpx 10rpx rgba(0,0,0,0.05);">
				                <image :src="item.url" mode="widthFix" style="width: 100%; display: block;"></image>
				                <view class="padding-sm">
				                    <view class="text-cut-2 text-black text-sm">{{item.content}}</view>
				                    <view class="flex justify-between align-center margin-top-sm">
				                        <view class="text-red text-lg">￥{{item.price}}</view>
				                    </view>
				                </view>
				            </view>
				        </view>
				    </view>
				</mescroll-body>
			</view>
		</view>
	</view>
</template>

<script>
	import TopBar from '@/components/TopBar/TopBar.vue';
	import MescrollMixin from "@/uni_modules/mescroll-uni/components/mescroll-uni/mescroll-mixins.js";

	export default {
		mixins: [MescrollMixin],
		components: {
			TopBar,
		},
		data() {
			return {
				pageConfig: {
					defaultTitle: '鲜花',
					popupClearText: '清除选择',
					defaultMoreText: '更多分类'
				},
				
				// 1. 一级排序：补全 link
				sortTabs: [
					{ id: 0, name: '综合', hasSortIcon: false},
					{ id: 1, name: '销量', hasSortIcon: false},
					{ id: 2, name: '价格', hasSortIcon: true},
					{ id: 3, name: '最新', hasSortIcon: false}
				],
				// 2. 二级快捷标签：补全 link
				quickFilters: [
					{ id: 0, name: '送女友', pageTitle: '送女友鲜花'},
					{ id: 1, name: '送闺蜜', pageTitle: '送闺蜜鲜花'},
					{ id: 2, name: '送朋友', pageTitle: '友情鲜花'},
					{ id: 3, name: '送长辈', pageTitle: '问候长辈鲜花'}
				],

				TopBarHeight: 0,
				title: '鲜花',
				index_first: 0,
				isPriceAsc: false,
				index_second: null,
				show: false,
				selected: null,
				moreClassify: '更多分类',
				
				// 侧边分类内容升级为对象数组并补全 link
				classify: [
					{ title: '人群', content: [
						{ name: '送女友', link: '#' }, { name: '送闺蜜'}, 
						{ name: '送朋友', link: '#' }, { name: '送长辈'}, 
						{ name: '送男性', link: '#' }, { name: '送老师'}
					]},
					{ title: '场合', content: [
						{ name: '爱情鲜花', link: '#' }, { name: '生日鲜花'}, 
						{ name: '表白求婚', link: '#' }, { name: '周年纪念'}, 
						{ name: '祝寿鲜花', link: '#' }, { name: '探病慰问'}, 
						{ name: '商务鲜花', link: '#' }, { name: '祝福庆贺'}, 
						{ name: '婚庆鲜花', link: '#' }, { name: '道歉鲜花'}, 
						{ name: '哀思鲜花', link: '#' }, { name: '港澳台鲜花'}
					]},
					{ title: '类别', content: [
						{ name: '鲜花抱抱桶', link: '#' }, { name: '传情花束'}, 
						{ name: '创意花盒', link: '#' }, { name: '星花'}, 
						{ name: '精致花篮', link: '#' }, { name: '开业花篮'}, 
						{ name: '设计师款式', link: '#' }
					]},
					{ title: '花材', content: [
						{ name: '玫瑰', link: '#' }, { name: '百合'}, 
						{ name: '康乃馨', link: '#' }, { name: '向日葵'}, 
						{ name: '扶郎', link: '#' }, { name: '绣球'}, 
						{ name: '郁金香'}
					]},
				],

				List: { left: [], right: [] },
				
				// 模拟数据源补全 link
				resource: [
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012676.jpg_220x240.jpg', content: '初心如一/红玫瑰款·红玫瑰11枝，白桔梗3枝', price: '168', detail: 5.07 * 10000, link: '#' },
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg', content: 'Love you·红玫瑰14枝 香槟玫瑰5枝', price: '236', detail: 2.33 * 10000, link: '#' },
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012830.jpg_220x240.jpg', content: '一路生花/油画风系列·向日葵绿心5枝，黄玫瑰6枝，绿康乃馨6枝', price: '298', detail: 2585, link: '#' },
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012802.jpg_220x240.jpg', content: '白羊座守护花星座花·国王日橙色玫瑰7枝，白色紫罗兰4枝', price: '229', detail: 886, link: '#' },
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012676.jpg_220x240.jpg', content: '初心如一/红玫瑰款·红玫瑰11枝，白桔梗3枝', price: '168', detail: 5.07 * 10000, link: '#' },
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012709.jpg_220x240.jpg', content: 'Love you·红玫瑰14枝 香槟玫瑰5枝', price: '236', detail: 2.33 * 10000, link: '#' },
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012830.jpg_220x240.jpg', content: '一路生花/油画风系列·向日葵绿心5枝，黄玫瑰6枝，绿康乃馨6枝', price: '298', detail: 2585, link: '#' },
					{ url: 'https://img01.hua.com/uploadpic/newpic/9012802.jpg_220x240.jpg', content: '白羊座守护花星座花·国王日橙色玫瑰7枝，白色紫罗兰4枝', price: '229', detail: 886, link: '#' }
				],
				
				downOption:{ native: true },
				upOption:{
					noMoreSize: 4, 
					empty:{ tip: '~ 搜索无数据 ~', btnText: '去看看' }
				},
				goods: [],
				// tabs 补全 link
				tabs: [
					{name:'全部',type:'xx', link: '#'}, 
					{name:'奶粉',type:'xx', link: '#'}, 
					{name:'面膜',type:'xx', link: '#'}, 
					{name:'图书',type:'xx', link: '#'}
				],
				tabIndex: 0 
			}
		},
		onReady() {
			this.getTopBarHeight();
		},
		methods: {
			getTopBarHeight() {
				this.$nextTick(() => {
					const query = uni.createSelectorQuery().in(this);
					query.select('.top-bar-box').boundingClientRect((rect) => {
						if (rect) {
							this.TopBarHeight = rect.height;
						}
					}).exec();
				});
			},
			
			// --- 新增：点击跳转处理逻辑 ---
			handleJump(url) {
				console.log("检测到点击事件，准备跳转至：", url);
				if (!url || url === '#') {
					console.warn("当前地址为占位符 #，未执行跳转。");
					return;
				}
				// 实际跳转逻辑，根据项目需求可使用 uni.navigateTo 等
				uni.navigateTo({
					url: url,
					fail: () => {
						console.error("跳转失败，请检查路径是否正确:", url);
					}
				});
			},
			
			updataFirst(index) {
			    if (index === 2) {
			        if (this.index_first === 2) {
			            this.isPriceAsc = !this.isPriceAsc;
			        } else {
			            this.index_first = index;
			            this.isPriceAsc = false; 
			        }
			    } else {
			        this.index_first = index;
			    }
			},
			
			updataSecond(index) {
				this.index_second = index;
				const filterItem = this.quickFilters.find(f => f.id === index);
				if (filterItem) {
					this.title = filterItem.pageTitle;
				}
			},
			
			open() {},
			close() {
				this.show = false
			},
			
			SelectThis(SelectingThis) {
				this.selected = SelectingThis;
				this.show = false;
				const [index, index_] = SelectingThis.split('-');
				const outerIndex = parseInt(index);
				const innerIndex = parseInt(index_);
				// 因为 content 变成了对象数组，所以这里要取 .name
				this.moreClassify = this.classify[outerIndex].content[innerIndex].name;
			},
			
			clearSelection() {
				this.selected = null; 
				this.moreClassify = this.pageConfig.defaultMoreText;
			},

			upCallback(page) {
			    setTimeout(() => {
			        try {
			            if (page.num == 1) {
			                this.List.left = [];
			                this.List.right = [];
			            }
			            
			            let newMockData = [];
			            for (let i = 0; i < 10; i++) {
			                const randomIndex = Math.floor(Math.random() * this.resource.length);
			                newMockData.push(this.resource[randomIndex]);
			            }
			            
			            newMockData.forEach((item) => {
			                if (this.List.left.length <= this.List.right.length) {
			                    this.List.left.push(item);
			                } else {
			                    this.List.right.push(item);
			                }
			            });
			
			            this.mescroll.endSuccess(newMockData.length, true);
			            
			        } catch (e) {
			            this.mescroll.endErr();
			        }
			    }, 800);
			},
			
			emptyClick(){
				uni.showToast({ title:'点击了按钮' })
			},
			
			tabChange() {
				this.List.left = [];
				this.List.right = [];
				this.mescroll.resetUpScroll(); 
			},
			
			triggerDownScroll(){
				this.mescroll.triggerDownScroll()
			},
			
			goBack() {
				uni.navigateBack({ delta: 1 })
			}
		}
	}
</script>