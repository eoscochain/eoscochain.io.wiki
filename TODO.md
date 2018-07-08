## Features

* ICP relay
  * P2P connection management for relays across source and desitnation chains.
  * Follow source chain block headers and post them to destination chain.
  * Filter and post ICP transactions from source chain to destination chain.
* ICP contract mechanism SDK
  * Implement fork database for contract, based on EOS Multi-Index API.
  * Store irreversible block and multiple fork chains.
  * State rollback due to slashing fork chain.
  * Validate source chain block headers through producer signatures and proofs.
  * Validate ICP transactions through proofs in block headers.
  * Parse ICP transactions into local defined structures.
* ICP asset transfer contract
  * Token mine, issue, transfer, lock, release, burn.
  * Token transfer from source chain to destination chain.
  * Rollback token manipulation due to slashing fork chain.
* ICP asset exchange contract (Decentralized exchange)

## Enhanced features

* MySQL database plugin and block explorer, which supply more query conditions and related multi-dimensional results.

## Solve issues

* RAM consumption computation: https://github.com/EOSIO/eos/issues/4532
* Buy RAM or delegate CPU/NET to oneself: https://github.com/EOSIO/eos/issues/4297
* Show transactions on block explorer for Issuing token on contract account other than eosio.token: https://github.com/EOSIO/eos/issues/4233
* Get historical received actions for specified account: https://github.com/EOSIO/eos/issues/4274