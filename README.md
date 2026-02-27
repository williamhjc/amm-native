# Constant Sum AMM (Native)

This program will create a constant sum AMM.

*** Hint ***
See [`instructions/lib.rs`]for token helpers.

# Tool version
solana-cargo-build-sbf 3.1.6
platform-tools v1.52
rustc 1.89.0

# Implement [`instructions::init_pool`]
- Verify `payer` is signer
- Check token decimals are equal
- Verify `pool`, `pool_a`, `pool_b` and `mint_pool` accounts are not initialized
- Verify provided `pool` PDA matches the one calculated by `lib::get_pool_pda`
- Verify provided `mint_pool` PDA matches the one calculated by `lib::get_mint_pool_pda`
- Create `pool` PDA
- Create `pool_a` associated token account
- Create `pool_b` associated token account
- Create `mint_pool` PDA
- Initialize `mint_pool`
- Initialize `Pool` state

# Implement [`instructions::add_liquidity`]
- Verify `payer` is signer
- Verify provided `pool` PDA matches the one calculated by `lib::get_pool_pda`
- Verify provided `mint_pool` PDA matches the one calculated by `lib::get_mint_pool_pda`
- Get `Pool` state
- Verify `Pool` state `mint_a` = `mint_a` from `accounts_iter`
- Verify `Pool` state `mint_b` = `mint_b` from `accounts_iter`
- Get `pool_a` and `pool_b` amounts
- Get `mint_pool` supply
- Calculate shares to mint
- Initialize `payer_liq` (associated token account for `mint_pool` owned by `payer`) if not initialized.
- Transfer `mint_a` from payer to `pool_a`
- Transfer `mint_b` from payer to `pool_b`
- Mint LP tokens to `payer`

# Implement [`instructions::remove_liquidity`]
- Verify `payer` is signer
- Verify provided `pool` PDA matches the one calculated by `lib::get_pool_pda`
- Verify provided `mint_pool` PDA matches the one calculated by `lib::get_mint_pool_pda`
- Get `Pool` state
- Verify `Pool` state `mint_a` = `mint_a` from `accounts_iter`
- Verify `Pool` state `mint_b` = `mint_b` from `accounts_iter`
- Get `pool_a` and `pool_b` amounts
- Get `mint_pool` supply
- Calculate amounts of token A and B to withdraw
- Check amounts to withdraw are greater or equal to minimum specified by user
- Burn LP tokens from payer
- Transfer token A from pool to `payer`
- Transfer token B from pool to `payer`

# Implement [`instructions::swap`]
- Verify `payer` is signer
- Verify provided `pool` PDA matches the one calculated by `lib::get_pool_pda`
- Get `Pool` state
- Verify `Pool` state `mint_a` = `mint_a` from `accounts_iter`
- Verify `Pool` state `mint_b` = `mint_b` from `accounts_iter`
- Calculate amount out with fee
- Check amount out is >= minimum amount specified by payer
- Determine swap direction
- Transfer token from `payer` to pool
- Transfer token from pool to `payer`

# Build

```shell
cargo build-sbf
```

# Test
```shell
cargo test -- --nocapture
```

# Test with script

Run local validator
```shell
solana config set -ul
solana-test-validator
```

Deploy program
```shell
solana program deploy ./target/deploy/amm.so
```

Execute demo script
```shell
PROGRAM_ID=your program ID
RPC=http://localhost:8899
KEYPAIR=path to key pair

cargo run --example demo $KEYPAIR $RPC $PROGRAM_ID
```

https://explorer.solana.com/address/Bd2gJwwuiesyFJ47qT8ahZSHZSUR1N1Bz3XZnfw7WFS2?cluster=devnet