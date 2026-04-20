# EDGE Toolkit: Normative

## APPENDIX IV
(Hash Functions, MACs, KDFs, and Password Hashing Schemes)

### CHAPTER I — GENERAL PROVISIONS

**Art. 1º** This Appendix establishes the normative framework for non-reversible cryptographic primitives implemented in the EDGE Toolkit (edgetk), covering hash functions, Message Authentication Codes (MACs), Key Derivation Functions (KDFs), and Password Hashing Schemes (PHS).

§ 1º Non-reversible primitives are defined as cryptographic functions from which the original input cannot be feasibly reconstructed from the output, even when the function parameters are known.

§ 2º These primitives are organized according to the following functional categories:

<ol type="I">
  <li>unkeyed hash functions, which map arbitrary input to fixed-size output without a secret key;</li>
  <li>keyed hash functions (MACs), which require a secret key to produce and verify authentication tags;</li>
  <li>key derivation functions (KDFs), which derive cryptographic keys from secrets or passwords;</li>
  <li>password hashing schemes (PHS), which are designed specifically for secure storage of user passwords.</li>
</ol>

§ 3º This Appendix complies with the concepts, classifications, and objectives set forth in the General Codex of edgetk, particularly Chapter II, Section II on Hash Functions and MACs.

---

### CHAPTER II — CRYPTOGRAPHIC HASH FUNCTIONS

**Art. 2º** A cryptographic hash function is an irreversible function that maps input data of arbitrary length to a fixed-size output digest.

§ 1º A cryptographic hash function shall satisfy the following security properties:

<ol type="I">
  <li>preimage resistance: given a digest, it is infeasible to find any input that produces that digest;</li>
  <li>second-preimage resistance: given an input, it is infeasible to find a different input that produces the same digest;</li>
  <li>collision resistance: it is infeasible to find any two distinct inputs that produce the same digest.</li>
</ol>

§ 2º Hash functions are used for the following purposes in edgetk:

<ol type="I">
  <li>data integrity verification, detecting accidental or intentional modifications;</li>
  <li>digital signature preprocessing, reducing the signature input to a fixed size;</li>
  <li>password protection, when combined with salts and stretching techniques;</li>
  <li>content addressing and deduplication;</li>
  <li>pseudorandom generation and key derivation.</li>
</ol>

---

#### SECTION I — APPROVED HASH FUNCTIONS

**Art. 3º** The following cryptographic hash functions are approved for use in edgetk.

§ 1º **SHA-256**:

<ol type="I">
  <li>produces a 256-bit (32-byte) digest;</li>
  <li>part of the SHA-2 family standardized by NIST;</li>
  <li>recommended for general-purpose hashing requiring 128 bits of collision resistance;</li>
  <li>shall be used as the default hash function unless a specific use case requires alternatives.</li>
</ol>

§ 2º **SHA-512**:

<ol type="I">
  <li>produces a 512-bit (64-byte) digest;</li>
  <li>provides 256 bits of collision resistance;</li>
  <li>recommended for applications requiring higher security margins;</li>
  <li>may be more efficient than SHA-256 on 64-bit architectures.</li>
</ol>

§ 3º **SHA-3 (Keccak)**:

<ol type="I">
  <li>available in output sizes of 224, 256, 384, and 512 bits;</li>
  <li>based on the sponge construction, fundamentally different from SHA-2;</li>
  <li>provides resistance against length extension attacks without additional precautions;</li>
  <li>recommended for new designs where SHA-2 compatibility is not required.</li>
</ol>

§ 4º **BLAKE2**:

<ol type="I">
  <li>available as BLAKE2b (optimized for 64-bit platforms) and BLAKE2s (optimized for 8- to 32-bit platforms);</li>
  <li>provides performance superior to SHA-2 and SHA-3 in software implementations;</li>
  <li>supports keyed hashing (directly functioning as a MAC);</li>
  <li>includes built-in salt and personalization features.</li>
</ol>

---

#### SECTION II — DEPRECATED AND PROHIBITED HASH FUNCTIONS

**Art. 4º** The following hash functions are either deprecated or prohibited in edgetk.

§ 1º **Deprecated functions** (allowed only for legacy compatibility):

<ol type="I">
  <li>SHA-1: shall not be used for digital signatures or collision-resistant applications; permitted only for non-security contexts such as checksums;</li>
  <li>MD5: shall not be used for any security purpose; permitted only for non-security checksums in isolated legacy systems.</li>
</ol>

§ 2º **Prohibited functions**:

<ol type="I">
  <li>MD4;</li>
  <li>RIPEMD-128;</li>
  <li>any hash function producing digests smaller than 224 bits for security-critical applications.</li>
</ol>

---

### CHAPTER III — MESSAGE AUTHENTICATION CODES (MACs)

**Art. 5º** A Message Authentication Code (MAC) is a keyed cryptographic function used to ensure the integrity and authenticity of a message.

§ 1º A MAC shall satisfy the following security properties:

<ol type="I">
  <li>unforgeability: an attacker without the secret key cannot produce a valid tag for any message not previously seen;</li>
  <li>key recovery resistance: the secret key cannot be derived from observed message-tag pairs.</li>
</ol>

§ 2º MACs provide the following guarantees:

<ol type="I">
  <li>integrity of the message, as any modification will invalidate the tag;</li>
  <li>authenticity of the message origin, as only a holder of the secret key can produce a valid tag.</li>
</ol>

§ 3º Unlike digital signatures, MACs do not provide non-repudiation, as the same secret key is shared between communicating parties.

---

#### SECTION I — APPROVED MAC CONSTRUCTIONS

**Art. 6º** The following MAC constructions are approved for use in edgetk.

§ 1º **HMAC (Hash-based Message Authentication Code)**:

<ol type="I">
  <li>constructed from a cryptographic hash function and a secret key;</li>
  <li>security reduces to the properties of the underlying hash function;</li>
  <li>approved combinations: HMAC-SHA-256 and HMAC-SHA-512;</li>
  <li>shall be used with keys of at least the output size of the underlying hash function.</li>
</ol>

§ 2º **CMAC (Cipher-based Message Authentication Code)**:

<ol type="I">
  <li>based on a block cipher, operating in a mode similar to CBC-MAC but with improved security for variable-length messages;</li>
  <li>uses the same block cipher keying material as the associated encryption operation when applicable;</li>
  <li>approved for use with AES as the underlying block cipher (AES-CMAC);</li>
  <li>provides authentication without requiring a hash function, suitable for hardware-constrained environments.</li>
</ol>

§ 3º **BLAKE2 as a keyed hash**:

<ol type="I">
  <li>BLAKE2 directly supports keyed operation without requiring the HMAC construction;</li>
  <li>provides higher performance than HMAC for the same security level;</li>
  <li>shall be used with keys of at least 128 bits for BLAKE2s and 256 bits for BLAKE2b.</li>
</ol>

§ 4º **Poly1305**:

<ol type="I">
  <li>a high-speed polynomial-based MAC designed for software implementation;</li>
  <li>requires a uniformly random 256-bit key;</li>
  <li>typically combined with ChaCha20 as part of ChaCha20-Poly1305 AEAD;</li>
  <li>may be used as a standalone MAC when appropriate keying material is available.</li>
</ol>

---

#### SECTION II — PROHIBITED MAC CONSTRUCTIONS

**Art. 7º** The following MAC constructions are prohibited in edgetk.

§ 1º **Prohibited constructions**:

<ol type="I">
  <li>CBC-MAC without appropriate safeguards (e.g., used with variable-length messages);</li>
  <li>MACs based on MD5 or SHA-1;</li>
  <li>any MAC using keys smaller than 128 bits.</li>
</ol>

---

### CHAPTER IV — KEY DERIVATION FUNCTIONS (KDFs)

**Art. 8º** A Key Derivation Function (KDF) is a cryptographic primitive that derives one or more cryptographic keys from a secret input, such as a shared secret, a password, or a master key.

§ 1º KDFs are classified into two operational contexts:

<ol type="I">
  <li>KDFs for key expansion, deriving multiple keys from a single high-entropy secret;</li>
  <li>KDFs for password-based key derivation, deriving keys from low-entropy passwords (covered in Chapter V).</li>
</ol>

§ 2º A key derivation function for key expansion shall satisfy the following properties:

<ol type="I">
  <li>pseudorandomness: output bits are indistinguishable from random;</li>
  <li>key independence: derived keys are independent of each other;</li>
  <li>preimage resistance: the input secret cannot be recovered from the output.</li>
</ol>

---

#### SECTION I — APPROVED KDFs FOR KEY EXPANSION

**Art. 9º** The following KDFs for key expansion are approved for use in edgetk.

§ 1º **HKDF (HMAC-based Key Derivation Function)**:

<ol type="I">
  <li>defined in RFC 5869, based on HMAC;</li>
  <li>consists of an extract phase (concentrating input entropy) and an expand phase (generating output keys);</li>
  <li>approved with HMAC-SHA-256 and HMAC-SHA-512 as underlying primitives;</li>
  <li>recommended for deriving keys from Diffie-Hellman shared secrets and other high-entropy sources.</li>
</ol>

§ 2º **KDF based on SHA-3 (KECCAK)**:

<ol type="I">
  <li>uses the SHAKE extendable-output functions (XOFs);</li>
  <li>provides arbitrary-length output directly from the sponge construction;</li>
  <li>simpler than HKDF when SHA-3 is already in use;</li>
  <li>approved for deriving keys from high-entropy secrets.</li>
</ol>

§ 3º **BLAKE2 as KDF**:

<ol type="I">
  <li>BLAKE2 includes built-in key derivation capabilities via its salt and personalization parameters;</li>
  <li>provides high performance and arbitrary output length;</li>
  <li>approved for use in edgetk as a lightweight KDF alternative.</li>
</ol>

---

### CHAPTER V — PASSWORD HASHING SCHEMES (PHS)

**Art. 10º** A Password Hashing Scheme (PHS) is a specialized KDF designed to derive cryptographic keys from low-entropy passwords, incorporating features that increase the cost of brute-force and dictionary attacks.

§ 1º Password hashing schemes differ from general-purpose hash functions in the following ways:

<ol type="I">
  <li>they incorporate a salt to prevent precomputation attacks (rainbow tables);</li>
  <li>they are intentionally slow or memory-hard to increase the cost of exhaustive search;</li>
  <li>they include a cost factor or work factor that can be increased as hardware improves.</li>
</ol>

§ 2º A password hashing scheme shall satisfy the following security properties:

<ol type="I">
  <li>salt uniqueness: each password shall be hashed with a distinct, cryptographically random salt;</li>
  <li>key stretching: the function shall be computationally expensive to execute;</li>
  <li>memory hardness: the function shall require significant memory to resist GPU and ASIC acceleration.</li>
</ol>

§ 3º Password hashing schemes shall be used exclusively for the following purposes:

<ol type="I">
  <li>storage of user passwords for authentication verification;</li>
  <li>derivation of encryption keys from user passwords.</li>
</ol>

---

#### SECTION I — APPROVED PASSWORD HASHING SCHEMES

**Art. 11º** The following password hashing schemes are approved for use in edgetk.

§ 1º **Argon2**:

<ol type="I">
  <li>winner of the Password Hashing Competition (PHC);</li>
  <li>available in three variants: Argon2d (resistant to GPU cracking), Argon2i (resistant to side-channel attacks), and Argon2id (combined approach);</li>
  <li>Argon2id shall be the default choice for password hashing;</li>
  <li>provides configurable parameters: memory size (m), number of iterations (t), and degree of parallelism (p);</li>
  <li>minimum parameters: memory of 64 MB, 3 iterations, parallelism of 1 for interactive systems; higher values are recommended for offline storage.</li>
</ol>

§ 2º **bcrypt**:

<ol type="I">
  <li>based on the Blowfish block cipher with a configurable cost factor (log2 rounds);</li>
  <li>includes a 128-bit salt automatically generated per password;</li>
  <li>output includes the salt, cost factor, and hash in a single encoded string;</li>
  <li>minimum cost factor shall be 10 (2¹⁰ rounds); cost factor shall be increased as hardware improves;</li>
  <li>recommended for legacy compatibility and environments where Argon2 is not available.</li>
</ol>

§ 3º **PBKDF2 (Password-Based Key Derivation Function 2)**:

<ol type="I">
  <li>defined in RFC 8018, based on HMAC;</li>
  <li>provides configurable iteration count and output length;</li>
  <li>not memory-hard, making it less resistant to GPU and ASIC attacks than Argon2;</li>
  <li>approved only when Argon2 is unavailable; minimum iteration count shall be 600,000 for SHA-256;</li>
  <li>shall be used with HMAC-SHA-256 or HMAC-SHA-512, never with SHA-1 or MD5.</li>
</ol>

§ 4º **Balloon** (optional):

<ol type="I">
  <li>memory-hard password hashing function with provable security guarantees;</li>
  <li>provides resistance against GPU and ASIC attacks comparable to Argon2;</li>
  <li>approved as an alternative to Argon2 for specialized applications.</li>
</ol>

---

#### SECTION II — PROHIBITED PASSWORD HASHING METHODS

**Art. 12º** The following password hashing methods are expressly prohibited in edgetk.

§ 1º **Prohibited methods**:

<ol type="I">
  <li>plaintext storage of passwords;</li>
  <li>unsalted hash functions (e.g., raw SHA-256, MD5) for password storage;</li>
  <li>salted but fast hash functions without iteration (e.g., single-round SHA-256 with salt);</li>
  <li>custom or proprietary password hashing algorithms not peer-reviewed;</li>
  <li>encryption of passwords instead of hashing (except when used with hardware security modules).</li>
</ol>

---

### CHAPTER VI — USAGE GUIDELINES AND SELECTION CRITERIA

**Art. 13º** The selection of the appropriate non-reversible primitive in edgetk shall follow these normative guidelines.

§ 1º **Hash function selection**:

<ol type="I">
  <li>use SHA-256 as the default general-purpose hash function;</li>
  <li>use SHA-512 for 64-bit platforms requiring higher security margins;</li>
  <li>use SHA-3 for new designs requiring length extension attack resistance;</li>
  <li>use BLAKE2 when maximum software performance is required.</li>
</ol>

§ 2º **MAC selection**:

<ol type="I">
  <li>use HMAC-SHA-256 as the default MAC construction;</li>
  <li>use KMAC when SHA-3 is already deployed in the system;</li>
  <li>use BLAKE2 in keyed mode for high-performance applications;</li>
  <li>use Poly1305 as part of AEAD (ChaCha20-Poly1305) or when a polynomial-based MAC is specifically required.</li>
</ol>

§ 3º **KDF selection**:

<ol type="I">
  <li>use HKDF with SHA-256 as the default KDF for key expansion from high-entropy secrets;</li>
  <li>use SHAKE (SHA-3) for KDF when SHA-3 is already in use;</li>
  <li>use password hashing schemes (Chapter V) exclusively for password-based key derivation.</li>
</ol>

§ 4º **Password hashing scheme selection**:

<ol type="I">
  <li>use Argon2id as the default password hashing scheme;</li>
  <li>use bcrypt for legacy systems or when Argon2 is unavailable;</li>
  <li>use PBKDF2 only when neither Argon2 nor bcrypt is available, with appropriately high iteration counts;</li>
  <li>all password hashing operations shall use a minimum salt length of 128 bits (16 bytes).</li>
</ol>

---

### CHAPTER VII — PARAMETER RECOMMENDATIONS

**Art. 14º** The following parameter recommendations are normative for all non-reversible primitives in edgetk.

§ 1º **Output length requirements**:

<ol type="I">
  <li>hash functions: minimum output of 256 bits for general use; 512 bits for high-security applications;</li>
  <li>MACs: minimum tag length of 128 bits; 256 bits recommended;</li>
  <li>password hash salts: minimum 128 bits (16 bytes); 256 bits (32 bytes) recommended.</li>
</ol>

§ 2º **Argon2 parameter recommendations**:

<ol type="I">
  <li>authentication and interactive logins: memory = 64 MB, iterations = 3, parallelism = 1, output length = 256 bits;</li>
  <li>file and disk encryption: memory = 256 MB, iterations = 4, parallelism = 2, output length = 256 bits;</li>
  <li>offline key storage: memory = 1 GB, iterations = 5, parallelism = 4, output length = 512 bits.</li>
</ol>

§ 3º **bcrypt parameter recommendations**:

<ol type="I">
  <li>minimum cost factor: 10;</li>
  <li>recommended cost factor for new deployments: 12 or higher;</li>
  <li>cost factor shall be increased as processing power improves over time.</li>
</ol>

§ 4º **PBKDF2 parameter recommendations** (when used):

<ol type="I">
  <li>minimum iteration count for SHA-256: 600,000;</li>
  <li>iteration counts shall be increased as processing power improves;</li>
  <li>output length shall be at least 256 bits.</li>
</ol>

---

### CHAPTER VIII — FINAL PROVISIONS

**Art. 15º** This Appendix may be extended to include additional hash functions, MACs, KDFs, or password hashing schemes, provided they conform to the classification framework established in this Appendix and the General Codex.

§ 1º Future extensions may include the BLAKE3 hash function, additional SHA-3 variants, or newly standardized password hashing schemes.

§ 2º Any proposed addition shall demonstrate resistance to known cryptanalytic attacks and provide clear security and performance trade-offs.

§ 3º Deprecated primitives shall be removed from edgetk after a transition period of no less than two years from the date of deprecation notice.

**Art. 16º** This Appendix enters into force upon its publication as part of the EDGE Toolkit Normative Codex.