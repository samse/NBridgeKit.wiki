Welcome to the NBridgeKit wiki!

below javascript code is core lib for web to native communication!

var nbridge = (function () {
    return {
        platform: function () {
            android = true;
            try {
                nBridge
            } catch(e) {
                android = false;
            }

            if (android) {
                return 'android';
            }
            ios = true;
            try {
                window.webkit.messageHandlers.nBridge
            } catch(e) {
                ios = false;
            }
            if (ios) {
                return 'ios';
            }
            return 'web';
        },
        promises: [],
        onBridgeReady: function () {
            if (nbridge.platform() == 'android') {
                nBridge.onBridgeReady();
            } else if (nbridge.platform() == 'ios') {
                var res = {command: 'onBridgeReady'};
                window.webkit.messageHandlers.nBridge.postMessage(JSON.stringify(res));
            }
        },
        callToNative: function(service, action, option) {
            var retain = option.retainCallback;
            var promise = new Promise(function (resolve, reject) {
                var promiseId = nbridge.generatePromiseId();
                nbridge.promises[promiseId] = {resolve, reject, retain};
                try {
                    var command = {service: service, action: action, promiseId: promiseId, option: option};
                    if (nbridge.platform() == 'android') {
                        nBridge.callFromWeb(JSON.stringify(command));
                    } else if (nbridge.platform() == 'ios') {
                        window.webkit.messageHandlers.nBridge.postMessage(JSON.stringify(command));
                    }
                } catch (exception) {
                    console.error(exception);
                }
            });
            return promise;
        },
        generatePromiseId: function () {
            return ([1e7]+-1e3+-4e3+-8e3+-1e11).replace(/[018]/g, c =>
                (c ^ crypto.getRandomValues(new Uint8Array(1))[0] & 15 >> c / 4).toString(16)
                );
        },
        resolvePromise: function (promiseId, data, error) {
            if (error) {
                nbridge.promises[promiseId].reject(data);
                delete nbridge.promises[promiseId];
            } else {
                if (nbridge.promises[promiseId].retain == undefined) {
                    nbridge.promises[promiseId].resolve(data);
                    delete nbridge.promises[promiseId];
                } else {
                    nbridge.promises[promiseId].retain(data);
                }
            }
        },
        finallyResolvePromise: function (promiseId, data, error) {
            if (error) {
                nbridge.promises[promiseId].reject(data);
            } else {
                nbridge.promises[promiseId].resolve(data);
            }
            delete nbridge.promises[promiseId];
        },
        deepCopyObject: function(inObject) {
            var outObject, value, key;
            if(typeof inObject !== "object" || inObject === null) {
                return inObject;
            }
            outObject = Array.isArray(inObject) ? [] : {};
            for (key in inObject) {
                value = inObject[key];
                outObject[key] = (typeof value === "object" && value !== null) ? deepCopyObject(value) : value;
            }
            return outObject;
        }
    }
})();