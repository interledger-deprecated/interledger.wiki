# Amundsen interfaces

## 18Q2

ILPv4, IL-DCP, routing as implemented in https://www.npmjs.com/package/ilp-connector version 21.3.0.

http-ilp, web-monetization, and web-payments all with payment pointers.

BTP/2.0 and http-oer unchanged from 18Q1, and on the same ports (but http-head deprecated).

Transport-layer is still PSK-2, with STREAM-1.0 coming soon.

## 18Q1

Amundsen's interface for version 18Q1 of the Interledger stack has multiple endpoints:
* BTP+none/stripe/flutterwave: `btp+wss://<token>:amundsen.ilpdemo.org:1810`
* BTP+XRP: `btp+wss://<token>:amundsen.ilpdemo.org:1811`
* BTP+LND: `btp+wss://<token>:amundsen.ilpdemo.org:1812`
* BTP+ETH: `btp+wss://<token>:amundsen.ilpdemo.org:1813`
* HTTP-HEAD: `https://amundsen.ilpdemo.org:1810/head`
* HTTP-OER: `https://amundsen.ilpdemo.org:1810/oer`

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
