8545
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
> node scripts/testrun.js 1 clp clp
> node scripts/testrun.js 1 clp eth
> node scripts/testrun.js 1 eth clp
> node scripts/testrun.js 1 eth eth
```

Note that even if your Rinkeby node is correctly submitting transactions and downloading blocks, it can take several minutes before your transaction gets mined,
so be patient. :)
