# Fee estimate message

Different properties of a fee estimate message may have varying meanings based on their context. A description of each context is provided below.

### Message properties

##### ber
Base Effective Rate (BER) is the rate between the base currencies of source and destination networks (domains). 

> Example: If we are requesting a fee estimate to bridge from Polygon to Ethereum, BER would indicate the current ratio of MATIC/ETH

*This is a floating-point number represented by `uint256` and has a fixed precision of 18.*

##### ter
Token Effective Rate is the rate between the provided token (specified as the resourceID) and the base currency on the destination network (domain).

> Example: If we are requesting a fee estimate to pay the fee in UNI tokens when bridging from Polygon to Ethereum, TER would indicate the current ratio of UNI/ETH

*This is a floating-point number represented by `uint256` and has a fixed precision of 18.*

##### expiresAt
This property is a Unix timestamp that specifies the point in time until which the fee estimate is considered valid.

##### fromDomainID / toDomainID

These properties define source and destination networks (domains) for the issued fee estimate.

##### resourceID

This property defines resource being bridged for the issued fee estimate.

##### msgGasLimit

This property defines the maximum amount of gas units that should be spent on execution.

> msgGasLimit parameter is only being used for generic message requests 

##### sig

Signature of entire fee estimate message - signed by Fee Oracle identity key.

### EVM context

```
ber * 10^18:  uint256                   // BER
ter * 10^18:  uint256                   // TER
dstGasPrice:  uint256                   // 
expiresAt:    uint256                   // timestamp until this fee ticket is considered valid
fromDomainID: uint8 encoded as uint256  // source domain identifier
toDomainID:   uint8 encoded as uint256  // destination domain identifier
resourceID:   bytes32                   // unique resource identifier
msgGasLimit:  uint256 (not used)        // 
sig:          bytes(65 bytes)           // signature
```


### Substrate context

```
ber * 10^18:  uint256                   // BER
ter * 10^18:  uint256                   // TER
finalFee:     uint256                   // 
expiresAt:    uint256                   // timestamp until this fee ticket is considered valid
fromDomainID: uint8 encoded as uint256  // source domain identifier
toDomainID:   uint8 encoded as uint256  // destination domain identifier
resourceID:   bytes32                   // unique resource identifier
msgGasLimit:  uint256 (not used)        // 
sig:          bytes(65 bytes)           // signature
```