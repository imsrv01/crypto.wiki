

The wallet (primary user interface)
- controls access to a user’s money 
- managing keys and addresses
- tracking the balance
- creating and signing transactions.

It is a data structure used to store and manage a user’s keys.

Implemented as structured files or simple databases.

wallet contains only keys. The "coins" are recorded in the blockchain on the bitcoin network

Users control the coins on the network by signing transactions with the keys in their wallets

Bitcoin wallets contain keys, not coins. 

Each user has a wallet containing keys. 

Wallets are really keychains containing pairs of private/public keys (see [private_public_keys]). 

Users sign transactions with the keys, thereby proving they own the transaction outputs (their coins). 

The coins are stored on the blockchain in the form of transaction outputs (often noted as vout or txout).