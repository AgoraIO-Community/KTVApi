## v4.5.3.12

发布日期：2026-12-30

##### 1、适配 RTC SDK 4.5.3 系列，更新播放器和音乐内容中心回调接口。

##### 2、iOS Demo 切换到 CocoaPods 国内源并升级 Agora RTC SDK，补充播放器缓存、播放统计及扩展响应回调。

##### 3、修复 iOS 原唱、伴奏音轨切换，版权音乐使用 `setPlayMode`，本地音乐使用播放器音轨选择接口。

##### 4、Android 同步升级 RTC SDK，补充蓝牙权限、16 KB 页面兼容配置及歌曲加载失败提示。

## v4.3.0

##### 1、完善数据上报模块以及日志写入模块

## v4.0.0

##### 1、新增 removeMusic 接口, 支持打断版权音乐下载并删除本地缓存

##### 2、将 setOnMicMute 接口改为 muteMic, 该 API 适用于 K 歌场景中开关麦克风的逻辑

##### 3、Android 版本将 KTVAPI 的 log 写入 SDKLog 中

##### 4、优化合唱者也应用了导唱模块导致浪费资源的问题


## v3.3.2

##### 1、修正 iOS KTVAPI 伴唱默认未播放伴奏问题



## v3.3.1

##### 1、修正 Android KTVAPI 在4.1.1.17版本 RTC SDK 上加入合唱子频道的回调重复触发问题

##### 2、修正 renewToken 后未更新合唱子频道 token 导致的无法加入合唱子频道的问题



## v3.3.0

##### 1、KTVApiConfig

新增参数musicType: 音乐类型，默认为mcc曲库

##### 2、KTVMusicType

新增类型

~~~
/**
	* KTV歌曲类型
	* @param SONG_CODE mcc版权歌单songCode
	* @param SONG_URL 本地歌曲地址url
  */
  enum class KTVMusicType(val value: Int) {
  	SONG_CODE(0),
  	SONG_URL(1)
  }
~~~

##### 3、enableProfessionalStreamerMode

新增接口, 专业模式开关, 开启专业模式后, 场景化api会针对耳机/外放采用不同的音频配置
