# JWT
* [RS256 vs HS256: What's The Difference?](https://auth0.com/blog/rs256-vs-hs256-whats-the-difference/)

# decentralized message transmission

---

## [Nostr and ATProto](https://shreyanjain.net/2024/07/05/nostr-and-atproto.html)
* [Merkle Tree](https://youtu.be/3giNelTfeAk)

### Identity

* [Zooko’s Triangle](https://en.wikipedia.org/wiki/Zooko%27s_triangle): it’s not easy to have all three of these nice properties - Secure, Human-Meaningful, and Decentralized - at once.
  * Your identity should not be permanently tied to a single server - Decentralization.
  * Your data should be cryptographically verifiable as coming from your identity - Security.
  * There are two “layers” of identity - a permanent computer-oriented one and a changeable human-friendly one - Human-Meaningful.

* Nostr: identity = a secp256k1 keypair
  * Pros:
    * Decentralization
    * if any of the servers involved in the system goes down or is no longer friendly with you, your identity doesn’t even need to be “recovered”
  * Cons:
    * Managing a cryptographic keypair is simply not very user-friendly.
    * If an attacker gets a hold of your private key, that identity is gone.
    * Solution: [NIP-07](https://github.com/nostr-protocol/nips/blob/master/07.md)
* Bluesky: have your signing keypair live on a server - your Personal Data Server, or PDS. 
* ATProto: did:plc (Decentralized IDentifiers PLaCeholder)
  * A did:plc: contains two public keys - rotation key and signing key. 
  * Cons: Centralized


---