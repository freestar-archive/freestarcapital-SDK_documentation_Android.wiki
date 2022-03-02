<a href="https://github.com/freestarcapital/SDK_documentation_Android/wiki/Change-Log">Change Log</a>

Freestar provides an effective ad mediation solution.  The Freestar mediation method is universal auction, not the traditional waterfall.  Universal auction is more sophisticated than waterfall and provides, by far, the best eCPM.
This document describes how to integrate the Freestar SDK into your native Android app quickly and easily.  This repo is a fully integrated Android sample app.  Feel free to clone it, open with Android Studio and run it on a device.

<blockquote>
  Note: You can remotely toggle on/off any of the following ad providers as you see fit using our web dashboard.  
  <i>All</i> applicable providers are enabled by default.
</blockquote>

<h2>Supported Ad Partners</h2>

<table>
  <tr>  <td>Ad Provider</td><td>SDK Version</td><td>Ad Unit Types</td></tr>
  <tr>  <td>Amazon TAM</td> <td>9.2.1</td>  <td>Fullscreen Interstitial, Banner 300x250, 320x50, 728x90</td> </tr>  
  <tr>  <td>AdColony</td> <td>4.6.4</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50, 728x90</td> </tr>
  <tr>  <td>AppLovin</td> <td>11.1.2</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50, 728x90</td>  </tr>
  <tr>  <td>Criteo</td> <td>4.4.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50</td> </tr>
  
  <tr>  <td>Facebook</td> <td>6.8.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50, Native</td> </tr>
  <tr>  <td>Admob</td> <td>20.5.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50, 728x90, Native</td> </tr>
  <tr>  <td>Google Ads Manager</td> <td>20.5.0</td>  <td>Fullscreen Interstitial & Rewarded, 300x250, 320x50, 728x90, Native</td> </tr>
  <tr>  <td>Google IMA SDK</td> <td>3.23.0</td>  <td>Preroll</td> </tr>
  
  <tr>  <td>MoPub</td> <td>5.18.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50, 728x90, Native</td> </tr>
  <tr>  <td>Nimbus</td> <td>1.10.4</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50, 728x90, Preroll</td> </tr>
  <tr>  <td>Tapjoy</td> <td>12.4.2</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>Unity Ads</td> <td>3.7.5</td>  <td>Fullscreen Interstitial & Rewarded, Banner 320x50, 728x90</td> </tr>
  <tr>  <td>Vungle</td> <td>6.10.4</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, 320x50, 728x90</td> </tr>
  <tr>  <td>Pangle</td> <td>3.6.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 320x50, 300x250, Native</td> </tr>
  <tr>  <td>HyprMX</td> <td>6.0.1</td>  <td>Fullscreen Interstitial & Rewarded, 300x250, 320x50, 728x90</td> </tr>
  <tr>  <td>Yahoo/Verizon</td> <td>1.14.0</td>  <td>Fullscreen Interstitial, 300x250, 320x50</td> </tr>
</table>

<h2>Getting Started</h2>
Follow the simple steps below to start monetizing with Freestar Ads in your native Android app today!

<h2>Project Setup</h2>

<h3>Modify Gradle</h3>

Merge in the following repositories to your <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/build.gradle">TOP-LEVEL build.gradle</a>:

https://github.com/freestarcapital/SDK_documentation_Android/blob/master/build.gradle  (top-level build.gradle example)

<pre>
repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
        maven { url 'https://freestar.jfrog.io/artifactory/freestar-mediation-android-sdk' }
        maven { url 'https://s3.amazonaws.com/moat-sdk-builds' }
        maven { url 'https://sdk.tapjoy.com/' }
        maven { url 'https://artifact.bytedance.com/repository/pangle' }
        maven { url 'https://hyprmx.jfrog.io/artifactory/hyprmx' }
        maven { url 'https://adsbynimbus-public.s3.amazonaws.com/android/sdks' }
        maven { url 'https://artifactory.verizonmedia.com/artifactory/maven/' }    
}
</pre>

Use build tools version 4.0.1 or greater:

<pre>
buildscript {

    dependencies {
        classpath("com.android.tools.build:gradle:4.0.1")  //Make sure to use 4.0.1  or greater
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}
</pre>

<h3>Modify app-level build.gradle</h3>

Merge the following into your <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/build.gradle">APP-LEVEL build.gradle</a>:

<pre>
android {

    compileSdkVersion 31
    
    defaultConfig {

        minSdkVersion 19  //Important: 19 is the minimum SDK int level supported!
        targetSdkVersion 31 
   
        multiDexEnabled true
    }

    compileOptions { 

        sourceCompatibility JavaVersion.VERSION_1_8 
        targetCompatibility JavaVersion.VERSION_1_8 

    }

    packagingOptions {
        exclude 'META-INF/*.kotlin_module'
    }

}
</pre>


<h2>Dependencies</h2>

Merge the following dependencies into your <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/build.gradle">APP-LEVEL build.gradle</a>:

https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/build.gradle  (example app-level build.gradle)

<pre>
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])

    //begin Freestar
    implementation 'com.freestar.android.ads:freestar:4.6.3'
    implementation 'com.freestar.android.ads.admob:freestar-admob-adapter:20.5.0.0'
    implementation 'com.freestar.android.ads.applovin:freestar-applovin-adapter:11.1.2.0'
    implementation 'com.freestar.android.ads.applovinmax:freestar-applovinmax-adapter:11.1.2.0'
    implementation 'com.freestar.android.ads.tam:freestar-tam-adapter:8.4.3.3'
    implementation 'com.freestar.android.ads.adcolony:freestar-adcolony-adapter:4.6.4.0'
    implementation 'com.freestar.android.ads.google:freestar-google-adapter:20.5.0.0'
    implementation 'com.freestar.android.ads.criteo:freestar-criteo-adapter:4.2.1.2'
    implementation 'com.freestar.android.ads.unityads:freestar-unity-adapter:3.7.5.0'
    implementation 'com.freestar.android.ads.vungle:freestar-vungle-adapter:6.10.2.2'
    implementation 'com.freestar.android.ads.facebook:freestar-facebook-adapter:6.1.0.1'
    implementation 'com.freestar.android.ads.tapjoy:freestar-tapjoy-adapter:12.2.1.1'
    implementation 'com.freestar.android.ads.mopub:freestar-mopub-adapter:5.18.0.0'
    implementation 'com.freestar.android.ads.nimbus:freestar-nimbus-adapter:1.10.4.1'
    implementation 'com.freestar.android.ads.pangle:freestar-pangle-adapter:3.6.0.0'
    implementation 'com.freestar.android.ads.hyprmx:freestar-hyprmx-adapter:6.0.1.0'
    implementation 'com.freestar.android.ads.yahoo:freestar-yahoo-adapter:1.14.0.0'

    implementation 'com.applovin:applovin-sdk:11.1.2'
    implementation 'com.criteo.publisher:criteo-publisher-sdk:4.4.0'
    implementation 'com.google.android.gms:play-services-ads:20.5.0'
    implementation 'com.google.ads.mediation:facebook:6.8.0.0' //fb fill via gam
    //implementation('com.google.android.ads.consent:consent-library:1.0.8') {
    //    exclude group: 'com.android.support'
    //    exclude group: 'com.google.code.gson', module: 'gson'
    //}
    implementation 'com.mopub.mediation:facebookaudiencenetwork:6.5.1.0'
    implementation('com.facebook.android:audience-network-sdk:6.8.0') {
        exclude group: 'com.google.android.exoplayer'
        exclude group: 'com.google.android.gms'
        exclude group: 'com.android.support'
    }
    implementation 'com.tapjoy:tapjoy-android-sdk:12.4.2@aar'
    implementation 'com.vungle:publisher-sdk-android:6.10.2'
    implementation('com.mopub:mopub-sdk:5.18.0@aar') {
        transitive = true
        exclude group: 'com.android.support'
    }
    implementation 'androidx.constraintlayout:constraintlayout:2.0.4' //new dependency requirement

    //Note: if you are using Preroll, un-comment the following lines:
    //start preroll
    /*
    implementation 'com.google.ads.interactivemedia.v3:interactivemedia:3.23.0'
    implementation 'com.google.android.exoplayer:exoplayer-core:2.13.3'
    implementation 'com.google.android.exoplayer:exoplayer-ui:2.13.3'
    implementation 'com.google.android.exoplayer:extension-ima:2.13.3'
    */
    //end preroll

    //nimbus
    implementation "com.adsbynimbus.android:nimbus:1.10.4" // Full Nimbus SDK with NimbusAdManager
    implementation "com.adsbynimbus.android:extension-okhttp:1.10.4" // Use OkHttp with NimbusAdManager
    implementation "com.adsbynimbus.android:extension-facebook:1.10.4"
    implementation "com.adsbynimbus.openrtb:kotlin:0.7.4"

    //Amazon Transparent Ads Marketplace
    implementation 'com.amazon.android:aps-sdk:9.2.1@aar'

    //Pangle; also requires play-services-ads-identifier but already in Criteo
    implementation 'com.pangle.global:ads-sdk:3.6.0.4'

    //adcolony
    implementation 'com.adcolony:sdk:4.6.4'

    //hyprmx
    implementation 'com.hyprmx.android:HyprMX-SDK:6.0.1'

    //yahoo/verizon
    implementation 'com.verizon.ads:android-vas-standard-edition:1.14.0'
    implementation 'androidx.browser:browser:1.4.0'


    //REACT-NATIVE NOTE: Uncomment the line below if your project is React Native
    //implementation 'com.freestar.android.ads:react-native-android:1.1.1'

    //App Open Ads (startup ads)
    implementation "androidx.lifecycle:lifecycle-runtime:2.4.0"
    implementation "androidx.lifecycle:lifecycle-common-java8:2.4.0"
    implementation "androidx.lifecycle:lifecycle-process:2.4.0"

    //GAM mediation adapters
    implementation 'com.google.ads.mediation:applovin:11.1.2.0'
    implementation 'com.google.ads.mediation:adcolony:4.6.5.0'
    implementation 'com.google.ads.mediation:tapjoy:12.9.0.0'
    implementation 'com.google.ads.mediation:facebook:6.8.0.0'

    //end, Freestar
    
</pre>


<h3>AndroidManifest.xml</h3>

<blockquote>
Note: The values will be different for your final production build.
</blockquote>

Merge the following &lt;meta-data&gt; tags into the &lt;application&gt; tag of your **AndroidManifest.xml**

<pre>
&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.freestar.android.sample"&gt;


   &lt;application
        
       &lt;meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version"/&gt;

       &lt;meta-data
            android:name="com.google.android.gms.ads.APPLICATION_ID"
            android:value="ca-app-pub-3940256099942544~3347511713"/&gt;

       &lt;meta-data
            android:name="applovin.sdk.key"
            android:value="hO52kFtMvEo_AoeRzED0_XXfS1B1VQp9GW50yudJO-eUUTOmRBLl3c-2GyTevLNspll_fN5PLTbAHOakoTuHuP" /&gt;

            
   &lt;/application&gt;

</pre>

See the <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/src/main/AndroidManifest.xml">AndroidManifest.xml</a>:

https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/src/main/AndroidManifest.xml

<h2>Initialize Freestar Ads</h2>

Freestar Ads must be initialized before you start requesting ads.

<pre>
        //You may use application or activity context
        adRequest = new AdRequest(context);
        adRequest.addCustomTargeting("some target", "my value"); //optional
        FreeStarAds.init(context, "XqjhRR", adRequest);    //Use our test key until our solutions team creates your own key!

        //If you do not have custom targeting parameters, then you
        //can just call FreeStarAds.init(context, "XqjhRR")

</pre>

<h2>Custom Targeting</h2>

Freestar Ads allows for custom targeting parameters that will be sent to our Google Ads Manager adapter.

<pre>
        adRequest = new AdRequest(context);
        adRequest.addCustomTargeting("target1", "value1"); //optional
        adRequest.addCustomTargeting("target2", "value2"); //optional
</pre>



<h2>App Open Ad</h2>

App Open Ad is a fullscreen ad that shows when the app starts (including 'cold starts') and when the app is resumed from the background.

To utilize App Open Ads in your application, call the following method before calling FreeStarAds.init as follows:

<pre>
FreeStarAds.requestAppOpenAds("app-open-ad-placement", true, null);   //Obtain a proper placement from our Solutions Team
FreeStarAds.init(...);
</pre>



<h2>Interstitial Ad</h2>

Note: Please do not "prefetch" the next interstial ad on app startup or after dismissals or no-fills; we do this automatically and internally for you.

<pre>
InterstitialAd interstitialAd = new InterstitialAd(this, this); //Requires Activity context
interstitialAd.loadAd(adRequest);

//You can also load associated to a placement as follows
//interstitialAd.loadAd(adRequest, "my_placement_p1"); 
</pre>

<blockquote>
If you plan to use more than one placement in your app, please adhere to the placement naming convention
as follows:  
<br> 
  
  "my_placement_name_pN", where N is the number of your placement.  
  
  
For example, let us 
assume you are using 2 interstitial ad placements in your game or app.  The first placement would be
the default placement; simply do not specifiy a placement name by using the <strong>loadAd()</strong> method without 
the placement parameter.  The second placement would be, for example,  "my_search_screen_p1".  The ending 
"p1" tells the SDK to use the second placement you created in our web dashboard for the interstitial ad unit.
  
This process is the same for all the other ad units, such as rewarded ads and banner ads.
</blockquote>

When the interstitial ad is ready, the <strong>onInterstitialLoaded</strong> callback will occur.

<pre>
    @Override
    public void onInterstitialLoaded(String placement) {
        interstitialAd.show();  //You can display the ad now OR show it later; your choice.
        
        //Note: Placement will be null if not specified in the original loadAd request.
        
    }
</pre>

There are other callbacks that will occur in other events, such as in the rare event where a load ad request
does not result in a fill.  Please see the <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/src/main/java/com/freestar/android/sample/MainActivity.java">MainActivity</a> on this sample for those details.

<blockquote>
❗⚠Warning: Attempting to load a new ad from the onInterstitialFailed() method is <strong>strongly</strong> discouraged. If you must load an ad from onInterstitialFailed(), limit ad load retries to avoid continuous failed ad requests in situations such as limited network connectivity.
</blockquote>


<h2>Banner Ad</h2>

Freestar supports <strong>300x250</strong> and <strong>320x50</strong> banner ad formats and allows you to
control the refresh intervals remotely.

<pre>
        BannerAd bannerAd = new BannerAd(this);  //in Activity
        bannerAd.setAdSize(AdSize.BANNER_320_50);
        bannerAd.loadAd(adRequest);
        
        //Note: you may pass in a "placement" parameter in loadAd but it requires prior remote staff setup
        
</pre>

When the banner ad is ready, the <strong>onBannerAdLoaded</strong> callback will occur.

<pre>
    @Override
    public void onBannerAdLoaded(View bannerAd, String placement) {

        //Note: Placement will be null if not specified in the original loadAd request.
        //'banner_container' is your ad container

        ((ViewGroup) findViewById(R.id.banner_container)).removeAllViews();
        ((ViewGroup) findViewById(R.id.banner_container)).addView(bannerAd);   //You MUST add the banner to your container here!
   
    }
</pre>

Another way to display banner ads is to put BannerAd directly into your XML layout as follows.
<b>NOTE: If you choose this route, then you do not need any code in java or kotlin as the ad
will automatically be fetched.</b>  Also, if you need to set targeting parameters in the 
AdRequest, then please use the programmatic approach and do not put the banner in the layout.

See <strong>com.freestar.android.ads.BannerAd</strong> in the <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/src/main/res/layout/activity_main.xml">sample layout</a>:

https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/src/main/res/layout/activity_main.xml

<pre>
            &lt;com.freestar.android.ads.BannerAd xmlns:ads="http://schemas.android.com/apk/res-auto"
            android:id="@+id/freestarBannerAd_2"
            android:layout_width="320dp"
            android:layout_height="50dp"
            ads:FreeStarAdSize="BANNER"/&gt;
</pre>


<h2>Adaptive Banner Ad (new)</h2>

Freestar now supports Adaptive Banner Ads, which are 320x50 banner ads that will automatically fill the full width of the device.  AdMob and Google Ads Manager are two supporting demand source partners at this time.  
To start displaying Adaptive Banner Ads today, follow the same instructions per our standard banner ads (above).  We recommend setting your ad container dimensions to WRAP_CONTENT x WRAP_CONTENT.  Then, call the following method before or after our init method:

<pre>
FreeStarAds.init(....)
FreeStarAds.showAdaptiveBannerAdsWhenAvailable( true );  //default is false
</pre>

So, using Adaptive Banner Ads is not much different from our standard 320x50 banner ads.

NOTE: If there is no-fill for Adaptive Banner (from AdMob or Google Ads Manager), then Freestar will fallback to the standard sized banner ad (320x50) provided by our other demand source partners.  You may receive a banner ad that fills the full width of the screen OR you may get a banner ad that fills 320x50. 


<h2>Rewarded Ad</h2>

Note: Please do not "prefetch" the next rewarded ad on app startup or after dismissals or no-fills; we do this automatically and internally for you.

<blockquote>
  A common myth regarding Rewarded Ads is publishers are required to <i>give something</i> to the user.
  But, that's not true.  You can simply tell the user they must watch the ad in order to be able to 
  proceed to the next level or proceed to content.
</blockquote>

<pre>
  RewardedAd rewardedAd = new RewardedAd(this, this); //Must use Activity context
  rewardedAd.loadAd(adRequest);

//You can also load an ad tied to an Interstitial 'placement' as follows
//rewardedAd.loadAd(adRequest, "my_placement_p1"); //'placement' is OPTIONAL and only if 
                                                       //you plan to have more than one Rewarded
                                                       //placement
</pre>

When the rewarded ad is ready, the <strong>onRewardedVideoLoaded</strong> callback will occur.

<pre>
    @Override
    public void onRewardedVideoLoaded(String placement) {
        rewardedAd.showRewardAd("my_optional_secret", "my_optional_userid", "Gold Coins", "100");  //Display Ad
        
        //Note: Placement will be null if not specified in the original <strong>loadAd</strong> request.

        //Note: If you want to use server-to-server rewarded callbacks, the Freestar team will provide
        //      you with a secret and only that will work.
        //      However, if you want to use client-side only rewarded callbacks, then you can supply
        //      your own "secret" or null as the first parameter.
    }
</pre>

When the user has fully watched the rewarded ad, the following callback will occur:

<pre>
    @Override
    public void onRewardedVideoCompleted(String placement) {
       //allow user to proceed to app content or next level in app/game
    }
</pre>


When the user has closed the rewarded ad, the following callback will occur:

<pre>
    @Override
    public void onRewardedVideoDismissed(String placement) {

    }
</pre>

<blockquote>
  If the user does not watch the rewarded ad thru to completion, <strong>onRewardedVideoCompleted</strong> will not occur.
  However, the <strong>onRewardedVideoDismissed</strong> will always occur when the rewarded ad is dismissed
  regardless if the user watched the entire rewarded ad or not.
</blockquote>

<blockquote>
❗⚠ Please assume that ads will expire in about 1 hour after the loaded callback.  Meaning, you may <i>cache</i> an ad 
  in your app or game, but must be displayed within the alloted hour.  Also note that some SDK partners, at their own discretion, may expire their ads earlier than one hour.
</blockquote>



<h2>Preroll Ad</h2>

Freestar supports preroll video ads.

<pre>

        PrerollAd prerollAd = new PrerollAd(this);  //Activity context
        prerollAd.loadAd(adRequest, AdSize.PREROLL_320_480, "optional-placement-string", listener);
       
</pre>

When the preroll ad is ready, the <strong>onPrerollAdLoaded</strong> callback will occur:

<pre>
    @Override
    public void onPrerollAdLoaded(View prerollView, String placement) {

        ((ViewGroup) findViewById(R.id.ad_container)).removeAllViews();
        ((ViewGroup) findViewById(R.id.ad_container)).addView(prerollView); //add view to layout
        prerollAd.showAd();  //play the video ad
   
    }
</pre>

<h2>Additional Preroll Dependencies</h2>

As mentioned in the <a href="#dependencies">dependencies</a> section above, please take of note of the preroll-specific dependencies.

Please see the <code>MainActivity.java</code> of our sample app at the bottom of this page to see how preroll ads work.


<h2>Native Ad Unit</h2>

Freestar supports <a href="https://github.com/freestarcapital/SDK_documentation_Android/wiki/Android-Native-Ad-Unit">Native Ad format</a> where you may customize the look and feel of the ad itself.  



<h2>Sample Project</h2>
<b>
All of this and more, such as <i>Preroll Ads</i> can be seen in the sample <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/src/main/java/com/freestar/android/sample/MainActivity.java">MainActivity</a>:
</b>

https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/src/main/java/com/freestar/android/sample/MainActivity.java
