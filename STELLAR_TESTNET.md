# Stellar Testnet runbook

AgentMesh was rebuilt for **Stellar Meridian 2026**.

## Bootstrap

```bash
pnpm stellar:bootstrap
```

This creates and Friendbot-funds an orchestrator plus three agent accounts, writes each agent&apos;s `manageData` registry, and saves testnet-only secrets in ignored `.env.local`.

## Verify identities

```bash
pnpm stellar:verify
```

The verifier loads all three accounts through Horizon and confirms that `agent.name` and `agent.role` are present.

## Verify an execution

After a task reaches `execution-complete`, open its transaction hash at:

```text
https://stellar.expert/explorer/testnet/tx/<transaction-hash>
```

The transaction contains the native payment plus the `audit.<task-id>.*` account data operations.

Verified Meridian smoke transaction:

```text
3892b4b5cc4f08d7c093a61ee5411e0712a3ea3a8725ba40ad85d78c7e2eb063
ledger 5973063 · 1 payment · 3 manageData operations
```

## Verify a settlement in the app

Open the completed task and choose **Verify settlement** in the execution panel. The
read-only verifier compares the Horizon transaction and operations with the recorded
receipt and lists each check: source, destination, exact XLM amount, ledger, the three
audit entries, and the task memo. It reports `verified`, `mismatched`, `pending`, or
`unavailable` and never asks for a secret key.

## Browse audit history

`/audit` lists AgentMesh `manageData` writes for the executor account, grouped by
transaction and audit namespace. Set `STELLAR_EXECUTOR_ACCOUNT` to the executor public
G-address. The browser pages through Horizon operations, filters by audit key, and
labels incomplete receipts, deleted entries, and unrecognized data names.

## Reset disposable testnet identities

Move the ignored `.env.local` out of the project, then run the bootstrap command again. Do not reuse any of these seeds on mainnet.
