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

* Nostr (max-decentralization): identity = a secp256k1 keypair
  * Pros:
    * Decentralization
    * if any of the servers involved in the system goes down or is no longer friendly with you, your identity doesn’t even need to be “recovered”
  * Cons:
    * Managing a cryptographic keypair is simply not very user-friendly.
    * If an attacker gets a hold of your private key, that identity is gone.
    * Solution: [NIP-07](https://github.com/nostr-protocol/nips/blob/master/07.md)
* Bluesky: have your signing keypair live on a server - your Personal Data Server, or PDS. 
* ATProto (user-friendliness): did:plc (Decentralized IDentifiers PLaCeholder)
  * A did:plc: contains two public keys - rotation key and signing key. 
  * Cons: Centralized
  * [Aaron Goldman talks about DID - YouTube video](https://www.youtube.com/watch?v=Z04RGWgHzvU&list=PLXOcdqnFkrN8KWmcoFjYyGaW1XxDEeWJu&index=10&pp=iAQB)

### Data

The peer-to-peer world couldn’t afford to define pure transport protocols - they had to design standardized data structures that were self-certifying and self-contained.

* Nostr
  * There’s only one kind of server in Nostr - a Relay
    1. Receive data to store
    1. Return that data when asked for it
    1. Provide a continuous stream of the data being placed on that Relay
  * Nostr makes clients verify everything themselves.
  * Nostr events all exist as individual units following a fixed JSON format with a strict signing convention.
  * Nostr event IDs are fully content-addressed.
* ATProto
  * ATProto stores your data as records in what it calls a repo.
  * Importantly, records are _mutable_, unlike nostr events, and the contents an at:// uri points to may change.
  * However, all the commits to your repo, which contain changes like record creation, editing, and deletion, are content-addressed using a CID, and these are _immutable_, and are all signed using your repo’s signing key.

### Trust

* Nostr trusts nobody, and is built accordingly, with clients verifying everything themselves.
* ATProto assumes you trust somebody, but lets you choose whom you trust, and provides the mechanisms needed to verify that trust is placed correctly.

---