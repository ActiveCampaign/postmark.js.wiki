## Installation fails

When trying to install Postmark in my development environment, the install fails with the following message:

```
error upath@1.0.4: The engine "node" is incompatible with this module. Expected version ">=4 <=9".
```

possible resolution:

check out:

* [read article](https://github.com/airbnb/enzyme/issues/1637)
* [read article](https://github.com/anodynos/upath/issues/20)

Removing lock files [might solve](https://github.com/wildbit/postmark.js/issues/33) the problem above. 