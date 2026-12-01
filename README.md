# Distributed Counter

A small Sui Move package that defines a shared `Counter` object. Anyone can increment it. Only the owner can set its value.

This is a sample / learning contract, not a deployed product. There is no frontend and no published package address in `Move.toml` (the named address is `0x0`).

## What it does

The module `counter::counter` (`Counter/sources/counter.move`) defines:

- `Counter`: a shared object with `id`, `owner` and `value`
- `create`: publishes a new counter, owned by the transaction sender, with `value` starting at 0, and shares it
- `increment`: adds 1 to `value` (no owner check)
- `set_value`: sets `value` to a chosen `u64`, but aborts unless the sender is `owner`

## Layout

```
Counter/
├── Move.toml
├── sources/counter.move
└── tests/counter_tests.move
```

The test file is a commented-out placeholder. It does not currently exercise `create`, `increment` or `set_value`.

The package uses the Move 2024.beta edition.

## Setup

Install the [Sui CLI](https://docs.sui.io/guides/developer/getting-started/sui-install), then:

```bash
cd Counter
sui move build
```

To run tests once you have written them:

```bash
cd Counter
sui move test
```

## Status

Sample contract only. Not claimed as deployed on Sui mainnet or testnet.
