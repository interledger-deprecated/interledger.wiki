For sending Interledger payments over ETH, we use the solidity contract [ledger.sol](https://github.com/interledgerjs/ilp-plugin-ethereum/blob/master/contracts/ledger.sol), deployed to Rinkeby at [`0x8B3fBD781096b51e68448C6e5B53B240f663199F`](https://rinkeby.etherscan.io/address/0x8B3fBD781096b51e68448C6e5B53B240f663199F). This contracts allows you to prepare, fulfill, and reject transfers, and you can put the ILP packet in the memo.

Check out the ['More ledgers'](https://github.com/interledger/interledger/wiki/IToT-6-More-ledgers) tutorial to see it in action.
