# WARNING
### Currently, the Rinkeby testnet seems to be unreachable, and on the Ropsten testnet, it seems that the [faucet](http://faucet.ropsten.be:3001/) has [run dry](https://ropsten.etherscan.io/address/0x687422eea2cb73b5d3e242ba5456b782919afc85).

Sending Interledger payments over Ethereum's testnet is slightly more complicated, because you need to run a geth node, connected to the Rinkeby network.

First, choose if you want to run locally or hosted. If hosted, get a VPS with 2Gb of memory, and Docker installed (you can also do it without Docker, if you just follow the same steps directly on your host). Create a new folder called 'geth-docker', cd into is, and save the following under the name 'Dockerfile':
* `Dockerfile`
```sh

FROM ubuntu
RUN apt-get update
RUN apt-get install -y software-properties-common
RUN add-apt-repository -y ppa:ethereum/ethereum
RUN apt-get update
RUN apt-get install -y ethereum wget git vim
RUN wget https://www.rinkeby.io/rinkeby.json
RUN geth --datadir=$HOME/.rinkeby init rinkeby.json
RUN wget https://dl.dropboxusercontent.com/u/4270001/testnet_genesis.json
RUN mv testnet_genesis.json ropsten.json
RUN geth --datadir=$HOME/.ropsten init ropsten.json
EXPOSE 8545
EXPOSE 30303
EXPOSE 30303/udp
# To run a rinkeby archive node:
#CMD geth --networkid=4 --datadir=$HOME/.rinkeby --cache=1024 --syncmode=full --ethstats='yournode:Respect my authoritah!@stats.rinkeby.io' --bootnodes=enode://a24ac7c5484ef4ed0c5eb2d36620ba4e4aa13b8c84684e1b4aab0cebea2ae45cb4d375b77eab56516d34bfbd3c1a833fc51296ff084b770b94fb9028c4d25ccf@52.169.42.101:30303?discport=30304 --rpc --rpcapi="personal,eth,network" --rpcaddr "127.0.0.1"

# To run a rinkeby full node:
CMD geth --networkid=4 --datadir=$HOME/.rinkeby --cache=128 --ethstats='yournode:Respect my authoritah!@stats.rinkeby.io' --bootnodes=enode://a24ac7c5484ef4ed0c5eb2d36620ba4e4aa13b8c84684e1b4aab0cebea2ae45cb4d375b77eab56516d34bfbd3c1a833fc51296ff084b770b94fb9028c4d25ccf@52.169.42.101:30303?discport=30304 --rpc --rpcapi="personal,eth,network" --rpcaddr "127.0.0.1"

# To run a ropsten full node:
#CMD geth --networkid=3 --datadir=$HOME/.ropsten --cache=128  --bootnodes "enode://20c9ad97c081d63397d7b685a412227a40e23c8bdc6688c6f37e97cfbc22d2b4d1db1510d8f61e6a8866ad7f0e17c02b14182d37ea7c3c8b9c2683aeb6b733a1@52.169.14.227:30303,enode://6ce05930c72abc632c58e2e4324f7c7ea478cec0ed4fa2528982cf34483094e9cbc9216e7aa349691242576d552a2a56aaeae426c5303ded677ce455ba1acd9d@13.84.180.240:30303" --rpc --rpcapi="personal,eth,network" --rpcaddr "127.0.0.1"

# To run a rinkeby light node:
#CMD geth --networkid=4 --datadir=$HOME/.rinkeby --syncmode=light --ethstats='yournode:Respect my authoritah!@stats.rinkeby.io' --bootnodes=enode://a24ac7c5484ef4ed0c5eb2d36620ba4e4aa13b8c84684e1b4aab0cebea2ae45cb4d375b77eab56516d34bfbd3c1a833fc51296ff084b770b94fb9028c4d25ccf@52.169.42.101:30303?discport=30304 --rpc --rpcapi="personal,eth,network" --rpcaddr "127.0.0.1"

# To run a rinkeby embedded node (experimental):
# CMD geth --networkid=4 --datadir=$HOME/.rinkeby --cache=32 --syncmode=light --ethstats='yournode:Respect my authoritah!@stats.rinkeby.io' --bootnodes=enode://a24ac7c5484ef4ed0c5eb2d36620ba4e4aa13b8c84684e1b4aab0cebea2ae45cb4d375b77eab56516d34bfbd3c1a833fc51296ff084b770b94fb9028c4d25ccf@52.169.42.101:30303?discport=30304 --rpc --rpcapi="personal,eth,network" --rpcaddr "127.0.0.1"
```
Now run the following steps to get started:
```sh
export NETWORK=rinkeby
docker build --tag geth-$NETWORK .
export PWD=`pwd`
# copy empty network database to host for easy reuse:
docker run -v $PWD:/host geth-$NETWORK cp -r /root/.$NETWORK /host/$NETWORK
# start syncing:
CONTAINER=`docker run -d --net=host -v $PWD/$NETWORK:/root/.$NETWORK geth-$NETWORK`
docker logs -f $CONTAINER
> ...
> INFO [07-27|12:16:14] Imported new block headers               count=2048 elapsed=2.468s    number=104768 hash=c839e8…e23ba4 ignored=0
> ...
```

If it's not syncing (no 'INFO' log lines show up), try connecting to Ropsten instead, as follows:
* edit the Dockerfile to comment out the CMD line for Rinkeby full node, and to uncomment the CMD line for Ropsten full node.
* repeat the exact same steps as above, except for the first command, which should this time be `export NETWORK=ropsten`.

When tested on 3 August, the Rinkeby testnet was unreachable, but the Ropsten testnet synced up to block 1,400,000 in about 2 hours (Rinkeby, when it's reachable, is a bit faster).

Once the 'number' is in those logs is equal to the current 'Best Block' on https://www.rinkeby.io/ in the Rinkeby case, or the highest block number you see on https://ropsten.etherscan.io/ or https://rinkeby.etherscan.io/ respectively, your node is in sync with the network. You can then generate your two wallets (one for sending, one for receiving):

```sh
pwgen 40 2
> jai1uNgee2shaikeepai7ca0chahQu7eilah5boo
> AhbeiQuie0ohshohshaa6kaew9mohMie1me9job3
docker run -it --net=host geth-$NETWORK geth attach http://localhost:8545
> personal.newAccount('jai1uNgee2shaikeepai7ca0chahQu7eilah5boo')
"0x534b76f8528e5458ea58589426745d9fbcd794ed"
> personal.newAccount('AhbeiQuie0ohshohshaa6kaew9mohMie1me9job3')
"0xb8eb3e2a6c5e41C27fe92ed28306590ea99cf13c"
```

Now go to https://ropsten.etherscan.io/ or https://rinkeby.etherscan.io/ and in the box at the top, search for your newly created wallets (0xb8eb3e2a6c5e41C27fe92ed28306590ea99cf13c without quotes). Once they show up, you can get some funding into the sending one.

We're working on an Interledger faucet that would allow you to easily get some funds into your wallet on any testnet, but for now you'll have to use the testnet-native faucet:

* For Rinkeby, create a gist on https:gist.github.com, containing just that string, and paste the gist URL into the 'Crypto Faucet' page of https://www.rinkeby.io/. It should say 'Funding request accepted', and a funding transaction of 3 Ether should show op in the 'Block Explorer' page when you search for your wallet again.

* For Ropsten, use http://faucet.ropsten.be:3001/. It seems though that this faucet has been dry for over a month, so you could also try `miner.start(8)` in the geth-attach cli, and wait to see `eth.getBalance(eth.accounts[0])` to become non-zero (`miner.stop()` or stop the container if you want to give up). 

You only have to fund the first wallet. The second wallet you created will be the
receiver in your test transaction, so you don't have to fund it. (you can only fund one account every 8 hours, so make sure you don't have typos, and you don't forget the secret for the wallet you're funding).

One point to note that's maybe not so obvious, is that your wallet is tied to your geth node. You can connect to your own geth node to unlock your wallet using your secret, but if you try to do that on another geth node, it will not work. You can type `eth.accounts` into the geth-attach cli to see which wallets "live" at that particular geth node.

This also means that if you repeat the "init" step of your geth node, wiping out its copy of the blockchain, then your wallet is also lost, even if you still have both its address and its secret. This is also the reason why (unlike for the XRP testnet) everybody has to run a geth node in order to participate.

Once you have your two wallet addresses and secrets, put them in the following file, and save it as 'eth-tester.js'. Don't forget the `.toUpperCase()` for the addresses, and don't accidentally upper case the 'x' from the '0x' prefix.

If you're on MacOS, then you need to enter into a container to get access to the rpc interface:
```sh
docker run -it --net=host ubuntu /bin/bash
> apt update
> apt install -y curl vim git
> curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
> export NVM_DIR="$HOME/.nvm"
> [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
> [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
> nvm install 7
> nvm use 7
> vim test-payment.js
```

* `eth-tester.js`
```js
const PROVIDER = 'http://localhost:8545'
const ADDRESS1 = '0x' + '534b76f8528e5458ea58589426745d9fbcd794ed'.toUpperCase()
const SECRET1 = 'jai1uNgee2shaikeepai7ca0chahQu7eilah5boo'
const ADDRESS2 = '0x' + 'b8eb3e2a6c5e41C27fe92ed28306590ea99cf13c'.toUpperCase()
const SECRET2 = 'AhbeiQuie0ohshohshaa6kaew9mohMie1me9job3'
const PREFIX = 'test.crypto.eth.rinkeby.'
// or:
// const PREFIX = 'test.crypto.eth.ropsten.'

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

// pay from wallet 1 to wallet 2:
pay(sender, receiver, PREFIX + ADDRESS2)
```

Make sure you have the 'test-payment.js' file from the [Interledger over XRP tutorial](Interledger-over-XRP) in the same folder, next to your xrp-tester.js script. Now you can unlock your wallets and make a test payment:

From the host:
```sh
docker run -it --net=host geth-$NETWORK geth attach http://localhost:8545
> personal.unlockAccount('0x534B76F8528E5458EA58589426745D9FBCD794ED', 'jai1uNgee2shaikeepai7ca0chahQu7eilah5boo')
true
> personal.unlockAccount('0xB8EB3E2A6C5E41C27FE92ED28306590EA99CF13C', 'AhbeiQuie0ohshohshaa6kaew9mohMie1me9job3')
true
> eth.accounts
["0x534B76F8528E5458EA58589426745D9FBCD794ED", "0xB8EB3E2A6C5E41C27FE92ED28306590EA99CF13C"]
> eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1], value: web3.toWei(0.001, "ether")})
"0x1be76a1c8d29ef9f0d052aaf7b80f58856ec3b78174219c914fc6e6b7ff10b61"
> eth.accounts.map(function (account) { return web3.fromWei(eth.getBalance(account), "ether") })
[3, 0]
> exit
```

If you now look at the docker logs of your Rinkeby node, you should see a line where it submitted your transaction to the network:
```sh
INFO [09-07|07:00:48] Submitted transaction                    fullhash=0x1be76a1c8d29ef9f0d052aaf7b80f58856ec3b78174219c914fc6e6b7ff10b61 recipient=0xB8EB3E2A6C5E41C27FE92ED28306590EA99CF13C
```
and then you once it's mined, you should be able to see your transaction appear on etherscan:
https://rinkeby.etherscan.io/address/0xB8EB3E2A6C5E41C27FE92ED28306590EA99CF13C

If the balance on your Rinkeby node isn't updated then it's probably because it is successfully submitting transactions, but downloading blocks has stopped. In this case, check in the logs what the last downloaded block is, and whether you see new blocks coming in. Probably the last downloaded block is older than the one where etherscan says your transaction was included in. You can restart your Rinkeby node using `docker restart $CONTAINER; docker logs -f $CONTAINER` to fix this. Now, when you check:
```js
> eth.accounts.map(function (account) { return [account, web3.fromWei(eth.getBalance(account), "ether")] })
[["0x534B76F8528E5458EA58589426745D9FBCD794ED", 2.99834], ["0xB8EB3E2A6C5E41C27FE92ED28306590EA99CF13C", 0.001]]
```

From the host, make sure you have node version 7 or up installed, or on MacOS, from inside the ubuntu container you created:
```sh
npm install crypto ilp-packet uuid https://github.com/interledgerjs/ilp-plugin-ethereum.git#mj-dev
DEBUG=* node eth-tester.js
```