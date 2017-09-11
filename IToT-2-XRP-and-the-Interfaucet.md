# Second step: Connect an XRP testnet wallet
* Get your XRP credentials from https://ripple.com/build/ripple-test-net/
* Edit `config/xrp.js` in your local checkout of ilp-node
* Use the flood script to send XRP to CLP, CLP to XRP, and XRP to XRP payments
* The flood script will use the first entry's address from `config/xrp.js` as the connector address from XRP to anywhere
* The flood script will vouch for the second and third entry's address over its first and second CLP connection, respectively.
* You should see it can do around 0.3 payments per second if one or both of the hops go over the XRP testnet
