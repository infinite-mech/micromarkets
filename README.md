# micromarkets

Micro-markets for Bittensor miners: the `Vault` contract, for the subtensor EVM.

## Layout

The contracts form one inheritance chain; only `Vault` is deployed.

```
Roles → Accounts → Markets → Results → Oversight → Vault
```

| File | Role |
|---|---|
| `src/Roles.sol` | Owner, settler and pauser keys; two-step ownership; global pause |
| `src/Precompiles.sol` | Interfaces to the subtensor precompiles (staking, sr25519, metagraph, neuron, address mapping) |
| `src/Accounts.sol` | Miner accounts by hotkey: link a wallet, deposit stake, delayed withdrawals, exit |
| `src/Markets.sol` | The settler opens subsidised markets and posts locks within each miner's signed limit |
| `src/Results.sol` | Results are posted, finished after a wait, and the rest of the pool is burned |
| `src/Oversight.sol` | A validator flags a result; the owner confirms, corrects or voids it |
| `src/Vault.sol` | The deployed contract, wiring the settings into each layer |

## Tests

```
forge install foundry-rs/forge-std@v1.9.7 --no-git
forge fmt --check
forge test
```
