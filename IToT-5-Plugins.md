[MAINTENANCE: This tutorial is currently being proofread and will probably not work when you try it out, come to https://gitter.im/interledger/testnet-of-testnets for updates!]
[MAINTENANCE: This tutorial is currently being proofread and will probably not work when you try it out, come to https://gitter.im/interledger/testnet-of-testnets for updates!]
[MAINTENANCE: This tutorial is currently being proofread and will probably not work when you try it out, come to https://gitter.im/interledger/testnet-of-testnets for updates!]

# Using ILP Plugins

So far, you used ilp-node to run your IToT connector. The software architecture of ilp-node is based around Peers, and ledgers like XRP are implemented as 'virtual peers'. Each virtual peer uses a nodejs module that implements the ['ledger plugin interface'](https://interledger.org/rfcs/0004-ledger-plugin-interface/): it exposes a common way to prepare, fulfill, and reject a transfer, as well as events for when a transfer to your account is prepared by someone else. This tutorial shows you how to use such plugins on their own; in this case, ilp-plugin-xrp-escrow. That way, you get a bit more of an inside view on the software development around Interledger.

In this tutorial, we will use [Interledger over XRP](https://github.com/interledger/interledger/wiki/Interledger-over-XRP) to send an Interledger payment over the XRP ledger. Interledger payments are quite simple in fact, you just need to generate a random string called the fulfillment, and then send the SHA256 hash of that fulfillment along with your ledger-specific transfer. If you pay to yourself then you can easily reply to the incoming payment from the same script, using the fulfillment of the SHA256 condition. In a NodeJS script, this can be done as follows:
* Install NodeJS version 6 or higher, for instance using the [Node Version Manager (nvm)](https://github.com/creationix/nvm#installation).
* Run `npm install crypto ilp-packet uuid`
* save the following code as `test-payment.js`:
```js
const crypto = require('crypto')
const Packet = require('ilp-packet')
const uuid = require('uuid/v4')

// sender - an object that exposes https://interledger.org/rfcs/0004-ledger-plugin-interface
// receiver - an object that exposes https://interledger.org/rfcs/0004-ledger-plugin-interface
// connector - undefined or <String> an ILP address

module.exports = function(sender, receiver, connector) {
  return Promise.all([sender.connect(), receiver.connect()]).then(() => {
    console.log('connected', sender.getAccount(), receiver.getAccount())
    const secret = crypto.randomBytes(32)
    const executionCondition = crypto.createHash('sha256').update(secret).digest('base64').replace(/\//g, '_').replace(/\+/g, '-').replace(/=/g, '')

    receiver.on('incoming_prepare', (transfer) => {
      console.log('transfer arrived', transfer)
      receiver.fulfillCondition(transfer.id, secret.toString('base64').replace(/\//g, '_').replace(/\+/g, '-').replace(/=/g, ''))
    })

    sender.on('outgoing_fulfill', (transfer, fulfillment) => { console.log('test success!', transfer, fulfillment); process.exit(0) })
    sender.on('outgoing_reject', (transfer, reason) => { console.log('test failed by connector!', transfer, reason); process.exit(1) })
    sender.on('outgoing_cancel', (transfer, reason) => { console.log('test failed by ledger!', transfer, reason); process.exit(1) })

    return sender.sendTransfer({
      id: uuid(),
      ledger: sender.getInfo().prefix,
      from: sender.getAccount(),
      to: connector || sender.getInfo().connectors[0],
      amount: '10',
      expiresAt: new Date(new Date().getTime() + 100000).toISOString(),
      executionCondition,
      ilp: Packet.serializeIlpPayment({ amount: '1', account: receiver.getAccount() }).toString('base64'),
      noteToSelf: {}
    })
  })
}
```

Now you can compose the second NodeJS script, using the same XRP configs which you used in the [XRP and the Interfaucet](https://github.com/interledger/interledger/wiki/IToT-2-XRP-and-the-Interfaucet) tutorial:

* Download the plugin for connecting to XRP: `npm install michielbdejong/ilp-plugin-xrp-escrow#3fadeb4` (this revision has a few differences which have not been merged into the official ilp-plugin-xrp-escrow module yet).
* Save the following as xrp-tester.js (but filling in your own values for ACCOUNT and SECRET):
```js
const pay = require('./test-payment')
const Plugin = require('ilp-plugin-xrp-escrow')

const config1 = require('/path/to/ilp-node/config/client1').xrp
const config2 = require('/path/to/ilp-node/config/client2').xrp

console.log({ config1, config2 })

// Don't confuse your 'ILP ADDRESS' with your 'XRP ACCOUNT',
// which in the context of XRP is also sometimes called 'ADDRESS'...
const ILP_ADDRESS = config2.prefix + config2.account

// pay to self
pay(new Plugin(config1), new Plugin(config2), ILP_ADDRESS)
```

* now run the script: `node xrp-tester.js`
* it should output something like:

```js
{ config1:
   { secret: 'ssGjGT4sz4rp2xahcDj87P71rTYXo',
     account: 'rrhnXcox5bEmZfJCHzPxajUtwdt772zrCW',
     server: 'wss://s.altnet.rippletest.net:51233',
     prefix: 'test.crypto.xrp.' },
  config2:
   { secret: 'snWRByL1KRSSprArJJvxDaiJfujLC',
     account: 'rB1vPd6fnPZQUHmnxexfzXsUPdKKjfTQxQ',
     server: 'wss://s.altnet.rippletest.net:51233',
     prefix: 'test.crypto.xrp.' } }
connected test.crypto.xrp.rrhnXcox5bEmZfJCHzPxajUtwdt772zrCW test.crypto.xrp.rB1vPd6fnPZQUHmnxexfzXsUPdKKjfTQxQ
transfer arrived { id: 'be8fec6c-429f-4dbe-8369-9bd88a3e0d7e',
  to: 'test.crypto.xrp.rB1vPd6fnPZQUHmnxexfzXsUPdKKjfTQxQ',
  from: 'test.crypto.xrp.rrhnXcox5bEmZfJCHzPxajUtwdt772zrCW',
  direction: 'incoming',
  ledger: 'test.crypto.xrp.',
  amount: '10',
  ilp: 'AT0AAAAAAAAAATJ0ZXN0LmNyeXB0by54cnAuckIxdlBkNmZuUFpRVUhtbnhleGZ6WHNVUGRLS2pmVFF4UQAA',
  executionCondition: 'QrCxwWezWvpbY525fPlMqMeHGWMYZKY2qFXIYwV3uyQ',
  noteToSelf: undefined,
  expiresAt: '2017-09-13T12:00:16.000Z' }
test success! { id: 'be8fec6c-429f-4dbe-8369-9bd88a3e0d7e',
  to: 'test.crypto.xrp.rB1vPd6fnPZQUHmnxexfzXsUPdKKjfTQxQ',
  from: 'test.crypto.xrp.rrhnXcox5bEmZfJCHzPxajUtwdt772zrCW',
  direction: 'outgoing',
  ledger: 'test.crypto.xrp.',
  amount: '10',
  ilp: 'AT0AAAAAAAAAATJ0ZXN0LmNyeXB0by54cnAuckIxdlBkNmZuUFpRVUhtbnhleGZ6WHNVUGRLS2pmVFF4UQAA',
  executionCondition: 'QrCxwWezWvpbY525fPlMqMeHGWMYZKY2qFXIYwV3uyQ',
  noteToSelf: {},
  expiresAt: '2017-09-13T12:00:16.000Z' } zhNt6WOyCGhXRzNBk0Q8LeyEqzQKr2Xp6zpsb0RiRTw
```

## Becoming a connector

The previous test showed how you can send an Interledger payment from one XRP testnet wallet to the other.

The next step is to write an actual Interledger connector! Save the following file as `connector.js`:

```js
const Packet = require('ilp-packet')
const uuid = require('uuid/v4')

const config = require('../path/to/ilp-node/config/server').xrp
console.log(config)

const Plugin = require('ilp-plugin-xrp-escrow')
const plugins = {
  xrp: new Plugin(config)
}
const kv = {
  store: {},
  set(k, v) { this.store[k] = v },
  get(k) { return this.store[k] }
}

function getNextHop(transfer) {
  const packet = Packet.deserializeIlpPayment(Buffer.from(transfer.ilp, 'base64'))
  if (packet.account.startsWith(config.prefix)) {
    if (transfer.amount > packet.amount) {
      return {
        peer: 'xrp',
        transfer: {
          id: uuid(),
          ledger: config.prefix,
          from: config.prefix + config.account,
          to: packet.account, // the 'account' field in the ILP packet is an ILP address, not a ledger account
          amount: packet.amount,
          executionCondition: transfer.executionCondition,
          expiresAt: new Date(new Date(transfer.expiresAt).getTime() - 10000).toISOString(),
          ilp: transfer.ilp,
          noteToSelf: {}
        }
      }
    } else {
      console.log('more money needed', transfer, packet)
    }
  } else {
    console.log('wrong network', packet.account)
  }
}

for (let peer in plugins) {
  plugins[peer].connect()

  plugins[peer].on('incoming_prepare', (transfer) => {
    console.log('incoming prepare!')
    console.log('incoming prepare!', transfer)
    const nextHop = getNextHop(transfer)
    plugins[nextHop.peer].sendTransfer(nextHop.transfer)
    kv.set(nextHop.transfer.id, {
      id: transfer.id,
      peer
    })
  })

  plugins[peer].on('outgoing_fulfill', (transfer, fulfillment) => {
    console.log('outgoing fulfill!')
    console.log('outgoing fulfill!', transfer, fulfillment)
    const data = kv.get(transfer.id)
    console.log('got data', data, transfer.id, kv.store)
    plugins[data.peer].fulfillCondition(data.id, fulfillment)
  })
}

// needed for heroku web process deploy:
require('http').createServer((req, res) => { res.end('nothing to see here') }).listen(process.env.PORT)
```

It is built on top of the [LedgerPluginInterface](https://interledger.org/rfcs/0004-ledger-plugin-interface) and whenever it detects an `incoming_prepare` event, it triggers a forward `sendTransfer`. Then when `outgoing_fulfill` is triggered, it passes back that fulfillment using the `fulfillCondition` method.

As you can see, it uses a key-value store to remember where a previously forwarded transfer came from, so it can send the fulfillment back in the right direction (this code assumes the connector is single-threaded).

This connector can only deal with on-ledger escrow, and doesn't have BTP capabilities, but it does implement proper [Interledger chaining](https://github.com/interledger/interledger/wiki/IToT-2-Interledger-over-BTP#interledger-chaining).
To test it, run `node connector.js` in one terminal window, and then in another window run a slightly adapted tester script, 'xrp-tester2.js':
```js
const pay = require('./test-payment')
const Plugin = require('ilp-plugin-xrp-escrow')

const config1 = require('../path/to/ilp-node/config/client1').xrp
const config2 = require('../path/to/ilp-node/config/client2').xrp
const connectorConfig = require('../michielbdejong/ilp-node/config/server').xrp

console.log({ config1, config2, connectorConfig })

const CONNECTOR_ILP_ADDRESS = connectorConfig.prefix + connectorConfig.account

// pay to self
pay(new Plugin(config1), new Plugin(config2), CONNECTOR_ILP_ADDRESS)
```

# btp-frog and btp-cat

The ledger plugin interface ('LPI') is a great abstraction for, on the one hand, allowing people to build custom ledger plugins for all sorts of ledgers, and on the other allow people to build sender, receiver, and connector software, in a ledger-independent way. Each ledger plugin can also be turned into an adapter proxy which translates Interledger-over-BTP to for instance Interledger-over-XRP, or over any other ledger. We call the wrapper, that makes a plugin into a BTP server, the [btp-frog](https://github.com/michielbdejong/btp-frog). Especially if you are developing in a programming language other than JavaScript, you will find btp-frog useful, since it allows you to write your app with only BTP support, and then use Frogs as proxies to all ledger varieties.

Since BTP is a protocol over WebSockets and not over http, you can't very easily use curl for testing and debugging. Also, because it is a binary protocol and not JSON, you need to encode and decode BTP packets. To do both these things at the same time, use [btp-cat](https://github.com/michielbdejong/btp-cat). You can run the examples from the btp-cat README to see messages and payments travel over Cat1 -> Frog1 -> PluginBells1 -> https://red.ilpdemo.org/ledger -> PluginBells2 -> Frog2 -> Cat2. The Frog wraps around [PluginBells](https://github.com/interledgerjs/ilp-plugin-bells) to create a BTP-to-[FiveBellsLedger](https://github.com/interledgerjs/five-bells-ledger) proxy, which can act as a link between BtpCat and FiveBellsLedger. The example scripts send commands to the ledger, and BtpCat logs the outgoing BTP packets (in green) as well as the incoming BTP packets (in red), so that you can see exactly what happens on-the-wire in the WebSocket of both BTP connections.
