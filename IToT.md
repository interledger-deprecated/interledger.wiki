# The Interledger Testnet of Testnets (IToT)

Interledger is a protocol that connects ledgers to each other, making them interoperable. Therefore, it's only fitting that Interledger's testnet is not a separate network, but actually connects together the testnets of well-known ledgers like XRP, Ethereum, and Bitcoin.

The Interledger Testnet-of-Testnets ("IToT") is still under construction, but you can follow its development here. Once this information is more mature, it will move to a more permanent location, and a hyperlink will be left behind at this URL.

## First step: Interledger over XRP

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
* Download the plugin for connecting to XRP: `npm install ilp-plugin-xrp-escrow`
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

## Second step: Interledger over ETH

Sending Interledger payments over Ethereum's testnet is slightly more complicated, because you need to run a geth node, connected to the Rinkeby network.

First, choose if you want to run locally or hosted. If hosted, get a VPS with 2Gb of memory, and Docker installed (you can also do it without
Docker, if you just install geth and node, and then follow the same steps as [the geth-rinkeby Dockerfile](https://github.com/michielbdejong/geth-rinkeby-docker)).

Now, follow the [readme instructions](https://github.com/michielbdejong/geth-rinkeby-docker) to get geth-rinkeby running. You will have to create
your wallet and get it funded, but you don't need to compile/deploy a contract. You do need to create a second wallet, but that one will be the
receiver in your test transaction, so you don't have to fund it (you can only fund one account every 8 hours).

Once you have your two wallet addresses and secrets, put them in the following file, and save it as 'eth-tester.js'. Make sure to use upper case hex alphabet for addresses (0123456789ABCDEF).

* `eth-tester.js`
```js
const PROVIDER = 'http://localhost:8545'
const ADDRESS1 = '0x534B76F8528E5458EA58589426745D9FBCD794ED'
const SECRET1 = 'jai1uNgee2shaikeepai7ca0chahQu7eilah5boo'
const ADDRESS2 = '0xB8EB3E2A6C5E41C27FE92ED28306590EA99CF13C'
const SECRET2 = 'AhbeiQuie0ohshohshaa6kaew9mohMie1me9job3'
const CONNECTOR = '0x45A0C640B129E50C3DA474CAD9936DFD7D77868F'
const PREFIX = 'test.crypto.eth.rinkeby.'

const pay = require('./test-payment')
const Plugin = require('ilp-plugin-ethereum')

const sender = new Plugin({
  provider: PROVIDER,
  address: ADDRESS1,
  secret: SECRET1,
  contract: '0x8B3FBD781096B51E68448C6E5B53B240F663199F',
  prefix: PREFIX
})

const receiver = new Plugin({
  provider: PROVIDER,
  address: ADDRESS2,
  secret: SECRET2,
  contract: '0x8B3FBD781096B51E68448C6E5B53B240F663199F',
  prefix: PREFIX
})

// pay from wallet 1 to wallet 2 via the connector:
pay(sender, receiver, PREFIX + CONNECTOR)
```

Now you can make a test payment:

```sh
npm install https://github.com/michielbdejong/ilp-plugin-ethereum.git
docker run -it --net=host michielbdejong/geth-rinkeby geth attach http://localhost:8545
> personal.unlockAccount('0x534B76F8528E5458EA58589426745D9FBCD794ED', 'jai1uNgee2shaikeepai7ca0chahQu7eilah5boo')
> personal.unlockAccount('0xB8EB3E2A6C5E41C27FE92ED28306590EA99CF13C', 'AhbeiQuie0ohshohshaa6kaew9mohMie1me9job3')
> exit
DEBUG=* node eth-tester.js
```

## Third step: Interledger from XRP to ETH and back

The obvious next step is to deploy a connector that supports both XRP and ETH. This is something we're working on this week. Further updates soon!