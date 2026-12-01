# Tools instruction

Brevis provides preliminary CLI utilities to streamline common on-chain operations for the Base mainnet launch.

For complete prover and staking functionality, use the BaseScan explorer contract UI.

Provers can:
- [Init prover](#init-prover)
- [Claim commission](#claim-commission)
- [Stake more](#stake)
- [Unstake](#unstake)

Users can:
- [Request proofs](#request-proofs)
- [Refund not fulfilled requests](#refund-not-fulfilled-requests)
- [Stake to a prover](#stake)
- [Unstake from a prover](#unstake)

## Init prover

Note: `init-prover` will also auto-stake the configured minimum amount to ensure the prover meets the minimum self-stake requirement. Because the BREV token is originally issued on Ethereum, you must bridge your tokens to Base to meet the self-staking requirements (currently 1000 BREV).

1. From the `tools` directory in this repo, build the binary:

    ```
    cd tools
    go build
    ```

2. Update `config.toml` with the following fields:

    | Section | Field | Description |
    | ------- | ----- | ----------- |
    | chain | keystore | Path to your prover Ethereum account keystore JSON |
    | chain | passphrase | Passphrase for the prover keystore |
    | init_prover | submitter_keystore | (Optional) Submitter keystore if using a different account |
    | init_prover | submitter_passphrase | (Optional) Passphrase for the submitter account |
    | init_prover | prover_name | Name that identifies you or your organization |
    | init_prover | prover_icon | URL of the icon that represents you or your organization |
    | init_prover | default_commission_rate_bps | Default (fallback) commission rate in basis points (e.g., 500 = 5%) |
    | init_prover | proof_fee_commission_rate_bps | (Optional) BrevisMarket-specific commission rate in basis points (e.g., 5000 = 50%). Set to `0` to skip setting a per-source override; typically set this higher than `default_commission_rate_bps`. |

3. Run:

    ```
    ./tools init-prover --config ./config.toml
    ```

To add more stake after initialization, please use the [`stake`](#stake) command.

## Claim commission

1. From the `tools` directory, build the binary:

    ```
    cd tools
    go build
    ```

2. Update `config.toml` with:

    | Section | Field | Description |
    | ------- | ----- | ----------- |
    | chain | keystore | Path to your prover Ethereum account keystore JSON |
    | chain | passphrase | Passphrase for the prover keystore |

3. Run:

    ```
    ./tools claim-commission --config ./config.toml
    ```

## Stake

1. From the `tools` directory, build the binary:

    ```
    cd tools
    go build
    ```

2. Update `config.toml` with:

    | Section | Field | Description |
    | ------- | ----- | ----------- |
    | chain | keystore | Path to your Ethereum account keystore JSON |
    | chain | passphrase | Passphrase for the keystore |
    | stake | stake_to_prover | Prover address you want to stake to (provers can also stake more to themselves) |
    | stake | stake_amt | Stake amount in Wei |

3. Run:

    ```
    ./tools stake --config ./config.toml
    ```

## Unstake

This command unstakes all of your stake/shares from the specified prover.

Unstaking happens in two stages: submit the request, wait for the delay period, then complete the withdrawal.

1. From the `tools` directory, build the binary:

    ```
    cd tools
    go build
    ```

2. Update `config.toml` with:

    | Section | Field | Description |
    | ------- | ----- | ----------- |
    | chain | keystore | Path to your Ethereum account keystore JSON |
    | chain | passphrase | Passphrase for the keystore |
    | unstake | unstake_from_prover | Prover address you want to unstake from (provers can also use this to deactivate themselves) |

3. Run the commands for each stage:

    - Request stage

    ```
    ./tools unstake --config ./config.toml --stage request
    ```

    - Complete stage

    ```
    ./tools unstake --config ./config.toml --stage complete
    ```

## Request proofs

1. From the `tools` directory, build the binary:

    ```
    cd tools
    go build
    ```

2. Update the `[chain]` section in `config.toml`:

    | Field | Description |
    | ----- | ----------- |
    | keystore | Path to your Ethereum account keystore JSON |
    | passphrase | Passphrase for the keystore |

   Adjust the parameters inside each `[[request]]` section as needed. Add multiple `[[request]]` sections to submit more than one proof request. Programs built with Pico `v3.2.0` need `version=1`; see [How to Request a Proof](./request_proof.md).

3. Run:

    ```
    ./tools request-proof --config ./config.toml
    ```

## Refund not fulfilled requests

1. From the `tools` directory, build the binary:

    ```
    cd tools
    go build
    ```

2. Update `config.toml` with:

    | Section | Field | Description |
    | ------- | ----- | ----------- |
    | chain | keystore | Path to your Ethereum account keystore JSON |
    | chain | passphrase | Passphrase for the keystore |
    | refund | req_ids | Provide specific request IDs, or leave the array empty and use the `--all` flag |

3. Run the appropriate command:

    - If `req_ids` are specified in `config.toml`:

    ```
    ./tools request-proof --config ./config.toml
    ```

    - To refund every eligible request:

    ```
    ./tools request-proof --config ./config.toml --all
    ```
