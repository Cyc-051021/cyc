<template>
  <view>
    <!-- 歌曲收藏列表 -->
    <view class="audio-list" v-for="current in audioList" :key="current.id">
      <audio :src="current.src" :poster="current.img" :name="current.name" :author="current.author" controls></audio>
      <uni-icons type="trash-filled" size="60" color="red" @click="showDeleteDialog(current)"></uni-icons>
    </view>

    <!-- 确认取消收藏弹窗 -->
    <uni-popup ref="deleteDialog" type="dialog">
      <uni-popup-dialog 
        title="取消收藏" 
        :content="`您确定要取消收藏歌曲《${currentToDelete.name}》吗？`"
        @confirm="confirmDelete(currentToDelete.id)"
      >
      </uni-popup-dialog>
    </uni-popup>
  </view>
</template>

<script>
export default {
  data() {
    return {
      audioList: [],
      currentToDelete: {},
    };
  },
  methods: {
    // 获取歌曲收藏初始数据
    fetchMusicData() {
      uni.request({
        url: "https://apifoxmock.com/m1/5460619-0-default/getAllFavorite",
        method: 'GET',
        success: (res) => {
          if (res.statusCode === 200) {
            this.audioList = res.data;
          }
        },
        fail: (err) => {
          uni.showToast({
            title: '网络错误，请稍后再试',
            icon: 'none'
          });
        }
      });
    },

    // 显示删除确认框
    showDeleteDialog(current) {
      this.currentToDelete = current; // 先赋值
      this.$refs.deleteDialog.open(); // 再打开弹窗
    },

    // 确认删除
    confirmDelete(id) {
      uni.request({
        url: `https://apifoxmock.com/m1/5460619-0-default/deleteFavoriteById/${id}`,
        method: 'DELETE',
        success: (res) => {
          if (res.statusCode === 200) {
            uni.showToast({ title: res.data.message || '删除成功' });
            // 前端手动更新列表
            this.audioList = this.audioList.filter(song => song.id !== id);
            this.$refs.deleteDialog.close();
          } else {
            uni.showToast({ title: res.data.message || "删除失败", icon: 'error' });
          }
        },
        fail: (err) => {
          uni.showToast({ title: '网络错误，请稍后再试', icon: 'none' });
        }
      });
    }
  },

  onLoad() {
    this.fetchMusicData();
  }
}
</script>

<style lang="scss">
  .audio-list {
    margin:0;
    padding: 10rpx;
    border-bottom: solid #eee;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
</style>