**Firebase**

Currently using v2, will need to eventually migrate to v3. 



To properly insert objects in the Firebase console


1. ```var ref = new Firebase(<url>);```

2. ```var trackedStocksRef = ref.child('trackedStocks')```

3. ```trackedStocksRef.push({'symbol' : 'GOOG'})```

Remove child by ```trackedStocksRef.child(<key>).remove();```



Current implementation is using CDN. 

When returning data from Firebase I will need to create an observable and then subscribe to it. Found http://stackoverflow.com/questions/37030961/firebase-doesnt-return-value-angular-2 for inspiration. Current code base has something similar in StockService.getTrackedStockSymbols(). 

The alternative would be to use the angular2 firebase module. Below is a working setup system js + typings.

1.  ```/// <reference path="../node_modules/angularfire2/firebase3.d.ts" /> ``` in typings/index.d.tx
2. In ```Systemjs.config.js``` add 
    ```'firebase' : 'node_modules/firebase',```
```    'angularfire2' : 'node_modules/angularfire2' ``` to the mapping.
3. Add ```'angularfire2': { defaultExtension: 'js',main: 'angularfire2.js'},
    'firebase': { defaultExtension: 'js',main: 'firebase.js'}``` to the packages.
4. https://github.com/angular/angularfire2/issues/234#issuecomment-229560239 did not help directly but many people faced the similar problems that I had to go through and there are a variety of possible solutions.

I abandoned Angularfire2 because the documentation is not great and I could get most of the same things with just the CDN and not have to worry about systemjs/typescript nonsense. 