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

## FINAL PROVISIONS

**Art. 11º** This normative structure may be extended to include additional cryptographic primitives, provided that they conform to the classification framework established in this Codex.

§ 1º Future extensions may include hybrid cryptographic systems, threat models, implementation guidelines, and key management policies.