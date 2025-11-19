# Travel Plan

## Project Description
The Travel Plan contract provides a simple system for storing and retrieving travel plans on the Stellar blockchain. It allows users to record their travel itineraries and destinations, creating an immutable record that can be accessed from anywhere. This enables travelers to maintain a secure backup of their travel information that cannot be lost or altered. The contract uses minimal storage to keep transaction costs low.

This contract is perfect for travelers, travel agencies, or anyone who needs to maintain permanent records of travel plans. By storing travel plans on the blockchain, you create a secure backup that cannot be lost even if your device is lost or damaged. The contract is ideal for storing flight details, hotel reservations, itinerary information, or any travel-related data that needs to be preserved permanently and accessed from anywhere in the world.

**Key Benefits:**
- **Secure Backup**: Travel plans are stored permanently and cannot be lost
- **Global Access**: Access travel plans from any device or location
- **Immutable Records**: Travel information cannot be altered once stored
- **Emergency Access**: Critical travel information available even if device is lost
- **Decentralized**: No dependency on a central server or service
- **Cost-Effective**: Low storage costs for maintaining travel records

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CBAAM2TYMRYDG6XDW7H3BPPKE4AZGZHSPMHL6R3TQ53Z6DDVM7RG4RKV`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CBAAM2TYMRYDG6XDW7H3BPPKE4AZGZHSPMHL6R3TQ53Z6DDVM7RG4RKV](https://stellar.expert/explorer/testnet/contract/CBAAM2TYMRYDG6XDW7H3BPPKE4AZGZHSPMHL6R3TQ53Z6DDVM7RG4RKV)

## Features
- Simple getter function to retrieve travel plans
- Simple setter function to store travel plans
- Basic storage model using address-to-plan mapping
- Minimal, gas-efficient logic

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-17.wasm \
  --source-account alice \
  --network testnet \
  --alias project-17
```


