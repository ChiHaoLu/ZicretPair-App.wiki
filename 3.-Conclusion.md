## Report

### Gas Report

```
·----------------------------------|---------------------------|-------------|-----------------------------·
|       Solc version: 0.8.17       ·  Optimizer enabled: true  ·  Runs: 200  ·  Block limit: 30000000 gas  │
···································|···························|·············|······························
|  Methods                                                                                                 │
···············|···················|·············|·············|·············|···············|··············
|  Contract    ·  Method           ·  Min        ·  Max        ·  Avg        ·  # calls      ·  usd (avg)  │
···············|···················|·············|·············|·············|···············|··············
|  ZicretPair  ·  approvePair      ·          -  ·          -  ·      70148  ·            2  ·          -  │
···············|···················|·············|·············|·············|···············|··············
|  ZicretPair  ·  online           ·          -  ·          -  ·      68699  ·            2  ·          -  │
···············|···················|·············|·············|·············|···············|··············
|  ZicretPair  ·  requestPair      ·          -  ·          -  ·     114824  ·            2  ·          -  │
···············|···················|·············|·············|·············|···············|··············
|  ZicretPair  ·  sendSharingInfo  ·      28385  ·     181935  ·     105160  ·            4  ·          -  │
···············|···················|·············|·············|·············|···············|··············
|  Deployments                     ·                                         ·  % of limit   ·             │
···································|·············|·············|·············|···············|··············
|  ZicretPair                      ·          -  ·          -  ·    1029748  ·        3.4 %  ·          -  │
·----------------------------------|-------------|-------------|-------------|---------------|-------------·
```

### Coverage Report

```
  ZicretPair
    Unit Test
      ✔ Should go online successfully (123ms)
      ✔ Should request Pair successfully
      ✔ Should approve Pair successfully
      ✔ Should send SharingInfo successfully
      ✔ Should calculatePSI successfully (79ms)
      ✔ Should fail if the interesets duplicated
    E2E Test
      ✔ Should decrypt the SharingInfo successfully


  7 passing (289ms)

-----------------|----------|----------|----------|----------|----------------|
File             |  % Stmts | % Branch |  % Funcs |  % Lines |Uncovered Lines |
-----------------|----------|----------|----------|----------|----------------|
 contracts/      |      100 |    69.23 |      100 |    94.29 |                |
  ZicretPair.sol |      100 |    69.23 |      100 |    94.29 |        137,141 |
-----------------|----------|----------|----------|----------|----------------|
All files        |      100 |    69.23 |      100 |    94.29 |                |
-----------------|----------|----------|----------|----------|----------------|
```

## Appendix

### Business Model
- Users will be charged a fee when sending the SharingInfo

### Secuity Consideration

1. Replay the others' `EncryptedInfo` to create the higer `matchScore`. 
    - Low Risk: Because the user still has no idea what the ture information is.
3. Intentional person can exhaustivity calculate the hash to break the privacy which depends on PSI.
    - High Risk: Because the user's privacy may be exposed.
    - Solution: Use Homomorphic encryption or more complex algorithms to achieve the PSI calculation.


### Further Enhancement

- **Integrate with the SubGraph**: To process on-chain events in general way.
- **Enhanced Gitcoin Passport Integration**: User MUST need to update their Gitcoin Passport score in period.
- **Communication Request Handling**: Need a protocol for requests error handling, timeouts to prevent the denial of `pairRequest`.
- **Secure Communication**: Emphasize the privacy by integrate the **ZKP or Homomorphic Encryption** to ensure the user's address and private information will not be exposed.
- Front-End enhancement:
    - Give each `nowUsers` a key, to prevent duplicate showing.
    - Give new member `isBroken` to kick off the unused `nowUsers`.


## Development Reference

- [Gitcoin Passport Documentation](https://docs.passport.gitcoin.co/building-with-passport/passport-api/tutorials/gating-access-with-passport-scores)
- [Gitcoin Passport gating app](https://github.com/gitcoinco/passport-scorer/tree/main/examples/passport-gated-content-app)
- User can identify [on-chain](https://docs.passport.gitcoin.co/building-with-passport/tutorials/integrating-onchain-stamp-data) or [off-chain](https://docs.passport.gitcoin.co/building-with-passport/introduction#passport-api)