[MAINTENANCE] this tutorial is currently not working, we hope to have it correct again later today (13 sep 2017)

**[MAINTENANCE] this tutorial is currently not working, we hope to have it correct again later today (13 sep 2017)**

[MAINTENANCE] this tutorial is currently not working, we hope to have it correct again later today (13 sep 2017)


# Using ILP Plugins

So far, you used ilp-node to run your IToT connector. The software architecture of ilp-node is based around Peers, and ledgers like XRP are implemented as 'virtual peers'. Each virtual peer uses a nodejs module that implements the ['ledger plugin interface'](https://interledger.org/rfcs/0004-ledger-plugin-interface/): it exposes a common way to prepare, fulfill, and reject a transfer, as well as events for when a transfer to your account is prepared by someone else. This tutorial shows you how to use such plugins on their own; in this case, ilp-plugin-xrp-escrow. That way, you get a bit more of an inside view on the software development around Interledger.

When you set up an IToT node, it doesn't matter which ledger you connect to first. Just like it doesn't matter whether you connect to the internet via WiFi or Ethernet or 3G. The easiest way to set up an IToT node, so far, is using a NodeJS script running on your laptop, in combination with an XRP testnet account. First, we need an Interledger payment script. Interledger payments are quite simple in fact, you just need to send the generate a random string called the fulfillment, and then send the SHA256 hash of that fulfillment along with your ledger-specific transfer. If you pay to yourself then you can easily reply to the incoming payment from the same script, using the fulfillment of the SHA256 condition. In a NodeJS script, this can be done as follows:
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
The next step is to get an XRP testnet wallet! :) So go to https://ripple.com/build/ripple-test-net/ and click 'Generate credentials'. Now put the values from there in a second NodeJS script, called 'xrp-tester.js'. Say your `'ADDRESS'` is for instance 'rKVxyVcWApvaKCEhEiXgJWdg2hdGuTwDEV' and your `'SECRET'` is for instance 'shRm6dnkLMzTxBUMgCy6bB6jweS3X'. As you can see, your wallet already contains 10,000 test-XRP, and on the right you see the server for `'WEBSOCKETS'` is 'wss://s.altnet.rippletest.net:51233'.
The only other thing you need to know to complete your xrp-tester.js script, is that we're running a service at XRP testnet address 'rPpjQCZL3tzXPo4Qx8Fm7Pe5s1Xsa98cHg', which you can use as the `CONNECTOR` to test against. So now you can compose the second NodeJS script, using all those values:
* Download the plugin for connecting to XRP: `npm install michielbdejong/ilp-plugin-xrp-escrow#mj-testnet-1` (once https://github.com/ripple/ilp-plugin-xrp-escrow/pull/9 and https://github.com/michielbdejong/ilp-plugin-xrp-escrow/pull/1 get merged, just `npm install ilp-plugin-xrp-escrow` will work as well)
* Save the following as xrp-tester.js (but filling in your own values for ADDRESS and SECRET):
```js
// the values from earlier, fill in your own ones here!
const ADDRESS='rKVxyVcWApvaKCEhEiXgJWdg2hdGuTwDEV'
const SECRET='shRm6dnkLMzTxBUMgCy6bB6jweS3X'
const WEBSOCKETS='wss://s.altnet.rippletest.net:51233'
const CONNECTOR='rPpjQCZL3tzXPo4Qx8Fm7Pe5s1Xsa98cHg'
const PREFIX = 'test.crypto.xrp.'

const pay = require('./test-payment')
const Plugin = require('ilp-plugin-xrp-escrow')

const plugin = new Plugin({
  secret: SECRET,
  server: WEBSOCKETS,
  prefix: PREFIX
})

// pay to self:
pay(plugin, plugin, PREFIX + CONNECTOR)
```
* now run the script: `node xrp-tester.js`
* it should scroll a lot of information (prepare out -> prepare in -> fulfill out -> fulfill in), ending with something like:
```sh
test success! { id: '665f9fb5-6988-47a9-a3c3-1ec27974ec96',
  to: 'test.crypto.xrp.rPpjQCZL3tzXPo4Qx8Fm7Pe5s1Xsa98cHg',
  from: 'test.crypto.xrp.rKVxyVcWApvaKCEhEiXgJWdg2hdGuTwDEV',
  direction: 'outgoing',
  ledger: 'test.crypto.xrp.',
  amount: '10',
  ilp: 'AT0AAAAAAAAAATJ0ZXN0LmNyeXB0by54cnAucktWeHlWY1dBcHZhS0NFaEVpWGdKV2RnMmhkR3VUd0RFVgAA',
  executionCondition: 'VKM6nZs6JsQ3nJ5xWWT_bkqShYh6dkLTxa-GAcloGQI',
  noteToSelf: undefined,
  expiresAt: '2017-08-03T09:01:21.000Z' } G2rV3ennnA3BWL3aJVNa46_jNEfKhEggn6oJYiEWDNg
```

## Becoming a connector

The previous test showed how you can send an Interledger payment from your XRP testnet wallet, to the XRP-compatible connector running on `test.crypto.xrp.rPpjQCZL3tzXPo4Qx8Fm7Pe5s1Xsa98cHg`, back to your own wallet.

The next step is to look at what this connector is actually doing. The connector you tested against runs on Heroku, and this is its source code:

```js
console.log('Instantiating xrp-to-xrp testnet connector',
  process.env.ADDRESS,
  process.env.SECRET,
  process.env.WEBSOCKETS,
  process.env.PREFIX
)
const Packet = require('ilp-packet')
const uuid = require('uuid/v4')

const Plugin = require('ilp-plugin-xrp-escrow')
const plugins = {
  xrp: new Plugin({
    secret: process.env.SECRET,
    server: process.env.WEBSOCKETS,
    prefix: process.env.PREFIX
  })
}
const kv = {
  store: {},
  set(k, v) { this.store[k] = v },
  get(k) { return this.store[k] }
}

function getNextHop(transfer) {
  const packet = Packet.deserializeIlpPayment(Buffer.from(transfer.ilp, 'base64'))
  if (packet.account.startsWith(prefix)) {
    if (transfer.amount > packet.amount) {
      return {
        peer: 'xrp',
        transfer: {
          id: uuid(),
          ledger: prefix,
          from: prefix + process.env.XRP_ADDRESS,
          to: packet.account,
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

To build a more interesting connector, we will need to connect at least one more ledger.
