# clone-lin-uniswap-v4-bips

Experimental LIN clone of Uniswap v4 `BipsLibrary.calculatePortion`
(uint64-scale leftover of floor-muldiv by 10000 bips).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_bips/`, `make uniswap-v4-bips-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_bips.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Amount and bips are function arguments.

## What this is not

- Not mainnet uint256 Uniswap v4 BipsLibrary parity
- Yul assembly, `InvalidBips` custom error, `10_000` underscore literals, wrapping/unchecked mul are **not executed**
- LPFeeLibrary, ProtocolFeeLibrary, PositionInfo, LiquidityAmounts, Position.update, getFeeGrowthInside and crossTick are cloned separately
- `bips > 10000`, negatives and product overflow fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `BPS_DENOMINATOR = 10000`
- `calculatePortion(10000, 10000) = 10000` (100%)
- `calculatePortion(10000, 5000) = 5000` (50%)
- `calculatePortion(10000, 30) = 30` (30 bps)
- `calculatePortion(1000000000, 30) = 3000000` (30 bps of 1e9)
- 1 bps of 9999 floors to 0 with remainder 9999
- reconstruction: `portion * 10000 + rem == amount * bips` when ok
- InvalidBips (`bips > 10000`), negatives, WAD*997 and I64MAX*2 fail-close

## Upstream pin

- Repo: [Uniswap/v4-periphery](https://github.com/Uniswap/v4-periphery) `src/libraries/BipsLibrary.sol`
- Commit: `b7cab4b22d5df30ba2ab947aa1fcc9e878ad0fef`
- Blob: `d85486a82bb2295af0b67409bbe6bad21f89bd3c` SHA-256 `7410a60efd885a9e9b7bbcc994c8323cd0624200d8594296754504b4ea62504f`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
