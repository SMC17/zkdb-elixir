# zkdb-elixir status

| | |
|---|---|
| Proof level | **unit-tested** (see [proof levels](https://github.com/SMC17/SMC17/blob/main/STANDARDS.md#proof-levels)) |
| Last verified | 2026-11-12, fresh clone, macOS on Apple M2 Max |
| Command | `mix test` |
| Result | 8/8 ExUnit tests pass, including 1M-row joins that must not hold a normal scheduler; mix builds the Zig NIF |

Linux check, 2026-12-31: Ubuntu 22.04 x86_64, Zig 0.16.0, `mix test` 8/8 with
OTP 29.0.6 / Elixir 1.20.5 and with OTP 27.3.4 / Elixir 1.18.0, on `ada7aa1`
plus documentation changes only. Run outside CI; it does not replace the macOS
row above.

What is not claimed, and what comes next: [ROADMAP.md](ROADMAP.md) and the [open issues](https://github.com/SMC17/zkdb-elixir/issues).
