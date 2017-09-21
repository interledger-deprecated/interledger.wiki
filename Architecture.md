It is useful to have some kind of big-picture view of the way the various pieces of this project fit together (or at least how they were intended to when we last discussed it). This page is an attempt to capture this, both to explain the purpose of the many components that have been written but also to guide further work in other languages.

In the images below I have used some conventions:
<img src="https://raw.githubusercontent.com/adrianhopebailie/ilp/master/docs/architecture_legend.png" align="right">
1. The dotted line admin boundary indicates that everything inside it is run by a single entity.
2. The blue blocks are services/applications running inside that admin boundary.
3. The white blocks are "components/modules" within the application/service
4. The black arrows non-specific messages
5. The colored arrows are messages using a specific protocol

The images are a guide. They are not accurate UML diagrams, class diagrams or anything of that sort they simply map out some pieces of the architecture so that different deployment configurations can be easily compared.

## Legacy Architecture (Javascript only)

Early on in the project the goal was to define a standard interface for "ledgers" which would abstract away the functions of a particular ledger and expose the functions required of a sender, receiver or connector. This interface is described in [IL-RFC 4 the Javascript Ledger Plugin Interface](https://interledger.org/rfcs/0004-ledger-plugin-interface/).

A number of Javascript plugins have been developed that expose this interface including:
* [ilp-plugin-bells](https://github.com/interledgerjs/ilp-plugin-bells) for the reference Five Bells Ledger
* [ilp-plugin-xrp-paychan](https://github.com/ripple/ilp-plugin-xrp-paychan) for XRP using Payment Channels
* [ilp-plugin-xrp-escrow](https://github.com/ripple/ilp-plugin-xrp-escrow) for XRP using XRP Escrow
* [ilp-plugin-ethereum](https://github.com/interledgerjs/ilp-plugin-ethereum) for Ethereum
* [ilp-plugin-bitcoin-paychan](https://github.com/interledgerjs/ilp-plugin-bitcoin-paychan) for Bitcoin using payment channels
* [ilp-plugin-virtual](https://github.com/interledgerjs/ilp-plugin-virtual) for establishing a "Virtual" ledger between two nodes
* [ilp-plugin-chain](https://github.com/interledgerjs/ilp-plugin-chain) for Chain 
* [ilp-plugin-lightning](https://github.com/interledgerjs/ilp-plugin-lightning) for Bitcoin/Litecoin lightning networks 

These plugins can be used directly within any Javascript project such as an ILP [client](https://github.com/interledgerjs/ilp) or a [connector](https://github.com/interledgerjs/ilp-connector) and such a deployment usually looks something like this:

<img src="https://raw.githubusercontent.com/adrianhopebailie/ilp/master/docs/architecture_legacy.png">

## New Approach

This legacy architecture is limiting in that it is difficult to re-use these integrations in other stacks.

Recently we came to consensus on a common wire protocol to use between nodes called the [Bilateral Transfer Protocol]() (BTP).

This allows for two different deployment scenarios without the need for a "virtual" ledger plugin as there is no assumption that a ledger exists between the two nodes. Rather, if a ledger does exist then an adaptor can be deployed to adapt BTP for that ledger. 

This also makes it easier for new implementations to be developed that are not bound to the Javascript interface, and to deploy the Javascript plugins within a ledger adaptor that runs as a stand-alone service and exposes a BTP interface.

New implementations are encouraged to natively support BTP and can run alongside a ledger adaptor such as Frog in the [BTP Toolbox](https://github.com/interledgerjs/btp-toolbox/) which can load ledger plugins as required and wrap these in a BTP interface.

<img src="https://raw.githubusercontent.com/adrianhopebailie/ilp/master/docs/architecture_new.png">

## Virtual Ledgers

The ideal way to peer two nodes on the Interledger if they do not share a common ledger that supports conditional-payments is through a direct BTP connection as follows

<img src="https://raw.githubusercontent.com/adrianhopebailie/ilp/master/docs/architecture_direct.png">

## Payment Channels

This direct model is also appropriate when using payment channels as the two nodes will maintain an internal record of the state of the channel and also a connection to the ledger under-writing the channel.
