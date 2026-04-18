# EDGE Toolkit Wiki

## Cryptographic Primitives

### Overview

Art. 1º The EDGE Toolkit ("edgetk") is a cryptographic toolkit designed to provide secure and high-performance primitives for modern computational systems, particularly those operating in distributed and edge environments.

§ 1º The design of edgetk prioritizes:
I - correctness in the implementation of cryptographic operations;  
II - composability between primitives and protocols;  
III - resistance to common implementation errors and misuse patterns.  

§ 2º The organization of cryptographic functionality within edgetk is structured according to the following axes:
I - key model, distinguishing between symmetric and asymmetric cryptography;  
II - reversibility, indicating whether the original data may be recovered from its transformed representation;  
III - security objective, including confidentiality, integrity, authenticity, and key agreement.  

§ 3º The structuring principles described in this Article aim to promote safer usage patterns and reduce the likelihood of incorrect or insecure implementations.

---

## Topics

### 1. Symmetric Cryptography

Art. 2º Symmetric cryptography consists of cryptographic constructions in which a single shared secret key is employed for both encryption and decryption operations.

§ 1º Such constructions are computationally efficient due to the absence of public-key overhead, and are therefore suitable for processing large volumes of data.

§ 2º Symmetric cryptography is primarily applied to ensure confidentiality in data storage and transmission contexts.

---

#### 1.1 Reversible Symmetric Cryptography (Bulk Encryption)

Art. 3º Reversible symmetric cryptography, also referred to as bulk encryption, comprises encryption schemes in which ciphertext may be transformed back into its original plaintext form through the use of the same secret key.

§ 1º The principal objective of bulk encryption is to ensure confidentiality, preventing unauthorized access to protected data.

§ 2º Modern implementations commonly adopt Authenticated Encryption with Associated Data (AEAD), which provides, cumulatively:
I - confidentiality, by preventing disclosure of plaintext content;  
II - integrity, by enabling detection of any modification to ciphertext;  
III - authenticity, by ensuring that only entities possessing the secret key may produce valid ciphertext.  

§ 3º Among the most widely adopted AEAD constructions are:
I - AES-GCM (Advanced Encryption Standard in Galois/Counter Mode), characterized by hardware acceleration and broad platform support;  
II - ChaCha20-Poly1305, characterized by high performance in software and suitability for constrained environments.  

§ 4º The secure use of bulk encryption requires observance of the following conditions:
I - uniqueness of nonces or initialization vectors (IVs), as reuse may compromise security guarantees;  
II - proper key lifecycle management, including secure generation, storage, and rotation;  
III - avoidance of improper composition patterns, particularly the separation of encryption and authentication mechanisms when AEAD is available.  

§ 5º Bulk encryption is commonly applied in:
I - file encryption systems;  
II - secure network communication protocols;  
III - protection of data at rest.  

---

#### 1.2 Irreversible Symmetric Primitives (Hash Functions and MACs)

Art. 4º Irreversible symmetric primitives are functions that produce fixed-size outputs from arbitrary inputs without permitting recovery of the original data.

§ 1º Such primitives are primarily employed to ensure data integrity and authenticity.

---

##### I - Hash Functions

Art. 5º A cryptographic hash function is a deterministic function that maps input data of arbitrary length to a fixed-length output, known as a digest.

§ 1º Hash functions shall satisfy the following security properties:
I - preimage resistance, defined as the computational infeasibility of deriving an input from a given output;  
II - second-preimage resistance, defined as the infeasibility of finding a distinct input producing the same output as a given input;  
III - collision resistance, defined as the infeasibility of finding any two distinct inputs that produce identical outputs.  

§ 2º Hash functions are considered irreversible due to the computational infeasibility of reconstructing the original input from the digest.

§ 3º Common hash functions include:
I - SHA-256;  
II - SHA-3.  

§ 4º Hash functions are applied in:
I - data integrity verification;  
II - preprocessing for digital signature schemes;  
III - password storage when combined with salting and key derivation techniques;  
IV - content addressing and fingerprinting systems.  

---

##### II - Message Authentication Codes (MACs)

Art. 6º A Message Authentication Code (MAC) is a keyed function that produces a fixed-size authentication tag from a message and a secret key.

§ 1º MACs provide:
I - integrity, by detecting any modification to the message;  
II - authenticity, by ensuring that only entities possessing the secret key may generate valid tags.  

§ 2º Unlike hash functions, MACs require a shared secret key.

§ 3º Examples of MAC constructions include:
I - HMAC (Hash-based Message Authentication Code);  
II - Poly1305.  

§ 4º MACs are considered irreversible in that:
I - the original message cannot be derived from the authentication tag;  
II - the secret key cannot be inferred from observed tags.  

§ 5º MACs are applied in:
I - API request authentication;  
II - secure messaging protocols;  
III - message validation at the protocol level.  

---

### 2. Asymmetric Cryptography

Art. 7º Asymmetric cryptography consists of cryptographic constructions based on a pair of mathematically related keys, namely:
I - a public key, which may be disclosed;  
II - a private key, which must remain confidential.  

§ 1º Operations performed with one key may only be reversed or verified using the corresponding key.

§ 2º This model enables secure communication between parties without prior exchange of secret keys.

---

#### 2.1 Reversible Asymmetric Cryptography

Art. 8º Reversible asymmetric cryptography comprises constructions in which operations performed with one key may be verified or reversed using the corresponding key.

---

##### I - Digital Signatures

Art. 9º Digital signature schemes enable an entity to produce a signature over data using a private key, such that any party may verify the signature using the corresponding public key.

§ 1º Digital signatures provide:
I - authenticity, by identifying the signer as the holder of the private key;  
II - integrity, by invalidating the signature upon any modification of the data;  
III - non-repudiation, by preventing the signer from denying authorship.  

§ 2º In typical implementations:
I - the data is first processed through a hash function;  
II - the signature algorithm is applied to the resulting digest.  

§ 3º Common algorithms include:
I - ECDSA (Elliptic Curve Digital Signature Algorithm);  
II - EdDSA, particularly Ed25519.  

§ 4º Digital signatures are applied in:
I - software distribution and verification;  
II - secure communication protocols;  
III - identity and authentication systems;  
IV - distributed ledger technologies.  

---

##### II - ElGamal Key Wrapping

Art. 10º ElGamal-based key wrapping is a public-key encryption technique intended for the secure encapsulation of symmetric keys.

§ 1º In hybrid encryption systems:
I - a random symmetric key is generated for data encryption;  
II - such key is encrypted using the recipient's public key;  
III - the encrypted key may only be recovered using the corresponding private key.  

§ 2º This approach combines:
I - the efficiency of symmetric cryptography for data encryption;  
II - the secure key distribution properties of asymmetric cryptography.  

§ 3º ElGamal constructions rely on the computational hardness of the discrete logarithm problem, commonly implemented over elliptic curve groups.

---

#### 2.2 Irreversible Asymmetric Primitives (Key Agreement)

Art. 11º Irreversible asymmetric primitives are those intended for the derivation of shared secrets, without enabling reconstruction of private keys.

---

##### I - ECDH (Elliptic Curve Diffie-Hellman)

Art. 12º ECDH is a key agreement protocol through which two parties derive a shared secret over an insecure channel.

§ 1º Each party generates:
I - a private key, kept confidential;  
II - a public key, shared with the counterparty.  

§ 2º The shared secret is computed by combining:
I - the party’s private key;  
II - the counterparty’s public key.  

§ 3º The resulting shared secret:
I - is identical for both parties;  
II - cannot be feasibly derived by third parties observing only public keys.  

§ 4º The security of ECDH relies on the hardness of the elliptic curve discrete logarithm problem.

§ 5º The derived secret is typically processed through a key derivation function (KDF) prior to use.

§ 6º ECDH is applied in:
I - TLS protocols;  
II - secure messaging systems;  
III - virtual private networks and encrypted tunnels.  

---

##### II - X25519

Art. 13º X25519 is a specific instantiation of elliptic curve Diffie-Hellman based on Curve25519.

§ 1º X25519 is designed to ensure:
I - implementation simplicity;  
II - high performance;  
III - resistance to common side-channel attacks.  

§ 2º Its characteristics include:
I - fixed and well-defined curve parameters;  
II - reduced risk of misconfiguration;  
III - efficiency across diverse computational environments.  

§ 3º X25519 is widely adopted in modern cryptographic protocols, including:
I - TLS 1.3;  
II - secure messaging systems;  
III - contemporary key exchange mechanisms.  

§ 4º As with ECDH, the output of X25519 is a shared secret that must be processed through a key derivation function prior to use.

---

## Next Steps

Art. 14º The edgetk documentation may be extended to include:

I - hybrid cryptographic constructions combining symmetric and asymmetric primitives;  
II - formal threat models and adversarial assumptions;  
III - detailed API specifications and usage examples;  
IV - analysis of common implementation pitfalls and misuse patterns;  
V - key management practices, including generation, storage, rotation, and derivation.