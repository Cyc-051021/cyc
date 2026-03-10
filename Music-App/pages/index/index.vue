<template>
	<view class="container">
		<Tabs>
			<template v-slot:my>
				<text>这是我的界面</text>
			</template>
			
			<template v-slot:music>
				<MusicTabPage />
			</template>
			
			<template v-slot:discover>
				<DiscoverTabPage />
			</template>
		</Tabs>
	</view>
	<!--底部导航栏-->
	
</template>

<script>
	import Tabs from "../../components/Tabs.vue"
	import MusicTabPage from "../../components/MusicTabPage.vue";
	import DiscoverTabPage from "../../components/DiscoverTabPage";
	//注册组件
	export default{
		components: {
			Tabs,
			MusicTabPage,
			DiscoverTabPage
		},
		data() {
			return{
				
			}
		},
		methods:{
			
		}
	}
</script>

<style>
</style>