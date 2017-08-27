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
* Other protocols which version 1 of the testnet-of-testnets uses on top of CLP include `"balance"`,
 `"routing"`, and `"vouch"`.

# Setup

For two nodes in the testnet-of-testnets to become connected, 'master' and 'slave' roles need to be assigned, and the 'slave' node needs to somehow obtain a secure Websocket (`wss://`) URL from the 'master' node, and connect a WebSocket client to that. For instance, a node could be listed on this wiki, along with instructions of how to obtain your `wss://` URL. This means that the pre-existing (listed) node is automatically assigned the 'master' role, hosting a WebSocket server, and the newcomer plays the 'slave' role, connecting with a WebSocket client.

The WebSocket URL is unique and secret, and the slave should only connect to it with one client at a time. The balance of the CLP connection starts at zero. The way to value of one ledger unit is fully controlled and determined by the master, as is the ledger prefix and the account names on there of both the master itself, and the slave. This effectively means the master is always right in case of disputes, and the slave takes a risk when depositing balance into the CLP trustline (payment-to-self), or fulfilling payments on there that arrive from elsewhere.

Both nodes can now announce their on-ledger addresses which the other node can use to initiate Interledger payments directly from a blockchain wallet (see Vouch protocol below).


# Balance
The `"balance"` protocol defines two packets: 'get balance request' (which travels inside a CLP `Message` from slave to master) and 'get balance response' (which travels inside a CLP `Response` from master to slave). The 'get balance request' packet is a single byte with a value of `0x01`. The 'get balance response' packet is 10 byte, the first of which has value `0x02`, the second has value `0x08`, and the remaining 8 represent the balance as a big-endian unsigned 64-bit integer.

# Routing
The `"routing"` protocol defines one route broadcast packet, which is an [`ilp-connector@7e4189d` routing update](https://github.com/interledgerjs/ilp-connector/blob/7e4189de27640e02de336331ff6c4f6a617a6fed/schemas/RoutingUpdate.json), encoded as a [utf-8 JSON](https://tools.ietf.org/html/rfc7159) document. CLP defines each protocol data entry as a variable-length octet string; in this case, that octet string can directly be interpreted as the UTF-8 bytes of the JSON document. A routing update can be responded to with an `Ack` or an `Error`.

Note that, although it is originally the master node who assigns an Interledger address (ledger prefix + account) to the slave, route broadcasts allow the slave to announce their own preferred Interledger address. Even when the other node responds with an `Ack`, there is no guarantee that the routes that were announce will become routable, as this depends not only on the direct peer, but also on other nodes in the network.

# Vouch
The vouch protocol is used to allow a node to initiate an Interledger payment directly from a blockchain wallet, without going through the CLP trustline. To vouch for your on-chain wallets, send a 'vouch for' sequence, which is an OER sequence containing the byte `0x01` followed by the wallet's Interledger address as a utf-8 variable-length octetstring.

The 'reach me at' sequence is the same, but with a first byte of `0x02`, and it indicates you invite your peer to try to send Interledger payments on top of on-ledger transfers to that address (after they vouched for their own on-ledger wallet address).

If an Interledger payment is attached to a conditional on-ledger transfer from that wallet to your peer's wallet on the same blockchain, your peer will be more likely to try to forward it. If the payment fails, the peer will adjust the balance of the trustline with a rollback penalty. When this happens, the peer will send an OER sequence containing the byte `0x03` ('roll back') followed by the source wallet's Interledger address as a utf-8 variable-length octetstring, followed by the execution condition of the rolled-back transfer as a UInt256, followed by a UInt64 amount. The trustline balance is then silently updated in favor of the master by that amount.

Note that this violates the design of CLP because this message would use the 'unconditional paid request' with a negative amount, if that request type would exist in CLP, but the current trustline balance can still be determined at any time by adding up all fulfilled CLP transfers in both directions, and all vouch protocol rollbacks in both directions.

Also note that the amount in the 'roll back' sequence can be determined by the peer (the fulfilling party), and there is no way to announce this amount in a quote request response. The node who sent the failed payment (the preparing party) can respond to a 'roll back' message with either `Ack` or `Error`, and it is ultimately the master who authoritatively keeps track of the balance. Future versions of the testnet-of-testnets may include machine-assisted dispute resolution, which would effectively give both the slave and the master a say in what the current trustline balance is, thus removing one of the two ways in which slaves differ from masters (the other difference being WebSocket server vs. WebSocket client).