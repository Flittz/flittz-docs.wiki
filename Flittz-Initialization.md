# Initialization Settings
There are a lot of different options to allow you to make Flittz yours. Below is a list of all the parameters that you can set upon initialization of Flittz.  

## environment  
Indicates which version of the admin your data will go in. Options are:  
* ‘stage’ – used when testing a new implementation  
* ‘preprod’ – used to mirror production and fix any bugs on production  
* ‘prod’ – live version

## content
Tells the data collector what is the title and category of your article.  
Example:  
```javascript
content: {
    title: [where on your site the title is],
    category: [where on your site the category is]
} 
```
## callbacks
See events page for a list of all events you can register to.

## siteCode
This will be provided upon completion of the pre-implementation process and is required for Flittz to initialize.

## debug
This will enable or disable debugging to the console. This should only be turned on if there are issues, since writing to the console can decrease performance. NOTE: This is only for debug messages, all errors and exceptions are written to the console regardless of this setting.  

## layouts  
The layouts object sets which layout to use for each user flow. This allows you to mix layout types. For example, you can use an ‘inline’ layout for when a user is logged in, but not purchased and a ‘panel’ layout if they have purchased the article.  NOTE: Creation of a new account will always happen in a modal format to accommodate the required input fields.

There are 3 types of layouts:  
* inline: This will go inline with your content. (Requires additional options)  Note: Please ensure that the container is large enough to display all information correctly.
* panel: This will appear to the left of your container and remain on the screen even as the user scrolls. (Requires additional options)  Note: We recommend only using this for hasPurchased and notPurchased user flow as it is smaller then other layout options.
* modal: Standard responsive modal.  

There are four types of user flows:  
* notPurchased – User is logged in, but has not purchased the content.  
* hasPurchased -  User is logged in and has purchased this content.  
* loggedOut - User is logged out.
* Auth - The login/registration screen.  
Some layouts require options (labeled above) which will be an object with 2 parameters ‘container’ and ‘addMethod’. The container should be a jquery selector on where the UI should be added to. The ‘addMethod’ is either ‘append’ or ‘prepend’ which is how the UI will be added.  
Example:  

```javascript
layouts:{
    notPurchased: {
        type: 'inline',
        options: {
            container: '#fz-inline-test',
            addMethod: 'append'
        }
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
            container: '#fz-inline-test',
            addMethod: 'append'
        }
    },
    auth: {
        type: 'modal'
    }
}
```

## logLevel
This sets the level of debugging which will write to the console.  For initial testing we recommend to set this to ‘debug’ since this will give us the most information.  The levels below are described. Please note that choosing one level will also include all levels below it; for example ‘Info’ will also show ‘Warn’, ‘Error’ and ‘Fatal’.  
* Debug: all messages are written to the console  
* Info: Informational messages will show, this will mostly be data objects so you can inspect.   
* Warn: only warning messages, these won’t necessarily cause the application to fail, but any warnings should be looked at.  
* Error: These are errors that will most likely cause the application to not work appropriately, but not always. For example, you will see this if a local storage for an expected item was not found. This wouldn’t cause a critical error because we would use the default value.  
* Fatal: This is a critical error which means Flittz will not run correctly.

## silentMode
If set to False Flittz will always show on your articles. If `silentMode` is true Flittz will be initialized, but no UI will be displayed.  If you are using this set to true then you must use the `data-fz-btn="smartAuth"` data attribute on a paywall buy- button. This attribute will determine the appropriate action to first take (show login screen if not logged in or show buy screen if already logged in).

## cost
This will override the default cost of your article, which comes from the admin. Varying this value will allow you to do split testing on your article cost. Note that this object has two properties: _display_ and _token_. Display is what the user will see and should always be in your currency. The token is the cost token we will provide to you.   
Example:  
```javascript
cost: {
    display: '.25',
    token: 'tokenvalue'
}
```

## runSettings
Is used for more accurate control of Flittz Init process. It is an object which have few options:

* `runPromise` – 3rd-party Promise object, based on which Resolve/Reject Flittz should start. Is supposed to be used if we want Flittz to start after some initial process finished
* `onRunPromiseResolved` - callback, which is called after runPromise was Resolved (by default internally Flittz.Run() is executed).
* `onRunPromiseRejected` -  callback, which is called after runPromise was Rejected
* `runOffset` - time offset in milliseconds after which Flittz will run in any case (in case if Promise for some reason did not finish it’s work)

Example:
```javascript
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
```

## PaywallIntegrationSettings
Helps to integrate Flittz with any Paywall.

PaywallIntegrationSettings has three properties:
* `hasAccessPaywallFunc` – callback, which is called when onAuthorized event is fired (User has access to current article).
* `noAccessPaywallFunc` - callback, which is called when onNotAuthorized event is fired (User does not have access to an article).
* `paywall` – paywall object, must have property ‘displayName’ (name of paywall).

First two properties are supposed to be used when Integration happens with unknown paywall (not a partner paywall). During Flittz Init process it will use Paywall’s appropriate methods to
* either show up (when Flittz will determine that user does not have access to an article – noAccessPaywallFunc should be defined appropriately for this Paywall’s behavior)
* or hide Paywall (when Flittz will determine that user has access to an article - hasAccessPaywallFunc should be defined appropriately for this Paywall’s behavior).

Last property “paywall” is supposed to be used when Integration happens with known paywall (a partner paywall). In this case it will be enough to define only this property, Flittz will do all integration work for you.

Example:
```javascript
PaywallIntegrationSettings: {
    paywall: Connext,
    hasAccessPaywallFunc: function() {
        console.info('hasAccessPaywallFunc called');
    },
    noAccessPaywallFunc: function() {
        console.info('noAccessPaywallFunc called');
    }
}
```

## Flittz Plugin Loader
Flittz was splitted in two parts: Loader and Plugin. Loader is responsible for determining where to download main Plugin from (based on environment, siteCode, version passed on initOptions object). Plugin is responsible for all the rest Plugin logic.
To the website from Now on we can include only PluginLoader.js.

For more accurate control of Flittz Init process runSettings option was exposed. It is an object which have few options:

* `runPromise` – 3rd-party Promise object, based on which Resolve/Reject Flittz should start. Is supposed to be used if we want Flittz to start after some initial process finished
* `onRunPromiseResolved` - callback, which is called after runPromise was Resolved (by default internally Flittz.Run() is executed).
* `onRunPromiseRejected` -  callback, which is called after runPromise was Rejected
* `runOffset` -  time offset in milliseconds after which Flittz will run in any case (in case if Promise for some reason did not finish it’s work)


## Flittz Initialization Example
```javascript
$(document).ready(function () {
    var mg2FlittzLoader = FlittzLoader.init({
        environment: ENVIRONMENT,
        version: FLITTZ_VERSION,

        initOptions: {
            siteCode: SITECODE,
            environment: ENVIRONMENT,
            debug: true,               // If you want to show debug panel and enable console logging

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
            },

            onNotAuthorized: function (data) {
                console.info('CLIENT.onNotAuthorized', data);
            },

            onArticleView: function (data) {
                console.info('CLIENT.onArticleView', data);
            },

            onPurchase: function (data) {
                console.info('CLIENT.onPurchase', data);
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

}
```