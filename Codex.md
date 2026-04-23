# EDGE Toolkit: Normative

## GENERAL PROVISIONS

### CHAPTER I — PURPOSE AND STRUCTURE

**Art. 1º** This Normative establishes the structural and conceptual framework for the cryptographic primitives implemented in the EDGE Toolkit (edgetk), defining their classification, purpose, and operational semantics.

§ 1º The edgetk system is designed to operate in distributed and edge computing environments, prioritizing security, performance, and composability.

§ 2º The cryptographic primitives are organized according to the following structural axes:

<ol type="I">
  <li>the key model, distinguishing symmetric and asymmetric cryptography;</li>
  <li>the reversibility of operations, indicating whether original data can be recovered;</li>
  <li>the security objective, including confidentiality, integrity, authentication, key agreement, and key derivation, including key expansion and password-based derivation.</li>
</ol>

§ 3º This structure is intended to reduce misuse and improve the correctness of cryptographic implementations.

---

### CHAPTER II — SYMMETRIC CRYPTOGRAPHY

**Art. 2º** Symmetric cryptography is defined as the class of cryptographic mechanisms in which a single secret key is used for both encryption and decryption operations.

§ 1º Symmetric cryptography is characterized by high computational efficiency and is primarily used for the protection of large volumes of data.

§ 2º The use of symmetric cryptography requires strict control of secret key distribution and lifecycle management.

---

#### SECTION I — BULK ENCRYPTION

**Art. 3º** Bulk encryption refers to symmetric cryptographic schemes in which ciphertext may be reverted to plaintext using the same secret key.

§ 1º The primary objective of bulk encryption is to ensure confidentiality of information.

§ 2º Modern bulk encryption schemes are implemented using Authenticated Encryption with Associated Data (AEAD), which provides:

<ol type="I">
  <li>confidentiality, ensuring that plaintext remains hidden;</li>
  <li>integrity, ensuring that unauthorized modifications are detectable;</li>
  <li>authenticity, ensuring that ciphertext originates from a holder of the secret key.</li>
</ol>

§ 3º The following constructions are commonly used:

<ol type="I">
  <li>AES-GCM, based on the Advanced Encryption Standard in Galois/Counter Mode;</li>
  <li>ChaCha20-Poly1305, a stream cipher combined with a message authentication code.</li>
</ol>

§ 4º The secure use of bulk encryption depends on the following requirements:

<ol type="I">
  <li>uniqueness of nonces or initialization vectors;</li>
  <li>proper key lifecycle management, including generation, storage, and rotation;</li>
  <li>correct use of authenticated encryption modes.</li>
</ol>

---

#### SECTION II — HASH FUNCTIONS, KDFs AND MACs

**Art. 4º** Cryptographic hash functions are irreversible functions that map arbitrary input data to fixed-size outputs.

§ 1º A cryptographic hash function must satisfy the following properties:

<ol type="I">
  <li>preimage resistance;</li>
  <li>second-preimage resistance;</li>
  <li>collision resistance.</li>
</ol>

§ 2º Hash functions are considered irreversible because the original input cannot be feasibly reconstructed from the output digest.

§ 3º Hash functions are used for data integrity verification, digital signature preprocessing, password protection, and content addressing.

---

**Art. 5º** Message Authentication Codes (MACs) are keyed cryptographic functions used to ensure integrity and authenticity of messages.

§ 1º MACs require a shared secret key between communicating parties.

§ 2º MACs provide the following guarantees:

<ol type="I">
  <li>integrity of the message;</li>
  <li>authenticity of the message origin.</li>
</ol>

§ 3º MAC constructions include HMAC and Poly1305.

§ 4º MACs are irreversible in the sense that neither the original message nor the secret key can be derived from the authentication tag.

---

**Art. 6º** Key Derivation Functions (KDFs) are cryptographic primitives that derive one or more secret keys from a master secret, a password, or a shared secret obtained through key agreement protocols.

§ 1º KDFs are classified into two operational contexts:

<ol type="I">
  <li>key expansion KDFs, which derive multiple cryptographic keys from a single high-entropy secret;</li>
  <li>password-based KDFs (PBKDFs), which derive keys from low-entropy passwords using stretching and salting techniques.</li>
</ol>

§ 2º A key derivation function shall satisfy the following properties:

<ol type="I">
  <li>pseudorandomness: the output bits are indistinguishable from random;</li>
  <li>key independence: derived keys are cryptographically independent from one another;</li>
  <li>preimage resistance: the input secret cannot be feasibly recovered from the output.</li>
</ol>

§ 3º KDFs are irreversible in the sense that the original master secret or password cannot be reconstructed from the derived key.

§ 4º Common KDF constructions include HKDF for key expansion, and Argon2, scrypt, and PBKDF2 for password-based derivation.

§ 5º The secure use of KDFs depends on the following requirements:

<ol type="I">
  <li>use of unique salts for each password-based derivation;</li>
  <li>sufficient iteration counts or memory parameters to increase computational cost;</li>
  <li>proper domain separation between different KDF invocations.</li>
</ol>

---

#### SECTION III — EVIDENCES OF SYMMETRIC CLASSIFICATION

**Art. 6º-A** The classification of Hash Functions, Message Authentication Codes (MACs), and Key Derivation Functions (KDFs) as symmetric cryptographic primitives is supported by the following evidences.

§ 1º These primitives operate under a single secret key model (keyed operations) or no key at all (unkeyed hashes).

§ 2º The irreversible nature of these primitives, while distinct from reversible bulk encryption, does not preclude their classification within symmetric cryptography.

§ 3º The following cryptographic constructions explicitly demonstrate the symmetric classification:

<ol type="I">
  <li><strong>ZUC-128 and ZUC-256</strong>: stream ciphers standardized by the Chinese government (GM/T 0001-2012). ZUC includes a built-in MAC component (ZUC-MAC) that operates using the same keystream and secret key, clearly illustrating the transition between bulk encryption (reversible) and authentication (irreversible) within the symmetric domain.</li>

  <li><strong>Skein and Threefish</strong>: Skein is a cryptographic hash function family submitted to the NIST SHA-3 competition, built upon the Threefish block cipher. Threefish is a symmetric block cipher, and Skein operates as a keyed hash (MAC) when a key is provided. This direct construction of a hash and MAC from a symmetric block cipher demonstrates that hash functions and MACs are fundamentally symmetric primitives.</li>

  <li><strong>CMAC (Cipher-based Message Authentication Code)</strong>: a MAC algorithm that uses a symmetric block cipher (e.g., AES) as its underlying primitive. CMAC is defined in NIST SP 800-38B and operates with the same secret key used for encryption. This construction provides clear evidence that MACs belong to symmetric cryptography, as they are directly built from symmetric block ciphers.</li>

  <li><strong>Whirlpool and Streebog</strong>: cryptographic hash functions that are explicit constructions of the Miyaguchi–Preneel compression function. Both are built directly from a dedicated 512-bit symmetric block cipher: Whirlpool uses the Whirlpool block cipher (a modified AES-like design), and Streebog (GOST R 34.11-2012) uses a 512-bit block cipher designated as Kuznechik or its internal cipher. The Miyaguchi–Preneel construction takes a block cipher and transforms it into a compression function for a hash algorithm, demonstrating that these hash functions are fundamentally symmetric primitives. This provides direct evidence that hash functions belong to symmetric cryptography, as they are constructed from symmetric building blocks.</li>

  <li><strong>SHACAL-2</strong>: a symmetric block cipher derived from the compression function of the SHA-256 hash function. SHACAL-2 is a 256-bit block cipher with a 512-bit key, designed by taking the SHA-256 compression function and adapting it for use as a block cipher. This demonstrates the bidirectional relationship between hash functions and block ciphers: just as Whirlpool and Streebog show hash functions built from block ciphers, SHACAL-2 shows a block cipher built from a hash function. Both constructions illustrate that these primitives belong to symmetric cryptography, as they share the same fundamental building blocks.</li>
</ol>

§ 4º Furthermore, Key Derivation Functions (KDFs) such as HKDF are constructed from HMAC, which itself is built from symmetric hash functions. Password-based KDFs (Argon2, scrypt, PBKDF2) operate on shared secrets (passwords). This chain of constructions consistently traces back to symmetric primitives.

§ 5º Therefore, for the purposes of the classification established in Art. 1º, § 2º, hash functions, MACs, and KDFs shall be considered part of **Symmetric Cryptography** (Chapter II), as they operate under a single secret key model (or no key).

---

### CHAPTER III — ASYMMETRIC CRYPTOGRAPHY

**Art. 7º** Asymmetric cryptography is defined as the class of cryptographic mechanisms based on a pair of mathematically related keys.

§ 1º The key pair consists of:

<ol type="I">
  <li>a public key, which may be distributed freely;</li>
  <li>a private key, which must remain strictly confidential.</li>
</ol>

§ 2º Operations performed with one key can only be verified or reversed using the other key of the pair.

---

#### SECTION I — DIGITAL SIGNATURES

**Art. 8º** Digital signatures are asymmetric cryptographic mechanisms used to ensure authenticity, integrity, and non-repudiation of digital data.

§ 1º A digital signature is generated using a private key and verified using the corresponding public key.

§ 2º Digital signatures provide the following guarantees:

<ol type="I">
  <li>authenticity of the signer;</li>
  <li>integrity of the signed data;</li>
  <li>non-repudiation of authorship.</li>
</ol>

§ 3º In practice, digital signatures are applied over cryptographic hashes of the original data.

§ 4º Common signature algorithms include ECDSA and EdDSA (Ed25519).

---

#### SECTION II — ELGAMAL KEY WRAPPING

**Art. 9º** ElGamal key wrapping is an asymmetric encryption mechanism used to securely encapsulate symmetric cryptographic keys.

§ 1º The process consists of:

<ol type="I">
  <li>generation of a symmetric key;</li>
  <li>encryption of the symmetric key using a public key;</li>
  <li>recovery of the symmetric key using the corresponding private key.</li>
</ol>

§ 2º This mechanism enables hybrid cryptographic systems combining symmetric efficiency with asymmetric key distribution security.

§ 3º The security of ElGamal-based schemes relies on the hardness of the discrete logarithm problem.

---

#### SECTION III — KEY AGREEMENT PROTOCOLS

**Art. 10º** Key agreement protocols are asymmetric mechanisms used to derive shared secrets between parties over insecure channels.

---

##### ECDH

§ 1º In the Elliptic Curve Diffie-Hellman (ECDH) protocol:

<ol type="I">
  <li>each party generates a public and private key pair;</li>
  <li>shared secrets are computed by combining private and public keys.</li>
</ol>

§ 2º The resulting shared secret is identical for both parties and cannot be derived by external observers.

§ 3º The security of ECDH relies on the elliptic curve discrete logarithm problem.

§ 4º The derived secret is processed through a key derivation function before use.

---

##### X25519

§ 5º X25519 is a standardized and optimized instantiation of ECDH based on Curve25519.

§ 6º Its design objectives include:

<ol type="I">
  <li>high computational performance;</li>
  <li>resistance to implementation errors;</li>
  <li>robustness against side-channel attacks.</li>
</ol>

§ 7º X25519 is widely used in modern secure communication protocols, including TLS 1.3 and Signal.

---

### CHAPTER IV — PKI AND IBE COMPARISON

**Art. 11º** Public Key Infrastructure (PKI) and Identity-Based Encryption Key Management System (IBE KMS) represent two distinct paradigms for key management in asymmetric cryptography, each with specific architectural choices, trust models, and operational requirements.

§ 1º PKI is defined as the set of policies, roles, and procedures required to create, manage, distribute, use, store, and revoke digital certificates based on the X.509 standard, as established in Appendix I.

§ 2º IBE KMS is defined as the set of entities, protocols, and secure channels responsible for the generation, distribution, storage, and revocation of identity-based private keys, as established in Appendix II.

---

#### SECTION I — ARCHITECTURAL DIFFERENCES

**Art. 12º** The fundamental architectural distinction between PKI and IBE KMS lies in how public keys are bound to identities.

§ 1º In PKI:

<ol type="I">
  <li>public keys are randomly generated and then bound to identities through digitally signed certificates issued by a Certificate Authority (CA);</li>
  <li>certificates must be distributed, stored, and verified by relying parties;</li>
  <li>revocation is managed through Certificate Revocation Lists (CRL) or OCSP.</li>
</ol>

§ 2º In IBE KMS:

<ol type="I">
  <li>public keys are derived directly from identity strings using system public parameters;</li>
  <li>no certificates are required; any party can encrypt using only the recipient's identity;</li>
  <li>revocation is managed through identity status directories published by the Public Parameter Server (PPS).</li>
</ol>

---

#### SECTION II — TRUST MODEL DIFFERENCES

**Art. 13º** PKI and IBE KMS embody fundamentally different trust models.

§ 1º PKI trust model:

<ol type="I">
  <li>decentralized trust: multiple CAs may operate independently;</li>
  <li>relying parties must trust the CA that issued the certificate;</li>
  <li>the CA does not hold user private keys and cannot impersonate users;</li>
  <li>non-repudiation is supported as private keys are under exclusive user control.</li>
</ol>

§ 2º IBE KMS trust model:

<ol type="I">
  <li>centralized trust: a single Private Key Generator (PKG) or a threshold set of PKGs holds the master secret;</li>
  <li>relying parties must trust the PKG to not forge signatures or decrypt messages;</li>
  <li>the PKG can derive any user's private key, creating inherent key escrow;</li>
  <li>non-repudiation is limited as the PKG can produce valid signatures for any identity.</li>
</ol>

§ 3º Threshold IBE mitigates centralization by distributing the PKG across multiple independent servers, requiring collaboration of at least a minimum number of servers to derive any user private key.

---

#### SECTION III — OPERATIONAL DIFFERENCES

**Art. 14º** The operational characteristics of PKI and IBE KMS differ significantly in deployment, management, and scalability.

| Criterion | PKI (X.509) | IBE KMS |
|-----------|-------------|---------|
| Public key distribution | Certificates (out-of-band or directory) | Identity string (implicit) |
| Private key distribution | User generates locally or receives securely | PKG generates and delivers securely via RA |
| Key revocation | CRL or OCSP | Identity status directory (PPS) |
| Infrastructure components | CA, RA, Repository, CRL issuer | PKG, RA, PPS, User Terminal |
| Certificate/Key size | Larger (certificates include metadata) | Smaller (just the private key) |
| Suitable for | Open systems, public internet, e-commerce | Closed systems, email, IoT, enterprise |
| Scalability | O(n) certificate distribution | O(1) parameter distribution |

---

#### SECTION IV — SELECTION GUIDELINES

**Art. 15º** The selection between PKI and IBE KMS in edgetk deployments shall follow these normative guidelines.

§ 1º **Use PKI when**:

<ol type="I">
  <li>non-repudiation and absence of key escrow are legal or operational requirements;</li>
  <li>interoperability with existing X.509-based systems (TLS, S/MIME, code signing) is required;</li>
  <li>decentralized trust among multiple independent parties is necessary;</li>
  <li>certificate transparency and auditability are required.</li>
</ol>

§ 2º **Use IBE KMS when**:

<ol type="I">
  <li>simplified key management and reduced infrastructure complexity are priorities;</li>
  <li>encryption is performed by users who do not have prior access to recipient public keys;</li>
  <li>closed ecosystems with centralized trust are acceptable (e.g., enterprise, government, military);</li>
  <li>low-latency, low-bandwidth environments benefit from certificate-less operation.</li>
</ol>

§ 3º **Use Threshold IBE when**:

<ol type="I">
  <li>the centralized trust of single-PKG IBE is unacceptable;</li>
  <li>distributed trust among multiple independent servers is required;</li>
  <li>resilience against single-point compromise or failure is necessary.</li>
</ol>

---

### CHAPTER V — KEY SIZES

**Art. 16º** **Bit-length Equivalence** – The table below presents the correspondence between symmetric key sizes, RSA/ElGamal key sizes, and ECC key sizes for equivalent security levels:

§ 1º Key sizes
- **Bit-length Equivalence**

    | Symmetric Key Size  | RSA and EG Key Size   | ECC Key Size   | 
    |:-------------------:|:---------------------:|:--------------:| 
    | 80                  | 1024                  | 160            | 
    | 112                 | 2048                  | 224            | 
    | 128                 | 3072                  | 256            | 
    | 192                 | 7680                  | 384            | 
    | 256                 | 15360                 | 512            |  

§ 2º The relationship between hash functions and symmetric ciphers follows the principle that the security level of a hash function is half its output size. Thus, a 512-bit hash (such as SHA-512 or BLAKE2b) provides 256 bits of collision security, equivalent to a symmetric cipher with a 256-bit key (such as AES-256). A 256-bit hash provides 128 bits of collision security, equivalent to AES-128. A 384-bit hash provides 192 bits of collision security, equivalent to AES-192. This relationship is fundamental for parameter selection in hybrid systems that combine hashing and symmetric cryptography.
  
---

### CHAPTER VI — FINAL PROVISIONS

**Art. 17º** This normative structure may be extended to include additional cryptographic primitives, provided that they conform to the classification framework established in this Codex.

§ 1º Future extensions may include hybrid cryptographic systems, threat models, implementation guidelines, and key management policies.