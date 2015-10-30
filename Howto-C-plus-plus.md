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
adCtl->setAdMobId("some id");
//...see example for setting variables in QML section and in API Refenece https://github.com/kafeg/adctl/wiki/API-Reference
adCtl->init();
```