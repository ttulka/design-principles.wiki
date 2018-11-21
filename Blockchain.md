## Bitcoin
"Can Great Satoshi create a block so big that even he can’t propagate it?" 🤔

Bitcoin consists of:
- A decentralized peer-to-peer network (the bitcoin protocol)
- A public transaction ledger (the blockchain)
- A set of rules for independent transaction validation and currency issuance (consensus rules)
- A mechanism for reaching global decentralized consensus on the valid blockchain (Proof-of-Work algorithm)

Bitcoin is a protocol that can be accessed using a client application that speaks the protocol. A “bitcoin wallet” is the most common user interface to the bitcoin system, just like a web browser is the most common user interface for the HTTP protocol.

Any system, such as a server, desktop application, or wallet, that participates in the bitcoin network by “speaking” the bitcoin protocol is called a *bitcoin node*.

Any bitcoin node that receives a valid transaction it has not seen before will immediately forward it to all other nodes to which it is connected, a propagation technique known as *flooding*.

### Bitcoin Addresses

Bitcoin addresses start with a 1 or 3. Like email addresses, they can be shared with other bitcoin users who can use them to send bitcoin directly to your wallet. There is nothing sensitive, from a security perspective, about the bitcoin address. It can be posted anywhere without risking the security of the account. Unlike email addresses, you can create new addresses as often as you like, all of which will direct funds to your wallet. In fact, many modern wallets automatically create a new address for every transaction to maximize privacy. A wallet is simply a collection of addresses and the keys that unlock the funds within. 

In most wallets, there is no association between the bitcoin address and any externally identifiable information including the user’s identity.

![Bitcoin: Keys - Addresses](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/bitcoin-keys-addresses.png)

A bitcoin address is a string of digits and characters that can be shared with anyone who wants to send you money. Addresses produced from public keys consist of a string of numbers and letters, beginning with the digit “1”.
```
1J7mdg5rbQyUHENYdx39WVWK7fsLpEoXZy
```
Starting with the public key K, we compute the SHA256 hash and then compute the RIPEMD160 hash of the result, producing a 160-bit (20-byte) number:
```
A = RIPEMD160(SHA256(K))
```
A bitcoin address is not the same as a public key. Bitcoin addresses are derived from a public key using a one-way function.

| Type | Version prefix (hex) | Base58 result prefix |
| ---- | -------------------- | -------------------- |
| Bitcoin Address              | 0x00       | 1          |
| Pay-to-Script-Hash Address   | 0x05       | 3          |
| Bitcoin Testnet Address      | 0x6F       | m or n     |
| Private Key WIF              | 0x80       | 5, K, or L |
| BIP-38 Encrypted Private Key | 0x0142     | 6P         |
| BIP-32 Extended Public Key   | 0x0488B21E | xpub       |

#### Multisignature Addresses

The bitcoin multi-signature feature is designed to require M signatures (also known as the “threshold”) from a total of N keys, known as an M-of-N multisig, where M is equal to or less than N.

This would be similar to a “joint account” as implemented in traditional banking where either spouse can spend with a single signature.

2-of-3 multisignature address for his business that ensures that no funds can be spent unless at least two of the business partners sign a transaction.

### Bitcoin Wallets

The “wallet” refers to the data structure used to store and manage a user’s keys.

A common misconception about bitcoin is that bitcoin wallets contain bitcoin. In fact, the wallet contains only keys. The “coins” are recorded in the blockchain on the bitcoin network. Users control the coins on the network by signing transactions with the keys in their wallets. In a sense, a bitcoin wallet is a *keychain*.

#### Nondeterministic Wallet

In a nondeterministic wallet each key is independently generated from a random number. The keys are not related to each other. This type of wallet is also known as a JBOK wallet from the phrase “Just a Bunch Of Keys.”

#### Deterministic Wallet

In a deterministic wallet all the keys are derived from a single master key, known as the seed. All the keys in this type ofwallet are related to each other and can be generated again if one has the original seed.

#### Paper Wallets

Paper wallets are bitcoin private keys printed on paper. Often the paper wallet also includes the corresponding bitcoin address for convenience, but this is not necessary because it can be derived from the private key. Paper wallets are a very effective way to create backups or offline bitcoin storage, also known as “cold storage”.

### Bitcoin Transactions

Bitcoin is the authoritative ledger of all transactions.

Bitcoin transactions are irreversible. Most electronic payment networks such as credit cards, debit cards, PayPal, and bank account transfers are reversible.

There is no way that Bitcoin could possibly scale to being a general utility. At 1 MB per block, the blockchain can only do a maximum of 7 transactions per second, worldwide total!

### Bitcoin Mining

Mining nodes validate all transactions by reference to bitcoin’s *consensus rules*. Therefore, mining provides security for bitcoin transactions by rejecting invalid or malformed transactions.

Mining creates new bitcoin in each block, almost like a central bank printing new money. The amount of bitcoin created per block is limited and diminishes with time, following a fixed issuance schedule.

Mining uses electricity to solve a mathematical problem. A successful miner will collect a reward in the form of new bitcoin and transaction fees.

The “puzzle” used in bitcoin is based on a cryptographic hash and exhibits similar characteristics: it is asymmetrically hard to solve but easy to verify, and its difficulty can be adjusted. Finding such a solution, the so-called *Proof-of-Work* (PoW).

The algorithm for Proof-of-Work involves repeatedly hashing the header of the block and a random number with the SHA256 cryptographic algorithm until a solution matching a predetermined pattern emerges. The first miner to find such a solution wins the round of competition and publishes that block into the blockchain.

New transactions are added to a temporary pool of unverified transactions maintained by each node. As miners construct a new block, they add unverified transactions from this pool to the new block and then attempt to prove the validity of that new block, with the mining algorithm (Proof-of-Work).

Transactions are added to the new block, prioritized by the highest-fee transactions first and a few other criteria. Each miner starts the process of mining a new block of transactions as soon as he receives the previous block from the network, knowing he has lost that previous round of competition. He immediately creates a new block, fills it with transactions and the fingerprint of the previous block, and starts calculating the Proof-of-Work for the new block. Each miner includes a special transaction in his block, one that pays his own bitcoin address the block reward plus the sum of transaction fees from all the transactions included in the block.

Each block mined on top of the one containing the transaction counts as an additional confirmation for a transaction. As the blocks pile on top of each other, it becomes exponentially harder to reverse the transaction, thereby making it more and more trusted by the network.

## References
- Andreas M. Antonopoulos: Mastering Bitcoin
- https://coinmarketcap.com
- https://www.bitaddress.org
- Blockchain Demo: https://anders.com/blockchain
- Web 3.0 Explained: https://www.youtube.com/watch?v=aPVmd7SyKfQ
- David Gerard: Attack of the 50 Foot Blockchain
- https://blog.po.et/in-the-crypto-ecosystem-its-still-1968-but-we-re-moving-fast-8995770a2863