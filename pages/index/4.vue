<template>
	<view class="" style="background-color: #F3F5F7; min-height: 100vh;">
		<TopBar :pageConfig="pageConfig"></TopBar>

		<Cart v-if="cartItems.length > 0" :cartItems="cartItems" :list1="List_1" :list2="List_2"
			:pageConfig="pageConfig" :totalMoney="total_money" :isSelectedAll="isSelectedAll" @select-item="SelectThis"
			@minus="handleMinus" @plus="updateTotal_Plus" @jump="handleJump" @add-to-cart="addGoodtoList"
			@toggle-select="toggleSelect" />

		<Empty v-else :pageConfig="pageConfig" :recommendLeft="recommendListLeft" :recommendRight="recommendListRight"
			@jump="handleJump" />

		<view class="cu-tabbar-height"></view>
	</view>
</template>

<script>
	import TopBar from '../../components/4/TopBar.vue';
	import Cart from '../../components/4/Cart.vue';
	import Empty from '../../components/4/Empty.vue';
	import {
		pinyin
	} from 'pinyin-pro';

	export default {
		components: {
			TopBar,
			Cart,
			Empty
		},
		data() {
			return {
				// --- 配置 ---
				statusBarHeight: 0,
				show: false, // 弹窗控制状态

				// 静态配置 (
				pageConfig: {
					title: '购物车',
					location: {
						modalTitle: '配送至',
						hotCityTitle: '热门城市',
						swipeTitle: '上划选择省份/地区',
						placeholder: '请选择配送地区'
					},
					cart: {
						addonTitle: '超值加购',
						alsoBoughtTitle: '购买该商品的还购买了',
						totalText: '合计:',
						checkoutBtnText: '去结算',
						buyIconUrl: 'https://img02.hua.com/m/home/img/home_buy_btn.png'
					},
					empty: {
						imageUrl: 'https://img02.hua.com/m/Shopping/m_shopping_empty_cart.png',
						tips: '登陆后将同步您的购物车商品',
						loginBtnText: '登录',
						recommendTitle: '为你推荐'
					}
				},

				//选址弹窗相关数据
				selectedAddress: '',
				nowList: [],
				chooseList: [{
					choice: '请选择',
					qingxuanze: '请选择'
				}],
				hotCities: [
					'北京', '上海', '广州', '深圳',
					'杭州', '南京', '苏州', '天津',
					'武汉', '长沙', '重庆', '成都'
				],
				validIndexList: ['A', 'B', 'C', 'F', 'G', 'H', 'J', 'L', 'M', 'N', 'Q', 'S', 'T', 'X', 'Y', 'Z'],
				placesList: [
					// A
					[{
						city: '安徽',
						place: [{
							'合肥市': ['蜀山区', '包河区', '庐阳区']
						}, {
							'芜湖市': ['镜湖区', '弋江区', '鸠江区']
						}]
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
						}, {
							'福州市': ['闽侯县', '仓山区', '鼓楼区']
						}, {
							'厦门市': ['思明区', '湖里区']
						}]
					}],
					// G
					[{
						city: '甘肃',
						place: [{
							'兰州市': ['城关区', '七里河区', '安宁区']
						}, {
							'天水市': ['秦州区', '麦积区']
						}]
					}, {
						city: '广东',
						place: [{
							'广州市': ['天河区', '白云区', '越秀区']
						}, {
							'深圳市': ['南山区', '福田区', '宝安区']
						}, {
							'东莞市': ['南城街道', '东城街道']
						}]
					}, {
						city: '广西',
						place: [{
							'南宁市': ['青秀区', '兴宁区', '江南区']
						}, {
							'桂林市': ['秀峰区', '象山区', '七星区']
						}]
					}],
					// H
					[{
						city: '海南',
						place: [{
							'海口市': ['龙华区', '美兰区', '秀英区']
						}, {
							'三亚市': ['吉阳区', '天涯区', '海棠区']
						}]
					}, {
						city: '河北',
						place: [{
							'石家庄市': ['长安区', '桥西区', '裕华区']
						}, {
							'保定市': ['竞秀区', '莲池区']
						}]
					}, {
						city: '河南',
						place: [{
							'郑州市': ['金水区', '中原区', '二七区']
						}, {
							'洛阳市': ['洛龙区', '涧西区', '西工区']
						}]
					}, {
						city: '黑龙江',
						place: [{
							'哈尔滨市': ['道里区', '南岗区', '松北区']
						}, {
							'大庆市': ['萨尔图区', '让胡路区']
						}]
					}, {
						city: '湖北',
						place: [{
							'武汉市': ['武昌区', '洪山区', '江汉区']
						}, {
							'宜昌市': ['西陵区', '伍家岗区']
						}]
					}, {
						city: '湖南',
						place: [{
							'长沙市': ['岳麓区', '芙蓉区', '天心区']
						}, {
							'株洲市': ['天元区', '芦淞区']
						}]
					}],
					// J
					[{
						city: '吉林',
						place: [{
							'长春市': ['朝阳区', '南关区', '宽城区']
						}, {
							'吉林市': ['船营区', '昌邑区']
						}]
					}, {
						city: '江苏',
						place: [{
							'南京市': ['玄武区', '建邺区', '鼓楼区']
						}, {
							'苏州市': ['姑苏区', '吴中区', '工业园区']
						}, {
							'无锡市': ['滨湖区', '梁溪区']
						}]
					}, {
						city: '江西',
						place: [{
							'南昌市': ['红谷滩区', '东湖区', '西湖区']
						}, {
							'赣州市': ['章贡区', '南康区']
						}]
					}],
					// L
					[{
						city: '辽宁',
						place: [{
							'沈阳市': ['和平区', '沈河区', '铁西区']
						}, {
							'大连市': ['中山区', '西岗区', '沙河口区']
						}]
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
						}, {
							'包头市': ['昆都仑区', '青山区']
						}]
					}, {
						city: '宁夏',
						place: [{
							'银川市': ['兴庆区', '金凤区', '西夏区']
						}]
					}],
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
						}, {
							'青岛市': ['市南区', '崂山区', '黄岛区']
						}]
					}, {
						city: '上海',
						place: [{
							'浦东新区': ['陆家嘴街道', '三林镇', '川沙新镇']
						}, {
							'黄浦区': ['南京东路街道', '外滩街道', '豫园街道']
						}, {
							'静安区': ['静安寺街道', '南京西路街道']
						}, {
							'徐汇区': ['徐家汇街道', '斜土路街道']
						}]
					}, {
						city: '山西',
						place: [{
							'太原市': ['迎泽区', '小店区', '杏花岭区']
						}, {
							'大同市': ['平城区', '云冈区']
						}]
					}, {
						city: '陕西',
						place: [{
							'西安市': ['雁塔区', '未央区', '碑林区']
						}, {
							'咸阳市': ['秦都区', '渭城区']
						}]
					}, {
						city: '四川',
						place: [{
							'成都市': ['武侯区', '锦江区', '高新区']
						}, {
							'绵阳市': ['涪城区', '游仙区']
						}]
					}],
					// T
					[{
						city: '台湾',
						place: [{
							'台北市': ['大安区', '信义区', '中山区']
						}, {
							'新北市': ['板桥区', '中和区']
						}]
					}, {
						city: '天津',
						place: ['和平区', '南开区', '河西区', '滨海新区']
					}],
					// X
					[{
						city: '香港',
						place: ['中西区', '湾仔区', '九龙城区', '油尖旺区']
					}, {
						city: '新疆',
						place: [{
							'乌鲁木齐市': ['天山区', '沙依巴克区', '新市区']
						}, {
							'喀什地区': ['喀什市', '疏附县']
						}]
					}],
					// Y
					[{
						city: '云南',
						place: [{
							'昆明市': ['五华区', '盘龙区', '官渡区']
						}, {
							'大理州': ['大理市', '祥云县']
						}]
					}],
					// Z
					[{
						city: '浙江',
						place: [{
							'杭州市': ['西湖区', '滨江区', '余杭区']
						}, {
							'宁波市': ['海曙区', '鄞州区', '北仑区']
						}]
					}]
				],

				// 购物车及商品数据
				cartItems: [], // 购物车商品列表

				// 附加列表
				List_1: [],

				// 附加列表 (List_2: 购买该商品的还购买了) —— 加上 link 字段
				List_2: [],

				// --- 空购物车推荐数据 ---
				// 拆分为左右两列数组，确保原有的双列瀑布流 DOM 渲染不被破坏 —— 加上 link 字段
				recommendListLeft: [{
						url: 'https://img01.hua.com/uploadpic/newpic/9012471.jpg',
						title: '你是唯一',
						price: '146',
						link: '#'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/9012450.jpg',
						title: '韩式系列/初心不负',
						price: '229',
						link: '#'
					}
				],
				recommendListRight: [{
						url: 'https://img01.hua.com/uploadpic/newpic/9012451.jpg',
						title: '韩式系列/公主的假日',
						price: '218',
						link: '#'
					},
					{
						url: 'https://img01.hua.com/uploadpic/newpic/9012078.jpg',
						title: '你的香气',
						price: '146',
						link: '#'
					}
				]
			}
		},
		onShow() {
			this.loadCartData();
		},
		computed: {
			total_money() {
				return this.cartItems.reduce((total, item) => total + (item.checked ? item.price * item.count : 0), 0);
			},
			isSelectedAll() {
				return this.cartItems.length > 0 && this.cartItems.every(item => item.checked);
			},
		},

		methods: {
			
			// loadCartData() {
			// 	this.cartItems = [{
			// 		url: 'https://img01.hua.com/uploadpic/newpic/5221035.jpg_220x240.jpg',
			// 		content: '深爱（1磅）',
			// 		price: '268',
			// 		count: 1,
			// 		checked: true,
			// 		link: '#'
			// 	}];
			// },
			loadCartData() {
				uni.request({
					url: 'http://fastudy.cc/api/cart/index',
					method: 'GET',
					success: (res) => {
						if (res.data && res.data.code === 1) {
							const d = res.data.data;
		
							// 购物车商品（会自动触发 computed 中的 total_money / isSelectedAll）
							this.cartItems = d.cartItems;
							
							// 
							this.cartItems.push()
							
							// 超值加购 + 关联购买
							this.List_1 = d.list1;
							this.List_2 = d.list2;
		
							// 空购物车推荐双列
							this.recommendListLeft  = d.recommendListLeft;
							this.recommendListRight = d.recommendListRight;
						}
					},
					fail: (err) => {
						console.log('购物车接口请求失败', err);
					}
				});
			},

			handleJump(link) {
				if (!link || link === '#') {
					return;
				}
				uni.navigateTo({
				    url: link
				});
			},
			handleMinus(data) {
				const {
					item,
					index
				} = data;

				if (item.count > 1) {
					item.count--;
					console.log('数量减1，当前数量：', item.count);
				} else {
					uni.showModal({
						title: '提示',
						content: '确认删除此商品吗？',
						confirmColor: '#FF734C',
						success: (res) => {
							if (res.confirm) {
								this.cartItems.splice(index, 1);
							}
						}
					});
				}
			},

			updateTotal_Plus(item) {
				item.count++;
				// TEST
				console.log('数量加1，当前数量：', item.count);
			},

			SelectThis(item) {
				item.checked = !item.checked;
			},

			toggleSelect(e) {
				const isAll = e.value;
				this.cartItems.forEach(item => {
					item.checked = isAll;
				});
			},
			addGoodtoList(item) {
				const existingItem = this.cartItems.find(cartItem => cartItem.url === item.url);

				if (existingItem) {
					console.log('已经在购物车里了，数量加1');
					existingItem.count++;
					return;
				}

				const newItem = {
					url: item.url,
					content: item.content,
					price: item.price,
					count: 1,
					checked: true,
					link: item.link || '#'
				};
				this.cartItems.push(newItem);
			},
		}
	}
</script>

<style lang="scss" scoped>
</style>