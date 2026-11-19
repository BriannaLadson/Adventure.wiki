# Banks

Banks provide currency exchange and checking accounts.

Each bank uses its settlement’s currency. Banking transactions have unlimited funding and do not depend on the town treasury.

Step onto a bank’s entrance to access the **Bank** and **Checking** tabs.

---

## Currency Exchange

Currency exchange converts foreign coins carried by your character into the settlement’s currency. A checking account is not required.

### Exchanging Currency

1. Open the **Bank** tab.
2. Select **Exchange Currency**.
3. Choose a foreign currency from your wallet.
4. Enter the number of coins to exchange.
5. Review the gross exchange value, service fee, and amount received.
6. Select **OK** to complete the exchange.

Only foreign currencies currently carried by your character appear in the list.

An exchange requires:

- A positive whole number of coins.
- Enough source coins in your wallet.
- A payout greater than zero after fees.

### Exchange Rates

Exchange rates use the base values and quantities of the metal bars required to produce each coin.

They do not use current market prices.

```text
Currency Value = sum(Bar Base Value × Bar Quantity in Coin Recipe)

Gross Coins = floor(Source Currency Value × Coins Exchanged / Target Currency Value)
```

For example, if a Gold Coin’s currency value is 10 and a Platinum Coin’s is 20:

- 2 Gold Coins exchange for 1 Platinum Coin before fees.
- 1 Platinum Coin exchanges for 2 Gold Coins before fees.

Fractional results are rounded down. Modifying metal values or coin recipes can change exchange rates.

### Exchange Fees

Each bank receives a randomly generated exchange fee between **1% and 50%**.

The fee is charged in the settlement’s currency:

```text
Fee = max(1, floor(Gross Coins × Fee Percentage / 100))
Amount Received = Gross Coins − Fee
```

The minimum fee is **one target coin**. Small exchanges may therefore produce no payout and cannot be completed.

For example, exchanging 20 Gold Coins for Platinum Coins at a 5% fee, using currency values of 10 and 20:

| Calculation | Amount |
|---|---|
| Gross exchange value | 10 Platinum Coins |
| Fee, including the one-coin minimum | 1 Platinum Coin |
| Amount received | 9 Platinum Coins |

Fees vary between banks.

### NPC Currency Exchange

NPCs can exchange foreign coins at their settlement’s bank.

In the active town, an NPC travels to the bank before completing the exchange. Offscreen NPCs can resolve the exchange directly through their AI.

NPC exchanges use the same currency values and bank fees as player exchanges.

---

## Checking Accounts

Checking accounts store settlement currency at an individual bank.

Accounts belong to the character who opens them and are local to that bank. A balance at one bank cannot be accessed through another bank.

### Opening an Account

Each bank has a randomly generated minimum opening deposit between **1 and 100 coins**.

1. Open the **Checking** tab.
2. Review the minimum opening deposit.
3. Enter an amount at least as large as the minimum.
4. Select **Open Account**.

Your character must carry enough of the settlement’s currency.

The opening deposit becomes the account balance. It is not a fee.

Each character can have one checking account per bank.

### Deposits

Deposits transfer settlement currency from your wallet into your checking account.

1. Enter a positive whole number.
2. Select **Deposit**.

Your wallet must contain enough local currency. The minimum opening deposit does not apply to later deposits.

### Withdrawals

Withdrawals transfer settlement currency from your checking account into your wallet.

1. Enter a positive whole number.
2. Select **Withdraw**.

Your account balance must cover the withdrawal. Withdrawals are independent of the settlement treasury.

### Closing an Account

Select **Close Account** to withdraw the remaining balance and remove the account.

An empty account can also be closed.

---

## Currency Weight

Carried coins contribute to encumbrance.

Depositing coins removes their weight from your carried total. Withdrawals and currency exchanges update your carried coin weight.

---

## Current Limits

Banks currently support:

- Currency exchange into the settlement’s currency
- NPC currency exchange
- Checking accounts
- Deposits and withdrawals
- Account closure

Interest, loans, and transfers between banks are not currently implemented.