Integration with ConneXt
If you’re using MG2’s ConneXt as your paywall provider, we’ve done the code work for you.   

## Displaying Flittz
ConneXt already has several templates that contain the proper data attribute to bring Flittz out of silent mode. If you want to add this ability to an area outside of ConneXt you should use the html tag attribute `data-fz-btn='smartAuth'`

## Initialization Example

ConneXt:

```javascript
mg2Connext = Connext.init({
    silentmode: true,	    //if Flittz intregration enabled
    siteCode: 'SITECODE',
    environment: ENVIRONMENT,
    configCode: 'CONFIGCODE',
    attr: 'set1',
    debug: true,	    //if you want to show debug panel and enable console logging
    integrateFlittz: true,

    onNoConfigSettingFound: function (e) {
        console.info('onNoConfigSettingFound.Callback', e);
    },
    onActionShow: function (e) {
        console.info('onActionShow.Callback', e);
    },
    onActionHide: function (e) {
        console.info('onActionHide.Callback', e);
    },
    onAuthenticateSuccess: function (e) {
        console.info('onAuthenticateSuccess.Callback', e);
    },
    onAuthenticateFailure: function (e) {
        console.info('onAuthenticateFailure.Callback', e);
    },
    onMeterLevelSet: function (e) {
        console.info('onMeterLevelSet.Callback', e);
    },
    onHasAccessToken: function (e) {
        console.info('onHasAccessToken.Callback', e);
    },
    onHasUserToken: function (e) {
        console.info('onHasUserToken.Callback', e);
    },
    onUserTokenSuccess: function (e) {
        console.info('onUserTokenSuccess.Callback', e);
    },
    onUserTokenFailure: function (e) {
        console.info('onUserTokenFailure.Callback', e);
    },
    onAuthorized: function (e) {
        console.info('onAuthorized.Callback', e);
    },
    onNotAuthorized: function (e) {
        console.info('onNotAuthorized.Callback', e);
    },
    onCheckAccessFailure: function (e) {
        console.info('onCheckAccessFailure.Callback', e);
    },
    onCriticalError: function (e) {
        console.info('onCriticalError.Callback', e);
    },
    onFlittzButtonClick: function (e) {
        console.info('onFlittzButtonClick', e);
    },
    onInit: function (e) {

    }
});
```

Flittz:
```javascript
var Loader = Loader.init({
    environment: ENVIRONMENT,
    version: FLITTZ_VERSION,

    initOptions: {
        siteCode: SITECODE,
        environment: ENVIRONMENT,
        debug: true,	          // If you want to show debug panel and enable console logging

        content: {
            title: $('.title-post h1').html(),
            type: 'url'
        },

        layouts: {
            notPurchased: {
                type: 'modal',
                options: {}
            },
            hasPurchased: {
                type: 'panel',
                options: {
                    container: 'body',
                    addMethod: 'append'
                }
            },
            loggedOut: {
                type: 'inline',
                options: {
                    container: '.flittz-container',
                    addMethod: 'append'
                }
            },
            auth: {
                type: 'modal',
                options: {}
            }
        },

        PaywallIntegrationSettings: {
            paywall: Connext,
            hasAccessPaywallFunc: function() {
                console.info('hasAccessPaywallFunc called');
            },
            noAccessPaywallFunc: function() {
                console.info('noAccessPaywallFunc called');
            }
        },

        runSettings: {
            runPromise: deferred,
            runOffset: 500,
            onRunPromiseResolved: function() {
                console.info('Promise resolved')
            },
            onRunPromiseRejected: function() {
                console.info('Promise rejected');
            }
        },

        onReady: function () {},

        onLogin: function (data) {
            console.info('CLIENT.onLogin', data);
        },

        onAuthorized: function (data) {
            console.info('CLIENT.onAuthorized', data);
            Connext.IntegrateProduct();
        },

        onNotAuthorized: function (data) {
            console.info('CLIENT.onNotAuthorized', data);
            Connext.Run();
        },

        onLoggedOut: function (data) {
            console.info('CLIENT.onLoggedOut', data);
        },

        onPurchase: function (data) {
            console.info('CLIENT.onPurchase', data);
            Connext.IntegrateProduct();
        }
    }
});
```
