<template>
  <view class="simple-search">
    <!-- 搜索框区域 -->
    <view class="search-container">
      <view class="search-box">
        <icon type="search" size="20" color="#000"></icon>
        <input 
          v-model="searchText" 
          placeholder="搜索歌曲、歌手" 
          @confirm="doSearch"
        ></input>
        <icon 
          v-if="searchText" 
          type="clear" 
          size="20" 
          color="#999" 
          @click="clearInput"
        ></icon>
      </view>
      <button class="search-btn" @click="doSearch">搜索</button>
    </view>

    <!-- 轮播图 -->
    <view class="carousel-container">
      <swiper 
        indicator-dots 
        autoplay 
        interval="3000" 
        duration="500"
        circular
      >
        <swiper-item 
          v-for="(item, index) in carouselImages" 
          :key="index"
        >
          <image 
            :src="item.imgUrl" 
            mode="widthFix" 
            class="carousel-image"
          ></image>
        </swiper-item>
      </swiper>
    </view>

    <!-- 金刚区 -->
    <uni-grid class="grid" :column="5" :highlight="true" :square="true"
	:showBorder="false">    
      <uni-grid-item v-for="(item, index) in contentBar" :key="index" >
        <view class="grid-item-box">
			<uni-icons fontFamily="CustomFont" :size="25" color="#fff">
				{{item.src}}
			</uni-icons>
			<text class="text">{{item.name}}</text>
		</view>
      </uni-grid-item>
    </uni-grid>
 
     <!-- 个性电台 -->
	 <view class="radio-body">
		 <uni-row>
		 <uni-col :span="9">
			 <view class="radio-image" @click="goToMusicPage">
				 <image :src="content.img"></image>
				 <view class="radio-text">
					 <uni-icons type="headphones" color="#fff" size="60rpx"></uni-icons>
					 <text>{{content.imgTitle}}</text>
				 </view>
			 </view>
		 </uni-col>
		 
		 <!-- 第二列：右侧列表 -->
		 <uni-col :span="15"> 
			 <uni-list-item 
			   v-for="(item, index) in content.list" 
			   :key="index"
			   v-bind:title="item.name" 
			   v-bind:note="item.disc"
			   @click="goToMusicPage"
			 >
				 <template v-slot:footer>
					<image class="slot-image" v-bind:src="item.src" mode="widthFix"></image>
				 </template>
			 </uni-list-item>
		 </uni-col>
		</uni-row>
	 </view>

	 <!-- 音乐列表 -->
	 <view>
		 <!-- 为您推荐 -->
		 <uni-section :title="recommend.title" type="circle">
			 <MusicListComponent :column="3" :list="recommend.list"></MusicListComponent>
		 </uni-section>
		 <!-- 最新专辑 -->
		 <uni-section :title="newest.title" type="circle">
		 			 <MusicListComponent :column="3" :list="newest.list"></MusicListComponent>
		 </uni-section>
		 <!-- 独家内容 -->
		 <uni-section :title="sole.title" type="circle">
		 			 <MusicListComponent :column="3" :list="sole.list"></MusicListComponent>
		 </uni-section>
	 </view>
  </view>
</template>

<script>
	import { contentBar, content, recommend, newest, sole } from '../commons/mock.js';
	import MusicListComponent from './MusicListComponent';
export default {
  name: "MusicTabPage",
  components:{
	  MusicListComponent
  },
  data() {
    return {
      searchText: "",
      showResult: false,
      resultList: [],
	  contentBar,
	  content,
	  recommend,
	  newest,
	  sole,
      carouselImages: [
        {
          imgUrl: "/static/image/bg_img/swiper_image1.jpg"
        },
        {
          imgUrl: "/static/image/bg_img/swiper_image2.jpg"
        },
        {
          imgUrl: "/static/image/bg_img/swiper_image3.jpg"
        }
      ]
    };
  },
  methods: {
    doSearch() {
      if (!this.searchText.trim()) return;
      this.showResult = true;
      this.resultList = [];
    },
    clearInput() {
      this.searchText = "";
      this.showResult = false;
    },
    goToMusicPage() {
      uni.navigateTo({ url: "/pages/music/music" });
    }
  }
};
</script>

<style lang="scss">
.simple-search {
  padding: 20rpx 0;
  background-color: #f5f5f5;
  min-height: 100vh;
}

.search-container {
  display: flex;
  gap: 15rpx;
  margin: -100rpx 20rpx 30rpx; 
  
  .search-box {
    flex: 1;
    display: flex;
    align-items: center;
    background-color: #fff;
    border-radius: 30rpx;
    padding: 15rpx 20rpx;
    border: 1px solid #eee;
    
    input {
      flex: 1;
      margin: 0 10rpx;
      font-size: 28rpx;
      height: 40rpx;
      line-height: 40rpx;
    }
  }
  
  .search-btn {
    width: 120rpx;
    height: 70rpx;
    line-height: 70rpx;
    text-align: center;
    background-color: #3c9cff;
    color: #fff;
    border-radius: 30rpx;
    font-size: 28rpx;
    padding: 0;
  }
}

.carousel-container {
  margin: -26rpx 0rpx 30rpx;
  border-radius: 16rpx;
  overflow: hidden;
  height: 300rpx;
  
  swiper {
    width: 100%;
    height: 100%;
  }
  
  .carousel-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
}

.grid {
    margin: -50rpx 27rpx;
    width: 93%;
}

.grid-item-box {
    flex: 1;
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 30rpx 0;
    background-color: #00b86b;
}

.text {
    margin-top: 15rpx;
    font-weight: 600;
    color: #fff;
}

@font-face {
  font-family: CustomFont;
  src: url('/static/iconfont.ttf') format('truetype');
}

.radio-body {
    margin: 60rpx 20rpx 20rpx;
}

.radio-image {
    position: relative;
    image {
      width: 90%;
      height: 180rpx;
    }
}

.radio-text {
    position: absolute;
    top: 50%; 
    left: 50%; 
    transform: translate(-60%, -50%);
    color: white;
    font-size: 30rpx;
    font-weight: bold;
    text-align: center;
    
    text {
      display: block;
      margin-top: 10rpx;
    }
}

.slot-image {
    display: block;
    margin-right: 10rpx;
    width: 50rpx;
    height: 50rpx;
}
</style>