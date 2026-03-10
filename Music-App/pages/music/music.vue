<template>
  <view class="container">
    <!-- 全屏音频背景图片 -->
    <image 
      class="fullscreen-image"
      :src="currentAudio.img"  
      mode="aspectFill"
    ></image>
	
    <!-- 上一首按钮 -->
    <image src="/static/image/icons/last_music.png"
           class="control-button last-music"
           @click="previousSong">
    </image>

    <!-- 旋转图标 -->
    <view class="playing-icon">
      <image 
        :src="currentAudio.img"  
        class="rotate-icon"
        mode="aspectFill" 
      />
    </view>

    <yz-audio ref="audioPlayer" class="audio-controls">
      <!-- 自定义按钮 -->
      <template v-slot:extraCtrls>
        <uni-icons type="turn-filled" size="25" color="white" />
        <uni-icons type="pulldown" size="25" color="white" />
        <uni-icons fontFamily="CustomFont"
                   size="26"
                   color="white">
          &#xe633;
        </uni-icons>
        <uni-icons type="heart-filled" size="25" color="#fff"></uni-icons>
        <uni-icons type="cloud-download-filled" size="25" color="#fff"></uni-icons>
      </template>
    </yz-audio>

    <!-- 下一首按钮 -->
    <image src="/static/image/icons/next_music.png"
           class="control-button next-music"
           @click="nextSong">
    </image>
  </view>
</template>

<script>
import yzAudio from '../../components/yz-audio/yz-audio';
import { audioList } from '../../commons/mock';
export default {
  components: { yzAudio },
  data() {
    return {
      audioList,
      currentIndex:0
    };
  },
  computed: {
    // 新增：获取当前音频信息
    currentAudio() {
      return this.audioList[this.currentIndex] || {};
    }
  },
  methods: {
	  
    updateAudioPlayer() {
      let currentAudio = this.currentAudio;
      var audioPlayer = this.$refs.audioPlayer;
      if (audioPlayer && currentAudio.src) {
		  audioPlayer.setName(currentAudio.name);
		  audioPlayer.setSinger(currentAudio.author);
        audioPlayer.setSrc(currentAudio.src);
        audioPlayer.setPoster(currentAudio.img);
      }
    },
    // 完善上一首逻辑
    previousSong() {
      if (this.audioList.length === 0) return;
      this.currentIndex = (this.currentIndex - 1 + this.audioList.length) % this.audioList.length;
      this.updateAudioPlayer();
    },
    // 完善下一首逻辑
    nextSong() {
      if (this.audioList.length === 0) return;
      this.currentIndex = (this.currentIndex + 1) % this.audioList.length;
      this.updateAudioPlayer();
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.updateAudioPlayer();
    });
  }
};
</script>

<style lang="scss">
.container {
  width: 100%;
  height: 100vh;
  position: relative;

  .fullscreen-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: blur(2px);
    position: absolute;
    top: 0;
    left: 0;
  }

  .control-button {
    position: absolute;
    top: 45%;
    width: 80rpx;
    height: 80rpx;
    z-index: 10;

    &.last-music {
      left: 10%;
      opacity: 0.4;
    }

    &.next-music {
      right: 10%;
      opacity: 0.4;
    }
  }

  .playing-icon {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: 5;

    .rotate-icon {
      width: 400rpx;
      height: 400rpx;
      border-radius: 50%;
      animation: spin 8s linear infinite;
      opacity: 0.55;
      transform-origin: center;
    }
  }

  // 合并音频控制组件样式
  .audio-controls {
    position: absolute;
    bottom: 50rpx; /* 统一使用 rpx 适配 */
    left: 10px;
    right: 10px;
    z-index: 10;
    opacity: 0.5;
	
  }
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@font-face {
  font-family: CustomFont;
  src: url('/static/iconfont.ttf');
}
</style>