# Flow Smart Contracts

Three small Cadence projects for the Flow blockchain, written while learning the language in June 2024.

| Project | What it is | Concept |
| --- | --- | --- |
| [01-college-info](01-college-info) | A contract that stores student names by roll number | Structs, dictionaries and transactions |
| [02-access-control](02-access-control) | A book library contract whose fields and functions use different access modifiers | Read, write and call scope |
| [03-crypto-pets-nft](03-crypto-pets-nft) | An NFT contract for pets with a name, type and age | Resources, collections, minting and contract interfaces |

## Cadence version

The code uses pre-1.0 Cadence syntax, such as `pub` and `AuthAccount`. Flow Mainnet moved to Cadence 1.0 on 4 September 2024, so these contracts will not deploy on current Flow networks without changes. The [Cadence 1.0 migration guide](https://cadence-lang.org/docs/cadence-migration-guide) lists what has to change.

## Structure

```
.
├── 01-college-info/
│   ├── contracts/CollegeInfoContract.cdc
│   ├── transactions/add_college.cdc
│   └── README.md
├── 02-access-control/
│   ├── contracts/BookLibraryContract.cdc
│   ├── scripts/area_4_script.cdc
│   └── README.md
├── 03-crypto-pets-nft/
│   ├── contracts/
│   │   ├── CryptoPets.cdc
│   │   └── NonFungibleToken.cdc
│   ├── scripts/
│   │   ├── get_pet_ids.cdc
│   │   └── get_pet_metadata.cdc
│   ├── transactions/
│   │   ├── mint_pet.cdc
│   │   └── setup_collection.cdc
│   └── README.md
├── LICENSE
└── README.md
```

## Trying it

The simplest way to use this repo is to read it: start with the contract in each folder, then its transactions and scripts.

To run the code, either:

- use a [Flow CLI](https://github.com/onflow/flow-cli/releases) release from before 2.0, which was the release that moved to Cadence 1.0, with its local emulator, or
- migrate the code to Cadence 1.0 first.

There is no `flow.json` in the repo, so you need to create one. The import addresses in the files (`0x01`, `0x05`, `0x06`) are placeholders. Replace them with the accounts you deploy to. Each project's README lists its steps and known issues.

## Credits

- `NonFungibleToken.cdc` is an older version of Flow's standard NFT interface, not original work. The current version is in [onflow/flow-nft](https://github.com/onflow/flow-nft).
- The access control project is adapted from an exercise in Emerald Academy's [beginner Cadence course](https://github.com/emerald-dao/beginner-cadence-course).
- `CryptoPets.cdc` follows the pattern of the CryptoPoops example in the same course.

## Licence

[MIT](LICENSE)
