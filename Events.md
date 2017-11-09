You can use your own tracking software to track events in Flittz. All event listeners should be defined as callback functions in options object. All events return 1 argument which is an object with event specific data.  
For example:   
```javascript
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
    }
});
```            
                        
## onLogin _added: 1.0_  
Fired after the user manually logs in  

Parameters:
* Profile – The user data object for this user.  
* Account – The account data for this user (optional)  

## onLoggedIn _added: 1.0_  
This event fires when the user gets logged in via sso  

Parameters:
* Profile – The user data object for this user.  
* Account – The account data for this user (optional)

## onAuthorized _added: 1.0_
This event fires when a user has already purchased content with Flittz and is authorized to view it.  

Parameters:
* Profile – The user data object for this user.
* Account – The account data for this user (optional)
* Purchase – The purchase object associated with the purchase of this content.
* OfferId – Id of the purchased offer.


## onNotAuthorized _added: 1.0_
Fired if the user is not authorized to view this content.
It will be fired if a user is not logged in as well as when the user is logged in and has not purchased content.
Also it will send the price amount for the article to well known paywall, before paywall will be shown.

Parameters:
* Profile – The user data object for this user.
* Account – The account data for this user (optional)
* Offers – List of available offers for current article.

## onCriticalError _added: 1.0_
Fired for any critical error.  

Parameters:
* Profile – The user data object for this user. (optional)
* Account – The account data for this user (optional)
* Error – Error object

## onLogout _added: 1.0_
Fired when the user actually logs out.  

Parameters:
* Profile – The user data object for this user.
* Account – The account data for this user (optional)

## onLoggedOut _added: 1.0_
Fired when we first determine a user is logs out.  

Parameters:
* Profile – The user data object for this user.
* Account – The account data for this user (optional)

## onLoginStatusChanged _added: 1.0_
Fired when we first determine a user is logs out.  

Parameters:
* Source: ‘sso’ or ‘manual’
* Status: ‘logged in’ or ‘logged out’
* Profile – The user data object for this user.
* Account – The account data for this user (optional)

## onPurchase _added: 1.0_
Fired at the time of purchase.  

Parameters:
* Profile – The user data object for this user.
* Account – The account data for this user (optional)
* Purchase – The purchase object returned from the API
* OfferId - The id of purchased offer

## onPurchaseError _added: 1.0_
Fired when a purchase does not go through. This could be because of a wrong pin, server error etc.

Parameters:
* Current USER data object
* Current PURCHASE data object.

## onRefund
Fired when article was refunded

Parameters
* Account – The account data for this user

## onArticleView
Fired when article was refunded

Parameters:
* OfferId – The offer id of current article
* SiteId – Current site id