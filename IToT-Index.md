# The Interledger Testnet of Testnets (IToT)

Interledger is a protocol that connects ledgers to each other, making them interoperable. Therefore, it's only fitting that Interledger's testnet is not a separate network, but actually connects together the testnets of well-known ledgers like XRP, Ethereum, and Bitcoin.

The Interledger Testnet-of-Testnets ("IToT") is still under construction, but you can follow its development here. Once this information is more mature, it will move to a more permanent location, and a hyperlink will be left behind at this URL.

* First step: [Interledger over XRP](Interledger-over-XRP)

## Second step: Interledger over ETH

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
docker build --tag michielbdejong/geth-rinkeby .
export PWD=`pwd`
# copy empty Rinkeby database to host for easy reuse:
docker run -v $PWD:/host michielbdejong/geth-rinkeby cp -r /root/.rinkeby /host/rinkeby
# start syncing:
CONTAINER=`docker run -d --net=host -v $PWD/rinkeby:/root/.rinkeby michielbdejong/geth-rinkeby`
docker logs -f $CONTAINER
> ...
> INFO [07-27|12:16:14] Imported new block headers               count=2048 elapsed=2.468s    number=104768 hash=c839e8…e23ba4 ignored=0
> ...
```

If it's not syncing (no 'INFO' log lines show up), try connecting to Ropsten instead: 
(...)

Follow the rest of the [readme instructions](https://github.com/michielbdejong/geth-rinkeby-docker) to get geth-rinkeby running. You will have to create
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