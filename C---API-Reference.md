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
adMobBannerHeight | Read/Write | Desctiprion
adMobBannerWidth | Read/Write | Desctiprion
startAdBannerHeight | Read/Write | Desctiprion
startAdBannerWidth | Read/Write | Desctiprion
adMobBannerPosition | Read/Write | Desctiprion
startAdBannerPosition | Read/Write | Desctiprion
startAdBannerSize | Read/Write | Desctiprion
adMobBannerRealX | Read| Desctiprion
AdMobBannerRealY | Read| Desctiprion
startAdBannerRealX | Read| Desctiprion
startAdBannerRealY | Read| Desctiprion
adMobId | Read/Write | Desctiprion
startAdId | Read/Write | Desctiprion
gAnalyticsId | Read/Write | Desctiprion
gpgsSignedIn | Read/Write | Desctiprion


### Method list

Method name | Desctiprion
------------|------------
init()|Initialize library with setted atributes
