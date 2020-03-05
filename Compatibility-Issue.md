## CSP Policy Changes

In latest Chrome, the inline script is not evaluated on the HTML because of the [CSP](https://developer.chrome.com/extensions/contentSecurityPolicy).

As a result, some apps was using older version TAU may not work properly in Tizen 5.5

So If your app is using the version before a [patch](https://github.com/Samsung/TAU/commit/c31e728072792108efc4f9d25c03e54582b62f8a) for compatibility, you need to upgrade the TAU version.

We will upload some versions to keep the compatibility of TAU. 

Please check your version and update your TAU version.

### For Wearable

|Version|Link|
|---|---|
|0.13.29|[Download](https://github.com/Samsung/TAU/releases/download/csp/tau_0.13.29+fix_inlineJS.zip)|
|0.13.1|[Download](https://github.com/Samsung/TAU/releases/download/csp/tau_0.13.1+fix_inlineJS.zip)|
|0.11.8|[Download](https://github.com/Samsung/TAU/releases/download/csp/tau_0.11.8+fix_inlineJS.zip)|
|0.11.4|[Download](https://github.com/Samsung/TAU/releases/download/csp/tau_0.11.4+fix_inlineJS.zip)|
|0.10.30|[Download](https://github.com/Samsung/TAU/releases/download/csp/tau_0.10.30+fix_inlineJS.zip)|
