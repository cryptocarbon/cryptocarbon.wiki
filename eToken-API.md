## General information
### Single asset specification
* `symbol` - `bytes32` unique asset identifier, used in every function call. **Note:** in string representation case sensitive!
* `totalSupply` - `uint` amount of tokens in circulation;
* `baseUnit` - `uint8` number digits in fractional part. Example: baseUnit 2 means that 105 tokens should be treated as 1.05;
* `isReissuable` - `bool` is it allowed to issue new tokens;
* `name` - `string` informational field;
* `description` - `string` informational field;
* `owner` - `address` asset issuer address.

## Reference
* [Asset related data](#asset-related-data)
  * [isCreated](#etokeniscreated)
  * [baseUnit](#etokenbaseunit)
  * [name](#etokenname)
  * [description](#etokendescription)
  * [isReissuable](#etokenisreissuable)
  * [owner](#etokenowner)
  * [totalSupply](#etokentotalsupply)
* [Account related data](#account-related-data)
  * [balanceOf](#etokenbalanceOf)
  * [allowance](#etokenallowance)
* [Transfers](#transfers)
  * [transfer](#etokentransfer)
  * [transferWithReference](#etokentransferwithreference)
  * [transferToICAP](#etokentransfertoicap)
  * [transferToICAPWithReference](#etokentransfertoicapwithreference)
* [Allowances](#allowances)
  * [approve](#etokenapprove)
  * [transferFrom](#etokentransferfrom)
  * [transferFromWithReference](#etokentransferfromwithreference)
* [Events](#events)
  * [Transfer](#transfer)
  * [TransferToICAP](#transfertoicap)
  * [Approve](#approve)

## Collecting data (assuming that synchronous requests are used)
### Asset related data

#### eToken.isCreated

    eToken.isCreated(symbol);

Check if an asset is created.

##### Parameters

1. `String` - string representation of symbol, or symbol hex.

##### Returns

`Boolean` - `true` if asset is created, `false` otherwise.

##### Example

```js
var result = eToken.isCreated("EXMPL");
console.log(result); // true

result = eToken.isCreated("0x45584d504c000000000000000000000000000000000000000000000000000000");
console.log(result); // true
```

***

#### eToken.baseUnit

    eToken.baseUnit(symbol);

Get asset base unit.

##### Parameters

1. `String` - string representation of symbol, or symbol hex.

##### Returns

`BigNumber` - number of digits in fractional part that.

##### Example

```js
var result = eToken.baseUnit("EXMPL");
console.log(result.valueOf()); // 2
```

***

#### eToken.name

    eToken.name(symbol);

Get asset name.

##### Parameters

1. `String` - string representation of symbol, or symbol hex.

##### Returns

`String` - asset name.

##### Example

```js
var result = eToken.name("EXMPL");
console.log(result); // "Example"
```

***

#### eToken.description

    eToken.description(symbol);

Get asset description.

##### Parameters

1. `String` - string representation of symbol, or symbol hex.

##### Returns

`String` - asset description.

##### Example

```js
var result = eToken.description("EXMPL");
console.log(result); // "eToken example currency"
```

***

#### eToken.isReissuable

    eToken.isReissuable(symbol);

Check if issuer is allowed to issue new tokens.

##### Parameters

1. `String` - string representation of symbol, or symbol hex.

##### Returns

`Boolean` - `true` if new tokens can be issued, `false` otherwise.

##### Example

```js
var result = eToken.isReissuable("EXMPL");
console.log(result); // false
```

***

#### eToken.owner

    eToken.owner(symbol);

Get asset owner address.

##### Parameters

1. `String` - string representation of symbol, or symbol hex.

##### Returns

`String` - asset owner address.

##### Example

```js
var result = eToken.owner("EXMPL");
console.log(result); // "0xd0b3e80c208a5a91baffe2216e62a1616c38d3bb"
```

***

#### eToken.totalSupply

    eToken.totalSupply(symbol);

Get amount of asset tokens in circulation.

##### Parameters

1. `String` - string representation of symbol, or symbol hex.

##### Returns

`BigNumber` - amount of tokens in circulation.

##### Example

```js
var result = eToken.totalSupply("EXMPL");
console.log(result.toNumber()); // 100000000
```

***

### Account related data

#### eToken.balanceOf

    eToken.balanceOf(account, symbol);

Get balance of asset tokens on specified account.

##### Parameters

1. `String` - valid Ethereum address;
2. `String` - string representation of symbol, or symbol hex.

##### Returns

`BigNumber` - amount of tokens on account.

##### Example

```js
var result = eToken.balanceOf("0x53786e5722f854a62783395dcdc27d633a9b063e", "EXMPL");
console.log(result.toNumber()); // 119000
```

***

#### eToken.[allowance](#allowances)

    eToken.allowance(holder, spender, symbol);

Check the sum of tokens that spender is allowed to transfer from holder.

##### Parameters

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `String` - string representation of symbol, or symbol hex.

##### Returns

`BigNumber` - remaining sum of tokens that is allowed to be spent.

##### Example

```js
var result = eToken.allowance("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", "EXMPL");
console.log(result.toNumber()); // 3000
```

***

## Performing operations (assuming that synchronous requests are used)
### Transfers

#### eToken.transfer

    eToken.transfer(to, value, symbol, {gas: 150000});

Send tokens to account.

##### Parameters

1. `String` - valid Ethereum address;
2. `Mixed` - number of tokens to send;
3. `String` - string representation of symbol, or symbol hex.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var baseUnit = eToken.baseUnit("EXMPL").toNumber();
var amountWithBaseUnit = 12;
var amountOfTokens = amountWithBaseUnit * (Math.pow(10, baseUnit)); // 12 * 10^2 = 1200
var success = eToken.transfer.call("0x28fCebB90035e25136D1887B6F0851D41281da20", amountOfTokens, "EXMPL", {gas: 150000});
console.log(success); // true
eToken.transfer("0x28fCebB90035e25136D1887B6F0851D41281da20", amountOfTokens, "EXMPL", {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 122000;
2. To existing account — 42000;
3. With enabled proxy contract — +3000.

##### Emit events

1. [Transfer](#transfer)

***

#### eToken.transferWithReference

    eToken.transferWithReference(to, value, symbol, reference, {gas: 150000});

Send tokens to account with informational text reference.

##### Parameters

1. `String` - valid Ethereum address;
2. `Mixed` - number of tokens to send;
3. `String` - string representation of symbol, or symbol hex;
4. `String` - informational text. **Note:** longer reference will result in a bigger gas usage.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = eToken.transferWithReference.call("0x28fCebB90035e25136D1887B6F0851D41281da20", 1200, "EXMPL", "Invoice#00318221", {gas: 150000});
console.log(success); // true
eToken.transferWithReference("0x28fCebB90035e25136D1887B6F0851D41281da20", 1200, "EXMPL", "Invoice#00318221", {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 123000;
2. To existing account — 43000;
3. With enabled proxy contract — +3000.

##### Emit events

1. [Transfer](#transfer)

***

#### eToken.transferToICAP

    eToken.transferToICAP(to, value, {gas: 150000});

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
var success = eToken.transferToICAP.call(to, 1200, {gas: 150000});
console.log(success); // true
eToken.transferToICAP(to, 1200, {gas: 150000});
```

##### Gas usage (less than)

1. To existing account — 65000;
2. With enabled proxy contract — +3000.

##### Emit events

1. [Transfer](#transfer)
1. [TransferToICAP](#transfertoicap)

***

#### eToken.transferToICAPWithReference

    eToken.transferToICAPWithReference(to, value, reference, {gas: 150000});

Send tokens to ICAP destination with informational text reference.

##### Parameters

1. `String` - indirect ICAP destination, or ICAP hex, 20 bytes long, **uppercase**;
2. `Mixed` - number of tokens to send;
3. `String` - informational text. **Note:** longer reference will result in a bigger gas usage.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var asset = "EXM";
var institution = "AMBI";
var client = "000000000";
var to = web3.eth.iban.fromBban(asset + institution + client).toString(); // "XE14EXMAMBI000000000"
var success = eToken.transferToICAPWithReference.call(to, 1200, "From eTokenExchange", {gas: 150000});
console.log(success); // true
eToken.transferToICAPWithReference(to, 1200, "From eTokenExchange", {gas: 150000});
```

##### Gas usage (less than)

1. To existing account — 68000;
2. With enabled proxy contract — +3000.

##### Emit events

1. [Transfer](#transfer)
1. [TransferToICAP](#transfertoicap)

***

### Allowances

#### eToken.approve

    eToken.approve(spender, value, symbol, {gas: 150000});

Allow another account to transfer your tokens.

##### Parameters

1. `String` - valid Ethereum address;
2. `Mixed` - sum of tokens that is allowed to be sent;
3. `String` - string representation of symbol, or symbol hex.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = eToken.approve.call("0x28fCebB90035e25136D1887B6F0851D41281da20", 3000, "EXMPL", {gas: 150000});
console.log(success); // true
eToken.approve("0x28fCebB90035e25136D1887B6F0851D41281da20", 3000, "EXMPL", {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 115000;
2. To existing account — 50000;
3. With enabled proxy contract — +3000.

##### Emit events

1. [Approve](#approve)

***

#### eToken.transferFrom

    eToken.transferFrom(from, to, value, symbol, {gas: 150000});

Send tokens from allowance to account.

##### Parameters

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `Mixed` - number of tokens to send;
4. `String` - string representation of symbol, or symbol hex.

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = eToken.transferFrom.call("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, "EXMPL", {gas: 150000});
console.log(success); // true
eToken.transferFrom("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, "EXMPL", {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 128000;
2. To existing account — 48000;
3. With enabled proxy contract — +3000.

##### Emit events

1. [Transfer](#transfer)

***

#### eToken.transferFromWithReference

    eToken.transferFromWithReference(from, to, value, symbol, reference, {gas: 150000});

Send tokens from allowance to account with informational text reference.

##### Parameters

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `Mixed` - number of tokens to send;
4. `String` - string representation of symbol, or symbol hex;
5. `String` - informational text. **Note:** longer reference will result in a bigger gas usage. 

##### Call returns

`Boolean` - `true` if operation will be successful, `false` otherwise.

##### Example

```js
var success = eToken.transferFromWithReference.call("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, "EXMPL", "Subscription#113", {gas: 150000});
console.log(success); // true
eToken.transferFromWithReference("0x28fCebB90035e25136D1887B6F0851D41281da20", "0x53786e5722f854a62783395dcdc27d633a9b063e", 1200, "EXMPL", "Subscription#113", {gas: 150000});
```

##### Gas usage (less than)

1. To new account — 131000;
2. To existing account — 50000;
3. With enabled proxy contract — +3000.

##### Emit events

1. [Transfer](#transfer)

***

## Events

#### Transfer

    eToken.Transfer({from: from, to: to, symbol: symbol}, handler);

Emitted when any kind of transfer is successful.

##### Filter parameters (optional)

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `String` - string representation of symbol, or symbol hex.

##### Additional data

1. `value` - `BigNumber` - amount of tokens that was sent;
2. `reference` - `String` - informational text as specified in `WithReference` operations, or empty string.

##### Example

```js
var handler = function(_, event) {
  console.log(event.args);
};
// var allEvents = eToken.Transfer(handler);
var events = eToken.Transfer({from: "0x53786e5722f854a62783395dcdc27d633a9b063e", to: "0x28fCebB90035e25136D1887B6F0851D41281da20", symbol: "EXMPL"}, handler);
eToken.transferWithReference("0x28fCebB90035e25136D1887B6F0851D41281da20", 1200, "EXMPL", "Invoice#00318221", {gas: 150000});
// Object {from: "0x53786e5722f854a62783395dcdc27d633a9b063e", to: "0x28fCebB90035e25136D1887B6F0851D41281da20", symbol: "0x45584d504c000000000000000000000000000000000000000000000000000000", value: e, reference: "Invoice#00318221"}
```

##### Triggers

* [transfer](#etokentransfer)
* [transferWithReference](#etokentransferwithreference)
* [transferFrom](#etokentransferfrom)
* [transferFromWithReference](#etokentransferfromwithreference)
* [transferToICAP](#etokentransfertoicap)
* [transferToICAPWithReference](#etokentransfertoicapwithreference)

***

#### TransferToICAP

    eToken.TransferToICAP({from: from, to: to, icap: icap}, handler);

Emitted when any kind of transfer is successful.

##### Filter parameters (optional)

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `String` - indirect ICAP destination, or ICAP hex, 20 bytes long, **uppercase**.

##### Additional data

1. `value` - `BigNumber` - amount of tokens that was sent;
2. `reference` - `String` - informational text as specified in `WithReference` operations, or empty string.

##### Example

```js
var handler = function(_, event) {
  console.log(event.args);
};
// var allEvents = eToken.TransferToICAP(handler);
var events = eToken.TransferToICAP({icap: "XE14EXMAMBI000000000"}, handler);
eToken.transferToICAPWithReference("XE14EXMAMBI000000000", 1200, "From eTokenExchange", {gas: 150000});
// Object {from: "0x53786e5722f854a62783395dcdc27d633a9b063e", to: "0xd0b3e80c208a5a91baffe2216e62a1616c38d3bb", icap: "0x58453430455850414d4249303030303030303030000000000000000000000000", value: e, reference: "From eTokenExchange"}
```

##### Triggers

* [transferToICAP](#etokentransfertoicap)
* [transferToICAPWithReference](#etokentransfertoicapwithreference)

***

#### Approve

    eToken.Approve({from: from, spender: spender, symbol: symbol}, handler);

Emitted when successful approve happen.

##### Filter parameters (optional)

1. `String` - valid Ethereum address;
2. `String` - valid Ethereum address;
3. `String` - string representation of symbol, or symbol hex.

##### Additional data

1. `value` - `BigNumber` - sum of tokens that is allowed to be sent.

##### Example

```js
var handler = function(_, event) {
  console.log(event.args);
};
// var allEvents = eToken.Approve(handler);
var events = eToken.Approve({to: "0x28fCebB90035e25136D1887B6F0851D41281da20", symbol: "EXMPL"}, handler);
eToken.approve("0x28fCebB90035e25136D1887B6F0851D41281da20", 3000, "EXMPL", {gas: 150000});
// Object {from: "0x53786e5722f854a62783395dcdc27d633a9b063e", to: "0x28fCebB90035e25136D1887B6F0851D41281da20", symbol: "0x45584d504c000000000000000000000000000000000000000000000000000000", value: e}
```

##### Triggers

* [approve](#etokenapprove)

***