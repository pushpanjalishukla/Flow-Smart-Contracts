# College Info

A contract that stores student names by roll number.

## Files

| File | What it does |
| --- | --- |
| `contracts/CollegeInfoContract.cdc` | Defines a `College` struct (`studentName`, `rollNo`) and a `colleges` dictionary keyed by roll number. `addCollege` saves a record and `getCollege` returns one, or `nil` if the roll number is not found. |
| `transactions/add_college.cdc` | Takes a student name and roll number and calls `addCollege`. |

Despite its name, each `College` record describes one student.

## Steps

1. Deploy `CollegeInfoContract`.
2. Set the import address in `add_college.cdc` to the account you deployed to.
3. Send `add_college.cdc` with a `studentName` and a `rollNo`.

There is no script for reading records. To look one up, write a short script that calls `getCollege(rollNo:)`.

## Known issues

- `addCollege` is public and does not check for an existing record, so anyone can add a student or overwrite one.

Written in pre-1.0 Cadence. See the [main README](../README.md#cadence-version).
