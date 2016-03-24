## Tripsters Android SDK (Android Studio版)
> **一个便于第三方应用使用趣皮士问答API的Android SDK**

### 文件说明
* tripsters-android-lib-1.0.aar : sdk的lib文件

* lib module: lib的源代码，aar文件由该工程生成

* app module: sdk的示例，使用了lib文件

### 配置SDK
1. 申请趣皮士平台上的appid（请发邮箱到 wendong.li@tripsters.cn 进行申请）

2. 将tripsters-android-lib-1.0.aar加入到项目的libs文件夹

3. 配置项目的gradle

    > 在android标签下添加以下内容

        android {
            // 其他配置

            repositories {
                flatDir {
                    dirs 'libs'
                }
            }

            packagingOptions {
                exclude 'META-INF/NOTICE'
                exclude 'META-INF/LICENSE'
            }
        }

    > 添加依赖

        dependencies {
            // 其他依赖

            compile(name: 'tripsters-android-lib-1.0', ext: 'aar')
        }

4. 在AndroidManifest.xml里配置在趣皮士平台上申请的appid

        <application>
            <!-- 其它配置 -->

            <!-- 趣皮士平台上的APP ID -->
            <meta-data
                android:name="tripsters_appid"
                android:value="您在趣皮士申请的appid" />
        </application>

5. 使用趣皮士lib（集成趣皮士消息推送，如不集成见6）

    > 在项目的Application的onCreate回调中初始化lib库

        @Override
        public void onCreate() {
            super.onCreate();

            TripstersManager.init(this, new TripstersPushMessageReceiver.PushMessageListener() {
                @Override
                public void onPushAnswerArrived() {
                    // 问题回复消息到达的处理
                    // IntentUtils.sendUnreadChangedBroadcast(TripstersSampleApplication.this);
                }

                @Override
                public void onPushAnswerClicked() {
                    // 问题回复消息点击的处理
                    // onReceivedAnswerClicked(TripstersSampleApplication.this);
                    // 
                    // IntentUtils.sendUnreadChangedBroadcast(TripstersSampleApplication.this);
                }
            });
        }

    > 在调用趣皮士用户登录接口成功后更新用户push信息

        new LoginTask(TripstersManager.mContext, appuid, nickname, avatar, gender, location,
                    new LoginTaskResult() {
                        @Override
                        public void onTaskResult(UserInfoResult result) {
                            // 用户登录成功
                            if (ErrorToast.getInstance().checkNetResult(result)) {
                                // 用户登录成功后的其他操作

                                // 如果注册push功能，用户登陆成功后需更新push信息
                                TripstersManager.updateUserInfo(result.getUserInfo());
                            }
                        }
                    }).execute();

6. 使用趣皮士lib（不集成趣皮士消息推送，如集成见5）

    > 在项目的Application的onCreate回调中初始化lib库

        @Override
        public void onCreate() {
            super.onCreate();

            TripstersManager.init(this);
        }

7. 此时您可以使用com.tripsters.android.net.NetRequest里的方法对趣皮士的网络接口进行调用了，方法返回的都是com.tripsters.android.model里的model对象

### 其他说明
1. 如何使用趣皮士网络接口和model
> 在子线程中通过com.tripsters.android.net.NetRequest类对趣皮士的相关HTTP网络请求进行异步调用，如需同步调用，com.tripsters.android.task包下对每一个网络请求进行了封装，以供程序在主线程进行代码调用。

2. 消息推送说明
> 趣皮士的lib使用了百度云推送进行消息推送，集成方式参见lib源代码，集成说明参见百度云推送Android SDK开发文档[http://push.baidu.com/doc/android/api](http://push.baidu.com/doc/android/api)。