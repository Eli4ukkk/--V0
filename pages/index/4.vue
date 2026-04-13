<template>
	<view class="" style="background-color: #F3F5F7; min-height: 100vh;">
		<view class="bg-white fixed flex align-center " :style="{paddingTop: statusBarHeight + 'px'}"
			style="z-index: 9; padding-bottom: 10px; position: fixed; width: 100%;">
			<text class="text-black text-xxl padding-left-sm" style="font-weight: bold;">购物车</text>
			<view>
				<u-popup :show="show" :round="20" mode="bottom" :closeOnClickOverlay="true" @close="close">
					<view style="height: 600px;">
						<view class="cu-bar">
							<view class="action"></view>
							<view class="content" style="font-weight: bold;">配送至</view>
							<view class="action cuIcon-close" @click="show = false"></view>
						</view>

						<view class="flex">
							<view class="flex" v-for="(item, index) in chooseList" :key="index"
								@tap="resetToProvince(index)">
								<view class="text-black margin-left-xl" style="border-bottom: 2px solid #FF734C;">
									{{item.choice}}
								</view>
							</view>
						</view>

						<block v-if="isLevelOne">
							<view class="margin-sm text-black" style="font-weight: bold;">
								热门城市
							</view>
							<view class="cu-list grid col-4 no-border" style="background-color: transparent;">
								<view class="cu-item flex align-center justify-center"
									v-for="(name, index) in hotCities" :key="index" @tap="onHotCityClick(name)">
									<view class="bg-gray round flex justify-center align-center"
										style="width: 140rpx; height: 50rpx; font-size: 26rpx; color: #333;">
										{{ name }}
									</view>
								</view>
							</view>
						</block>

						<view class="margin-sm text-black" style="font-weight: bold;">
							上划选择省份/地区
						</view>

						<scroll-view scroll-y style="height: 350px;">
							<view v-for="(itemGroup, groupIndex) in nowList" :key="groupIndex">
								
								<view class="flex align-center bg-white" style="padding: 24rpx 0;"
									v-for="(cell, cellIndex) in itemGroup" :key="cellIndex"
									@tap="onItemClick(cell.raw)">
						
									<view class="text-gray text-lg" style="width: 120rpx; text-align: center;">
										<text v-if="cellIndex === 0">{{ validIndexList[groupIndex] }}</text>
									</view>
						
									<view class="flex-sub text-black text-df">
										<text>{{ cell.displayName }}</text>
									</view>
						
								</view>
							</view>
						</scroll-view>
					</view>
				</u-popup>
				<view class="margin-left-sm">
					<u-button shape="circle" style="border-radius: 20px; background-color: #F2F2F2; padding: 5px 10px;"
						@click="show = true">
						<text class="cuIcon-location  round">{{ selectedAddress || '请选择配送地区' }}</text>
					</u-button>
				</view>

			</view>
		</view>
		<view class="" style="width: 100%;" :style="{height: statusBarHeight + 40 + 'px'}"></view>

		<block v-if="cartItems.length > 0">
			<view class="margin-sm bg-white" style="background-color: white; border-radius: 20rpx;">
				<view class="margin-top-sm margin-bottom-sm" v-for="(item, index) in cartItems" :key="index">
					<view class="flex" style="height: 120px; position: relative;">

						<u-checkbox-group class="margin-left-sm">
							<u-checkbox shape="circle" :checked="item.checked" activeColor="#FF734C"
								@change="SelectThis(item)"></u-checkbox>
						</u-checkbox-group>

						<view
							style="width: 100px; height: 120px; margin-left: 30px; display: flex; align-items: center; justify-content: center;">
							<image :src="item.url" mode="aspectFill"
								style="width: 100px; height: 100px; border-radius: 20rpx; display: block; flex-shrink: 0;">
							</image>
						</view>

						<view class="flex"
							style="flex-direction: column; justify-content: space-between; margin: 20rpx;">
							<view class="">
								<text>{{item.content}}</text>
							</view>
							<view class="" style="">
								<text class="text-price" style="color: #FF734C;">{{item.price}}</text>
							</view>
						</view>

						<view style="position: absolute; right: 20rpx; bottom: 20rpx;">
							<u-number-box v-model="item.count" :min="1">
								<view slot="minus" class="minus" @tap.stop="handleMinus(item, index)">
									<u-icon :name="item.count > 1 ? 'minus' : 'trash'" size="12" @click=""></u-icon>
								</view>
								<text slot="input" style="text-align: center;" class="input">{{item.count}}</text>
								<view slot="plus" class="plus" @click="updateTotal_Plus(item)">
									<u-icon name="plus" size="12"></u-icon>
								</view>
							</u-number-box>
						</view>

					</view>
				</view>
			</view>

			<view class="margin-left-sm margin-top">
				<text class="text-black margin text-lg" style="display: block;">超值加购</text>
				<view class="flex" style="overflow-x: auto;">
					<view class="flex" style="" v-for="(item, index) in List_1" :key="index">
						<view class="bg-white margin-right-sm" style="border-radius: 20rpx;">
							<image :src="item.url" mode="aspectFill"
								style="width: 100px; height: 100px; border-radius: 20rpx; display: block;"></image>
							<view class="text-cut text-sm padding-left-xs padding-right-xs text-black"
								style="width: 100px; height: 40px;">
								{{item.content}}
							</view>
							<view class="flex align-center justify-between padding-left-xs padding-right-xs"
								style="height: 20px; width: 100px; border-radius: 0 0 20rpx 20rpx;">
								<text class="text-price" style="color: #FF6663;">{{item.price}}</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix"
									style="width: 15px; display: block;" @click="addGoodtoList(item)"></image>
							</view>
						</view>
					</view>
				</view>
			</view>

			<view class="margin-left-sm margin-top" style="padding-bottom: 200px;">
				<text class="text-black margin text-lg" style="display: block;">购买该商品的还购买了</text>
				<view class="flex" style="overflow-x: auto;">
					<view class="flex" style="" v-for="(item, index) in List_2" :key="index">
						<view class="bg-white margin-right-sm" style="border-radius: 20rpx;">
							<image :src="item.url" mode="aspectFill"
								style="width: 100px; height: 100px; border-radius: 20rpx; display: block;"></image>
							<view class="text-cut text-sm padding-left-xs padding-right-xs text-black"
								style="width: 100px; height: 40px;">
								{{item.content}}
							</view>
							<view class="flex align-center justify-between padding-left-xs padding-right-xs"
								style="height: 20px; width: 100px; border-radius: 0 0 20rpx 20rpx;">
								<text class="text-price" style="color: #FF6663;">{{item.price}}</text>
								<image src="https://img02.hua.com/m/home/img/home_buy_btn.png" mode="widthFix"
									style="width: 15px; display: block;" @click="addGoodtoList(item)"></image>
							</view>
						</view>
					</view>
				</view>
			</view>

			<view class="cu-bar bg-white foot flex justify-between align-center padding-lr shadow cart-footer-fixed">

				<u-checkbox-group class="margin-left-sm">
					<u-checkbox shape="circle" :checked="isSelectedAll" activeColor="#FF734C" label="全选"
						@change="toggleSelect"></u-checkbox>
				</u-checkbox-group>

				<view class="flex align-center">
					<text class="text-black text-lg">合计:</text>
					<text class="text-price text-orange text-xxl margin-left-xs"
						style="font-weight: bold;">{{total_money}}</text>
					<view class="margin-left-sm">
						<u-button shape="circle" color="#EB5739" text="去结算"
							customStyle="width: 200rpx; height: 70rpx;"></u-button>
					</view>
				</view>
			</view>
			<view class="cu-tabbar-height"></view>
		</block>

		<block v-else>
			<view class="flex align-center justify-center" style="height: 300px; width: 100%; flex-direction: column;">
				<image src="https://img02.hua.com/m/Shopping/m_shopping_empty_cart.png" mode="widthFix"
					style="width: 50%;"></image>
				<text class="text-black" style="letter-spacing: 5rpx; margin-top: 50rpx;">登陆后将同步您的购物车商品</text>
				<view class="margin-top-sm cu-btn round lg text-white text-xl"
					style="background-color: #FF734C; padding: 0px 50rpx;">登录</view>
			</view>

			<view class="margin-top-sm padding" style="width: 100%;">
				<view class="flex">
					<text style="" class="text-xl margin-bottom-sm">为你推荐</text>
				</view>
				<view class="flex align-start">
					<view class="flex-sub margin-right-sm">
						<view class="pic bg-white margin-bottom-sm" style="border-radius: 10px; overflow: hidden;">
							<image style="width: 100%; display: block;"
								src="https://img01.hua.com/uploadpic/newpic/9012471.jpg" mode="widthFix"></image>
							<view class="padding-xs">
								<text class="margin-bottom-xs" style="display: block;">你是唯一</text>
								<view class="flex flex-direction-column justify-between">
									<text class="text-price" style="color: black; font-weight: bold;">146</text>
								</view>
							</view>
						</view>
						<view class="pic bg-white margin-bottom-sm" style="border-radius: 10px; overflow: hidden;">
							<image style="width: 100%; display: block;"
								src="https://img01.hua.com/uploadpic/newpic/9012450.jpg" mode="widthFix"></image>
							<view class="padding-xs">
								<text class="margin-bottom-xs" style="display: block;">韩式系列/初心不负</text>
								<view class="flex flex-direction-column justify-between">
									<text class="text-price" style="color: black; font-weight: bold;">229</text>
								</view>
							</view>
						</view>
					</view>
					<view class="flex-sub">
						<view class="pic bg-white margin-bottom-sm" style="border-radius: 10px; overflow: hidden;">
							<image style="width: 100%; display: block;"
								src="https://img01.hua.com/uploadpic/newpic/9012451.jpg" mode="widthFix"></image>
							<view class="padding-xs">
								<text class="margin-bottom-xs" style="display: block;">韩式系列/公主的假日</text>
								<view class="flex flex-direction-column justify-between">
									<text class="text-price" style="color: black; font-weight: bold;">218</text>
								</view>
							</view>
						</view>
						<view class="pic bg-white margin-bottom-sm" style="border-radius: 10px; overflow: hidden;">
							<image style="width: 100%; display: block;"
								src="https://img01.hua.com/uploadpic/newpic/9012078.jpg" mode="widthFix"></image>
							<view class="padding-xs">
								<text class="margin-bottom-xs" style="display: block;">你的香气</text>
								<view class="flex flex-direction-column justify-between">
									<text class="text-price" style="color: black; font-weight: bold;">146</text>
								</view>
							</view>
						</view>
					</view>
				</view>
			</view>
		</block>

	</view>
</template>

<script>
	import {
		pinyin
	} from 'pinyin-pro';
	export default {
		data() {
			return {
				statusBarHeight: 0,
				SelectedAll: true,
				show: false,

				selectedAddress: '',
				nowList: [],
				chooseList: [{
					choice: '请选择',
					qingxuanze: '请选择'
				}, ],
				hotCities: [
					'北京', '上海', '广州', '深圳',
					'杭州', '南京', '苏州', '天津',
					'武汉', '长沙', '重庆', '成都'
				],
				placesList: [
					// A
					[{
						city: '安徽',
						place: [{
								'合肥市': ['蜀山区', '包河区', '庐阳区']
							},
							{
								'芜湖市': ['镜湖区', '弋江区', '鸠江区']
							}
						]
					}],
					// B
					[{
						city: '北京',
						place: ['朝阳区', '海淀区', '昌平区', '丰台区']
					}],
					// C
					[{
						city: '重庆',
						place: ['渝中区', '江北区', '沙坪坝区', '南岸区']
					}],
					// F
					[{
						city: '福建',
						place: [{
								'泉州市': ['灵修镇', '永宁镇', '晋江市']
							},
							{
								'福州市': ['闽侯县', '仓山区', '鼓楼区']
							},
							{
								'厦门市': ['思明区', '湖里区']
							}
						]
					}],
					// G
					[{
							city: '甘肃',
							place: [{
									'兰州市': ['城关区', '七里河区', '安宁区']
								},
								{
									'天水市': ['秦州区', '麦积区']
								}
							]
						},
						{
							city: '广东',
							place: [{
									'广州市': ['天河区', '白云区', '越秀区']
								},
								{
									'深圳市': ['南山区', '福田区', '宝安区']
								},
								{
									'东莞市': ['南城街道', '东城街道']
								}
							]
						},
						{
							city: '广西',
							place: [{
									'南宁市': ['青秀区', '兴宁区', '江南区']
								},
								{
									'桂林市': ['秀峰区', '象山区', '七星区']
								}
							]
						}
					],
					// H
					[{
							city: '海南',
							place: [{
									'海口市': ['龙华区', '美兰区', '秀英区']
								},
								{
									'三亚市': ['吉阳区', '天涯区', '海棠区']
								}
							]
						},
						{
							city: '河北',
							place: [{
									'石家庄市': ['长安区', '桥西区', '裕华区']
								},
								{
									'保定市': ['竞秀区', '莲池区']
								}
							]
						},
						{
							city: '河南',
							place: [{
									'郑州市': ['金水区', '中原区', '二七区']
								},
								{
									'洛阳市': ['洛龙区', '涧西区', '西工区']
								}
							]
						},
						{
							city: '黑龙江',
							place: [{
									'哈尔滨市': ['道里区', '南岗区', '松北区']
								},
								{
									'大庆市': ['萨尔图区', '让胡路区']
								}
							]
						},
						{
							city: '湖北',
							place: [{
									'武汉市': ['武昌区', '洪山区', '江汉区']
								},
								{
									'宜昌市': ['西陵区', '伍家岗区']
								}
							]
						},
						{
							city: '湖南',
							place: [{
									'长沙市': ['岳麓区', '芙蓉区', '天心区']
								},
								{
									'株洲市': ['天元区', '芦淞区']
								}
							]
						}
					],
					// J
					[{
							city: '吉林',
							place: [{
									'长春市': ['朝阳区', '南关区', '宽城区']
								},
								{
									'吉林市': ['船营区', '昌邑区']
								}
							]
						},
						{
							city: '江苏',
							place: [{
									'南京市': ['玄武区', '建邺区', '鼓楼区']
								},
								{
									'苏州市': ['姑苏区', '吴中区', '工业园区']
								},
								{
									'无锡市': ['滨湖区', '梁溪区']
								}
							]
						},
						{
							city: '江西',
							place: [{
									'南昌市': ['红谷滩区', '东湖区', '西湖区']
								},
								{
									'赣州市': ['章贡区', '南康区']
								}
							]
						}
					],
					// L
					[{
						city: '辽宁',
						place: [{
								'沈阳市': ['和平区', '沈河区', '铁西区']
							},
							{
								'大连市': ['中山区', '西岗区', '沙河口区']
							}
						]
					}],
					// M
					[{
						city: '澳门',
						place: ['花地玛堂区', '大堂区', '氹仔', '路环']
					}],
					// N
					[{
							city: '内蒙古',
							place: [{
									'呼和浩特市': ['赛罕区', '新城区', '玉泉区']
								},
								{
									'包头市': ['昆都仑区', '青山区']
								}
							]
						},
						{
							city: '宁夏',
							place: [{
								'银川市': ['兴庆区', '金凤区', '西夏区']
							}]
						}
					],
					// Q
					[{
						city: '青海',
						place: [{
							'西宁市': ['城西区', '城中区', '城东区']
						}]
					}],
					// S
					[{
							city: '山东',
							place: [{
									'济南市': ['历下区', '市中区', '历城区']
								},
								{
									'青岛市': ['市南区', '崂山区', '黄岛区']
								}
							]
						},
						{
							city: '上海',
							place: [{
									'浦东新区': ['陆家嘴街道', '三林镇', '川沙新镇']
								},
								{
									'黄浦区': ['南京东路街道', '外滩街道', '豫园街道']
								},
								{
									'静安区': ['静安寺街道', '南京西路街道']
								},
								{
									'徐汇区': ['徐家汇街道', '斜土路街道']
								}
							]
						},
						{
							city: '山西',
							place: [{
									'太原市': ['迎泽区', '小店区', '杏花岭区']
								},
								{
									'大同市': ['平城区', '云冈区']
								}
							]
						},
						{
							city: '陕西',
							place: [{
									'西安市': ['雁塔区', '未央区', '碑林区']
								},
								{
									'咸阳市': ['秦都区', '渭城区']
								}
							]
						},
						{
							city: '四川',
							place: [{
									'成都市': ['武侯区', '锦江区', '高新区']
								},
								{
									'绵阳市': ['涪城区', '游仙区']
								}
							]
						}
					],
					// T
					[{
							city: '台湾',
							place: [{
									'台北市': ['大安区', '信义区', '中山区']
								},
								{
									'新北市': ['板桥区', '中和区']
								}
							]
						},
						{
							city: '天津',
							place: ['和平区', '南开区', '河西区', '滨海新区']
						}
					],
					// X
					[{
							city: '香港',
							place: ['中西区', '湾仔区', '九龙城区', '油尖旺区']
						},
						{
							city: '新疆',
							place: [{
									'乌鲁木齐市': ['天山区', '沙依巴克区', '新市区']
								},
								{
									'喀什地区': ['喀什市', '疏附县']
								}
							]
						}
					],
					// Y
					[{
						city: '云南',
						place: [{
								'昆明市': ['五华区', '盘龙区', '官渡区']
							},
							{
								'大理州': ['大理市', '祥云县']
							}
						]
					}],
					// Z
					[{
						city: '浙江',
						place: [{
								'杭州市': ['西湖区', '滨江区', '余杭区']
							},
							{
								'宁波市': ['海曙区', '鄞州区', '北仑区']
							}
						]
					}]
				],
				validIndexList: ['A', 'B', 'C', 'F', 'G', 'H', 'J', 'L', 'M', 'N', 'Q', 'S', 'T', 'X', 'Y', 'Z'],
				// total_money: 268,
				cartItems: [], // 购物车商品列表。未来添加商品，只需给这个数组 push 数据即可切换视图
				List_1: [{
						url: 'https://img01.hua.com/uploadpic/newpic/5221035.jpg_220x240.jpg',
						content: '深爱（1磅）',
						price: '268'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/5501012.jpg_220x240.jpg',
						content: '鲜奶水果(6寸)',
						price: '179'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/5301105.jpg_220x240.jpg',
						content: '瀚月星祈（6寸）',
						price: '299'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/5231000.jpg_220x240.jpg',
						content: '大都会红丝绒蛋糕（6寸）',
						price: '249'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/5501013.jpg_220x240.jpg',
						content: '德式巧克力松露（6寸）',
						price: '219'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/5222009.jpg_220x240.jpg',
						content: '朗姆芝士(2磅)',
						price: '298'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/5680358.jpg_220x240.jpg',
						content: 'FALANC 双鱼座·粉霞星海奶油蛋糕/6寸',
						price: '279'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/5371138.jpg_220x240.jpg',
						content: '粉色天鹅双层蛋糕/6+8寸',
						price: '499'
					}
				],
				List_2: [{
						url: 'https://img01.hua.com/uploadpic/newpic/3010003.jpg_220x240.jpg',
						content: '德芙心语98克铁盒或109克礼盒',
						price: '68'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/1201030.jpg_220x240.jpg',
						content: '巧罗无蔗糖纯手工花式夹心巧克力25颗礼盒装—格蕾之心',
						price: '289'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/3010001.jpg_220x240.jpg',
						content: '精美玻璃花瓶',
						price: '38'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/1201029.jpg_220x240.jpg',
						content: '巧罗无蔗糖纯手工花式夹心巧克力16颗礼盒装—格蕾之心',
						price: '209'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/1207008.jpg_220x240.jpg',
						content: '巧克巧蔻定制6粒装手工夹心巧克力',
						price: '108'
					}
				]
			}
		},
		onLoad() {
			this.getStatusBarHeight();
			// this.nowList = this.placesList;
			this.nowList = this.formatDisplayList(this.placesList);
		},
		onShow() {
			// 每次进入页面，重新读取购物车数据
			this.loadCartData();
		},
		onPullDownRefresh() {
			console.log('触发了下拉刷新！');
			this.loadCartData(); // 下拉刷新时也更新一下购物车数据
			setTimeout(() => {
				uni.stopPullDownRefresh();
			}, 1500);
		},

		computed: {
			total_money() {
				return this.cartItems.reduce((total, item) => total + (item.checked ? item.price * item.count : 0), 0);
			},

			isSelectedAll() {
				return this.cartItems.every(item => item.checked);
			},
			isLevelOne() {
				// 如果 chooseList 只有一项且是“请选择”，说明在第一级
				return this.chooseList.length === 1 && this.chooseList[0].qingxuanze === '请选择';
			}
		},

		methods: {
			getStatusBarHeight() {
				const systemInfo = uni.getSystemInfoSync();
				this.statusBarHeight = systemInfo.statusBarHeight;
			},
			loadCartData() {
				// test
				this.cartItems = [{
					url: 'https://img01.hua.com/uploadpic/newpic/5221035.jpg_220x240.jpg',
					content: '深爱（1磅）',
					price: '268',
					count: 1,
					checked: true // 默认选中
				}, ];
			},
			goTo(url) {
				uni.switchTab({
					url: url
				});
			},
			handleMinus(item, index) {
				if (item.count > 1) {
					item.count--;
				} else {
					// 数量等于1，询问是否删除
					uni.showModal({
						title: '提示',
						content: '确认删除此商品吗？',
						confirmColor: '#FF734C',
						success: (res) => {
							if (res.confirm) {
								// 从数组中移除
								this.cartItems.splice(index, 1);
							}
						}
					});
				}
			},
			addGoodtoList(item) {
				const existingItem = this.cartItems.find(cartItem => cartItem.url === item.url);

				if (existingItem) {
					// 如果已经在购物车里
					console.log('已经在购物车里了，数量加1');
					existingItem.count++;
					return;
				}

				// 创建新物品
				const newItem = {
					url: item.url,
					content: item.content,
					price: item.price,
					count: 1,
					checked: true
				};
				this.cartItems.push(newItem);
				this.updateTotal_Plus(item)
			},
			SelectThis(item) {
				item.checked = !item.checked;
			},
			toggleSelect(e) {
				const status = e;

				this.cartItems.forEach(item => {
					item.checked = status;
				});
			},
			open() {},
			close() {
				this.show = false
				// console.log('close');
			},
			// 热门城市点击
			onHotCityClick(name) {
				console.log("热门城市快捷选择:", name);
				// 从多级数据源中挖出该城市的完整数据对象（包含下级区县）
				let targetCell = this.findCityData(name);
				// 直接复用普通的列表点击下钻逻辑
				this.onItemClick(targetCell);
			},

			// 2. [新增] 辅助方法：在 placesList 中深层查找城市数据
			findCityData(name) {
				// ① 先找第一级 (匹配 北京、上海、重庆、天津 等直辖市)
				for (let group of this.placesList) {
					let target = group.find(item => item.city.includes(name));
					if (target) return target;
				}
				// ② 如果第一级没找到，深层遍历第二级 (匹配 广州市、深圳市、苏州市 等)
				for (let group of this.placesList) {
					for (let prov of group) {
						if (prov.place) {
							for (let sub of prov.place) {
								if (typeof sub === 'object') {
									let subName = Object.keys(sub)[0];
									// 模糊匹配：用 "广州" 匹配到 "广州市"
									if (subName.includes(name)) return sub;
								}
							}
						}
					}
				}
				return name; // 兜底防错
			},
			// [新增] 专门为微信小程序清洗数据的辅助方法
			formatDisplayList(list2D) {
				return list2D.map(group => {
					return group.map(cell => {
						let name = '';
						if (typeof cell === 'string') {
							name = cell;
						} else if (cell.city) {
							name = cell.city;
						} else {
							name = Object.keys(cell)[0];
						}
						return {
							displayName: name, // 给模板直接显示用的纯文本
							raw: cell          // 把原始数据存下来，供点击下钻时使用
						};
					});
				});
			},
			// 统一列表点击事件
			onItemClick(cell) {
				// 1. 提取当前点击的名称和子集
				let name = '';
				let children = null;

				if (typeof cell === 'string') {
					name = cell; // 第三级 (如: '朝阳区')
				} else if (cell.city) {
					name = cell.city;
					children = cell.place; // 第一级 (如: 安徽)
				} else {
					name = Object.keys(cell)[0];
					children = cell[name]; // 第二级 (如: {'泉州市': [...]})
				}

				// 2. 更新顶部面包屑
				let currentIndex = this.chooseList.findIndex(item => item.qingxuanze === '请选择');
				if (currentIndex !== -1) {
					this.chooseList[currentIndex].choice = name;
					this.chooseList[currentIndex].qingxuanze = '已选择';
				}

				// 3. 判断是否有下一级
				if (children && children.length > 0) {
					// 新增一个"请选择"占位符
					this.chooseList.push({
						choice: '请选择',
						qingxuanze: '请选择'
					});
					// 动态渲染下一级索引
					this.renderNextLevel(children);
				} else {
					// 没有子集了，选择结束
					this.finishSelection(name);
				}
			},

			// 将无序的子地区数组，转换为带 A-Z 索引的二维数组
			renderNextLevel(rawChildren) {
				let grouped = {};

				rawChildren.forEach(item => {
					let name = typeof item === 'string' ? item : (item.city ? item.city : Object.keys(item)[0]);
					let letter = this.getPinyinInitial(name);

					if (!grouped[letter]) grouped[letter] = [];
					grouped[letter].push(item);
				});

				// 按字母排序
				let letters = Object.keys(grouped).sort();
				let newList = [];
				letters.forEach(l => {
					newList.push(grouped[l]);
				});

				// 更新视图绑定的数组
				this.validIndexList = letters;
				// this.nowList = newList;
				this.nowList = this.formatDisplayList(newList);
			},

			// 模拟获取首字母（开发过渡用）
			getPinyinInitial(name) {
				if (!name) return 'A'; // 防错处理

				// 提取第一个字符
				const char = name.charAt(0);

				// 使用拼音库获取首字母 (pattern: 'first' 表示只要首字母)
				let initial = pinyin(char, {
					pattern: 'first',
					toneType: 'none'
				});

				// 转为大写，如果遇到非汉字（如数字、英文）库可能返回原字符
				initial = initial.toUpperCase();

				// 确保返回的是 A-Z，否则兜底放进 '#' 或 'A'
				if (/^[A-Z]$/.test(initial)) {
					return initial;
				} else {
					return '#'; // 或者继续用 'A'
				}
			},

			// 面包屑点击返回重置
			resetToProvince(index) {
				if (index === 0) {
					// 点了第1个
					this.chooseList = [{
						choice: '请选择',
						qingxuanze: '请选择'
					}];
					// this.nowList = this.placesList;
					this.nowList = this.formatDisplayList(this.placesList);
					this.validIndexList = ['A', 'B', 'C', 'F', 'G', 'H', 'J', 'L', 'M', 'N', 'Q', 'S', 'T', 'X', 'Y', 'Z'];
				}
			},

			// 3. [修改] 最终完成选择
			finishSelection(finalName) {
				// 提取面包屑上的所有已选层级，用空格拼接
				let fullPath = this.chooseList.map(item => item.choice).join(' ');

				// 赋值给绑定的展示变量
				this.selectedAddress = fullPath;

				// 关闭弹窗
				this.show = false;
			}

		}
	}
</script>

<style>
	.custom-navbar-bottom {
		position: fixed;
		bottom: 0;
		left: 0;
		width: 100%;
		background-color: #F7F9FA;
		z-index: 999;
	}

	.minus {
		border: 1px solid black;
		padding: 5rpx;
		border-radius: 20rpx 0 0 20rpx;
	}

	.input {
		border-top: 1px solid black;
		border-bottom: 1px solid black;
		width: 20px;
		height: 16px;
	}

	.plus {
		border: 1px solid black;
		padding: 5rpx;
		border-radius: 0 20rpx 20rpx 0;
	}

	.cart-footer-fixed {
		/* 关键：使用 var(--window-bottom) 自动避开 TabBar 高度 */
		/* 加上 !important 确保覆盖 ColorUI 默认的 bottom: 0 */
		bottom: var(--window-bottom) !important;
		z-index: 9999 !important;
		/* 增加阴影效果，防止和背景混在一起看不清 */
		box-shadow: 0 -2rpx 10rpx rgba(0, 0, 0, 0.1);
	}

	/* 确保占位符高度足够 */
	.cu-tabbar-height {
		min-height: 100rpx;
		padding-bottom: env(safe-area-inset-bottom);
	}
</style>