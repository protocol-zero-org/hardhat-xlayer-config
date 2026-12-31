# Hardhat-Xlayer-config-
# X Layer (OKX) Hardhat Setup

This README explains the changes made to `hardhat.config.ts` to add **X Layer** (OKX's OP Stack L2, chain ID `196`) alongside the existing Base and Sepolia setup.

## Summary of Changes

| Section | What Was Added | Why It Is There |
| :--- | :--- | :--- |
| `chainDescriptors` | `"196"` entry (`xlayer`, `op`, `isthmus`) | Tells Hardhat 3 how to identify X Layer's chain type and hardfork history. |
| `networks.xlayerFork` | `edr-simulated` OP fork (`chainId: 196`) | Runs a local simulated fork of X Layer for testing with dev accounts. |
| `networks.xlayerLocalHttp` | `http` on `http://127.0.0.1:8546` | Connects to a local X Layer fork node on port `8546` (avoids clashing with Base's `8545`). |
| `networks.xlayer` | `http` mainnet target (`chainId: 196`) | Broadcasts real transactions/deployments using `XLAYER_PRIVATE_KEY` (paid in OKB). |

## Detailed Changes

> Inside chainDescriptors {}


### 1. Chain Descriptor (`chainDescriptors["196"]`)
```ts

"196": {
  name: "xlayer",
  chainType: "op",
  hardforkHistory: {
    isthmus: {
      timestamp: 0,
    },
  },
},
```

> Inside networks {}

### 2. Local Fork 

```ts 

xlayerFork: {
  type: "edr-simulated",
  chainType: "op",
  chainId: 196,
  hardfork: "isthmus",
  forking: {
    url: "",
  },
},

```

### 3. Local Node 
```ts 

xlayerLocalHttp: {
  type: "http",
  chainType: "op",
  url: "[http://127.0.0.1:8546](http://127.0.0.1:8546)",
  chainId: 196,
},
```

### 4. Live mainet target

```ts 

xlayer: {
  type: "http",
  chainType: "op",
  chainId: 196,
  url: "",
  accounts: [configVariable("XLAYER_PRIVATE_KEY")],
},

```
