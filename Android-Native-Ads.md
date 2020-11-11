
<h2>Native Ad</h2>

Freestar supports the Native Ad unit.  Native ads are well suited for content-based or feed-based apps because developers can actually customize the ad layout to better match their user experience.
For example, the ad image or ad icon can be placed on the left and the ad text to the right.  The height of the ad can also be customized.  Many other items can be customized such as colors and font sizes.  Freestar supports 2 templates for Native Ads: **small and medium**.  Developers are welcome to provide overrides of our supplied templates, as long as the elements within the templates are not removed from the files.

<pre>
        NativeAd nativeAd = new NativeAd(this);  //in Activity
        nativeAd.setTemplate( NativeAd.TEMPLATE_SMALL );  //or NativeAd.TEMPLATE_MEDIUM
        nativeAd.setNativeAdListener(...);
        nativeAd.loadAd( adRequest, placement);
        //Note: you may pass in a "placement" parameter in loadAd but it requires prior remote staff setup
        
</pre>

When the native ad is ready, the <strong>onNativeAdLoaded</strong> callback will occur.

<pre>
    @Override
    public void onNativeAdLoaded(View nativeAd, String placement) {

        //Note: Placement will be null if not specified in the original loadAd request.

        ((ViewGroup) findViewById(R.id.ad_container)).removeAllViews();
        ((ViewGroup) findViewById(R.id.ad_container)).addView(nativeAd);   //Add the native ad to your container!
   
    }
</pre>

Another way to display native ads is to put NativeAd directly into your XML layout as follows.
<b>NOTE: If you choose this route, then you do not need any code in java or kotlin as the ad
will automatically be fetched and displayed.</b>  Also, if you need to set targeting parameters in the 
AdRequest, then please use the programmatic approach and do not put the native ad in the layout.

<pre>
            &lt;com.freestar.android.ads.NativeAd xmlns:ads="http://schemas.android.com/apk/res-auto"
            ads:FreestarNativeAdPlacement="test_placement"
            ads:FreestarNativeAdTemplate="SMALL_TEMPLATE"
            android:layout_width="match_parent"
            android:layout_height="wrap_content" /&gt;


            &lt;com.freestar.android.ads.NativeAd xmlns:ads="http://schemas.android.com/apk/res-auto"
            ads:FreestarNativeAdPlacement="test_placement_2"
            ads:FreestarNativeAdTemplate="MEDIUM_TEMPLATE"
            android:layout_width="match_parent"
            android:layout_height="wrap_content" /&gt;
</pre>

## Modify the Small Template
If you wish to modify the small template, <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/Native-Ads-Templates/freestar_gnt_small_template_view.xml">get a copy here</a>.  Make your changes and place **freestar_gnt_small_template_view.xml** in 
your **app/src/main/res/layout** folder.  You may modify the layout of the template, but do not remove any items as the SDK does require them.


## Modify the Medium Template
If you wish to modify the medium template, <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/Native-Ads-Templates/freestar_gnt_medium_template_view.xml">get a copy here</a>.  Make your changes and place **freestar_gnt_medium_template_view.xml** in 
your **app/src/main/res/layout** folder.


If you wish, you can also modify colors and font-sizes by making a copy of 
<a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/Native-Ads-Templates/fs_native_styles.xml">fs_native_styles.xml</a>
and copying to your **app/src/main/res/values** folder.


![medium native template](https://github.com/freestarcapital/SDK_documentation_Android/blob/master/Native-Ads-Templates/medium-native-customize.png)



![small native template](https://github.com/freestarcapital/SDK_documentation_Android/blob/master/Native-Ads-Templates/small-native-customize.png)