[MAINTENANCE: This tutorial is currently being proofread and will probably not work when you try it out, come to https://gitter.im/interledger/testnet-of-testnets for updates!]
[MAINTENANCE: This tutorial is currently being proofread and will probably not work when you try it out, come to https://gitter.im/interledger/testnet-of-testnets for updates!]
[MAINTENANCE: This tutorial is currently being proofread and will probably not work when you try it out, come to https://gitter.im/interledger/testnet-of-testnets for updates!]

# Next step: Connect to Ethereum Rinkeby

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
EXPOSE 8545
EXPOSE 30303
EXPOSE 30303/udp
CMD geth --networkid=4 --datadir=$HOME/.rinkeby --cache=128 --ethstats='yournode:Respect my authoritah!@stats.rinkeby.io' --bootnodes=enode://a24ac7c5484ef4ed0c5eb2d36620ba4e4aa13b8c84684e1b4aab0cebea2ae45cb4d375b77eab56516d34bfbd3c1a833fc51296ff084b770b94fb9028c4d25ccf@52.169.42.101:30303?discport=30304 --rpc --rpcapi="personal,eth,network" --rpcaddr "127.0.0.1"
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

Once the 'number' is in those logs is equal to the current 'Best Block' on https://www.rinkeby.io/ or the highest block number you see on https://rinkeby.etherscan.io/, your node is in sync with the network. You can then generate your two wallets (one for sending, one for receiving):

```sh
pwgen 40 2
> jai1uNgee2shaikeepai7ca0chahQu7eilah5boo
> AhbeiQuie0ohshohshaa6kaew9mohMie1me9job3
docker run -it --net=host geth-$NETWORK geth attach http://localhost:8545
> personal.newAccount('xidaequeequuu4xah8Ohnoo1Aesumiech6tiay1h')
"0x8b3fbd781096b51e68448c6e5b53b240f663199f"
> personal.newAccount('ahd0mooGh3tai5Lae9quahth9Eerah6eiGhahgoh')
"0xecfa6a8999a67a498524eaaf5287417c4569c6db"
> personal.newAccount('koo5nae6ij0iiNga5koh4mahmoo9oom3iehohcoo')
"0x85039b0ec7c8090fa375b065a3918afdb1ef65f2"
```

Now go to https://rinkeby.etherscan.io/address/0x8b3fbd781096b51e68448c6e5b53b240f663199f
to search for your newly created wallets (your address will be different, even if you used the same secrets). Once all three have shown up, you can get some funding into the sending one.

We're working on an Interledger faucet that would allow you to easily get some funds into your wallet on any testnet, but for now you'll have to use the testnet-native faucet:

* create a gist on https:gist.github.com, containing just that string, and paste the gist URL into https://faucet.rinkeby.io/. It should say 'Funding request accepted', and a funding transaction of 3 Ether should show up on https://rinkeby.etherscan.io/ when you search for your wallet again.

You can only fund one account every 8 hours, so make sure you don't have typos, and you don't forget the secret for the wallet you're funding.
You only have to fund the first wallet, and then send a transaction to spread the money to the other two; from the host:

```sh
docker run -it --net=host geth-$NETWORK geth attach http://localhost:8545
> personal.unlockAccount('0x8b3fbd781096b51e68448c6e5b53b240f663199f', 'xidaequeequuu4xah8Ohnoo1Aesumiech6tiay1h')
true
> eth.accounts
["0xfa5b9836c46b6559be750b2f3c12657081fab858", "0xecfa6a8999a67a498524eaaf5287417c4569c6db", "0x85039b0ec7c8090fa375b065a3918afdb1ef65f2"]
> eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1], value: web3.toWei(0.001, "ether")})
"0x1be76a1c8d29ef9f0d052aaf7b80f58856ec3b78174219c914fc6e6b7ff10b61"
> eth.accounts.map(function (account) { return [account, web3.fromWei(eth.getBalance(account), "ether")] })
[["0xfa5b9836c46b6559be750b2f3c12657081fab858", 3], ["0xecfa6a8999a67a498524eaaf5287417c4569c6db", 0], ["0x85039b0ec7c8090fa375b065a3918afdb1ef65f2", 0]]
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
[["0xfa5b9836c46b6559be750b2f3c12657081fab858", 0.99874], ["0xecfa6a8999a67a498524eaaf5287417c4569c6db", 1], ["0x85039b0ec7c8090fa375b065a3918afdb1ef65f2", 1]]
```

One point to note that's maybe not so obvious, is that your wallet is tied to your geth node. You can connect to your own geth node to unlock your wallet using your secret, but if you try to do that on another geth node, it will not work. You can type `eth.accounts` into the geth-attach cli to see which wallets "live" at that particular geth node.

This also means that if you repeat the "init" step of your geth node, wiping out its copy of the blockchain, then your wallet is also lost, even if you still have both its address and its secret. This is also the reason why (unlike for the XRP testnet) everybody has to run a geth node in order to participate.

Once you have your two wallet addresses and secrets, put them in the following file, and save it as 'eth-tester.js'. Don't forget the `.toUpperCase()` for the addresses, and don't accidentally upper case the 'x' from the '0x' prefix.

If you're on MacOS, then you need to enter into a container to get access to the rpc interface:
```sh
docker run -it --net=host ubuntu /bin/bash
> apt update
> apt install -y curl vim git python build-essential
> curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
> export NVM_DIR="$HOME/.nvm"
> [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
> [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
> nvm install 7
> nvm use 7
> git clone https://github.com/michielbdejong/ilp-node
> cd ilp-node
> npm install
> vim config/server.js # add the 'secret' and 'address' of your first wallet
> vim config/client1.js # add the 'secret' and 'address' of your second wallet
> vim config/client2.js # add the 'secret' and 'address' of your third wallet
```
Now connect with `docker run -it --net=host geth-$NETWORK geth attach http://localhost:8545`
again and run `personal.unlockAccount('0x8b3fbd781096b51e68448c6e5b53b240f663199f', 'xidaequeequuu4xah8Ohnoo1Aesumiech6tiay1h')`
to unlock the server account. Then, in your Apache container:

```sh
> node scripts/testrun.js 1 btp btp
> node scripts/testrun.js 1 btp eth
> node scripts/testrun.js 1 eth btp
> node scripts/testrun.js 1 eth eth
```

Note that even if your Rinkeby node is correctly submitting transactions and downloading blocks, it can take several minutes before your transaction gets mined,
so be patient. :)
