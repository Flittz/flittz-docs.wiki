             $(document).ready(function () {
                        var mg2Flittz = Flittz.init({
                     onReady: function () {
                            
                        },
                        onLogin: function (data) {
                            console.info('CLIENT.onLogin', data);
                        },
                        onAuthorized: function (data) {
                            //fired when user is authorized. (show content).
                            console.info('CLIENT.onAuthorized', data);

                        },
                        onNotAuthorized: function (data) {
                            console.info('CLIENT.onNotAuthorized', data);

                        },
                        onLoggedOut: function (data) {
                            console.info('CLIENT.onLoggedOut', data);

                        },
                        onPurchase: function (data) {
                            //fired when user purchases article.
                            console.info('CLIENT.onPurchase', data);
                                                    },
                        siteID: 'CODE'
                        environment: stage,
                        silentMode: true, content:{
   	                    title: $('.title-post h1').html(), 
                            category: 'sports'   
                         },
                      }                          
