<template>
	<view class="top">
		<view class="bar">
			<view class="tab-item" v-for="(tab,index) in tabs" :key="index"
			:class="{active: currentTab === tab.name}"
			@click="switchTab(tab.name)">
				{{tab.title}}
			</view>
		</view>
		<slot :name="currentTab"></slot>
	</view>
</template>

<script>
	export default {
		name:"Tabs",
		data() {
			return {
				//当前被选中的数据
				currentTab:'music',
				//tab数据
				tabs: [
				{
					name: 'music',
					title: '音乐馆'
				},
				{
					name: 'discover',
					title: '发现'
				}]
				
			};
		},
		methods:{
			//动态切换tab
			switchTab(tabName) {
				this.currentTab = tabName
			}
		}
	}
</script>

<style lang="scss" scoped>
	.top{
		width: 100%;
		box-sizing: border-box;//确保宽度为100%
		font-size: 32upx;
		
		.bar{
			//菜单导航
			display: flex;
			justify-content: center;
			line-height: 100rpx;
			background-color: #00c273;
			color: #fff;
			height: 15vh;
			
			.tab-item{
				//tab文字之间的间距
				margin: 0 10rpx;
			}
			//Tab菜单激活效果
			.active{
				color: black;
				font-size: 45rpx;
				font-weight: bold;
			}
		}
	}

</style>