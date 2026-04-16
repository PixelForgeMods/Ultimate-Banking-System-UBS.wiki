# ATM Flow

## Access Sequence

1. Open ATM block.
2. Account selection phase:
   - if a primary account exists, it is preselected
   - player can switch to another owned account
3. PIN phase:
   - no PIN set: player must create and confirm a 4-digit PIN
   - PIN set: player must authenticate with the 4-digit PIN
4. Main ATM menu opens after successful PIN auth.
<img width="500" alt="2026-04-15_23-35-08-png" src="https://github.com/user-attachments/assets/669d1fdf-4657-42a9-ac74-7ca79d8e4b1f" />

## Main ATM Actions

- `Balance Inquiry`
- `Withdraw Cash`
- `Deposit Cash`
- `Transfer Funds`
- `Transaction History`
- `Account Settings`
- `Pay Requests`
<img width="500" alt="2026-04-15_23-35-17-png" src="https://github.com/user-attachments/assets/66c4dd65-befb-41ef-897e-f716a27f5010" />
<img width="500" alt="2026-04-15_23-35-18-png" src="https://github.com/user-attachments/assets/235f9c7f-c5da-4437-b09d-fc1f70bf52bc" />

## Withdraw Rules

Validation path:

- account ownership
- account freeze state
- per-transaction ATM limit
- daily ATM limit
- balance availability
- whole-dollar amount requirement (ATM withdraw is bills only)
- bill dispense feasibility


Success result:

- balance decreases
- daily withdrawn amount updates
- bill items are dispensed
- transaction entry is recorded
<img width="500" alt="2026-04-15_23-35-21-png" src="https://github.com/user-attachments/assets/bd228368-d14a-48b9-9d8c-68c6d44af4d8" />

## Deposit Rules

Validation path:

- account ownership
- account freeze state
- required legal-tender cash denominations in inventory (bills + coins)
- exact amount representation by available cash items

Success result:

- selected cash items are removed
- balance increases
- transaction entry is recorded
<img width="500" alt="2026-04-15_23-35-29-png" src="https://github.com/user-attachments/assets/89bfd76b-5256-420d-9dbc-0d055f69c696" />

## Transfer Rules

- sender must belong to requesting player
- sender and receiver must be different accounts
- frozen accounts are blocked
- result logs transactions on both sides
- recipient receives balance-changed notification
<img width="500" alt="2026-04-15_23-35-22-png" src="https://github.com/user-attachments/assets/9311677d-4e0d-48a0-8e67-761eb6ea4044" />

## Pay Request UI

`Pay Requests` includes:

- inbox list
- `Accept`, `Decline`, and `Choose Account` controls
- `Create Pay Request` action
<img width="500" alt="2026-04-15_23-35-27-png" src="https://github.com/user-attachments/assets/3e8ef1fc-60a7-4849-8029-66ffa7c053ec" />
<img width="500" alt="2026-04-15_23-35-38-png" src="https://github.com/user-attachments/assets/ea0a19ed-f44b-4cfd-9cc8-06d031ad832d" />

Create flow:

- choose online target player (search + scroll list)
- enter amount
- choose destination account (primary is default)
- submit request

## Images:
<img width="500" alt="2026-04-15_23-35-24-png" src="https://github.com/user-attachments/assets/fde57b15-3442-44b5-895a-7ba84caae855" />
<img width="500" alt="2026-04-15_23-35-30-png" src="https://github.com/user-attachments/assets/9f20480d-ff1f-4c0b-9620-ebbde26155cd" />
<img width="500" alt="2026-04-15_23-35-32-png" src="https://github.com/user-attachments/assets/662f18ee-0434-4b9f-9b02-616781e1a4f5" />
<img width="500" alt="2026-04-15_23-35-33-png" src="https://github.com/user-attachments/assets/2edd9143-7916-4298-b67a-6c61477f6597" />
<img width="500" alt="2026-04-15_23-35-33_2-png" src="https://github.com/user-attachments/assets/9221a1f1-4a0a-4607-874b-714be4bc6c68" />
