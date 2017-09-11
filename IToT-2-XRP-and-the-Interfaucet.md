# Second step: Connect an XRP testnet wallet
* Get your XRP credentials from https://ripple.com/build/ripple-test-net/
* Edit `config/xrp.js` in your local checkout of ilp-node
* Use the flood script to send XRP to CLP, CLP to XRP, and XRP to XRP payments
* The flood script will use the first entry's address from `config/xrp.js` as the connector address from XRP to anywhere
* The flood script will vouch for the second and third entry's address over its first and second CLP connection, respectively.
* You should see it can do around 0.3 payments per second if one or both of the hops go over the XRP testnet

FIXME: see https://github.com/michielbdejong/ilp-node/issues/31

# Rollback

TODO: show how CLP balance decreases whenever your on-ledger transfer is rejected.

# Next

Although you now made a payment over the XRP testnet ledger, it was still a payment from yourself to yourself. It would be more interesting to connect the Interledger testnet of testnets, and interact with other users there. In the next tutorial, you'll connect to the Amundsen IToT bootstrap node, and learn how to set up an IToT node yourself.