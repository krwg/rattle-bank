[Русская версия](README.ru.md)

# Bank ledger

A teaching project in [Rattle](https://github.com/anthropics/rattle): a ledger of accounts and balances with proved contracts. There is no real bank, cards or networking. It is not meant for handling real money.

The code has two parts:

- **Core** (`ledger`) keeps the list of accounts and executes operations. It does not print or touch files.
- **Program** (`bank`) parses arguments, loads the ledger from `ledger.txt`, calls the core, and writes the file back if the state changed.

## About Rattle

Rattle resembles Rust: ownership, borrowing, structs, enums, `match`, `Vec`. Unlike Rust, it has no runtime checks for overflow or out-of-bounds access. Each such operation produces a proof obligation instead. The core therefore adds with `checked_add` and compares the balance with the amount before subtracting. If a proof fails, no executable is built.

Rattle is a research preview. It compiles for x86-64 Linux only, so on Windows you need WSL or another Linux environment. The language and standard library are still incomplete.

The sources are plain Rattle, not the Rust dialect. `.rt` files contain `requires` and `ensures` contracts, a type invariant and safety proofs for operators. Specifications are written in AnTT.

## Operations

| Operation | Effect |
|---|---|
| `open` | Opens an account with a zero balance |
| `restore` | Adds an account with a known balance (used when loading the file) |
| `deposit` | Increases a balance if the result fits in `u64` |
| `withdraw` | Decreases a balance if there are enough funds |
| `transfer` | Moves an amount between two different accounts |
| `balance` | Returns the balance of one account |
| `total` | Returns the sum of all balances as `u128`, or an empty result if it does not fit |
| `list` | Prints all accounts |

Operations fail with an error on a missing account, insufficient funds, a transfer to the same account, or balance overflow.

Account numbers are `u32`, balances are `u64`. Money is counted in whole units.

## Contracts

`Ledger` holds a `Vec<Account>` and a ghost field `unique`, which states that no two accounts share a number. The type requires every operation to preserve this. Contracts see the accounts as a mathematical list of `{ id, balance }` records.

Specifications describe what operations mean, not how they are carried out:

- `HasId`: the number is in the ledger.
- `Unique`: numbers do not repeat.
- `sum`: the sum of balances.
- `balance_of`: the balance of an account, if it exists.
- `credit`, `debit`, `opened`, `restored`, `moved`: the list that results from an operation.

Guarantees:

- A successful `deposit` raises the total by exactly the deposited amount.
- A successful `withdraw` lowers it by exactly the withdrawn amount.
- A successful `transfer` produces the list described by `moved` and leaves the total unchanged. If crediting the recipient fails, the amount goes back to the sender.
- Any error leaves the list of accounts unchanged.

Account lookup is a loop over indices. Its invariant says the scanned prefix does not contain the requested number, and its measure is the number of accounts left. The total is proved the same way: the sum of the processed prefix plus the sum of the remaining tail equals the sum of the whole ledger.

## Building

Requirements: x86-64 Linux, AVX2, Bazel, gcc and a built Rattle compiler. `MODULE.bazel` expects the `anthropics/rattle` repository next to the project. From the `rattle-bank` directory:

```sh
git clone https://github.com/anthropics/rattle.git ../rattle
(cd ../rattle/rattle && ./bootstrap.sh)
```

The first compiler build takes hours and works best with 32 GiB of RAM. Then:

```sh
bazel build //bank
./bazel-bin/bank/bank open 1
./bazel-bin/bank/bank deposit 1 100
./bazel-bin/bank/bank open 2
./bazel-bin/bank/bank transfer 1 2 40
./bazel-bin/bank/bank list
./bazel-bin/bank/bank total
```

A successful proof check usually prints nothing. Check the Bazel exit code: an old binary may still be in `bazel-bin`.

While proofs are failing, a rule can be built with `proved = False`. Such a build guarantees nothing, and a proved crate cannot depend on it.

For quick iteration use `bazel run //ledger:ledger.dev` and `bazel run //bank:bank.dev`. They recheck only what changed and do not give a verdict.

## Commands

```sh
bank open <id>
bank deposit <id> <amount>
bank withdraw <id> <amount>
bank transfer <from> <to> <amount>
bank balance <id>
bank total
bank list
```

The ledger file is always `ledger.txt` in the current directory. Exit code `0` means success, anything else is an error. Error messages go to stderr.

## Ledger file

Plain text, one account per line: number and balance. A missing or empty file means an empty ledger. If the file is malformed, loading fails and the program does not try to guess the state.

## Layout

| Path | Contents |
|---|---|
| `ledger/src/lib.rt` | Accounts, errors and operations with contracts |
| `ledger/specs/Lib.antt` | Specifications |
| `ledger/proofs/Lib.antt` | The `auto` tactic (default) |
| `ledger/proofs/Invariants.antt` | Loop invariants and measures for `find` and `total` |
| `bank/src/main.rt` | Command parsing, ledger file, output |
| `MODULE.bazel` | Link to the local Rattle |

Core operations are marked `#[total]`: they terminate and do not panic unless the heap or stack runs out. `main` and the printing functions are marked `#[unconfined]` because they do I/O. Nothing is proved about their output; the guarantees cover the core only.

## Limitations

- No owner names or operation history.
- No networking.
- One ledger at a time.
- No check that the file was not changed between reading and writing.
- No dedicated money type: amounts are plain integers.
