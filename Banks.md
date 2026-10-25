# Banks

Banks provide currency exchange and checking accounts.

Each Bank uses its settlement's currency and shares the settlement's currency reserves.

Enter a Bank building to access the **Bank** and **Checking** tabs.

***

# Currency Exchange

Currency exchange converts foreign coins carried by the player into the settlement's currency.

A checking account is not required.

## Exchanging Currency

1. Open the **Bank** tab.
2. Select **Exchange Currency**.
3. Choose a foreign currency from your wallet.
4. Enter the number of coins to exchange.
5. Review the exchange value, service fee, and amount received.
6. Select **OK** to complete the exchange.

Only foreign currencies currently carried by the player appear in the currency list.

The exchange cannot proceed unless:

- The amount is a positive whole number.
- The player has enough source coins.
- The amount received after fees is greater than zero.
- The Bank has enough settlement currency to pay the player.

***

## Exchange Rates

Exchange rates use the base values of the metal bars required to produce each coin.

They do not use the coins' base value of 1 or current Market prices.

The gross amount received is calculated as:

```text
Gross Coins = floor(Source Bar Value × Coins Exchanged / Target Bar Value)
```

With the standard metal definitions:

| Currency | Corresponding Bar Base Value |
| --- | --- |
| Gold Coin | 10 |
| Platinum Coin | 20 |

Before fees:

- 2 Gold Coins exchange for 1 Platinum Coin.
- 1 Platinum Coin exchanges for 2 Gold Coins.

Fractional results are rounded down.

***

## Exchange Fees

Each Bank receives a randomly generated exchange fee between **1% and 10%**.

The fee is calculated in the settlement's currency:

```text
Fee = max(1, floor(Gross Coins × Fee Percentage / 100))
Amount Received = Gross Coins − Fee
```

The minimum fee is **one target coin**.

Small exchanges may therefore provide no payout and cannot be completed.

### Example

Exchanging 20 Gold Coins at a Bank using Platinum Coins:

| Calculation | Amount |
| --- | --- |
| Gross exchange value | 10 Platinum Coins |
| Fee at 5%, with a minimum of 1 coin | 1 Platinum Coin |
| Player receives | 9 Platinum Coins |

Fees vary between Banks, so exchanging the same amount elsewhere may produce a different payout.

***

# Checking Accounts

Checking accounts store settlement currency at an individual Bank.

Accounts are local to that Bank. Opening an account does not provide access to the balance at other Banks.

***

## Opening an Account

Each Bank has a randomly generated minimum opening deposit between **1 and 100 coins**.

To open an account:

1. Open the **Checking** tab.
2. Review the minimum opening deposit.
3. Enter an amount at least as large as the minimum.
4. Select **Open Account**.

The player must carry enough of the settlement's currency.

The opening deposit becomes the account balance. It is not an account-opening fee.

Only one checking account per character can be opened at each Bank.

***

## Deposits

Deposits transfer settlement currency from the player's wallet into the account.

To deposit:

1. Enter a positive whole number in the amount field.
2. Select **Deposit**.

The player must have enough of the settlement's currency.

The minimum opening deposit does not apply to later deposits.

***

## Withdrawals

Withdrawals transfer currency from the account to the player's wallet.

To withdraw:

1. Enter a positive whole number in the amount field.
2. Select **Withdraw**.

Both conditions must be met:

- The account balance covers the amount.
- The Bank has enough settlement currency available.

An account balance records what the Bank owes the player. It does not reserve a separate supply of coins.

***

## Closing an Account

Select **Close Account** to withdraw the entire remaining balance and remove the account.

If the balance is greater than zero, the Bank must have enough currency to repay it.

An empty account can be closed without a payout.

***

# Bank Reserves

Banks share their settlement's wallet.

Local trading, coin production, exchanges, deposits, and withdrawals can therefore affect the currency available for banking operations.

A Bank may be unable to complete a withdrawal or close an account even when the player's recorded balance is sufficient.

***

# Currency Weight

Carried coins contribute to encumbrance.

Depositing coins removes their weight from the player's carried total. Withdrawing or receiving exchanged coins adds their weight back.

***

# Current Limits

Banks currently provide:

- Exchange into the local settlement currency
- Checking accounts
- Deposits and withdrawals
- Account closure

Interest, loans, and transfers between Banks are not currently implemented.