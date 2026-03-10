<template>
	<view class="container">
		<!-- 背景图片 -->
		<image class="bg-image" src="/static/image/bg/bg1.jpg"
		mode="aspectFill">
		</image>
		<!-- 专辑名称 -->
		<text class="bg-text">{{ albumName }}</text>
		
		<!-- 歌曲列表 -->
		<uni-list>
			<uni-list-chat v-for="(current, index) in audioList" 
			:key="index" 
			:title="current.name"
			:avatar="current.img" 
			:note="current.author"
			badge-text="收听" link @click="goMusic()(current, index)">
			</uni-list-chat>
		</uni-list>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				albumName: "",
				audioList:[]//音乐列表
			};
		},
		// 页面生命周期函数：页面加载时触发
		onLoad(options) {
			 // 打印从其他页面传递过来的参数
			console.log(options);
			
			// 检查是否有直接传递的album对象
			if(options && options.album) {
				try {
					const album = JSON.parse(decodeURIComponent(options.album));
					this.albumName = album.name;
					const albumId = album.id;
					//根据专辑id，获取该专辑下所有歌曲
					this.fetchMusicData(albumId);
				} catch (e) {
					console.error("解析album参数失败:", e);
					uni.showToast({
						title:'参数错误',
						icon:'none'
					});
				}
			} else {
				//获取专辑名称
				this.albumName = options.name;
				//获取专辑Id
				const albumId = options.id;
				//根据专辑id，获取该专辑下所有歌曲
				this.fetchMusicData(albumId);
			}
		},
		methods: {
			//获取指定专辑下所有歌曲
			fetchMusicData(albumId) {
				uni.request({
					url:`https://apifoxmock.com/m1/5460619-0-default/getAlbumById/${albumId}`,
					method:'GET',
					success: (res) => {
						if (res.statusCode === 200) {
							//请求成功
							//console.log(res);
							this.audioList = res.data;
						}else{
							//处理请求失败的情况
							uni.showToast({
								title:'获取音频详情失败,请稍后再试',
								icon:'none'
							});
						}
					},
					fail: (err) => {
						//处理网络错误
						uni.showToast({
							title:'网络错误，请稍后再试',
							icon:'none'
						});
						
					}
				});
			},
			//跳转到歌曲播放页面
			goMusic(current, index) {
				uni.navigateTo({
					url:`/pages/music/music?audioList=${encodeURIComponent(JSON.stringify(this.audioList))}&currentIndex=${index}`
				});
			}
		}
	}
</script>

<style lang="scss">
.container{
	 //背景图片
	 .bg-image {
		 position: relative; // 相对定位
		 width: 100%;
		 height: 30vh;
		 object-fit: cover; // 图片填充方式：保持比例并覆盖整个容器
	 }
	 
	 //专辑名称
	 .bg-text {
		 position: absolute; // 绝对定位
		 top: 25vh;
		 color: #fff;
		 left: 50%;
		 font-size: 55rpx;
		 font-weight: normal;
		 transform: translateX(-50%);
	 }
	
}
</style>