# EDGE Toolkit Wiki

### Overview

edgetk is a cryptographic toolkit designed to provide secure, high-performance primitives for modern systems, particularly those operating in distributed and edge environments. Its design emphasizes correctness, composability, and resistance to common implementation errors. The toolkit organizes cryptographic functionality along three main axes:

- Key model: symmetric vs. asymmetric
- Reversibility: whether original data can be recovered
- Security objective: confidentiality, integrity, authentication, or key agreement

By structuring cryptographic primitives in this way, edgetk aims to make correct usage more intuitive while reducing the likelihood of misuse.

---

## Topics

### 1. Symmetric Cryptography

Symmetric cryptography relies on a single shared secret key used by both the sender and the receiver. Because it avoids the computational overhead of public-key operations, it is significantly more efficient and is therefore the standard approach for encrypting large volumes of data.

---

#### 1.1 Reversible Symmetric Cryptography (Bulk Encryption)

Reversible symmetric cryptography refers to encryption schemes where ciphertext can be transformed back into the original plaintext using the same secret key.

The primary goal of bulk encryption is confidentiality: ensuring that unauthorized parties cannot access the content of the data.

Modern symmetric encryption schemes are typically implemented as Authenticated Encryption with Associated Data (AEAD), which simultaneously provides:

- Confidentiality: the plaintext is hidden
- Integrity: tampering with ciphertext is detectable
- Authenticity: the data origin can be verified (implicitly through possession of the key)

Two widely used AEAD constructions are:

- AES-GCM (Advanced Encryption Standard in Galois/Counter Mode): a hardware-accelerated block cipher mode widely supported across platforms.
- ChaCha20-Poly1305: a stream cipher combined with a MAC, optimized for software performance and commonly used in mobile and low-power environments.

Key considerations for bulk encryption include:

- Nonce/IV uniqueness: reuse can break security guarantees
- Key lifecycle management: secure generation, storage, and rotation
- Proper use of authenticated modes to avoid separate encryption and MAC composition errors

Typical applications include file encryption, secure network communication, and data-at-rest protection.

**Supported ciphers in edgetk:**

| Cipher | Type | Key sizes (bits) | Block size (bits) |
|--------|------|------------------|-------------------|
| AES | Block | 128, 192, 256 | 128 |
| Kuznechik | Block | 256 | 128 |
| SM4 | Block | 128 | 128 |
| Twofish | Block | 128, 192, 256 | 128 |
| Serpent | Block | 128, 192, 256 | 128 |
| Camellia | Block | 128, 192, 256 | 128 |
| ARIA | Block | 128, 192, 256 | 128 |
| SEED | Block | 128 | 128 |
| LEA | Block | 128, 192, 256 | 128 |
| Kalyna | Block | 128, 256, 512 | 128, 256, 512 |
| Curupira | Block | 96, 144, 192 | 96 |
| Magma | Block | 256 | 64 |
| Bel-T | Block | 128, 192, 256 | 128 |
| PRESENT | Block | 80, 128 | 64 |
| CLEFIA | Block | 128, 192, 256 | 128 |
| HIGHT | Block | 128 | 64 |
| ChaCha20 | Stream | 256 | — |
| SNOW 2.0 | Stream | 128, 256 | — |
| ZUC | Stream | 128, 256 | — |
| Sosemanuk | Stream | 128, 256 | — |
| HC-128/256 | Stream | 128, 256 | — |
| KCipher-2 | Stream | 128 | — |
| Rabbit | Stream | 128 | — |
| Salsa20 | Stream | 256 | — |
| Trivium | Stream | 80 | — |
| Ascon | Stream (AEAD) | 128 | — |
| Xoodyak | Permutation (AEAD) | 128 | — |

**Supported AEAD modes:** GCM, MGM, CCM, EAX, OCB, SIV

---

#### 1.2 Irreversible Symmetric Primitives (Hash Functions and MACs)

Irreversible primitives do not allow recovery of the original input. Instead, they produce fixed-size outputs that serve as verifiable representations of data.

##### Hash Functions

A cryptographic hash function takes an input of arbitrary size and produces a fixed-length output called a digest. These functions are deterministic and designed with the following security properties:

- Preimage resistance: given a hash output, it should be computationally infeasible to find an input that produces it.
- Second-preimage resistance: given an input, it should be infeasible to find a different input with the same hash.
- Collision resistance: it should be infeasible to find any two distinct inputs that produce the same hash.

Hash functions are considered irreversible because reconstructing the original input from the digest is computationally infeasible.

Common hash functions include SHA-256 and SHA-3. They are used in:

- Data integrity verification
- Digital signatures (as a preprocessing step)
- Password storage (when combined with salting and key stretching)
- Content addressing and fingerprinting

**Supported hash functions in edgetk:**

| Algorithm | Output size (bits) | Origin |
|-----------|-------------------|--------|
| SHA-2 (224/256/384/512) | 224-512 | NIST |
| SHA-3 (224/256/384/512) | 224-512 | NIST |
| Streebog | 256, 512 | GOST (Russia) |
| Kupyna | 256, 512 | DSTU (Ukraine) |
| SM3 | 256 | China |
| LSH | 256, 512 | Korea |
| BLAKE2b/s | 256, 512 | Aumasson |
| BLAKE3 | 256 | Aumasson |
| Whirlpool | 512 | ISO/IEC |
| RIPEMD (128/160/256/320) | 128-320 | RIPE |
| BASH | 256, 512 | Belarus |
| SHA-1 | 160 | ⚠️ Obsolete |
| MD5 | 128 | ⚠️ Obsolete |

##### Message Authentication Codes (MACs)

A Message Authentication Code (MAC) is a keyed function that produces a fixed-size tag from a message and a secret key. Unlike hash functions, MACs require a shared secret and provide:

- Integrity: detection of any modification to the message
- Authenticity: assurance that the message was generated by someone with access to the key

A widely used construction is HMAC (Hash-based Message Authentication Code), which combines a hash function with a secret key in a secure way. Another example is Poly1305, often used alongside ChaCha20.

MACs are irreversible in the sense that the original message cannot be derived from the MAC value, and the key cannot be inferred from observing MACs.

Common use cases include API request signing, secure messaging, and protocol-level message validation.

**Supported MACs in edgetk:**

| Algorithm | Type | Description |
|-----------|------|-------------|
| HMAC | Hash-based | Supports SHA-2, SHA-3, Streebog, SM3 |
| CMAC | Cipher-based | Supports AES, Kuznechik, SM4 |
| PMAC | Cipher-based | Parallelizable |
| GMAC | Galois | Used in GCM mode |
| Poly1305 | Universal | Used with ChaCha20 |
| SipHash | Keyed | Fast for short messages |
| KMAC | Keccak-based | SHA-3 derived |
| Chaskey | Lightweight | ESAT/COSIC |

---

### 2. Asymmetric Cryptography

Asymmetric cryptography uses a pair of mathematically related keys:

- A public key, which can be shared openly
- A private key, which must remain secret

Operations performed with one key can only be reversed or verified using the other. This model enables secure communication between parties that have not previously shared a secret.

---

#### 2.1 Reversible Asymmetric Cryptography

In this context, "reversible" refers to constructions where one operation (e.g., encryption or signing) can be verified or reversed using the corresponding key.

##### Digital Signatures

Digital signature schemes allow a party to sign data using a private key, producing a signature that can be verified by anyone with the corresponding public key.

They provide three essential guarantees:

- Authenticity: the signer is identified as the holder of the private key
- Integrity: any modification to the signed data invalidates the signature
- Non-repudiation: the signer cannot plausibly deny having produced the signature

In practice, data is first hashed, and the signature algorithm is applied to the hash rather than the raw data.

Common algorithms include:

- ECDSA (Elliptic Curve Digital Signature Algorithm)
- EdDSA (Edwards-curve Digital Signature Algorithm), particularly Ed25519, which offers better safety properties and simpler implementation

Digital signatures are used in software distribution, secure communication protocols, identity systems, and blockchain technologies.

**Supported signature algorithms in edgetk:**

| Algorithm | Curve/Base | Origin |
|-----------|------------|--------|
| ECDSA | NIST, Brainpool, secp256k1 | NIST |
| EdDSA (Ed25519, Ed448) | Curve25519, Curve448 | Bernstein |
| RSA (PSS, PKCS#1v1.5) | Integer factorization | RSA |
| GOST R 34.10-2012 | GOST paramSet A/B/C/D | Russia |
| SM2 | sm2p256v1 | China |
| EC-GDSA | Brainpool, NIST | BSI (Germany) |
| EC-SDSA | Any curve | ISO/IEC |
| EC-KCDSA | Korean curves | KISA (Korea) |
| BignV1 | — | Belarus |
| BIP0340 | secp256k1 | Bitcoin |
| BLS | BLS12-381, BN256 | Boneh-Lynn-Shacham |
| Schnorr | Finite field | Schnorr |
| ML-DSA | Lattice | NIST PQC |
| SLH-DSA | Hash-based | NIST PQC |
| LMS | Hash-based | IETF |

##### ElGamal Key Wrapping

ElGamal-based key wrapping is a public-key encryption technique used to securely encapsulate symmetric keys.

Instead of encrypting large datasets directly with asymmetric cryptography (which is inefficient), a random symmetric key is generated and then encrypted using the recipient’s public key. The encrypted symmetric key can only be recovered using the corresponding private key.

This approach enables hybrid encryption systems, combining:

- The efficiency of symmetric encryption for data
- The secure key distribution properties of asymmetric encryption

ElGamal operates over groups (commonly elliptic curves in modern variants) and relies on the hardness of the discrete logarithm problem.

**Supported key wrapping in edgetk:**

| Algorithm | Type | Use case |
|-----------|------|----------|
| ElGamal | Discrete logarithm | Generic key wrapping |
| EC-ElGamal | Elliptic curve | Compact key wrapping |
| RSA-OAEP | Integer factorization | PKCS#1 standard |
| SM2 | Elliptic curve | Chinese standard |
| ML-KEM | Lattice | Post-quantum KEM |

---

#### 2.2 Irreversible Asymmetric Primitives (Key Agreement)

Irreversible asymmetric primitives are primarily used for deriving shared secrets rather than encrypting or signing data directly. The resulting shared secret cannot be used to reconstruct the original private keys.

##### ECDH (Elliptic Curve Diffie-Hellman)

ECDH is a key agreement protocol that allows two parties to derive a shared secret over an insecure channel.

Each party generates:

- A private key (kept secret)
- A public key (shared openly)

By combining their private key with the other party’s public key, both parties independently compute the same shared secret. An eavesdropper observing only the public keys cannot feasibly derive this secret.

The security of ECDH relies on the hardness of the elliptic curve discrete logarithm problem.

The shared secret is typically passed through a key derivation function (KDF) before being used as a symmetric key.

ECDH is widely used in:

- TLS (Transport Layer Security)
- Secure messaging protocols
- VPNs and encrypted tunnels

**Supported ECDH curves in edgetk:**

| Curve | Size (bits) | Origin |
|-------|-------------|--------|
| NIST P-256, P-384, P-521 | 256, 384, 521 | NIST |
| Brainpool (r1, t1) | 256, 384, 512 | BSI |
| secp256k1 | 256 | Bitcoin |
| GOST paramSet A/B/C/D | 256, 512 | Russia |
| SM2 | 256 | China |

##### X25519

X25519 is a specific instantiation of elliptic curve Diffie-Hellman using Curve25519. It is designed for simplicity, performance, and resistance to implementation errors.

Key properties include:

- A fixed, well-studied curve with safe parameters
- Resistance to common side-channel attacks
- Minimal configuration, reducing the risk of misuse
- High performance across a wide range of platforms

X25519 is considered a modern standard for key agreement and is used in protocols such as TLS 1.3, Signal, and other secure communication systems.

Like ECDH, it produces a shared secret that is then processed by a key derivation function.

**Supported X25519 variants in edgetk:**

| Algorithm | Curve | Size (bits) |
|-----------|-------|-------------|
| X25519 | Curve25519 | 256 |
| X448 | Curve448 | 448 |

##### Other Key Agreement Mechanisms

| Algorithm | Type | Origin |
|-----------|------|--------|
| VKO | GOST-based | Russia |
| ECKA-EG | ElGamal-based | BSI (Germany) |
| ML-KEM | Lattice-based KEM | NIST PQC |

---

## Next Steps

Future expansions of the edgetk Wiki may include:

- Hybrid cryptographic constructions combining symmetric and asymmetric techniques
- Formal threat models and attacker assumptions
- Detailed API documentation and usage examples
- Common pitfalls and misuse patterns in cryptographic implementations
- Key management strategies, including generation, storage, rotation, and derivation
- Identity-Based Encryption (IBE) and Identity-Based Signatures (IBS)
- Zero-Knowledge Proofs (ZKP) and advanced cryptographic protocols
- Post-quantum cryptography migration strategies
- Integration guidelines for embedded systems
- Performance benchmarks and comparison with other toolkits