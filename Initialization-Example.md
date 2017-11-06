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

}                        
```