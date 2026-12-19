# Hello, Rattle!

Our first Rattle program explores **contracts**: conditions that describe what a function needs and what it promises to return. Rattle looks similar to Rust and uses a proof assistant called AnTT to check proofs about these conditions.

## Example 1: Add one

This example is in [src/main.rt](src/main.rt):

```rust
#[total]
fn add_one(number: u8) -> u8
    requires { number < 255 }
    ensures { result ≡ number + 1 }
{
    number + 1
}
```

- A `u8` holds numbers from 0 to 255.
- `requires` is a condition the caller must establish. Here the input must be less than 255, so adding one fits in a `u8`.
- `ensures` describes the result the function promises. `result` is the returned value, and `≡` means equals in the contract.
- `#[total]` states that the function terminates without panicking, subject to the language's stated assumptions.

For example, `add_one(41)` meets the requirement and returns `42`. Calling it with `255` would break the requirement: a verified caller must prove that it is met.

## Example 2: Withdraw from a balance

Here is an illustrative banking example from the notes. It uses whole units and assumes both values are unsigned numbers:

```rust
#[total]
fn withdraw(balance: u32, amount: u32) -> u32
    requires { 0 < amount }
    requires { amount ≤ balance }
    ensures { result ≡ balance - amount }
{
    balance - amount
}
```

- The first `requires` says the withdrawal must be positive.
- The second says it cannot exceed the available balance.
- The `ensures` clause says the returned balance equals the original balance minus the amount withdrawn.
- For a balance of 1,000 and a withdrawal of 300, the result is 700. A withdrawal of 1,500 does not meet the requirement.

This is an illustration, not a complete banking application. The snippet has not been compiled or proof-checked, and a proof-checked build may require additional proof files.

## Testing and proofs

Tests try selected inputs, such as withdrawing 300 from 1,000. A checked proof aims to establish the stated property for **all inputs that meet the requirements**, under the verifier's assumptions. Contracts are proof obligations, not automatic runtime checks: validate real user input before calling a function whose contract restricts it. A proof also only establishes what the specification actually says, so the requirements themselves need careful review.

## Running it

Rattle is a research preview that currently targets x86-64 Linux. Its compiler must be built from source, which the upstream instructions say requires 32 GiB RAM and four to six hours on 12 cores. A macOS machine needs access to a suitable x86-64 Linux environment (such as a remote machine or VM).

1. Follow [Anthropic's compiler setup instructions](https://github.com/anthropics/rattle/tree/main/rattle#getting-started).
2. Configure this project as an external Bazel module following [Rattle's outside-workspace example](https://github.com/anthropics/rattle/tree/main/rattle/tests/outside).
3. From this directory, run `bazel run //:hello`.

The Bazel module configuration and compiler are not included yet, so the command requires the setup above. The example has not been compiled or verified in Rattle. See the [language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) for contracts and proofs.
