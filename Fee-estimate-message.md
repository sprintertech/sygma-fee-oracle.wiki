## Format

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
> msgGasLimit - this parameter is only being used for generic message requests 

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
> msgGasLimit - this parameter is only being used for generic message requests 