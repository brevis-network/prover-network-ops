# How to Request a Proof

This guide covers proof requests on Base mainnet. The network's provers run Pico `v3.2.0`: build
your program with Pico `v3.2.0` and send the request with `version` 1.

## Write the Application and Prepare Inputs

### Install Pico CLI

Use Pico CLI `v3.2.0`. It builds with the nightly Rust that Pico pins, `nightly-2026-09-27`.

#### Option 1: Install via Cargo

```
rustup toolchain install nightly-2026-09-27
cargo +nightly-2026-09-27 install --git https://github.com/brevis-network/pico --tag v3.2.0 --locked pico-cli
```

#### Option 2: Install from a Local Checkout

```
git clone https://github.com/brevis-network/pico
cd pico
git checkout v3.2.0
cd sdk/cli
cargo install --locked --force --path .
```

Then install the guest toolchain (`riscv64im-pico-zkvm-elf`) and verify the installation:

```
cargo pico install
cargo pico --version
```

`cargo pico install` ships prebuilt guest toolchains for Apple silicon macOS and x86-64 Linux; see
Pico's [requirements](https://github.com/brevis-network/pico/blob/v3.2.0/docs/requirements.md).
A program written for Pico 1.x or 2.x must be rebuilt with `v3.2.0`; see
[Migrating from 2.x to 3.0](https://github.com/brevis-network/pico/blob/v3.2.0/docs/migration-2.x-to-3.0.md).

### Build the Application (ELF Artifact)

Follow the [Pico examples](https://github.com/brevis-network/pico/tree/v3.2.0/examples) to write
your program. Build it into an ELF with:

```
cd <app-name>
cargo pico build
cd ..
```

The ELF is `<app-name>/elf/riscv64im-pico-zkvm-elf`. It embeds the paths of its dependencies'
sources on the build machine, so a rebuild on another machine can give a different verification
key: compute the key from the exact ELF you upload for `imgURL`.

### Generate the Verification Key (App ID)

The verification key is the ELF's program id in whitelist mode, the mode the on-chain verifier
accepts. Compute it with Pico's host crate, `pico-prover`, in a small Rust program:

```toml
# Cargo.toml (add a rust-toolchain file with channel = "nightly-2026-09-27")
[dependencies]
pico-prover = { git = "https://github.com/brevis-network/pico", tag = "v3.2.0" }
anyhow = "1"
hex = "0.4"
```

```rust
use pico_prover::Prover;

fn main() -> anyhow::Result<()> {
    let elf = std::fs::read(std::env::args().nth(1).expect("usage: <ELF path>"))?;
    let prover = Prover::builder(&elf).shipped_whitelist().build()?;
    println!("vk: 0x{}", hex::encode(prover.program_id().vkey_hash()));
    Ok(())
}
```

Run it with the ELF's path. Example output, for Pico's prebuilt Reth ELF
(`perf/bench_data/rv64/reth-elf` at `v3.2.0`):

```
vk: 0x00c9b6e999f21aba6880abe3c9f1737458ec58c7ceaaa6f5b404aa851933d60c
```

### Encode the Input Data

Provers hand the request's input to the program as a list of buffers, in the order the program
reads them: each buffer is what one `read_vec()` returns, or what one `read_as::<T>()` decodes
(the bincode encoding of `T`). The encoding of `inputData` (or of the file at `inputURL`) is, all
little-endian:

1. the number of buffers, as a `u64`;
2. each buffer as its length (`u64`) followed by its bytes;
3. a `u64` zero (attaching proofs is not supported).

Example (the Fibonacci example reads `n` with `read_as::<u32>()`; here `n = 100`):

```
python3 -c "
import struct
def pack(bufs): return struct.pack('<Q', len(bufs)) + b''.join(struct.pack('<Q', len(b)) + b for b in bufs) + struct.pack('<Q', 0)
print('0x' + pack([struct.pack('<I', 100)]).hex())"
```

```
0x01000000000000000400000000000000640000000000000000000000
```

### Compute the Public Values Digest

Run the program in the emulator with the same input buffers, one `--input` per buffer in the
order the program reads them (`0x<hex>` for raw bytes, `u32:100` and the like for typed values,
`file:<path>` for a file), and write out the bytes it commits:

```
cargo pico execute --elf <app-name>/elf/riscv64im-pico-zkvm-elf --input u32:100 --pure --public-output pv.bin
```

The public values digest is the SHA-256 of those bytes truncated to its low 253 bits, that is with
the first byte masked with `0x1F`:

```
python3 -c "
import hashlib, sys
d = bytearray(hashlib.sha256(open(sys.argv[1], 'rb').read()).digest()); d[0] &= 0x1f
print('0x' + d.hex())" pv.bin
```

Persist the verification key, the input data and the digest: they flow directly into the
proof-request transaction.

## Send a Proof Request

The easiest way to submit requests is via the [CLI utility](./tools.md#request-proofs), which batches multiple entries and handles encoding. On Base mainnet, you must hold sufficient `BREV` to cover the proof fee.

To send a single request through a block explorer instead:

1. Approve BREV spending for `BrevisMarket` (address `0xcCec2a9FE35b6B5F23bBF303A4e14e5895DeA127`) using the [BREV contract](https://basescan.org/token/0x086F405146Ce90135750Bbec9A063a8B20A8bfFb#writeProxyContract).
2. Call `requestProof` on [BrevisMarket](https://basescan.org/address/0xcCec2a9FE35b6B5F23bBF303A4e14e5895DeA127#writeProxyContract) with the parameters gathered above.

Use the checklist below to fill each field correctly:

1. **`nonce`** – Unique identifier you choose per request.
2. **`vk`** – The verification key/app ID from [Generate the Verification Key](#generate-the-verification-key-app-id).
3. **`publicValuesDigest`** – The digest from [Compute the Public Values Digest](#compute-the-public-values-digest).
4. **`imgURL`** – URL hosting the ELF artifact built in [Build the Application (ELF Artifact)](#build-the-application-elf-artifact).
5. **`inputData`** – Encoded input from [Encode the Input Data](#encode-the-input-data).
6. **`inputURL`** – Optional URL pointing to the encoded input when it is too large to inline. Provide either `inputData` or `inputURL` (or both).
7. **`fee` tuple (`maxFee`, `minStake`, `deadline`)**:
	- `maxFee`: Maximum amount (BREV on Base) you are willing to pay for the proof. It is transferred to the market with the request. The lowest bid wins, you pay the second-lowest bid (the winning bid when there is only one) and get the rest back.
	- `minStake`: Minimum prover stake required to bid on this request; at least the market's minimum.
	- `deadline`: Unix timestamp by which the proof must be submitted, within 30 days of the request time. Bidding and revealing take the first 8 minutes, and provers skip requests that leave them too little time to prove after that (the reference bidder wants an hour), so allow at least a couple of hours.
8. **`version`** – Version of the Pico verifier: `1`, which verifies Pico `v3.2.0` proofs. Version `0` is the Pico `v1.2.2` verifier, which cannot verify the proofs the network's provers produce now.

If no proof arrives by the deadline, get your `maxFee` back with the CLI's [refund](./tools.md#refund-not-fulfilled-requests).

## Sample Apps for Testing

Use these reference programs, all at Pico `v3.2.0`, when validating your setup:

- **[Fibonacci](https://github.com/brevis-network/pico/tree/v3.2.0/examples/fibonacci)** – Computes the *n*-th Fibonacci number from a `u32` input. Lightweight workload for quick smoke tests.
- **[Tendermint](https://github.com/brevis-network/pico/tree/v3.2.0/examples/tendermint)** – Verifies consensus transitions between Tendermint light blocks. Medium-weight workload that exercises Merkle proofs and signature checks.
- **[Reth](https://github.com/brevis-network/pico/tree/v3.2.0/perf/bench_apps/reth-pico)** – Executes Ethereum block verification via the Reth executor. Heavy workload representative of production proving jobs. Its prebuilt ELF, [`perf/bench_data/rv64/reth-elf`](https://github.com/brevis-network/pico/blob/v3.2.0/perf/bench_data/rv64/reth-elf), is the one in the CLI utility's sample request (`tools/config.toml`).

The Fibonacci and Tendermint examples include their prebuilt ELFs (`app/elf/riscv64im-pico-zkvm-elf`); rebuild with `cargo pico build` inside the `app` directory.
