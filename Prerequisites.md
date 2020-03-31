# List XLA as an Exchange

This document describes the steps that an exchange needs to take to list XLA.

## Alpha Exchange

For illustrative purposes, this document uses a fictitious business called _Alpha Exchange_ to explain the high-level steps required to list XLA. For the purposes of this document, Alpha Exchange:

* Currently specializes in listing BTC/USD

* Wants to add BTC/XLA and XLA/USD trading pairs

* Maintains balances for all of its customers

* Maintains balances for each of its supported currencies

### User Benefits

Alpha Exchange wants to list BTC/XLA and XLA/USD trading pairs partially because listing these pairs benefits its users. Specifically, this support wants to enable its users to:

* Deposit XLA _to_ Alpha Exchange _from_ the XLA Ledger

* Withdraw XLA _from_ Alpha Exchange _to_ the XLA Ledger

* Trade XLA with other currencies, such as BTC, USD, among others

## Prerequisites for Supporting XLA

To support XLA, Alpha Exchange must:

* Create and maintain new [accounts](#accounts)

* Create and maintain [balance sheets](#balance-sheets)

### Partial Payments

Before integrating, exchanges should be aware of the [partial payments](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Partial-Payments) feature. This feature allows XLA Ledger users to send successful payments that reduce the amount received instead of increasing the `SendMax`. 

#### Partial Payments Warning

When the [tfPartialPayment flag](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Partial-Payments#partial-flag) is enabled, the `Amount` field **_is not guaranteed to be the amount received_**. The `delivered_amount` field of a payment's metadata indicates the amount of currency actually received by the destination account. When receiving a payment, use `delivered_amount` instead of the Amount field to determine how much your account received instead.

**Warning:** Be aware that malicious actors could exploit this. For more information, see [Partial Payments](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Partial-Payments).

### Accounts

XLA is held in _accounts_ (also referred to as _wallets_ or _addresses_  ) on the XLA Ledger. Accounts on the XLA Ledger are different than accounts on other blockchain ledgers, such as Bitcoin, where accounts incur little to no overhead. In the XLA Ledger, account state is stored per ledger and accounts are [not easy to delete](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Accounts#deletion-of-accounts). To offset the costs associated with storing accounts, each account must hold a separate [reserve of XLA](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves) that cannot be sent to others. For these reasons, Ripple Alpha recommends that institutions not create excessive or needless accounts.

To follow Ripple Alpha's recommended best practices, Alpha Exchange should create at least two new accounts on the XLA Ledger. To minimize the risks associated with a compromised secret key, Ripple Alpha recommends creating _cold_, _hot_, and _warm_ accounts (these are sometimes referred to, respectively, as cold, hot, and warm wallets). The hot/warm/cold model is intended to balance security and convenience. Exchanges listing XLA should create the following accounts:

* A [_cold wallet_](#issuing-address) to securely hold the majority of XLA and customers' funds. For exchanges, this is also the address to which its users send [deposits](#deposit-xla-into-exchange).   To provide optimal security, this account's secret key should be offline.

    If a malicious actor compromises an exchange's cold wallet, the possible consequences are:

    * The malicious actor gets full access to all XLA in the cold wallet.

    * If the master key is compromised, the malicious actor can irrevocably take control of the cold wallet forever (by disabling the master key and setting a new regular key or signer list). This would also give the malicious actor control over all future XLA received by the cold wallet.

        * If this happens, the exchange has to make a new cold wallet address and tell its customers the new address.

    * If the regular key or signer list are compromised, the exchange can regain control of the cold wallet. However, some of a malicious actor's actions cannot easily be undone:

        * The malicious actor could issue currency in the XLA Ledger by using the cold wallet, but that currency should not be valued by anyone (unless the exchange explicitly stated it was also a gateway).

        * If a malicious actor sets the asfRequireAuth flag for the account, that cannot be unset, although this only relates to issuing currency and should not affect an exchange that is not also a gateway. Any other settings a malicious actor sets or unsets with a master key can be reverted.

* One or more [_hot wallets_](#operational-addresses) to conduct the day-to-day business of managing customers' XLA withdrawals and deposits. For example, with a hot wallet, exchanges can securely support these types of automated XLA transfers. Hot wallets need to be online to service instant withdrawal requests.

    For more information about the possible consequences of a compromised hot wallet, see [Operational Account Compromise](#operational-address-compromise).

* Optionally, one or more warm wallets to provide an additional layer of security between the cold and hot wallets. Unlike a hot wallet, the secret key of a warm wallet does not need to be online. Additionally, you can distribute the secret keys for the warm wallet to several different people and implement [multi-signing](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Multi-Signing) to increase security.

    For more information about the possible consequences of a compromised warm wallet, see [Standby Account Compromise](#standby-address-compromise).


See also:

* [Creating Accounts](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Accounts#creating-accounts)

* [Reserves](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves)

### Balance Sheets

To custody its customers' XLA, Alpha Exchange must track each customer's XLA balance and its own holdings. To do this, Alpha Exchange must create and maintain an additional balance sheet or accounting system. The following table illustrates what this balance sheet might look like.

The new XLA Ledger accounts (_Alpha Hot_, _Alpha Warm_, _Alpha Cold_) are in the *User* column of the *XLA Balances on XLA Ledger* table.

The *Alpha Exchange XLA Balances* table represents new, additional balance sheet. Alpha Exchange’s software manages their users’ balances of XLA on this accounting system.


<table>
  <tr>
    <td><b><i>XLA Balances
on XLA Ledger</i></b></td>
    <td></td>
    <td></td>
    <td><b><i>Alpha Exchange
XLA Balances</i></b></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><b>User</b></td>
    <td><b>Balance</b></td>
    <td></td>
    <td><b>Acct #</b></td>
    <td><b>User</b></td>
    <td><b>Balance</b></td>
  </tr>
  <tr>
    <td>Dave</td>
    <td>25,000</td>
    <td></td>
    <td>123</td>
    <td>Alice</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Edward</td>
    <td>45,000</td>
    <td></td>
    <td>456</td>
    <td>Bob</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Charlie</td>
    <td>50,000</td>
    <td></td>
    <td>789</td>
    <td>Charlie</td>
    <td>0</td>
  </tr>
  <tr>
    <td><i>Alpha Hot</i></td>
    <td>0</td>
    <td></td>
    <td>...</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><i>Alpha Warm</i></td>
    <td>0</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><i>Alpha Cold</i></td>
    <td>0</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>...</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

#### XLA Amounts

Amounts of XLA are represented on the XLA Ledger as an unsigned integer count of _drops_, where one XLA is 1,000,000 drops. Ripple Alpha recommends that software store XLA balances as integer amounts of drops, and perform integer arithmetic on these values. However, user interfaces should present balances in units of XLA.

One drop (.000001 XLA) cannot be further subdivided. Keep this in mind when calculating and displaying FX rates between XLA and other assets.

#### On-Ledger and Off-Ledger

With exchanges like _Alpha Exchange_, XLA can be "on-ledger" or "off-ledger":

* **On-Ledger XLA**: XLA that can be queried through the public XLA Ledger by specifying the public [address](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Accounts#addresses) of the XLA holder. The counterparty to these balances is the XLA Ledger. For more information, see [XLA](https://github.com/ripple-alpha/ripple-alpha-core/wiki/XLA).

* **Off-Ledger XLA**: XLA that is held by the accounting system of an exchange and can be queried through the exchange interface. Off-ledger XLA balances are credit-based. The counterparty is the exchange holding the XLA.

    Off-ledger XLA balances are traded between the participants of an exchange. To support these trades, the exchange must hold a balance of _on-ledger XLA_ equal to the aggregate amount of _off-ledger XLA_ that it makes available for trade.


## Flow of Funds

The remaining sections describe how funds flow through the accounts managed by Alpha Exchange as its users begin to deposit, trade, and redeem XLA balances. To illustrate the flow of funds, this document uses the tables introduced in the ["Balance Sheets" section](#balance-sheets).

There are four main steps involved in an exchange's typical flow of funds:

1. [Deposit XLA into Exchange](#deposit-xla-into-exchange)

2. [Rebalance XLA Holdings](#rebalance-xla-holdings)

3. [Withdraw XLA from Exchange](#withdraw-xla-from-exchange)

4. [Trade XLA on the Exchange](#trade-xla-on-the-exchange)


This list does not include the [prerequisites](#prerequisites-for-supporting-xla) required of an exchange.

At this point, _Alpha Exchange_ has created [hot, warm, and cold wallets](#accounts) on the XLA Ledger and added them to its balance sheet, but has not accepted any deposits from its users.


<table>
  <tr>
    <td><b><i>XLA Balances
on XLA Ledger</i></b></td>
    <td></td>
    <td></td>
    <td><b><i>Alpha Exchange
XLA Balances</i></b></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><b>User</b></td>
    <td><b>Balance</b></td>
    <td></td>
    <td><b>Acct #</b></td>
    <td><b>User</b></td>
    <td><b>Balance</b></td>
  </tr>
  <tr>
    <td>Dave</td>
    <td>25,000</td>
    <td></td>
    <td>123</td>
    <td>Alice</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Edward</td>
    <td>45,000</td>
    <td></td>
    <td>456</td>
    <td>Bob</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Charlie</td>
    <td>50,000</td>
    <td></td>
    <td>789</td>
    <td>Charlie</td>
    <td>0</td>
  </tr>
  <tr>
    <td><i>Alpha Hot</i></td>
    <td>0</td>
    <td></td>
    <td>...</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><i>Alpha Warm</i></td>
    <td>0</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><i>Alpha Cold</i></td>
    <td>0</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>...</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>


### Deposit XLA into Exchange

To track [off-ledger XLA balances](#on-ledger-and-off-ledger), exchanges need to create new [balance sheets](#balance-sheets) (or similar accounting systems). The following table illustrates the balance changes that take place on Alpha Exchange's new balance sheet as users begin to deposit XLA.

A user named Charlie wants to deposit 50,000 XLA to Alpha Exchange. Doing this involves the following steps:

1. Charlie submits a payment of 50,000  XLA (by using RippleAlphaAPI or similar software) to Alpha Exchange's [cold wallet](#accounts).

    a. Charlie adds an identifier (in this case, `789`) to the payment to associate it with his account at Alpha Exchange. This is called a [_destination tag_](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Become-An-Xla-Ledger-Gateway#source-and-destination-tags). (To use this, Alpha Exchange should have set the asfRequireDest flag on all of its accounts to require all incoming payments to have a destination tag like Charlie's.

2. The software at Alpha Exchange detects the incoming payment, and recognizes `789` as the destination tag for Charlie’s account.

3. When it detects the incoming payment, Alpha Exchange's software updates its balance sheet to indicate that the 50,000 XLA it received is controlled by Charlie.

    Charlie can now use up to 50,000 XLA on the exchange. For example, he can create offers to trade XLA with BTC or any of the other currencies Alpha Exchange supports.

<table>
  <tr>
    <td><b><i>XLA Balances
on XLA Ledger</i></b></td>
    <td></td>
    <td></td>
    <td><b><i>Alpha Exchange
XLA Balances</i></b></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><b>User</b></td>
    <td><b>Balance</b></td>
    <td></td>
    <td><b>Acct #</b></td>
    <td><b>User</b></td>
    <td><b>Balance</b></td>
  </tr>
  <tr>
    <td>Dave</td>
    <td>25,000</td>
    <td></td>
    <td>123</td>
    <td>Alice</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Edward</td>
    <td>45,000</td>
    <td></td>
    <td>456</td>
    <td>Bob</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Charlie</td>
    <td><s>100,000</s>
<br>50,000</td>
    <td></td>
    <td>789</td>
    <td>Charlie</td>
    <td><s>0</s>
<br>50,000</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Alpha Hot</td>
    <td>0</td>
    <td></td>
    <td>...</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Alpha Warm</td>
    <td>0</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Alpha Cold</td>
    <td><s>0</s>
<br>50,000</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>...</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>


### Trade XLA on the Exchange

Alpha Exchange users (like Charlie) can trade credit-based balances on Alpha Exchange. Alpha Exchange should keep track of user balances on its new balance sheet as these trades are made. These trades are _off-ledger_ and independent from the XLA Ledger, so the balance changes are not recorded on the XLA Ledger.


### Rebalance XLA Holdings

Exchanges can adjust the balances between their hot and cold wallets at any time. Each balance adjustment consumes a [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost), but does not otherwise affect the aggregate balance of all the accounts. The aggregate, on-ledger balance should always exceed the total balance available for trade on the exchange. (The excess should be enough to cover the XLA Ledger's transaction costs.)

The following table demonstrates a balance adjustment of 80,000 XLA (via a Payment transaction on the XLA Ledger) between Alpha Exchange's cold wallet and its hot wallet, where the cold wallet was debited and the hot wallet was credited. If the payment were reversed (debiting the hot wallet and crediting the cold wallet), the hot wallet balance would decrease. Balance adjustments like these allow an exchange to limit the risks associated with holding XLA in online hot wallets.


<table>
  <tr>
    <td><b><i>Alpha Exchange XLA
Off-Ledger Balances</i></b></td>
    <td></td>
    <td></td>
    <td></td>
    <td><b><i>Alpha Exchange XLA On-Ledger Balances</i></b></td>
    <td></td>
  </tr>
  <tr>
    <td><b>Acct #</b></td>
    <td><b>User</b></td>
    <td><b>Balance</b></td>
    <td></td>
    <td><b>XLA Ledger Account</b></td>
    <td><b>Balance</b></td>
  </tr>
  <tr>
    <td>123</td>
    <td>Alice</td>
    <td>80,000</td>
    <td></td>
    <td>Hot</td>
    <td><s>0</s>
<br>80,000</td>
  </tr>
  <tr>
    <td>456</td>
    <td>Bob</td>
    <td>50,000</td>
    <td></td>
    <td>Warm</td>
    <td>0</td>
  </tr>
  <tr>
    <td>….</td>
    <td></td>
    <td></td>
    <td></td>
    <td>….</td>
    <td></td>
  </tr>
  <tr>
    <td>789</td>
    <td>Charlie</td>
    <td>50,000</td>
    <td></td>
    <td>Cold</td>
    <td><s>180,000</s>
<br>100,000</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>...</td>
    <td></td>
    <td></td>
    <td></td>
    <td>...</td>
    <td></td>
  </tr>
</table>


### Withdraw XLA from Exchange

Withdrawals allow an exchange's users to move XLA from the exchange's off-ledger balance sheet to an account on the XLA Ledger.

In this example, Charlie withdraws 25,000 XLA from Alpha Exchange. This involves the following steps:

1. Charlie initiates the process on Alpha Exchange’s website. He provides instructions to transfer 25,000 XLA to a specific account on the XLA Ledger (named "Charlie XLA Ledger" in the following table).

2. In response to Charlie’s instructions, Alpha Exchange does the following:

    a. Debits the amount (25,000 XLA) from Charlie’s account on its off-ledger balance sheet

    b. Submits a payment on the XLA Ledger for the same amount (25,000 XLA), from Alpha Exchange's hot wallet to Charlie’s XLA Ledger account


<table>
  <tr>
    <td><b><i>XLA Ledger On-Ledger XLA Balances</td>
    <td></td>
    <td></td>
    <td><b><i>Alpha Exchange XLA
Off-Ledger Balances</td>
    <td></td>
    <td></td>
    <td></td>
    <td><b><i>Alpha Exchange XLA On-Ledger Balances</td>
    <td></td>
  </tr>
  <tr>
    <td><b>User</td>
    <td><b>Balance</td>
    <td></td>
    <td><b>Acct #</td>
    <td><b>User</td>
    <td><b>Balance</td>
    <td></td>
    <td><b>XLA Ledger Account</td>
    <td><b>Balance</td>
  </tr>
  <tr>
    <td>Dave</td>
    <td>25,000</td>
    <td></td>
    <td>123</td>
    <td>Alice</td>
    <td>80,000</td>
    <td></td>
    <td>Hot</td>
    <td><s>80,000</s>
<br>55,000</td>
  </tr>
  <tr>
    <td>Edward</td>
    <td>45,000</td>
    <td></td>
    <td>456</td>
    <td>Bob</td>
    <td>50,000</td>
    <td></td>
    <td>Warm</td>
    <td>0</td>
  </tr>
  <tr>
    <td>….</td>
    <td></td>
    <td></td>
    <td>….</td>
    <td></td>
    <td></td>
    <td></td>
    <td>….</td>
    <td></td>
  </tr>
  <tr>
    <td>Charlie XLA Ledger</td>
    <td><s>50,000</s>
<br>75,000</td>
    <td></td>
    <td>789</td>
    <td>Charlie</td>
    <td><s>50,000</s>
<br>25,000</td>
    <td></td>
    <td>Cold</td>
    <td>100,000</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>...</td>
    <td></td>
    <td></td>
    <td>...</td>
    <td></td>
    <td></td>
    <td></td>
    <td>...</td>
    <td></td>
  </tr>
</table>

## Issuing Address

The issuing address is like a vault. Partners, customers, and operational addresses create accounting relationships (trust lines) to the issuing address, but this address sends as few transactions as possible. Periodically, a human operator creates and signs a transaction from the issuing address to refill the balances of a standby or operational address. Ideally, the secret key used to sign these transactions should never be accessible from any internet-connected computer.

Unlike a vault, the issuing address can receive payments directly from customers and partners. Since all transactions in the XLA Ledger are public, automated systems can monitor for payments to the issuing address without needing a secret key.

### Issuing Address Compromise

If a malicious actor learns the secret key behind a institution's issuing address, that actor can create new issuances without limit and trade them in the decentralized exchange. This would make it difficult for the financial institution to distinguish legitimately-obtained issuances and redeem them fairly. If a financial institution loses control of its issuing address, the institution must create a new issuing address, and all users who have accounting relationships with the old issuing address must create new accounting relationships with the new address.

### Multiple Issuing Addresses

A financial institution can issue more than one currency in the XLA Ledger from a single issuing address. However, there are some settings that apply equally to all currencies issued from an address, including the percentage for [transfer fees](transfer-fees.html) and the [global freeze](freezes.html) status. If the financial institution wants the flexibility to manage settings differently for each currency, the institution must use a different issuing address for each currency.

## Operational Addresses

An operational address is like a cash register. It makes payments on behalf of the institution by transferring issuances to customers and partners. To sign transactions automatically, the secret key for an operational address must be stored on a server that is connected to the internet. (The secret key can be stored encrypted, but the server must decrypt it to sign transactions.) Customers and partners do not, and should not, create accounting relationships with an operational address.

Each operational address has a limited balance of issuances. When the balance of an operational address gets low, the financial institution refills it by sending a payment from the issuing address or a standby address.

### Operational Address Compromise

If a malicious actor learns the secret key behind an operational address, the financial institution can only lose as much currency as that operational address holds. The institution can switch to a new operational address with no action from customers and partners.


## Standby Addresses

Another optional step that an institution can take to balance risk and convenience is to use "standby addresses" as an intermediate step between the issuing address and operational addresses. The institution can fund additional XLA Ledger addresses as standby addresses, whose keys are not stored online, but are entrusted to different trusted users.

When an operational address is running low on funds, a trusted user can use a standby address to refill the operational address's balance. When a standby addresses run low on funds, the institution can use the issuing address to send more currency to a standby address in a single transaction, and the standby addresses can distribute that currency among themselves if necessary. This improves security of the issuing address, allowing it to make fewer total transactions, without leaving too much money in the control of a single automated system.

As with operational addresses, a standby address must have an accounting relationship with the issuing address, and not with customers or partners. All precautions that apply to operational addresses also apply to standby addresses.

### Standby Address Compromise

If a standby address is compromised, the consequences are like an operational address being compromised. A malicious actor can steal any balances possessed by the standby address, and the financial institution can change to a new standby address with no action from customers and partners.

