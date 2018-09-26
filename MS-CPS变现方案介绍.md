我们是行业内第一家也是独家与阿里巴巴深度合作，建立CPS联盟业务和充分挖掘商品CPS变现的公司。我们拥有最全的sku产品库，目前已经通过API已经和正在对接Aliexpress，淘宝，Lazada，Amazon等大型电商平台以及平台上10W+的品牌卖家的对接，日均有将近100W+的商品对我们的广告位进行填充，填充率可以高达100%。
<br>

### 一、支持的广告样式

| AdType | 状态 |
| --- | --- |
| 横幅 | 支持 |
| 插屏 | 支持 |
| 锁屏广告 | 支持 |
| 通知栏广告 | 支持 |
| 原生 | 开发中 |
| 商品墙 | 开发中 |
| 开屏广告 | 开发中 |

<br>
<br>

### 二、效果图
#### 横幅
<img src="https://raw.githubusercontent.com/mobisummer/cps-sdk-demo/master/res/images/banner.png" width="320">



#### 插屏
<img src="images/interstitial.png" width="320">

#### 锁屏

<img src="images/lockscreen.png" width="320">



#### 通知栏

<img src="images/notification.png" width="320">

### 三、预估收益

| DAU | 俄罗斯($) | 北美($) | 欧洲($) | 东南亚($) | 中东($) |
| --- | --- | --- | --- | --- | --- |
| 10W | 70-100 | 75-90 | 80-100 | 35-50 | 40-60 |

<br>
<br>

### 四、SDK接入文档

#### I.初始化

1. 在build.gralde(project)中添加

   ```groovy
   repositories { 
   	maven { url "https://raw.githubusercontent.com/mobisummer/cps-sdk/master" }
   }
   ```

2. 在build.gradle(module)中添加以下依赖

   ```groovy
   dependencies {
     implementation 'com.google.code.gson:gson:2.8.5'
     implementation "com.ms.mscps:sdk:1.0.9"
   }
   ```

3. 初始化SDK（请尽早初始化SDK）

   ```java
   AdSdk.start(context, "app_id");//app_id请联系商务获取
   ```

#### II.横幅广告

1. 加载&展示广告

   ```java
   BannerAd mBannerAdView = new BannerAd(context);
   youLayout.addView(bannerAd);//在布局中添加view
   AdRequest request = AdRequest.newBuilder().pub("pid").build();//pid请联系商务获取
   bannerAd.loadAd(request);
   ```

2. 设置监听器（可选）

   ```java
   bannerAd.setAdListener(new AdListener() {
     @Override
     public void onAdError(Ad ad, int i, String s) {
          //广告加载出错
     }
     @Override
     public void onAdLoaded(Ad ad) {
          //广告加载完毕
     }
     @Override
     public void onAdShowed(Ad ad) {
          //广告展示
     }
     @Override
     public void onAdClosed(Ad ad) {
          //广告关闭
     }
     @Override
     public void onAdClicked(Ad ad) {
          //广告被点击
     }
   });
   ```

#### III.插屏广告

1. 加载广告

   ```java
   InterstitialAd interstitialAd = new InterstitialAd();
   AdRequest request = AdRequest.newBuilder().pub("pid").build();//pid请联系商务获取
   interstitialAd.loadAd(request);
   ```

2. 展示广告

   ```java
   interstitialAd.showAd();//建议写在监听器的onAdLoaded中
   ```

3. 设置监听器（可选）

   ```java
   interstitialAd.setAdListener(new AdListener() {
     @Override
     public void onAdError(Ad ad, int i, String s) {
          //广告加载出错
     }
     @Override
     public void onAdLoaded(Ad ad) {
          //广告加载完毕
     }
     @Override
     public void onAdShowed(Ad ad) {
          //广告展示
     }
     @Override
     public void onAdClosed(Ad ad) {
          //广告关闭
     }
     @Override
     public void onAdClicked(Ad ad) {
          //广告被点击
     }
   });
   ```
