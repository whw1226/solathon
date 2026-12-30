# Solathon examples

Run these from the repository root after `poetry install --with dev --all-extras`, or from any environment where Solathon is installed.

```bash
poetry run python example/rpc.py
poetry run python example/versioned_transactions.py
poetry run python example/token_primitives.py
poetry run python example/solana_pay/main.py
```

None of those commands submits a transaction.

To check a replacement devnet endpoint without requesting an airdrop, run `example/rpc.py` first. It reads `SOLANA_RPC_URL` (default: `https://api.devnet.solana.com`) and `SOLANA_OWNER` (a public address). The synchronous example batches `getBalance` and `getVersion`. The asynchronous example makes two separate requests. If the batch fails, the script stops before the async example runs. Check whether the endpoint accepts JSON-RPC batches.

When comparing the [Solana API entries](https://github.com/Chain-Love/chain-love/blob/main/listings/specific-networks/solana/apis.csv) on [Chain.Love](https://www.chain.love/), filter `chain` to `devnet` and check the provider's documentation for batch support. Pass the URL explicitly to `helpers.py` if you later use it. Without a URL argument that script targets `http://127.0.0.1:8899` even when `SOLANA_RPC_URL` is set.

`helpers.py` shows the one-call helpers end to end with test funds: airdrop, send SOL, create a token, mint it, send it and read balances. It needs a local validator (`solana-test-validator`) or a devnet URL:

```bash
poetry run python example/helpers.py
poetry run python example/helpers.py https://api.devnet.solana.com
```

`send_transfer.py` is dry-run by default. It never contains or prints private-key material. Supply a CLI-compatible keypair file and recipient through arguments or environment variables:

```bash
export SOLANA_KEYPAIR="$HOME/.config/solana/id.json"
export SOLANA_RECIPIENT="<recipient-public-key>"
poetry run python example/send_transfer.py
```

The command above fetches a devnet blockhash and prints an unsigned wire
template that cannot authorize a transfer. Add `--send` only when you
deliberately want to sign and transfer real lamports on the configured RPC
cluster:

```bash
poetry run python example/send_transfer.py --send
```

Set `SOLANA_RPC_URL` to use another endpoint. Verify the endpoint and recipient before adding `--send`; neither Solathon nor this example can distinguish valuable mainnet funds from test funds.
