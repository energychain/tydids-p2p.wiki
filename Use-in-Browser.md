This page shows how to use TyDIDs-P2P from within your browser. It only covers the basic includes and a skeleton to start with. 

## Source Code
### index.html
```html
<html>
  <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/sea.js"></script>
  <script src="https://unpkg.com/tydids-p2p@1.2.5/dist/tydidsp2p.bundle.js"></script>
  <body>
    Your Self Sovereign Identity: <span id="address"></span>
  </body>
  <script src="./index.js"></script>
</html>
``` 

### index.js
```javascript
(async function() {
  
  // Create a new private key in Browser an save it in localStorage. 
  let privateKey = window.localStorage.getItem("privateKey");
  if((typeof privateKey == 'undefined') || (privateKey == null)) {
    const tmpwallet = TyDIDs.ethers.Wallet.createRandom();
    privateKey  = tmpwallet.privateKey;
    window.localStorage.setItem("privateKey",pktmp);
  }
  
  // Initialize P2P Communication   
  const gun = GUN({peers:['https://webrtc.tydids.com/gun']});
  
  // Instanziate our Identity.
  const ssi = await TyDIDs.ssi(privateKey,true,gun);
  
  // Now Render our Identity
  var nl = document.getElementById("address");
  nl.innerHTML = ssi.identity.address; 
  
})();
```

[![CodePen]((https://img.shields.io/badge/Codepen-000000?style=for-the-badge&logo=codepen&logoColor=white))](https://codepen.io/zoernert/pen/mdprvWP)

## Background
One of the key concepts of decentralized identity is *the ownership* of data. Within the ecosystem of TyDIDs data is always owned data. Using cryptographic functions, it is possible to figure out if data is coming from a particular identity (owner, signer,...). The displayed identity is the one that got derived from a private key. 

