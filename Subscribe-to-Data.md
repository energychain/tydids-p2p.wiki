This page shows how to use subscribe to a Presentation (data updates) of a foreign peer. 

It uses the presentation `0xA22bcEb9BCcEbcDd207eb24F4139abfc6a97EeB3` which should update every 30 seconds.

## Source Code
### index.html
```html
<html>
  <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/sea.js"></script>
  <script src="https://unpkg.com/tydids-p2p@1.2.5/dist/tydidsp2p.bundle.js"></script>
  <body>
    P2P Data received:<br/>
    <pre id="p2pdata"></pre>
  </body>
</html>
``` 

### index.js
```javascript
(async function() {
  const samplePresentation = "0xA22bcEb9BCcEbcDd207eb24F4139abfc6a97EeB3";
  // Create a new private key ....  as we just want to view (not present)
  const tmpwallet = TyDIDs.ethers.Wallet.createRandom();
  privateKey  = tmpwallet.privateKey;
  
  // Initialize P2P Communication   
  const gun = GUN({peers:['https://webrtc.tydids.com/gun']});
  
  // Instanziate our Identity.
  const ssi = await TyDIDs.ssi(privateKey,true,gun);
  
  // Subscribe to resentation updates
  ssi.onACK(function(presentation) {
    // Render payload
    var nl = document.getElementById("p2pdata");
    nl.innerHTML = JSON.stringify(presentation.payload);
  });
  const initialPresentation = await ssi.retrievePresentation(samplePresentation);
  var nl = document.getElementById("p2pdata");
  nl.innerHTML = JSON.stringify(initialPresentation);
})();
```

[![CodePen]((https://img.shields.io/badge/Codepen-000000?style=for-the-badge&logo=codepen&logoColor=white))](https://codepen.io/zoernert/pen/zYpKbrx?)

## Background
Initially, the presented data (a timestamp in `value` field) is retrieved. However, as we would like to subscribe the `onACK()` callback gets used to get updates and display them. 

Usind `onACK()` it is possible to use one handler for all presentations required, but it is required to retrieve them once using `retrievePresentation(address)`.


