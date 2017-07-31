# The Interledger Testnet of Testnets (IToT)

Interledger is a protocol that connects ledgers to each other, making them interoperable. Therefore, it's only fitting that Interledger's testnet is not a separate network, but actually connects together the testnets of well-known ledgers like XRP, Ethereum, and Bitcoin.

The Interledger Testnet-of-Testnets ("IToT") is still under construction, but you can follow its development here. Once this information is more mature, it will move to a more permanent location, and a hyperlink will be left behind at this URL.

## First step: Interledger over XRP

When you set up an IToT node, it doesn't matter which ledger you connect to first. Just like it doesn't matter whether you connect to the internet via WiFi or Ethernet or 3G. The easiest way to set up an IToT node, so far, is using [xrp-tester.js](https://github.com/michielbdejong/ilp-node/tree/mj-xrp-to-xrp) in combination with an XRP testnet account. The XRP connector is currently down, but we're working on getting it back up asap.

## Second step: Interledger over ETH

Sending Interledger payments over Ethereum's testnet is slightly more complicated, because you need to run a geth node, connected to the Rinkeby network. Instructions for this are [here](https://github.com/michielbdejong/ilp-node/tree/mj-eth-to-eth#ilp-node-mj-eth-to-eth-branch).

## Third step: Interledger from XRP to ETH and back

The obvious next step is to deploy a connector that supports both XRP and ETH. This is something we're working on this week. Further updates soon!