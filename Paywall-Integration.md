# Integrating with any third party paywall
before it is initialized  so that Flittz can communicate if the user should have access (due to a previous purchase). Note that it will be the responsibility of the paywall to trim and show content.   

You will also need to call `Flittz.PushData(‘paywallReady’, {});` when your paywall is shown. This will integrate your paywall into our analytics.

##Flittz events for paywalls
The third party paywall should listen to Flittz events that will tell whether user has / does not have access to an article. There are three events it needs to listen for:  

* `onNotAuthorized` Fired when user has NO access to the article. If a user really purchased but hadn’t logged in he will also get this event only because he is not authorized (event has a param that will tell the reason of this event). The normal response to this is to trim content and show a paywall.
* `onPurchase` Fired at the moment of purchase. After this event the user expect to have access to purchased article. The normal response to this is to expose trimmed content and remove any paywall. 
* `onAuthorized` Fired when user has access to the article. Normally this Flittz event should make the paywall to show the article – it should either untrim hidden content, or not even show if the content is already shown.

##Displaying Flittz
Any link or button you wish to bring Flittz out of silent mode should use the html tag attribute `data-fz-btn='smartAuth'`  

##Flittz Initialization Example:  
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
			// TODO: make the third party paywall to show; 
	                    },
	                    onLoggedOut: function (data) {
	                        console.info('CLIENT.onLoggedOut', data); // TODO: make the third party paywall to show; 
	                    },
	                    onPurchase: function (data) {
	                        //fired when user purchases article.
	                        console.info('CLIENT.onPurchase', data);
			// TODO: make the third party paywall to untrim hidden content and close paywall 
	                    },
	                    silentmode: true
	                });



