## Installation 

There are many different tools providing access to the Ethereum network and its underlying protocol. It is instructive to stick with the command line tools to start out. To install `geth`, a command line interface for running an ethereum node, written in Go, run: 


    sudo apt-get install software-properties-common
    sudo add-apt-repository -y ppa:ethereum/ethereum
    sudo apt-get update
    sudo apt-get install ethereum


## Private Network
To keep things simple for now, we will start a private network to see the basic data structures, objects, and procedures, without the delay and complications of hopping onto an existing large-scale blockchain. To do this, we need to create our own genesis block. This is done by invoking `geth` with the `--genesis` flag, passing a JSON file containing the relevant block parameters. Save the following in a file called `genesis.json`.

```json
    {
      "nonce": "0x0000000000000042",
      "timestamp": "0x0",
      "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "extraData": "0x0",
      "gasLimit": "0x8000000",
      "difficulty": "0x400",
      "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "coinbase": "0x3333333333333333333333333333333333333333",
      "alloc": {}
    }
```
---
**_todo_**

The parameter summary is as follows.

* nonce:
* timestamp:
* parentHash:
* extraData:
* gasLimit:
* difficulty:
* mixHash: 
* coinbase:
* alloc:

---

Future blocks will contain more fields, but this is sufficient for initialization. 

To start a node, run

    geth --genesis genesis.json

This will use the above json file to write block 0 of the blockchain, the genesis block. This block has no affiliation with the main Ethereum network, and hence provides a simple environment for starting out with accounts, transactions, and smart contracts. You will then see some networking logs - this is starting the server to which other nodes, and the provided interactive console, can connect. 

## Javascript Console
To connect to your node through an interactive Javascript console, from another terminal, type

    geth attach

This will launch the Javascript Runtime Environment included in `geth`. Here, you have access to a variety of management APIs, and you can write ordinary Javascript code. It is instructive to keep an eye on both windows simultaneously, to obtain descriptive logs while executing commands that affect the network.

---
**__todo__**

A brief API summary is as follows.

* web3:
* eth:
* admin:
* miner:
* personal:
* txpool:
* debug:

---

Start by inspecting the state of the network.

```javascript
    > eth.accounts
    []
    > eth.blockNumber
    0
    > eth.getBlock(0)
    {
      difficulty: 1024,
      extraData: "0x00",
      gasLimit: 134217728,
      gasUsed: 0,
      hash: "0x6650a0ac6c5e805475e7ca48eae5df0e32a2147a154bb2222731c770ddb5c158",
      logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
      miner: "0x3333333333333333333333333333333333333333",
      nonce: "0x0000000000000042",
      number: 0,
      parentHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
      receiptRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
      sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
      size: 507,
      stateRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
      timestamp: 0,
      totalDifficulty: 1024,
      transactions: [],
      transactionsRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
      uncles: []
    }
```
As expected, the network is at block number 0, the genesis block, with fields as provided in our `genesis.json` file, plus some additional information. Create a couple of accounts, so we can start doing stuff with them.

```javascript
    > personal.newAccount("strong password that no one will crack")
    "0x3476d0fe76ef66ed7b6c7d20bc09717a67a967c3"
    > personal.newAccount("lol")
    "0xb422f4c4b2271fe877686a9eb7ff2f89db6375b0"
    > eth.accounts
    ["0x3476d0fe76ef66ed7b6c7d20bc09717a67a967c3", "0xb422f4c4b2271fe877686a9eb7ff2f89db6375b0"]
    > var A = eth.accounts[0]
    > var B = eth.accounts[1]
    > eth.getBalance(A)
    > eth.getBalance(B)
```

## 🔨 Mining 
To do stuff with our accounts, we need Ether. To start mining, run

```javascript
    > miner.start()
```
Observe the logs.

        I0504 02:50:20.899630    3948 ethash.go:252] Generating DAG: 0%
        I0504 02:50:23.513987    3948 ethash.go:252] Generating DAG: 1%
        I0504 02:50:26.124176    3948 ethash.go:252] Generating DAG: 2%
        I0504 02:50:28.697096    3948 ethash.go:252] Generating DAG: 3%
        I0504 02:50:31.270358    3948 ethash.go:252] Generating DAG: 4%
        I0504 02:50:33.849723    3948 ethash.go:252] Generating DAG: 5%

In order to begin mining, an underlying data structure, the `DAG` must be generated. This data structure is successively modified as the blockchain grows. Once the base DAG is fully generated, mining will start.


       I0504 02:54:41.111545    3948 ethash.go:237] Done generating DAG for epoch 0, it took 4m20.971408197s
       I0504 02:54:42.033288    3948 worker.go:348] 🔨  Mined block (#1 / 361a2a85). Wait 5 blocks for confirmation
       I0504 02:54:42.033470    3948 worker.go:569] commit new work on block 2 with 0 txs & 0 uncles. Took 146.272µs
       I0504 02:54:42.033614    3948 worker.go:569] commit new work on block 2 with 0 txs & 0 uncles. Took 106.4µs
       I0504 02:54:42.037508    3948 worker.go:348] 🔨  Mined block (#1 / 7a7e3a89). Wait 5 blocks for confirmation
       I0504 02:54:42.125448    3948 worker.go:569] commit new work on block 2 with 0 txs & 0 uncles. Took 1.002436ms

We can now verify our primary account (the default recipient of our mined Ether), has a non-zero balance.

```javascript
    > eth.getBalance(A)
    35000000000000000000
    > eth.getBalance(B)
    0
    > eth.getBalance(A)
    65000000000000000000
```

Through the two calls to `eth.getBalance(A)`, we can see Ether is added to the account rapidly. The units returned are __Wei__. To convert this to Ether, use the function `web3.fromWei`:

```javascript
    > web3.fromWei(eth.getBalance(A))
    65
```
To stop mining, run

```javascript
    > miner.stop()
```

To send Ether, use `eth.sendTransaction`:

```javascript
    > eth.sendTransaction({from: A, to: B, value: 10})
```

You will then see a log similar to the following. 

    

---
## TODO

* **Transactions**
* **Smart Contracts**
* **Solidity**
* **Testnet**
* **Main Network**