<template>
	<view class="">
		<view class="bg-white fixed flex align-center " :style="{paddingTop: statusBarHeight + 'px'}"
			style="z-index: 9; padding-bottom: 10px; position: fixed; width: 100%;">

			<text class="text-black text-xxl padding-left-sm" style="font-weight: bold;">{{ pageConfig.title }}</text>

			<view>
				<u-popup :show="show" :round="20" mode="bottom" :closeOnClickOverlay="true" @close="close">
					<view style="height: 600px;">
						<view class="cu-bar">
							<view class="action"></view>
							<view class="content" style="font-weight: bold;">{{ pageConfig.location.modalTitle }}</view>
							<view class="action cuIcon-close" @click="show = false"></view>
						</view>

						<view class="flex">
							<view class="flex" v-for="(item, index) in chooseList" :key="index"
								@tap="resetToProvince(index)">
								<view class="text-black margin-left-xl"
									:style="item.qingxuanze === '请选择' ? 'border-bottom: 2px solid #FF734C;' : ''">
									{{item.choice}}
								</view>
							</view>
						</view>

						<block v-if="isLevelOne">
							<view class="margin-sm text-black" style="font-weight: bold;">
								{{ pageConfig.location.hotCityTitle }}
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
							{{ pageConfig.location.swipeTitle }}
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
						<text class="cuIcon-location round" style="font-size: 24rpx;">
							{{ selectedAddress || pageConfig.location.placeholder }}
						</text>
					</u-button>
				</view>
			</view>
		</view>

		<view class="" style="width: 100%;" :style="{height: statusBarHeight + 45 + 'px'}"></view>
	</view>
</template>

<script>
	import {
		pinyin
	} from 'pinyin-pro';

	export default {
		props: {
			pageConfig: {
				type: Object,
				default: () => ({})
			}
		},
		data() {
			return {
				statusBarHeight: 0,
				show: false,
				selectedAddress: '',
				nowList: [],
				chooseList: [{
					choice: '请选择',
					qingxuanze: '请选择'
				}],
				hotCities: ['北京', '上海', '广州', '深圳', '杭州', '南京', '苏州', '天津', '武汉', '长沙', '重庆', '成都'],
				validIndexList: ['A', 'B', 'C', 'F', 'G', 'H', 'J', 'L', 'M', 'N', 'Q', 'S', 'T', 'X', 'Y', 'Z'],
				placesList: [
					[{
						city: '安徽',
						place: [{
							'合肥市': ['蜀山区', '包河区', '庐阳区']
						}, {
							'芜湖市': ['镜湖区', '弋江区', '鸠江区']
						}]
					}],
					[{
						city: '北京',
						place: ['朝阳区', '海淀区', '昌平区', '丰台区']
					}],
					[{
						city: '重庆',
						place: ['渝中区', '江北区', '沙坪坝区', '南岸区']
					}],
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
					[{
						city: '辽宁',
						place: [{
							'沈阳市': ['和平区', '沈河区', '铁西区']
						}, {
							'大连市': ['中山区', '西岗区', '沙河口区']
						}]
					}],
					[{
						city: '澳门',
						place: ['花地玛堂区', '大堂区', '氹仔', '路环']
					}],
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
					[{
						city: '青海',
						place: [{
							'西宁市': ['城西区', '城中区', '城东区']
						}]
					}],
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
					[{
						city: '云南',
						place: [{
							'昆明市': ['五华区', '盘龙区', '官渡区']
						}, {
							'大理州': ['大理市', '祥云县']
						}]
					}],
					[{
						city: '浙江',
						place: [{
							'杭州市': ['西湖区', '滨江区', '余杭区']
						}, {
							'宁波市': ['海曙区', '鄞州区', '北仑区']
						}]
					}]
				],
			}
		},
		computed: {
			isLevelOne() {
				return this.chooseList.length === 1 && this.chooseList[0].qingxuanze === '请选择';
			}
		},
		mounted() {
			// 组件初始化
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
			this.nowList = this.formatDisplayList(this.placesList);
		},
		methods: {
			close() {
				this.show = false;
			},
			// 格式化列表显示数据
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
							displayName: name,
							raw: cell
						};
					});
				});
			},
			// 点击列表项
			onItemClick(cell) {
				let name = '';
				let children = null;

				if (typeof cell === 'string') {
					name = cell;
				} else if (cell.city) {
					name = cell.city;
					children = cell.place;
				} else {
					name = Object.keys(cell)[0];
					children = cell[name];
				}

				let currentIndex = this.chooseList.findIndex(item => item.qingxuanze === '请选择');
				if (currentIndex !== -1) {
					this.chooseList[currentIndex].choice = name;
					this.chooseList[currentIndex].qingxuanze = '已选择';
				}

				if (children && children.length > 0) {
					this.chooseList.push({
						choice: '请选择',
						qingxuanze: '请选择'
					});
					this.renderNextLevel(children);
				} else {
					this.finishSelection();
				}
			},
			// 渲染下一级（带拼音索引排序）
			renderNextLevel(rawChildren) {
				let grouped = {};
				rawChildren.forEach(item => {
					let name = typeof item === 'string' ? item : (item.city ? item.city : Object.keys(item)[0]);
					let letter = this.getPinyinInitial(name);
					if (!grouped[letter]) grouped[letter] = [];
					grouped[letter].push(item);
				});

				let letters = Object.keys(grouped).sort();
				let newList = letters.map(l => grouped[l]);
				this.validIndexList = letters;
				this.nowList = this.formatDisplayList(newList);
			},
			// 获取拼音首字母
			getPinyinInitial(name) {
				if (!name) return 'A';
				const char = name.charAt(0);
				let initial = pinyin(char, {
					pattern: 'first',
					toneType: 'none'
				});
				initial = initial.toUpperCase();
				return /^[A-Z]$/.test(initial) ? initial : '#';
			},
			// 热门城市点击处理
			onHotCityClick(name) {
				let targetCell = this.findCityData(name);
				this.onItemClick(targetCell);
			},
			findCityData(name) {
				for (let group of this.placesList) {
					let target = group.find(item => item.city.includes(name));
					if (target) return target;
				}
				return name;
			},
			// 重置到省份选择
			resetToProvince(index) {
				if (index === 0) {
					this.chooseList = [{
						choice: '请选择',
						qingxuanze: '请选择'
					}];
					this.nowList = this.formatDisplayList(this.placesList);
					this.validIndexList = ['A', 'B', 'C', 'F', 'G', 'H', 'J', 'L', 'M', 'N', 'Q', 'S', 'T', 'X', 'Y', 'Z'];
				}
			},
			// 完成选择
			finishSelection() {
				let fullPath = this.chooseList.map(item => item.choice).join(' ');
				this.selectedAddress = fullPath;
				this.show = false;
				// 选完后将地址传给父组件，如果父组件需要的话
				this.$emit('address-change', fullPath);
			}
		}
	}
</script>

<style>
</style>