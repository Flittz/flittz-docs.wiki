Integration with ConneXt
If you’re using MG2’s ConneXt as your paywall provider, we’ve done the code work for you.   

## Displaying Flittz
ConneXt already has several templates that contain the proper data attribute to bring Flittz out of silent mode. If you want to add this ability to an area outside of ConneXt you should use the html tag attribute `data-fz-btn='smartAuth'`

## Initialization Example

ConneXt:

```javascript
mg2Connext = Connext.init({
    siteCode: SITECODE,
    environment: ENVIRONMENT,
    configCode: CONFIGCODE,   // It's not required, verify with MG2 whether need to define it
    attr: set1,               // It's not required, verify with MG2 whether need to define it
    debug: true,	    // if you want to show debug panel and enable console logging
    integrateFlittz: true,

    onInit: function (e) {
        console.info('onInit.Callback', e);
    },

    onMeterLevelSet: function (e) {
        console.info('onMeterLevelSet.Callback', e);
    },

    onDynamicMeterFound: function (e) {
        console.info('onDynamicMeterFound.Callback', e);
    },

    onCampaignFound: function (e) {
        console.info('onCampaignFound.Callback', e);
    },

    onConversationDetermined: function (e) {
        console.info('onConversationDetermined.Callback', e);
    },

    onActionShown: function (e) {
        console.info('onActionShown.Callback', e);
    },

    onActionClosed: function (e) {
        console.info('onActionClosed.Callback', e);
    },

    onButtonClick: function (e) {
        console.info('onButtonClick.Callback', e);
    },

    onHasAccess: function (e) {
        console.info('onHasAccess.Callback', e);
    },

    onHasAccessNotEntitled: function (e) {
        console.info('onHasAccessNotEntitled.Callback', e);
    },

    onHasNoActiveSubscription: function (e) {
        console.info('onHasNoActiveSubscription.Callback', e);
    },

    onLoggedIn: function (e) {
        console.info('onLoggedIn.Callback', e);
    },

    onAccessTemplateShown: function (e) {
        console.info('onAccessTemplateShown.Callback', e);
    },

    onAccessTemplateClosed: function (e) {
        console.info('onAccessTemplateClosed.Callback', e);
    },

    onAccessGranted: function (e) {
        console.info('onAccessGranted.Callback', e);
    },

    onAccessDenied: function (e) {
        console.info('onAccessDenied.Callback', e);
    },

    onActivationFormShown: function (e) {
        console.info('onActivationFormShown.Callback', e);
    },

    onActivationLoginStepShown: function (e) {
        console.info('onActivationLoginStepShown.Callback', e);
    },

    onActivationLoginStepClosed: function (e) {
        console.info('onActivationLoginStepClosed.Callback', e);
    },

    onActivationLinkStepShown: function (e) {
        console.info('onActivationLinkStepShown.Callback', e);
    },

    onActivationLinkStepClosed: function (e) {
        console.info('onActivationLinkStepClosed.Callback', e);
    },

    onActivationLinkStepSubmitted: function (e) {
        console.info('onActivationLinkStepSubmitted.Callback', e);
    },

    onActivationLinkSuccessStepShown: function (e) {
        console.info('onActivationLinkSuccessStepShown.Callback', e);
    },

    onActivationLinkSuccessStepClosed: function (e) {
        console.info('onActivationLinkSuccessStepClosed.Callback', e);
    },

    onActivationLinkErrorStepShown: function (e) {
        console.info('onActivationLinkErrorStepShown.Callback', e);
    },

    onActivationLinkErrorStepClosed: function (e) {
        console.info('onActivationLinkErrorStepClosed.Callback', e);
    },

    onActivationFormClosed: function (e) {
        console.info('onActivationFormClosed.Callback', e);
    },

    onFlittzPaywallShown: function (e) {
        console.info('onFlittzPaywallShown.Callback', e);
    },

    onFlittzPaywallClosed: function (e) {
        console.info('onFlittzPaywallClosed.Callback', e);
    },

    onFlittzButtonClick: function (e) {
        console.info('onFlittzButtonClick.Callback', e);
    },

    onAuthorized: function (e) {
        console.info('onAuthorized.Callback', e);
    },

    onNotAuthorized: function (e) {
        console.info('onNotAuthorized.Callback', e);
    },

    onCriticalError: function (e) {
        console.info('onCriticalError.Callback', e);
    }
});
```

Flittz:
```javascript
var mg2FlittzLoader = FlittzLoader.init({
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

        onReady: function (data) {
            console.info('CLIENT.onReady', data);
        },

        onAuthTokenExpired: function (message) {
            console.info('CLIENT.onAuthTokenExpired', message);
        },

        onLogin: function (data) {
            console.info('CLIENT.onLogin', data);
        },

        onLoggedIn: function (data) {
            console.info('CLIENT.onLoggedIn', data);
        },

        onLogout: function (data) {
            console.info('CLIENT.onLogout', data);
        },

        onLoggedOut: function (data) {
            console.info('CLIENT.onLoggedOut', data);
        },

        onAuthorized: function (data) {
            console.info('CLIENT.onAuthorized', data);
            Connext.IntegrateProduct();
        },

        onNotAuthorized: function (data) {
            console.info('CLIENT.onNotAuthorized', data);
            Connext.Run();
        },

        onArticleView: function (data) {
            console.info('CLIENT.onArticleView', data);
        },

        onPurchase: function (data) {
            console.info('CLIENT.onPurchase', data);
            Connext.IntegrateProduct();
        },

        onPurchaseError: function (data) {
            console.info('CLIENT.onPurchaseError', data);
        },

        onContentRated: function (data) {
            console.info('CLIENT.onContentRated', data);
        },

        onRefund: function (data) {
            console.info('CLIENT.onRefund', data);
        },

        onRefundError: function (data) {
            console.info('CLIENT.onRefundError', data);
        },

        onCriticalError: function (data) {
            console.info('CLIENT.onCriticalError', data);
        }
    }
});
```
