### Sample of use
Add to main.cpp or your base class
```
#include <mobile/adctl/adctl.h>

...

//AdCtl
QApplication::setApplicationName("Darkstories");
QApplication::setApplicationVersion("1.1");
AdCtl *adCtl = new AdCtl();
adCtl->setAdMobBannerEnabled(true);
...see example for setting variables in QML section and in adctl.h...
adCtl->init();
```

### Available properties

Property name | Type | Desctiprion
--------------|------|------------
adMobBannerEnabled | Read/Write | AdMob Banner enabled/disabled init switcher
adMobIinterstitialEnabled | Read/Write | AdMob Interstitial enabled/disabled init switcher
startAdBannerEnabled | Read/Write | StartAd.mobi enabled/disabled init switcher
gAnalyticsEnabled | Read/Write | StartAd.mobi enabled/disabled init switcher
adMobBannerHeight | Read/Write | Init height of AdMob banner
adMobBannerWidth | Read/Write | Init width of AdMob banner
startAdBannerHeight | Read/Write | Init height of StartAd.mobi banner
startAdBannerWidth | Read/Write |  Init width of StartAd.mobi banner
adMobBannerPosition | Read/Write | Init position of AdMob  banner
startAdBannerPosition | Read/Write | Init position of StartAd.mobi banner
startAdBannerSize | Read/Write | Init size of StartAd.mobi banner
adMobBannerRealX | Read| Real native position of AdMob banner - X axis
AdMobBannerRealY | Read| Real native position of AdMob banner - Y axis
startAdBannerRealX | Read| Real native position of StartAd.mobi banner - Y axis
startAdBannerRealY | Read| Real native position of StartAd.mobi banner - Y axis
adMobId | Read/Write | Id for AdMob banner and AdMob interstitial from your AdMob account
startAdId | Read/Write | Id for StartAD.mobi banner from your account
gAnalyticsId | Read/Write | Id for Google Analytics from your account
gpgsSignedIn | Read/Write | This property is NOTIFY you when user logged in or not


### Method list

Method name | Desctiprion
------------|------------
init()|Initialize library with setted atributes
