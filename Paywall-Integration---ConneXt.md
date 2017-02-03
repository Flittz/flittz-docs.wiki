#Integration with ConneXt
If you’re using MG2’s ConneXt as your paywall provider, we’ve done the code work for you.   

## Display Flittz 
ConneXt already has several templates that contain the proper data attribute to bring Flittz out of silent mode. If you want to add this ability to an area outside of ConneXt you should use the html tag attribute `data-fz-btn='smartAuth'`

## Initialization Example  

ConneXt:

    mg2Connext = Connext.init({
	                    silentMode: true,
	                    siteCode: 'TNS',
	                    configCode: 'Flittz3',
	                    debug: true,
	                    onNoConfigSettingFound: function (e) {
	                        console.info('onNoConfigSettingFound.Callback', e);
	                    },
	                    onActionShow: function (e) {
	                        console.info('onActionShow.Callback', e);
                               Flittz.PushData(‘paywallReady’, {});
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
	                    onCriticalError: function (e) {
	                        console.info('onCriticalError.Callback', e);
	                    },
	                    onInit: function (e) {
	                    }
	                }); 


Flittz:

      mg2Flittz = Flittz.init({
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
	                    onLogin: function (data) {
	                        console.info('CLIENT.onLogin', data);
	                    },
	                    onAuthorized: function (data) {
	                        //fired when user is authorized. (show content)
	                        console.info('CLIENT.onAuthorized', data);
    // untrim hidden content and close paywall
		          Connext.ShowTrimmedContent();
	                        Connext.CloseTemplates();
	                    },
	                    onNotAuthorized: function (data) {
	                        console.info('CLIENT.onNotAuthorized', data);
		       	// show paywall;
	                        Connext.Run();
	                    },
	                    onLoggedOut: function (data) {
	                        console.info('CLIENT.onLoggedOut', data);
			       // show paywall;
	                        Connext.Run();
	                    },
	                    onPurchase: function (data) {
	                        //fired when user purchases article.
	                        console.info('CLIENT.onPurchase', data); // untrim hidden content and close paywall
	                        Connext.ShowTrimmedContent();
	                        Connext.CloseTemplates();
	                    },
	                    silentmode: true
	                });
