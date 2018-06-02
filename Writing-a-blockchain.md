Since writing a blockchain is alot to take on, it'll be helpful to break the process down into smaller steps which are individually achievable.

Many parts of the data structure will be taken verbatim from Ethereum. It'll probably be fair to call it an Ethereum fork at the end of the day, though it won't contain the Ethereum VM, at least initially, and it'll be different in some key ways.

### Similarities to Ethereum

* Will use Patricia trees and accounts data structure
* Will use Ethereum transaction data structure pretty much verbatim, also receipts.
* Will have a native token for the chain
* Accounts may be simple balances or contracts

### Differences from Ethereum

* Will use Tendermint for consensus. Won't have block uncles or anything like that.
* Won't support Ethereum VM, won't support creation of contracts using turing complete on-chain language
* Contracts will be native chain code, initially in C++ and later on with an API for other languages.
* Won't use gas in many cases. Gas will generally stay at 0.
* Nonce isn't a property of a contract; it's the contract's job to prevent repetition, nonce may be more finely grained.
* Parallel execution engine for transactions

## Steps

1. Create a server that accepts an Ethereum transaction and prints it to stdout (using cpp-ethereum).
    - Create tool to encode Ethereum transactions from JSON

:heavy_check_mark:

2. Tool initializes blockchain and advances state machine on each invocation.