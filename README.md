
LoanEdu is a transparent student-loan repayment system built in Clarity. It enables an admin (the contract deployer) to originate loans to specific student borrowers, track balances and payments on-chain, and allow partial repayments in STX. The model is intentionally simple and avoids cross-contract calls and traits.

## Key Features

- Admin-origination of loans to a designated borrower principal
- Flat-rate interest computed up-front for full transparency
- Partial repayments in STX with an immutable on-chain payment ledger
- Real-time loan status: pending, active, repaid, defaulted, cancelled
- Read-only views for balances, payment history, and status
- No traits, no cross-contract calls, clean and minimal design

## Concepts

- Each loan has a unique `loan-id` (uint) and is bound to a single `borrower` (principal)
- Total due = `principal + (principal * interest-bps / 10_000)`
- Term length in blocks; a loan is considered defaulted if not fully repaid by `start-height + term-blocks`
- Borrower activates the loan once they are ready; repayments can start immediately after activation

## Contract Roles

- Admin: The deployer of the contract (`contract-owner`). Can create, cancel loans and withdraw collected STX
- Borrower: The principal assigned to the loan. Can activate their loan and submit repayments

## Data Model

- `loans` map: stores loan metadata (borrower, principal, interest-bps, term-blocks, status, etc.)
- `repayments` map: indexed by `(loan-id, payment-index)` to store each payment
- `next-loan-id` var: monotonically increasing identifier for loans
- `paid-amounts` map: cumulative STX paid per loan
- `repay-count` map: number of payments recorded per loan

## Lifecycle

1) Admin creates a loan offer for a `borrower` with `principal`, `interest-bps`, and `term-blocks`
2) Borrower activates the loan (status moves from `pending` to `active` and the start-height is set)
3) Borrower makes one or more repayments (partial or full)
4) If `paid >= total-due`, the loan is marked `repaid`
5) If the current block height exceeds `start-height + term-blocks` and the loan is not repaid, it may be marked `defaulted`

## Build and Check

- Create a new contract scaffold:
  ```bash
  clarinet contract new loan-edu
  ```
- Place the implementation in `contracts/loan-edu.clar`
- Type-check and lint the project:
  ```bash
  clarinet check
  ```

## Local Development

- Install Clarinet: https://docs.hiro.so/clarinet
- Recommended flow:
  - `clarinet check` often while iterating
  - Add unit tests in `tests/` (optional)

## Security and Simplicity Notes

- No traits, no cross-contract calls; only native `stx-transfer?` for receiving repayments to the contract principal
- Admin `withdraw` is limited to transferring STX from the contract to the admin
- Arithmetic uses integers and basis points (bps) for interest; carefully handles division order to avoid truncation surprises

## License

MIT
