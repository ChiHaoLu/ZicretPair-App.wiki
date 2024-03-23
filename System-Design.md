## System Design

### Glossary

| Term | Definition | 
| :--------: | -------- |
| ZicretPair Board | A website that user can <br/> 1. build their `LocalProfile` and deploy its cypher text(`EncryptedInfo`). <br/> 2. browse others' `EncryptedInfo` and `Default Humanity Score`. <br/> 3. calculate the `matchScore` with PSI. <br/> 4. send `pairRequest` to preferred user. <br/> 5. listen on the `pairRequest` whose target is himself/herself. <br/> 6.  produce `pairApprovement` with ECDH and send it to requester. |
| online | To avoid the requester's `pairRequest` being ignored, ZicretPair Board will only fetch the users' `EncryptedInfo` who deploy after requester.|
| [Gitcoin Passport](https://passport.gitcoin.co/) | Gitcoin Passport is an identity verification application. It enables users to collect verifiable credentials or Stamps, that prove their identity and trustworthiness without exposing personally identifying information, which presented in `Default Humanity Score`.|
|[PSI](https://en.wikipedia.org/wiki/Private_set_intersection)|Private set intersection is a secure multiparty computation cryptographic technique that allows two parties holding sets to compare encrypted versions of these sets in order to compute the intersection. In this scenario, neither party reveals anything to the counterparty except for the elements in the intersection.|
|[ECDH](https://en.wikipedia.org/wiki/Elliptic-curve_Diffie%E2%80%93Hellman)|Elliptic-curve Diffie–Hellman (ECDH) is a key agreement protocol that allows two parties, each having an elliptic-curve public–private key pair, to establish a shared secret over an insecure channel. This shared secret may be directly used as a key, or to derive another key. The key, or the derived key, can then be used to encrypt subsequent communications using a symmetric-key cipher. It is a variant of the Diffie–Hellman protocol using elliptic-curve cryptography.|

### Workflow

![Zicret Pair](https://hackmd.io/_uploads/SJYcBFuRa.png)

1. Molly logins and connects to the Gitcoin Passport with her EVM-compatible account (e.g. Optimism, Linea), and updates her score.
4. Molly creates her personal profile in `ZicretPair Board`, then encrypts `privateInfo` to get the `EncryptedInfo`, which will be used for PSI calculation.
```json
LocalProfile = {
    "publicInfo": {
        "MBTI": "ESTJ"
    },
    "privateInfo": {
        "personalInfo": {
            "twitter": "molly_1234",
            "name": "Molly"
        },
        "matchInfo": {
            "gender": "Female",
            "nation": "Taiwan",
            "town": "Taipei",
            "age": "2x",
            "interest": ["i1", "i2", "i4"]
        },
        "matchRequest": {
            "gender": "Male",
            "nation": "Any",
            "town": "Any",
            "age": "3x",
            "interest": ["i1", "i2", "i4", "i6", "i8", "i10"]
        }    
    }
}

EncryptedInfo = {
    "publicInfo": { ... },
    "privateInfo": { ... }
}
```
3. Deploy `EncryptedInfo` to the ZicretPair.
3. Molly grabs each **online** user's `EncryptedInfo`, loads their `Default Humanity Score`, and calculates the `matchScore` with PSI.
4. If there is somebody's `matchScore` satisfying Molly's requirement, she can send `pairRequest` to this user (assume it is Alfred). The `pairRequest` will including the public value of Diffie Hellman Key Exchange.
```json
pairRequest = {
    "target": <Alfred's Address>,
    "pubKey": <Molly's Public Key>,
    "encryptedInfo": <Molly's EncryptedInfo>
}
```
6. When receiving a `pairRequest`, Alfred can calculate the `matchScore` for his and Molly's `EncryptedInfo`. *At this time, they haven't known each other's private information.*
5. If the `matchScore` of Molly's `EncryptedInfo` satisfies Alfred's requirement, he can send an `pairApprovement` to Molly.
```json
pairApprovement = {
    "target": <Molly's Address>,
    "pubKey": <Alfred's Public Key>,
    "encryptedInfo": <Alfred's EncryptedInfo>
}
```
8. Molly and Alfred calculate the `sharingKey` and encrypt their `personalInfo` themself to get the `SharingInfo` (ciphertext).
7. They send the `SharingInfo` to each other.
8. Finally they can decrypt the receiving`SharingInfo`  with the `sharingKey`, and get the each other's personal information!!!
- **Appendix:** Molly and Alfred can send the `SharingInfo` to the NFT claiming page to mint the ZicretPair PairProof(ZPPP) NFT! 
    - In the future, ZPPP will be a part of Gitcoin Passport Stamps, and there will be a NFT empowerment that when user holds the ZPPP, their `Humanity Score` will have bonus.
