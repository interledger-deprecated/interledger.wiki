This wiki-page defines version 1 of the testnet-of-testnets, from the point of view of messages exchanged on the wire. It does not describe the part of the interaction which goes via one of the blockchain testnets, only the direct node-to-node communication.

# CLP

The Common Ledger Protocol (CLP), in its current form, is a simple binary protocol which supports unpaid and conditionally paid requests. These can be requests for information, or requests for action. The payment is denominated in abstract "ledger base units", and it's up to higher-level protocols to peg those to a well-known unit of value, or otherwise add semantics to them. The Common Ledger Protocol defines a number of calls (4 request calls and 3 response calls), and its rules are as follows:

* A `Message` from Alice to Bob triggers either a `Response` or an `Error` back from Bob to Alice. No payment is involved.
* A `Prepare` from Alice immediately triggers an `Ack` from Bob, and will be reciprocated later with either a `Fulfill` or a `Reject` from Bob.
* A `Fulfill` from Bob either triggers an `Ack` from Alice (in which case, the balance is adjusted in Bob's favor, by the amount mentioned in the corresponding Prepare), or an `Error`.
* A `Reject` from Bob either triggers an `Ack` from Alice, or an `Error`.
* A response call (`Response`, `Error`, and `Ack`) has the same `requestId` as the request call (`Message`, `Prepare`, `Fulfill`, or `Reject`) that triggered it, and travels in the opposite direction (e.g. Alice requests, Bob responds). A call is considered a repeat if its `requestId` is the same as a previous call in the same direction. All calls can be repeated indefinitely (idempotency of sending a call), as long all fields contain the same data.
* Two of the three request calls, `Fulfill` and `Reject`, can be thought of as 'result-reporting request calls', and they are "requests" in the sense that they request the other party to update the state of a transaction. At the same time, they "report the result" of the higher-level request linked to that transaction. This means that CLP has two levels of back-and-forth linking: request call - response call (linked via `requestId`), and `Prepare` call - result-reporting request call (linked via `transactionId`).
* The exact format is [CLP as defined in interledger rfcs version `8b65d63`](https://github.com/interledger/rfcs/blob/8b65d63e3aeaadeeb40ca5d2c86722eadf11ab77/asn1/CommonLedgerProtocol.asn), encoded in [OER](http://www.itu.int/rec/T-REC-X.696-201508-I), transmitted over [WebSockets](https://tools.ietf.org/html/rfc6455).
* On top of CLP, higher-level protocol data defines what information or action is requested in a `Message` or `Prepare` request call. One important such protocol is of course `"ilp"`, [as defined in interledger rfcs version `8b65d63`](https://github.com/interledger/rfcs/blob/8b65d63e3aeaadeeb40ca5d2c86722eadf11ab77/asn1/InterledgerPacket.asn).
* Other protocols which version 1 of the testnet-of-testnets uses on top of CLP include `"balance"`, `"info"`, `"routing"`, and `"vouch"`.

# Setup

For two nodes in the testnet-of-testnets to become connected, 'master' and 'slave' roles need to be assigned, and the 'slave' node needs to somehow obtain a secure Websocket (`wss://`) URL from the 'master' node, and connect a WebSocket client to that. For instance, a node could be listed on this wiki, along with instructions of how to obtain your `wss://` URL. This means that the pre-existing (listed) node is automatically assigned the 'master' role, hosting a WebSocket server, and the newcomer plays the 'slave' role, connecting with a WebSocket client.

The WebSocket URL is unique and secret, and the slave should only connect to it with one client at a time. The balance of the CLP connection starts at zero.