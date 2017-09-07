# The Interledger Testnet of Testnets (IToT)

Interledger is a protocol that connects ledgers to each other, making them interoperable. Therefore, it's only fitting that Interledger's testnet is not a separate network, but actually connects together the testnets of well-known ledgers like XRP, Ethereum, and Bitcoin.

The Interledger Testnet-of-Testnets ("IToT") is still under construction, but you can follow its development here. Once this information is more mature, it will move to a more permanent location, and a hyperlink will be left behind at this URL.

# Before you start:
* connect to https://gitter.im/interledger/testnet-of-testnets . We're here to help, and the testnet of testnets is still a work in progress, so you'll probably need our help soon.
* we love hearing from people like you, so even if you don't need help, just come and say Hi! :)

# First step: Set up an ILP node on your laptop
* make sure you have node installed (you can easily install it using http://nvm.sh)
* Install the testnet connector from https://github.com/michielbdejong/ilp-node
* Follow the testnet connector's readme instructions to run a server on your laptop (it will listen for insecure WebSocket connections to localhost:8000).
* Run the 'flood' script from the readme of ilp-node, to send CLP to CLP payments on localhost
* You should see it can do around 3000 payments per second.

# Second step: Connect an XRP testnet wallet
* Get your XRP credentials from https://ripple.com/build/ripple-test-net/
* Edit `config/xrp.js` in your local checkout of ilp-node
* Use the flood script to send XRP to CLP, CLP to XRP, and XRP to XRP payments
* The flood script will use the first entry's address from `config/xrp.js` as the connector address from XRP to anywhere
* The flood script will vouch for the second and third entry's address over its first and second CLP connection, respectively.
* You should see it can do around 0.3 payments per second if one or both of the hops go over the XRP testnet

# Third step: Connect to Amundsen
* Run `node scripts/genSecrets.js wss://amundsen.herokuapp.com` to switch your `config/clp.js` file from two local CLP accounts to two CLP accounts at the Heroku-hosted 'Amundsen' testnet connector.

# Fourth step: Connect to Ethereum Rinkeby
* Follow the instructions on https://github.com/interledger/interledger/wiki/Interledger-over-ETH

# Fifth step: Up to you!
* We have a list of open issues on https://github.com/michielbdejong/ilp-node/issues but that's by no means an exhaustive list.
* We can experiment with the Routing protocol
* We can connect more testnets
* We can do benchmark tests and improve transaction speed
* We can experiment with exchange rates, rollback, whatever you find interesting! :)