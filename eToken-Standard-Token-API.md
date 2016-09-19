## General information
It is possible to interact with any eToken asset through the [standard token API](https://github.com/ethereum/EIPs/issues/20) as long as the specific asset have this option enabled. It is achieved through the deployment of additional contract for the asset that serves as a proxy. In the eToken environment we call it a **proxy contract**. Proxy contract may implement additional features, but the main point is that it implements Ethereum Standard Token interface. With this approach it is possible to use any eToken asset with official Ethereum wallet aka Mist browser. Valid operations on main eToken contract will trigger events in proxy contract and vice versa.

## Reference
* [Asset related data](#asset-related-data)
  * [symbol](#proxysymbol)
  * [totalSupply](#proxytotalsupply)
* [Account related data](#account-related-data)
  * [balanceOf](#proxybalanceOf)
  * [allowance](#proxyallowance)
* [Transfers](#transfers)
  * [transfer](#proxytransfer)
  * [transferWithReference](#proxytransferwithreference)
* [Allowances](#allowances)
  * [approve](#proxyapprove)
  * [transferFrom](#proxytransferfrom)
  * [transferFromWithReference](#proxytransferfromwithreference)
* [Events](#events)
  * [Transfer](#transfer)
  * [Approve](#approve)

## Collecting data (assuming that synchronous requests are used)
### Asset related data

#### proxy.symbol

    proxy.symbol();

Get the asset identifier that current proxy is operating with.

##### Returns

`String` - symbol hex.

##### Example

```js
var result = proxy.symbol();
console.log(web3.toAscii(result)); // "EXMPL"
```

***

#### proxy.totalSupply

    proxy.totalSupply();

Get amount of tokens in circulation.

##### Returns

`BigNumber` - amount of tokens in circulation.

##### Example

```js
var result = proxy.totalSupply();
console.log(result.toNumber()); // 100000000
```

***

### Account related data

#### proxy.balanceOf

    proxy.balanceOf(account);

Get balance of tokens on specified account.

##### Parameters

1. `String` - valid Ethereum address.

##### Returns

`BigNumber` - amount of tokens on account.

##### Example

```js
var result = proxy.balanceOf("0x53786e5722f854a62783395dcdc27d633a9b063e");
console.log(result.toNumber()); // 119000
```

***

#### proxy.[allowance](#allowances)

    proxy.allowance(holder, spender);

Check the sum of tokens that spender is allowed to transfer from holder.

##### Parameters

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address.

##### Returns

`BigNumber` - remaining sum of tokens that is allowed to be spent.

##### Example

```js
var result = proxy.allowance("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e");
console.log(result.toNumber()); // 3000
```

***

## Performing operations (assuming that synchronous requests are used)
### Transfers

#### proxy.transfer

    proxy.transfer(to, value, {gas: 150000});

Send tokens to account.

##### Parameters

1. `String` - valid Ethereum address;
2. `Mixed` - number of tokens to send.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var baseUnit = eToken.baseUnit("EXMPL").toNumber();
var amountWithBaseUnit = 12;
var amountOfTokens = amountWithBaseUnit * (Math.pow(10, baseUnit)); // 12 * 10^2 = 1200
var success = proxy.transfer.call("0x28fCebB90035e25136D1887B6F0851D41281da20", amountOfToken, {gas: 150000});
console.log(success); // true
eToken.transfer("0x28fCebB90035e25136D1887B6F0851D41281da20", amountOfTokens, {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 126000;
2. To existing account — 46000.

##### Emit events

1. _eTokenTransfer_
2. [Transfer](#transfer)

***

#### proxy.transferWithReference

    proxy.transferWithReference(to, value, reference, {gas: 150000});

Send tokens to account with informational text reference.

##### Parameters

1. `String` - valid Ethereum address;
2. `Mixed` - number of tokens to send;
3. `String` - informational text. **Note:** longer reference will result in a bigger gas usage.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = proxy.transferWithReference.call("0x28fCebB90035e25136D1887B6F0851D41281da20", 1200, "Invoice#00318221", {gas: 150000});
console.log(success); // true
proxy.transferWithReference("0x28fCebB90035e25136D1887B6F0851D41281da20", 1200, "Invoice#00318221", {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 128000;
2. To existing account — 48000.

##### Emit events

1. _eTokenTransfer_
2. [Transfer](#transfer)

***

#### proxy.transferToICAP

    proxy.transferToICAP(to, value, {gas: 150000});

Send tokens to ICAP destination.

##### Parameters

1. `String` - indirect ICAP destination, or ICAP hex, 20 bytes long, **uppercase**;
2. `Mixed` - number of tokens to send.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var asset = "EXM";
var institution = "AMBI";
var client = "000000000";
var to = web3.eth.iban.fromBban(asset + institution + client).toString(); // "XE14EXMAMBI000000000"
var success = proxy.transferToICAP.call(to, 1200, {gas: 150000});
console.log(success); // true
proxy.transferToICAP(to, 1200, {gas: 150000});
```

##### Gas usage (less than)

1. To existing account — 69000.

##### Emit events

1. _eTokenTransfer_
2. [Transfer](#transfer)
3. _eTokenTransferToICAP_

***

### Allowances

#### proxy.approve

    proxy.approve(spender, value, {gas: 150000});

Allow another account to transfer your tokens.

##### Parameters

1. `String` - valid Ethereum address;
2. `Mixed` - sum of tokens that is allowed to be sent.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = proxy.approve.call("0x28fCebB90035e25136D1887B6F0851D41281da20", 3000, {gas: 150000});
console.log(success); // true
proxy.approve("0x28fCebB90035e25136D1887B6F0851D41281da20", 3000, {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 119000;
2. To existing account — 54000.

##### Emit events

1. _eTokenApprove_
2. [Approve](#approve)

***

#### proxy.transferFrom

    proxy.transferFrom(from, to, value, {gas: 150000});

Send tokens from allowance to account.

##### Parameters

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `Mixed` - number of tokens to send.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = proxy.transferFrom.call("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, {gas: 150000});
console.log(success); // true
proxy.transferFrom("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 133000;
2. To existing account — 53000.

##### Emit events

1. _eTokenTransfer_
2. [Transfer](#transfer)

***

#### proxy.transferFromWithReference

    proxy.transferFromWithReference(from, to, value, reference, {gas: 150000});

Send tokens from allowance to account with informational text reference.

##### Parameters

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `Mixed` - number of tokens to send;
4. `String` - informational text. **Note:** longer reference will result in a bigger gas usage. 

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = proxy.transferFromWithReference.call("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, "Subscription#113", {gas: 150000});
console.log(success); // true
proxy.transferFromWithReference("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, "Subscription#113", {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 136000;
2. To existing account — 56000.

##### Emit events

1. _eTokenTransfer_
2. [Transfer](#transfer)

***

## Events

#### Transfer

    proxy.Transfer({from: from, to: to}, handler);

Emitted when any kind of transfer is successful.

##### Filter parameters (optional)

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address.

##### Additional data

1. `value` - `BigNumber` - amount of tokens that was sent;
2. `reference` - `String` - informational text as specified in `WithReference` operations, or empty string.

##### Example

```js
var handler = function(_, event) {
  console.log(event.args);
};
// var allEvents = proxy.Transfer(handler);
var events = proxy.Transfer({from: "0x53786e5722f854a62783395dcdc27d633a9b063e", to: "0x28fCebB90035e25136D1887B6F0851D41281da20"}, handler);
proxy.transferWithReference("0x28fCebB90035e25136D1887B6F0851D41281da20", 1200, "Invoice#00318221", {gas: 150000});
// Object {from: "0x53786e5722f854a62783395dcdc27d633a9b063e", to: "0x28fCebB90035e25136D1887B6F0851D41281da20", value: e, reference: "Invoice#00318221"}
```

##### Triggers

* _eTokenTransfer_
* [transfer](#proxytransfer)
* [transferWithReference](#proxytransferwithreference)
* [transferFrom](#proxytransferfrom)
* [transferFromWithReference](#proxytransferfromwithreference)

***

#### Approve

    proxy.Approve({from: from, spender: spender}, handler);

Emitted when a successful approve happen.

##### Filter parameters (optional)

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address.

##### Additional data

1. `value` - `BigNumber` - sum of tokens that is allowed to be sent.

##### Example

```js
var handler = function(_, event) {
  console.log(event.args);
};
// var allEvents = proxy.Approve(handler);
var events = proxy.Approve({to: "0x28fCebB90035e25136D1887B6F0851D41281da20"}, handler);
proxy.approve("0x28fCebB90035e25136D1887B6F0851D41281da20", 3000, {gas: 150000});
// Object {from: "0x53786e5722f854a62783395dcdc27d633a9b063e", to: "0x28fCebB90035e25136D1887B6F0851D41281da20", value: e}
```

##### Triggers

* _eTokenApprove_
* [approve](#proxyapprove)

***