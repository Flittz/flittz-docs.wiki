You can use your own tracking software to track events in Flittz. All event listeners should be defined as callback functions in options object. All events return 1 argument which is an object with event specific data.  
For example:   
```javascript
var mg2FlittzLoader = FlittzLoader.init({
    environment: ENVIRONMENT,
    version: FLITTZ_VERSION,

    initOptions: {
        siteCode: SITECODE,
        environment: ENVIRONMENT,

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

## onReady _added: 1.0_
Fired when Plugin is ready/not ready to authorize user

Parameters:
* Status

## onAuthTokenExpired _added: 1.0_
Fired after authentication token was expired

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
* OfferId – Id of the purchased offer that authorised the view..

## onNotAuthorized _added: 1.0_
Fired if the user is not authorized to view this content.
It will be fired if a user is not logged in as well as when the user is logged in and has not purchased content.
Also it will send the price amount for the article to well known paywall, before paywall will be shown.

Parameters:
* Profile – The user data object for this user.
* Account – The account data for this user (optional)
* Offers – List of available offers for current article.
* reason - 'Not Logged In' - after user logged out or not logged in. 'Social Account' - If error occurred during social log in
* ArticlePrice - The article price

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

## onPurchase _added: 1.0_
Fired at the time of purchase.  

Parameters:
* Profile – The user data object for this user.
* Account – The account data for this user (optional)
* Purchase – The purchase object returned from the API
* OfferId - Id of the purchased offer that authorised the view.

## onPurchaseError _added: 1.0_
Fired when a purchase does not go through. This could be because of a wrong pin, server error etc.

Parameters:
* User - Current USER data object
* data - Current PURCHASE data object.
* OfferId - Id of the not purchased offer that authorised the view.

## onContentRated
Fired after article was rated by user

Parameters:
* User – The account data for this user,
* Rating - Rating supplied for article by current user

## onRefund
Fired when article was refunded

Parameters:
* User – The account data for this user,
* Article - The information about article

## onRefundError
Fired if refund error was occured

Parameters:
* Error - Refund error message
* User – The account data for this user,
* Article - The information about article

## onArticleView
This event fires when a user has already purchased content and is authorized to view it.

Parameters:
* OfferId – The offer id of current article
* SiteId – Current site id
* Article - The information about article