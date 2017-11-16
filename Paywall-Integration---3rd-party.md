# Integrating with any 3rd party paywall
Before it is initialized  so that Flittz can communicate if the user should have access (due to a previous purchase). Note that it will be the responsibility of the paywall to trim and show content.

You will also need to call `Flittz.PushData(‘paywallReady’, {});` when your paywall is shown. This will integrate your paywall into our analytics.

## Flittz + any third party paywall set up
The easiest option provided to help integrate Flittz with any Paywall – we are exposing PaywallIntegrationSettings object inside Init options object.
PaywallIntegrationSettings has three properties:
* `hasAccessPaywallFunc` – callback, which is called when onAuthorized event is fired (User has access to current article).
* `noAccessPaywallFunc` - callback, which is called when onNotAuthorized event is fired (User does not have access to an article).
* `paywall` – paywall object, must have property ‘displayName’ (name of paywall).

First two properties are supposed to be used when Integration happens with unknown paywall (not a partner paywall). In this case it will be enough to define only these 2 properties.
Last property is supposed to be used when Integration happens with known paywall (a partner paywall). In this case it will be enough to define only this property, Flittz will do all integration work for you.

Another option (maximum flexible) - we are exposing some Events that Flittz is triggering during its workflow.
 Subscribing on appropriate events will implement Integration. Following events fired (when a user does some actions on a website):
* `onLogin` - is fired when user just logged in; This event callback should recalculate Paywall to show appropriate action based on new User’s status;
* `onPurchase` - is fired when article purchase just happened; This event callback should hide Paywall;
* `onLoggedOut` - is fired when just logged out; This event callback should recalculate Paywall to show appropriate action based on new User’s status;
* `onRefund` - is fired when article was refunded

Following events fired based on current user’s article access (fired on page load only):
* `onAuthorized` - is fired when User has access to current article. This event callback should hide Paywall if it is opened;
* `onNotAuthorized` - is fired when user does not have access to an article (either logged out or logged in but has no access);
 This event callback should show Paywall. Also onNotAuthorized event will send the price amount for the article to well known paywall, before paywall will be shown.

Last option provided to help integrate Flittz with any Paywall - we are exposing public JS promise that is resolved when user’s Access status is calculated.
* `flittzUserStatusPromise` - is resolved during Init process.

As soon as Flittz will calculate current User’s access status it will populate variable FlittzUserStatus = FlittzLooggedOut | FlittzLoggedIn | FlittzPurchased.
Reading this JS variable after it was initialized Paywall will be able to setup conversations in appropriate way. Additionally, this approach will require to listen to workflow events (see above)

## Flittz and 3rd party paywall initialize
There are few options to use Flittz integrated with 3rd party Paywall.

#### Option A
Paywall will be initialized on a page but should be on silent mode
(not showing up until it will get required User status data from Flittz – waiting for `onAuthorized` or `onNotAuthorized`) and available to be triggered at appropriate time by Flittz:
In this option Paywall should be initialized first on a page, it’s object should be available at the moment when Flittz is initialized.
During Flittz Init process it will use Paywall’s appropriate methods to
* either show up (when Flittz will determine that article is not purchased and should be paywalled - `OnNotAuthorized`)
* or hide Paywall (after article has been purchased and Paywall should go away - `OnAuthorized`).

During any user’s actions on a website Paywall should be able to react on it. Flittz will use Paywall’s appropriate methods to
* either recalculate Paywall to show appropriate action based on new User’s status (when user just Logged in/Logged out – `onLogin/onLoggedOut`)
* or hide Paywall (when article purchase just happened – `onPurchase`)

For both options can be applied a workaround – refresh the page on mentioned event callbacks to force Paywall recalculating.

NOTE: using this option Paywall’s appropriate Show/Hide/Recalculate method call scripts are required.

#### Option B
Paywall should not be even initialized, but will be initialized when Flittz will determine that article is not purchased and has to be paywalled:

In this option Paywall should NOT be initialized on a page as usual.
During Flittz Init process Flittz will initialize Paywall by itself
(when Flittz will determine that article is not purchased and should be paywalled – on `OnNotAuthorized` callback) or will not even initialize it (if article has already been purchased and Paywall should not show).

During any user’s actions on a website Paywall should be able to react on it. Flittz will use Paywall’s appropriate methods to
* either recalculate Paywall to show appropriate action based on new User’s status (when user just Logged in/Logged out – `onLogin/onLoggedOut`)
* or hide Paywall (when article purchase just happened – `onPurchase`)

For both options can be applied a workaround – refresh the page on mentioned event callbacks to force Paywall recalculating.

NOTE: using this option Paywall’s Init and Recalculate method call scripts are required.

#### Option С
Paywall will be initialized as usual on a page. On page load it
* may be waiting for Flittz public JS promise resolve that will provide FlittzUserStatus JS variable,
* may use Flittz public FlittzUserStatus JS variable directly (but should read it only after it was initialized by Flittz).

Start reading JS variables after they will be initialized can be implemented on Init plugins level.
There may be a Promise implemented that will be initializing Flittz and on both promise resolutions (Resolve or Reject) initialize Paywall.
In case Paywall will be initialized on Flittz Resolve it will be able to use Flittz variable already initialized.
In case Paywall will be initialized on Flittz Reject (means that something went wrong with Flittz initialize process) it will not be able to use Flittz variable,
but still will be initialized.

Based on appropriate FlittzUserStatus Paywall will be able to behave as expected,
either hide an article and pop up paywall if it wasn’t purchased or give an access to it if it was purchased.
In paywall case modal will include Flittz purchase-button that will fire flittz.

During any user’s actions on a website Paywall should be able to react on it. Flittz will use Paywall’s appropriate methods to
* either recalculate Paywall to show appropriate action based on new User’s status (when user just Logged in/Logged out – `onLogin/onLoggedOut`)
* or hide Paywall (when article purchase just happened – `onPurchase`)

For both options can be applied a workaround – refresh the page on mentioned event callbacks to force Paywall recalculating.

NOTE: using this option required is ability by Paywall to listen to Promises or to read Flittz JS variables
only after they’ve been initialized (to do second option Paywall should be initialized after Flittz has ben initialized).
Also using this option Paywall’s Init and Recalculate method call scripts are required.

#### Option D
Paywall will be initialized on a page with defined appropriately initOptions object PaywallIntegrationSettings.

PaywallIntegrationSettings has three properties:
* `hasAccessPaywallFunc` – callback, which is called when onAuthorized event is fired (User has access to current article).
* `noAccessPaywallFunc` - callback, which is called when onNotAuthorized event is fired (User does not have access to an article).
* `paywall` – paywall object, must have property ‘displayName’ (name of paywall).

First two properties are supposed to be used when Integration happens with unknown paywall (not a partner paywall). During Flittz Init process it will use Paywall’s appropriate methods to
* either show up (when Flittz will determine that user does not have access to an article – noAccessPaywallFunc should be defined appropriately for this Paywall’s behavior)
* or hide Paywall (when Flittz will determine that user has access to an article - hasAccessPaywallFunc should be defined appropriately for this Paywall’s behavior).

Last property “paywall” is supposed to be used when Integration happens with known paywall (a partner paywall). In this case it will be enough to define only this property, Flittz will do all integration work for you.

NOTE: using this option Paywall’s appropriate Show/Hide method call scripts are required.


#### Option E
Flittz was splitted in two parts: Loader and Plugin. Loader is responsible for determining where to download main Plugin from (based on environment, siteCode, version passed on initOptions object). Plugin is responsible for all the rest Plugin logic.
To the website from Now on we can include only PluginLoader.js.

For more accurate control of Flittz Init process runSettings option was exposed. It is an object which have few options:

* `runPromise` – 3rd-party Promise object, based on which Resolve/Reject Flittz should start. Is supposed to be used if we want Flittz to start after some initial process finished
* `onRunPromiseResolved` - callback, which is called after runPromise was Resolved (by default internally Flittz.Run() is executed).
* `onRunPromiseRejected` -  callback, which is called after runPromise was Rejected
* `runOffset` -  time offset in milliseconds after which Flittz will run in any case (in case if Promise for some reason did not finish it’s work)


## Displaying Flittz
To make Flittz work together with the Paywall, any button or link you wish to have bring Flittz out of silent mode (and therefore display the purchase or register option) should have the attribute `data-fz-btn='smartAuth'`.
For example: `<a href="#"  data-fz-btn="smartAuth" class="any">Buy</a>`.

## Loader Initialization example:
```javascript
$(document).ready(function () {
    var Loader = Loader.init({
        environment: ENVIRONMENT,
        version: FLITTZ_VERSION,
        demoSite: true,

        initOptions: {
            siteId: 8,
            siteCode: 'dailynewspass',
            environment: ENVIRONMENT,
            silentMode: false,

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
            },

            PaywalIntegrationSettings: {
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
            }
        }
    });
});
```

## Flittz Initialization Example:
```javascript  
mg2Flittz = Flittz.init({
    content: {
        title: $('.title-post h1').html(),
        category: 'sports'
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
    onLogin: function (data) {
        console.info('CLIENT.onLogin', data);
    },
    onAuthorized: function (data) {
        //fired when user is authorized. (show content).
        console.info('CLIENT.onAuthorized', data);
        // TODO: make the third party paywall to show the article – it should either untrim hidden content, or not even show if the content is already shown;
    },
    onNotAuthorized: function (data) {
        console.info('CLIENT.onNotAuthorized', data);
    },
    onLoggedOut: function (data) {
        console.info('CLIENT.onLoggedOut', data); // TODO: make the third party paywall to show; 
    },
    onPurchase: function (data) {
        console.info('CLIENT.onPurchase', data);
    },
    silentmode: true
});
```

