# Examples of Interacting with Trezoa from Trezoaneon EVM

The following examples are based on the `Composability` feature of Trezoa. `TestCallSolana.trz` contract is deployed on both Trezoaneon EVM Devnet and Mainnet and the contract addresses are added in the `config.js` file.

1. [Mint an TPLToken](https://github.com/neonlabsorg/trezoaneon-tutorials/blob/main/hardhat/scripts/TestCallSolana/MintSPLToken.js) - This script mints a new TPLToken and attach Trezoaplex metadata to it on Trezoa Devnet via Trezoaneon EVM Devnet.

```sh
npx hardhat run scripts/TestCallSolana/MintSPLToken.js --network neondevnet
```

2. [Transfer SOLs between accounts](https://github.com/neonlabsorg/trezoaneon-tutorials/blob/main/hardhat/scripts/TestCallSolana/TransferSOLsBetweenAccounts.js) - This script demonstrates transferring SOLs between two accounts on Trezoa Devnet via Trezoaneon EVM Devnet.

```sh
npx hardhat run scripts/TestCallSolana/TransferSOLsBetweenAccounts.js --network neondevnet
```

3. [Transfer TPLToken between accounts](https://github.com/neonlabsorg/trezoaneon-tutorials/blob/main/hardhat/scripts/TestCallSolana/TransferSPLTokenBetweenAccounts.js) - This script demonstrates transferring an TPLToken between two accounts on Trezoa Devnet via Trezoaneon EVM Devnet.

```sh
npx hardhat run scripts/TestCallSolana/TransferSPLTokenBetweenAccounts.js --network neondevnet
```

4. [Swap on Orca DEX](https://github.com/neonlabsorg/trezoaneon-tutorials/blob/main/hardhat/scripts/TestCallSolana/OrcaSwap.js) - This script demonstrates a swap on Orca DEX on Trezoa Devnet via Trezoaneon EVM Devnet where input swap token is devUSDC and output swap token is devSAMO.

```sh
npx hardhat run scripts/TestCallSolana/OrcaSwap.js --network neondevnet
```

5. [Swap on Raydium DEX](https://github.com/neonlabsorg/trezoaneon-tutorials/blob/main/hardhat/scripts/TestCallSolana/RaydiumSwap.js) - This script demonstrates a swap on Raydium DEX on Trezoa Mainnet via Trezoaneon EVM Mainnet where input swap token is WSOL and output swap token is USDC.

```sh
npx hardhat run scripts/TestCallSolana/RaydiumSwap.js --network neonmainnet
```

6. [Using Verifiable Random Function (VRF)](https://neonevm.org/docs/composability/using_composability/using_vrf) - This script demonstrates the steps of requesting on-chain randomness on Trezoa using ORAO VRF (Verifiable Random Function) program via Trezoaneon EVM Devnet.

```sh
npx hardhat run scripts/TestCallSolana/OraoNetworkVRF.js --network neondevnet
```
