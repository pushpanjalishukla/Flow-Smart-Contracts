# Access Control

A book library contract that shows how Cadence access modifiers limit who can read, change or call something.

It is adapted from the Chapter 3, Day 5 exercise in Emerald Academy's [beginner Cadence course](https://github.com/emerald-dao/beginner-cadence-course/tree/main/chapter3.0/day5), with the names changed to a library theme.

## Modifiers used

All of these are members of the `BookCollection` struct.

| Modifier | Field | Function | Scope |
| --- | --- | --- | --- |
| `pub(set)` | `title` | | Read and changed from anywhere |
| `pub` | `author` | `displayBookInfo`, `collectionFunc` | Read or called from anywhere; the field is changed only inside the struct |
| `access(contract)` | `isbn` | `catalogBook` | Read or called only inside the contract; the field is changed only inside the struct |
| `access(self)` | `publisher` | `editPublisher` | Used only inside the struct |

## The four areas

The code marks four places to compare. For each one, work out which fields and functions you can use.

| Area | Where |
| --- | --- |
| 1 | Inside the struct (`collectionFunc`) |
| 2 | Inside a resource in the same contract (`manageCopies`) |
| 3 | Inside a function of the contract itself (`manageLibrary`) |
| 4 | Outside the contract, in a script (`scripts/area_4_script.cdc`) |

The areas are empty on purpose, so the contract stores default values but does not do any library work.

## Known issues

- `area_4_script.cdc` imports `SomeContract`, the name used in the original exercise. Change it to `BookLibraryContract` before running it.

Written in pre-1.0 Cadence. See the [main README](../README.md#cadence-version).
