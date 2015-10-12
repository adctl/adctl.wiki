### Add to main.cpp or your base class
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

### Method list
