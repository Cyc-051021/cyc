<template>
    <view class="container">
        <!--顶部图像 -->
        <image src="/static/image/bg_img/swiper_gif.gif" mode="aspectFill" class="header-image"></image>
        
        <!--分段器tab-->
        <view class="tab">
            <uni-segmented-control :current="current" :values="items" :style-type="styleType"
            :inActiveColor="inActiveColor" :active-color="activeColor" @clickItem="onClickItem"></uni-segmented-control>
        </view>
        <view class="content">
            <!--登录面板-->
            <view v-if="current === 0">
                <view>
                    <uni-forms ref="baseForm" :modelValue="loginData" :rules="loginRules">
                        <uni-forms-item label="账号" required name="username">
                            <uni-easyinput placeholder="请输入账号" v-model="loginData.username"></uni-easyinput>
                        </uni-forms-item>
                        <uni-forms-item label="密码" required name="password">
                            <uni-easyinput placeholder="请输入密码" type="password" v-model="loginData.password"></uni-easyinput>
                        </uni-forms-item>
                    </uni-forms>
                </view>
                <button  @click="login">登录</button>
            </view>
            
            <!--注册面板-->
            <view v-if="current === 1">
                <view>
                    <uni-forms ref="rigeForm" v-model="registerData" :rules="rigeRules">
                        <uni-forms-item label="账号" required name="username">
                            <uni-easyinput placeholder="请输入账号" v-model="registerData.username"></uni-easyinput>
                        </uni-forms-item>
                        <uni-forms-item label="密码" required name="password">
                            <uni-easyinput placeholder="请输入密码" type="password" v-model="registerData.password"></uni-easyinput>
                        </uni-forms-item>
                        <uni-forms-item label="手机号" required name="phoneNumber">
                            <uni-easyinput placeholder="请输入手机号" v-model="registerData.phoneNumber"></uni-easyinput>
                        </uni-forms-item>
                    </uni-forms>
                </view>
                <button @click="register">注册</button>
            </view>
        </view>
        <!--跳转首页-->
        <view style="text-align: center; font-weight: bold;">
            <text @click="goToHome" style="color: #00ccff; cursor: pointer;">返回首页</text>
        </view>
    </view>
</template>

<script>
    export default {
        data() {
            return {
                //tab按钮名称
                items:['登录','注册'],
                //tab按钮未激活颜色
                inActiveColor:"#fff",
                //默认激活页面索引
                current:0,
                //tab按钮激活颜色
                activeColor:'#00ccff',
                //按钮默认样式
                styleType:'button',
                //登录数据
                loginData:{
                    username:'',
                    password:''
                },
                //注册数据
                registerData:{
                    username:'',
                    password:'',
                    phoneNumber:''
                },
                //表单验证规则
                rigeRules: {
                    username:{
                        rules:[{
                            required:true,//必须参数
                            errorMessage:"请输入用户名",//错误提示信息
                        },
                        {
                            minLength:3,//账户名长度最小值
                            maxLength:5,//长度最大值
                            errorMessage:'姓名长度在{minLength}到{maxLength}个字符'
                        },
                        ]
                    },
                    password:{
                        rules:[{
                            required:true,
                            errorMessage:"请输入密码"
                        }]
                    },
                    phoneNumber:{
                        rules: [{
                            required: true,
                            errorMessage:"请输入电话"
                        }]
                    }
                },
                //表单验证规则
                loginRules: {
                    username:{
                        rules:[{
                            required:true,//必须参数
                            errorMessage:"请输入用户名",//错误提示信息
                        },
                        {
                            minLength:3,//账户名长度最小值
                            maxLength:5,//长度最大值
                            errorMessage:'姓名长度在{minLength}到{maxLength}个字符'
                        },
                        ]
                    },
                    password:{
                        rules: [{
                                required: true,
                                errorMessage:"请输入密码"
                    }]
                }
            },
            }
        },
        methods:{
            //切换面板
            onClickItem(e) {
                if (this.current !== e.currentIndex) {
                    this.current = e.currentIndex
                }
            },
 // 登录
 async login() {
   let _that = this;
   try {
     uni.showLoading({ title: '登录中...', mask: true });
     // 1. 表单验证
     await this.$refs.baseForm.validate();
     console.log('表单验证通过，模拟登录成功');
 
     // 2. 跳过接口，直接模拟登录成功（重点修改）
     const loginSuccessUser = {
       username: this.loginData.username,
       password: this.loginData.password,
       id: 1 // 模拟用户ID，确保缓存有值
     };
     uni.setStorageSync('userData', loginSuccessUser); // 强制存入缓存
 
     // 3. 提示并跳转
     uni.showToast({ title: '登录成功', icon: 'success', duration: 1500 });
     setTimeout(() => {
       uni.switchTab({
         url: "/pages/my/my",
         fail: (err) => {
           console.error('跳转失败原因:', err); // 关键：打印具体错误
           uni.showToast({ title: `跳转失败:${err.errMsg}`, icon: 'none' });
         }
       });
     }, 1500);
 
   } catch (error) {
     uni.showToast({ title: error?.errorMessage || '请完善登录信息', icon: 'none' });
     console.error('登录异常:', error);
   } finally {
     uni.hideLoading();
   }
 },// 注册
              async register() {
                const _that = this;
            
                try {
                  uni.showLoading({ title: '注册中...', mask: true });
            
                  // 表单验证
                  const ress = await this.$refs.rigeForm.validate();
                  console.log('注册表单验证通过:', ress);
            
                  // 发起注册接口请求
                  const [err, res] = await new Promise((resolve) => {
                    uni.request({
                      url: "https://apifoxmock.com/m1/5460619-0-default/register",
                      method: 'POST',
                      data: _that.registerData,
                      header: { 'Content-Type': 'application/json' },
                      success: (resp) => resolve([null, resp]),
                      fail: (error) => resolve([error, null])
                    });
                  });
            
                  if (err) {
                    uni.showToast({ title: "注册失败，网络错误", icon: "error", duration: 2000 });
                    console.error('注册网络错误:', err);
                    return;
                  }
            
                  const responseData = res.data;
                  if (responseData.statusCode === 200) {
                    // 注册成功：保存用户信息到本地缓存（供本地登录校验）
                    uni.setStorageSync("currentUser", _that.registerData);
                    
                    uni.showToast({
                      title: responseData.message || '注册成功',
                      icon: 'success',
                      duration: 1500,
                      success: () => {
                        setTimeout(() => {
                          _that.current = 0; // 切换到登录页
                          _that.registerData = { username: '', password: '', phoneNumber: '' }; // 清空表单
                        }, 1500);
                      }
                    });
                  } else if (responseData.statusCode === 400 || responseData.statusCode === 401) {
                    uni.showToast({
                      title: responseData.message || '参数错误',
                      icon: 'none',
                      duration: 2000
                    });
                  } else {
                    uni.showToast({ title: "注册失败", icon: 'error', duration: 1500 });
                  }
            
                } catch (error) {
                  uni.showToast({ title: "请完善注册信息", icon: "none", duration: 1500 });
                  console.error('注册表单验证失败:', error);
                } finally {
                  uni.hideLoading();
                }
              },

             // 跳转到首页
              goToHome() {
                uni.switchTab({
                  url: '/pages/index/index'
                })
              }
        }
    }
</script>

<style lang="scss">
    //背景图
    .header-image {
        width: 100%;
        height: 28vh;
        border-radius: 0 0 50% 50%;
    }
    //分段器和面板
    .tab,
    .content {
        margin: 100rpx 100rpx 10rpx 100rpx;
        //按钮
        button {
            margin-top: 50rpx;
            background-color: #00ccff;
            color: #fff;
        }
    }
</style>