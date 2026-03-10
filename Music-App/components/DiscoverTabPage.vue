<template>
  <view class="container">
    <view>
      <!-- 搜索框 -->
      <uni-search-bar cancelButton="none" :focus="true" 
      placeholder="请输入歌手名称" v-model="searchValue" @confirm="search">
        <template v-slot:searchIcon>
          <uni-icons color="#00ccff" size="18" type="search" />
        </template>
      </uni-search-bar>
    </view>
    <!-- 专辑列表：专辑列表数据不为空时显示 -->
    <view v-if="albumList.length>0">
      <uni-grid :column="2" :highlight="true" :showBorder="false">
        <uni-grid-item v-for="(album, index) in albumList" :key="index">
          <view class="grid-item-box" @click="goToZuanji(album)">
            <image :src="album.coverImage" mode="aspectFill"></image>
            <view class="grid-info">
              <text class="text">{{ album.name }}</text>
              <text class="text">{{ album.artist }}</text>
            </view>
          </view>
        </uni-grid-item>
      </uni-grid>
    </view>
    
    <!-- 错误提示:专辑列表为空显示 -->
   <view v-else class="empty-container">
     <text class="empty-text">暂无记录</text>
     <image src="/static/10.png" class="empty-image" />
   </view>
  </view>
</template>

<script>
  export default {
    name: "DiscoverTabPage",
    data() {
      return {
        albumList: [], // 用于存储专辑列表响应数据
        searchValue: "" // 搜索关键词
      };
    },
    methods: {
      // 获取专辑数据
      getAlbumList() {
        uni.request({
          url: `https://apifoxmock.com/m1/5460619-0-default/getAlbumList`, // 获取默认专辑列表的接口
          method: 'GET', // 请求方式为GET
          success: (res) => { // 请求成功回调
            if (res.statusCode === 200) { // 接口返回成功状态（HTTP 200）
              this.albumList = res.data.data; // 将接口返回的专辑数据赋值给albumList，驱动页面渲染
            } else {
              console.error('获取专辑列表失败：', res.message || '未知错误'); // 打印错误信息
            }
          },
          fail: (err) => { // 请求失败回调（如网络错误）
            console.error('请求失败：', err); // 打印失败原因
          }
        });
      },
      // 搜索功能
      async search() {
        // 未输入搜索关键词
        if (!this.searchValue) {
          this.getAlbumList();
          return;
        }

        // 对搜索关键词进行 URL 编码
        const encodedKeyword = encodeURIComponent(this.searchValue);

        // 将输入的关键字 keyword 作为参数补充到请求路径中
        const response = await uni.request({
          url: `https://apifoxmock.com/m1/5460619-0-default/getAlbumByKeyword?keyword=${encodedKeyword}`,
          method: 'GET',
          success: (res) => {
            console.log(res);
            if (res.data.statusCode === 200) {
              // 搜索成功,将搜索结果赋值给专辑列表数据 albumList,从而重新渲染专辑列表
              this.albumList = res.data.data;
            } else if (res.data.statusCode === 400) {
              // 未找到符合结果的搜索数据,让专辑列表数据为空
              this.albumList = []
            }
          },
          fail: (err) => {
            console.log(err);
          }
        });
      },
	  // 跳转到专辑页面
	  goToZuanji(album) {
		  uni.navigateTo({
		  	url: `/pages/zuanji/zuanji?album=${encodeURIComponent(JSON.stringify(album))}`
		  });
	  }
    },
    created() {
      this.getAlbumList();
    },
  }
</script>

<style lang="scss">
  .container {
    padding: 0 20rpx;
    font-size: 14px;
    line-height: 24px;

    // 专辑
    .grid-item-box {
      position: relative;
      padding: 10rpx;
      width: 95%;
      height: 300rpx;

      // 专辑图片
      image {
        width: 98%;
        height: 100%;
        border-radius: 20rpx;
      }

      // 专辑信息
      .grid-info {
        position: absolute;
        width: 80%;
        bottom: 5%;
        left: 6%;
        background-color: #00c273;
        color: #fff;
        padding: 10rpx;
        border-radius: 10rpx;

        .text {
          font-weight: bold;
          text-align: center;
        }
      }
    }
	/* 容器样式 */
	.empty-container {
	  text-align: center;
	  display: flex;
	  flex-direction: column;
	  align-items: center;
	  padding: 60rpx 20rpx; /* 增加内边距，避免内容贴边 */
	}
	
	/* 文字样式 */
	.empty-text {
	  font-weight: bold;
	  color: #666; /* 灰色文字更适合空状态 */
	  margin-bottom: 20rpx; /* 文字与图片的间距 */
	  font-size: 28rpx; /* 适当调整字号 */
	}
	
	/* 图片样式 */
	.empty-image {
	  width: 220rpx; /* 固定宽度 */
	  height: 220rpx; /* 固定高度（根据图片比例调整） */
	  object-fit: contain; /* 保持图片比例，完整显示 */
	  opacity: 0.75; /* 轻微淡化，避免视觉过重 */
	}
  }
</style>