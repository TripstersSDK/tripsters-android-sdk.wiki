# Android SDK	
> **一个便于第三方应用使用趣皮士问答API的Android SDK**
* tripsters-android-1.0.jar : SDK的jar文件
* tripsters-android-sdk工程 : 使用SDK的demo

## 使用说明
### 配置SDK
1. 将tripsters_sdk.jar加入项目libs文件夹。
2. 在AndroidManifest.xml里配置趣皮士平台上的APP ID。
3. 在子线程中通过com.tripsters.android.net.NetRequest类对趣皮士的相关HTTP网络请求进行异步调用，如需同步调用，com.tripsters.android.task包下对每一个网络请求进行了封装，以供程序在主线程进行代码调用。

### 相关代码
1. AndroidManifest.xml配置

        <application>
            <!-- 其它配置 -->

            <!-- 趣皮士平台上的APP ID -->
            <meta-data
                android:name="tripsters_appid"
                android:value="jieda" />
        </application>

2. 使用消息推送
> 趣皮士后台使用了百度云推送进行消息推送，如果让程序支持趣皮士的消息推送，需要软件自行集成百度云推送，集成方式参见百度云推送Android SDK开发文档[http://push.baidu.com/doc/android/api](http://push.baidu.com/doc/android/api)。
> （代码实现可参考tripsters-android-sdk工程）
