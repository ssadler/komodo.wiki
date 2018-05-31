# New KMD main chain

## Why make a new chain?

I've been saying for a while, working with a Bitcoin fork is like trying to keep an 80 year old in the Olympics.

The Bitcoin data structure is quite fundamentally unhelpful when trying to write regular applications, because it isn't designed to accomodate mutable application states.

In order for KMD to thrive what we need to see is adoption by people with real use cases. Primarily, we need to make it attractive to developers. Developers will want to be able to write applications, in a language that isn't too alien to them, and they'll want to have a story in place so that their application has the properties of security, scalability and decentralization.

We can achieve this by leveraging our current architecture of having a main chain that tracks assetchains, with security provided by our notaries, and additionally making it easy to implement assetchains, that piggyback on our main chain for security, but also perform useful domain functions that an external developer can easily implement.

In order for this to happen, our main chain could use some upgrades.

## What do we need to see in our main chain to support an ecosystem of assetchains running custom apps?

* Assetchain tracker, so that application developers can create their own notary groups, and notarise their chain against ours.
* Permissioning for assetchain tracker, so that assetchain administrators can decide what other chains to be fungible with or do business with.
* ERC20 style tokens, fungible with assetchains, and preferably compatible with existing Ethereum wallets.
* On-chain atomic token exchange.
* Preferably compatability with Bitcoin transactions for our main token.
* The ability to easily implement new features, to support the growth of the ecosystem.

This is not all intended using an on-chain virtual machine such as EVM; the idea is not to create a virtual machine with a gas price and contract suicides and all that stuff. The idea is to write all the main chain functionality in C++ or similar, and for all the user-created applications to be programmed directly into assetchains by application developers, using an API that we provide and document, and using a language of their choice.

Another reason to make a new chain, is that we can easily get a massive performance boost. The above functionalities would be nigh on impossible to write using a Bitcoin codebase, and if you did, performance would still not be enough.

## What then is the story for assetchain developers if they want to build on us?

1. Create a token on KMD and run your ICO
2. Download our main-chain and develop your application using your choice of language, against the API we provide
3. Deploy your assetchain on your own machines; Register it with the KMD main chain.
4. Make it fungible with the token you created earlier, or simply airdrop your token to your new chain.
5. Register also the public keys required to make a notarisation of your application against the main chain.
6. Create a web interface for it, get people using it, etc etc. You're in control.

## What role do our notaries play?

Our notaries will run the main chain, which will be a multicore application, running the Tendermint consensus algorithm. Block time is 3-5 seconds. Notaries will not be required to run asset chains. We can also keep notarising the new main chain to BTC for extra security. Being a notary is expected to be more involved in terms of infrastructure in the very long run; notaries will need some dev-ops savvy, and possibly the ability to administer a separate database cluster such as PostgreSQL, that could be a good direction to take, again I'm not sure yet.

## What are the scalability properties of such a system?

Linear scalability. The bottleneck of the current architecture is each notary having to run each assetchain; O(notaries*assetchains), similar to quadratic scalability. When the notaries just need to run a fixed number of chains, independently of how many assetchains there are, then we are back to linear scalability.

In truth, running 1000 instances of komodod is a big headache, each instance uses 1GB of ram even if it's doing nothing. And application developers won't be able to convince notaries to run all of their on-chain functions. The notaries become a choke-point.

## Why is this better than the Ethereum programming model?

Two reasons:

1. The Ethereum programming model is too unforgiving, because the fates of all applications are intertwined; in reality, people will always make mistakes and there needs to be acceptance of that. There is alot of money tied up in Ethereum contracts that had bugs but nothing can be done about that unless Vitalik decides it's worthwhile.
2. Solidity is an alien programming environment, and in reality you can program smart contracts in any language you like. The whole requirement to execute untrusted code in a way that it won't DOS the entire system is unneccesary if small groups of people that trust each other can get together to execute applications. It's a more socially conscientious approach; fully trustless environments discard this as if it were a bad thing, when in reality our ability to organise ourselves and form relationships based on trust is one of the best things we have going.