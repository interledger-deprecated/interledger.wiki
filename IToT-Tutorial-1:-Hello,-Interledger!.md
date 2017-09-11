# Before you start:
* connect to https://gitter.im/interledger/testnet-of-testnets . We're here to help, and the testnet of testnets is still a work in progress, so you'll probably need our help soon.
* we love hearing from people like you, so even if you don't need help, just come and say Hi! :)

# First step: Set up an ILP node on your laptop
* make sure you have node installed (you can easily install it using http://nvm.sh)
* Install the testnet connector from https://github.com/michielbdejong/ilp-node
* Follow the testnet connector's readme instructions to run a server on your laptop (it will listen for insecure WebSocket connections to localhost:8000).
* Run the 'flood' script from the readme of ilp-node, to send CLP to CLP payments on localhost
* You should see it can do around 3000 payments per second.
