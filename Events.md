You can use your own tracking software to track events in Flittz. All event listeners should be defined as callback functions in options object. All events return 1 argument which is an object with event specific data.  
For example:   

            var mg2Flittz = Flittz.init({
                siteCode: 'XX',
                configCode: 'CFG1',
                onActionShow: function(e){
                },
                onActionHide: function(e){
                }
            });
                        
