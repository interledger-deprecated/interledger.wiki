# Amundsen interfaces

## 17Q2
There is currently no 17Q2 interface running on Amundsen, please request this in https://gitter.im/interledger/testnet-of-testnets if you need one (for instance if you want to connect an ilp-kit instance to the testnet).

## 17Q3

Amundsen's interface for version 17Q3 of the Interledger stack is:
```sh
clp+wss://amundsen.ilpdemo.org/api/17q3/<user>/<token>
```

## 17Q4

Amundsen's interface for version 17Q4 of the Interledger stack is:
```sh
btp+wss://<user>@<token>:amundsen.ilpdemo.org/api/17q4
```

## 18Q1

Amundsen's interface for version 18Q1 of the Interledger stack has multiple endpoints:
```sh
* BTP+none/stripe/flutterwave: `btp+wss://<token>:amundsen.ilpdemo.org:1810`
* BTP+XRP: `btp+wss://<token>:amundsen.ilpdemo.org:1811`
* BTP+LND: `btp+wss://<token>:amundsen.ilpdemo.org:1812`
* BTP+ETH: `btp+wss://<token>:amundsen.ilpdemo.org:1813`
* HTTP-HEAD: `https://amundsen.ilpdemo.org:1810/head`
* HTTP-OER: `https://amundsen.ilpdemo.org:1810/oer`
```

## 18Q2

To be announced.