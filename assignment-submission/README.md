# assignment-6

# Bitcoin Block and Merkle Tree Assignment

## Introduction

This assignment helped me understand how Bitcoin blocks are structured and how a Merkle tree is used to organize transaction hashes.

The assignment has two tasks:

1. Block Inspection
2. Merkle Tree Visualization

---

## Task 1: Block Inspection


For Task 1, I used a blockchain explorer to inspect Bitcoin block 962856.

## Block Inspection Results

```text
Block Height: 962856

Block Hash:
00000000000000000001ce6eea3b85a1b6f8214c915702a6abb84e81c5d51691

Previous Block Hash:
000000000000000000005033dacaf3b43fb7b458b9fe896f66f2572f5abe5a33

Merkle Root:
85d548a5ed49c283c9b9911d422e371ca1965225f46af941b102fc277e71822d

Number of Transactions:
3970

Timestamp:
2026-08-17 07:42:24 UTC

```
---
## Task 2: Merkle Tree Visualization

## Introduction

For this task, I used the first four transactions from Bitcoin block 962856 to demonstrate how a Merkle tree is constructed.

The block contains 3,970 transactions and has the following Merkle Root:

85d548a5ed49c283c9b9911d422e371ca1965225f46af941b102fc277e71822d

The first transaction in the block is the coinbase transaction. Bitcoin places the transaction IDs in order and combines them in pairs using double SHA-256 to construct the Merkle tree.

### Four Transaction Hashes

I selected the first four transactions from block 962856.

TxA

79c18f53a19f703d2649c0783a724c04547634726e60a63c759f12665084be6e


TxB

ebf91c3bd7a5c5113cf478f74f47581a93ebdea1e1558207f791913c08a9e12b

TxC

0fc20e7f039627f2622c0f502ba867853eeb28e116f4837ace5a815b35066f7a

TxD

74daf05d35265a0f4a47cd7a96867c88abeee3aa956e6d36f65af15024ea0bb2


### Constructing the Merkle Tree


The first pair is TxA and TxB.

The second pair is TxC and TxD.

Each pair is combined and hashed to create a parent hash.

The structure is:

                         Merkle Root
                              |
                    +---------+---------+
                    |                   |
                 Hash(AB)            Hash(CD)
                    |                   |
              +-----+-----+       +-----+-----+
              |           |       |           |
             TxA         TxB     TxC         TxD


### Hashing the First Pair

The first pair consists of TxA and TxB.

They are combined together and double SHA-256 is applied.

The calculation is:

Hash(AB) = SHA256(SHA256(TxA + TxB))

Using the actual transaction hashes:

TxA + TxB

produces:

Hash(AB)

The resulting hash represents the first pair of transactions.

### Hashing the Second Pair

The second pair consists of TxC and TxD.

They are also combined together and double SHA-256 is applied.

The calculation is:

Hash(CD) = SHA256(SHA256(TxC + TxD))

Using:

TxC + TxD

produces:

Hash(CD)

The resulting hash represents the second pair of transactions.

### Calculating the Merkle Root

After calculating Hash(AB) and Hash(CD), the two hashes are combined.

The calculation is:

Merkle Root = SHA256(SHA256(Hash(AB) + Hash(CD)))

This produces the parent hash at the top of the four-transaction tree.

The process is therefore:

TxA + TxB
    |
    v
Hash(AB)

TxC + TxD
    |
    v
Hash(CD)

Hash(AB) + Hash(CD)
    |
    v
Merkle Root


The expected final Merkle Root for the entire block 962856 is:

85d548a5ed49c283c9b9911d422e371ca1965225f46af941b102fc277e71822d

This is the Merkle Root recorded for block 962856.



