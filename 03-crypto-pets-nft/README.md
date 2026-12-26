# CryptoPets NFT

An NFT contract where each token is a pet with a name, type and age.

## Files

| File | What it does |
| --- | --- |
| `contracts/CryptoPets.cdc` | Defines the pet `NFT`, a `Collection` to hold pets and a `Minter` to create them. The `Minter` is saved to the deploying account. |
| `contracts/NonFungibleToken.cdc` | An older version of Flow's standard NFT interface, which `CryptoPets` implements. Not original work; see [onflow/flow-nft](https://github.com/onflow/flow-nft). |
| `transactions/setup_collection.cdc` | Creates an empty collection in the signer's account and links it publicly. |
| `transactions/mint_pet.cdc` | Mints a pet and deposits it in the recipient's collection. The signer must hold the `Minter`. |
| `scripts/get_pet_ids.cdc` | Returns the IDs of the pets in an account's collection. |
| `scripts/get_pet_metadata.cdc` | Meant to return one pet's details. It does not work yet; see below. |

## Steps

1. Deploy `NonFungibleToken`, then `CryptoPets`, updating the import addresses.
2. Send `setup_collection.cdc` from the account that will receive the pet.
3. Send `mint_pet.cdc` from the account that deployed `CryptoPets`, with the recipient's address and the pet's name, type and age.
4. Run `get_pet_ids.cdc` with the recipient's address.

## Known issues

- `setup_collection.cdc` links the full `Collection` publicly, including `withdraw`. Anyone could take pets out of the collection, so do not use this pattern for anything of value.
- `get_pet_metadata.cdc` reads `nftMeta.name`, but the field is called `petName`.
- `borrowAuthNFT`, which that script calls, looks in `ownedNFTsMetadata`. Nothing is ever added to that dictionary, so the call always fails.
- `totalSupply` starts at 0 and is not increased when a pet is minted.

Written in pre-1.0 Cadence. See the [main README](../README.md#cadence-version).
