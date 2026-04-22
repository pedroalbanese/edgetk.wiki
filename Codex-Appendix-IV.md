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

**Art. 3º** The following cryptographic hash functions are approved for use in edgetk:

<ol type="I">
  <li><strong>SHA-256</strong>: produces a 256-bit (32-byte) digest; part of the SHA-2 family standardized by NIST; recommended for general-purpose hashing requiring 128 bits of collision resistance; shall be used as the default hash function unless a specific use case requires alternatives;</li>
  <li><strong>SHA-512</strong>: produces a 512-bit (64-byte) digest; provides 256 bits of collision resistance; recommended for applications requiring higher security margins; may be more efficient than SHA-256 on 64-bit architectures;</li>
  <li><strong>SHA-3 (Keccak)</strong>: available in output sizes of 224, 256, 384, and 512 bits; based on the sponge construction, fundamentally different from SHA-2; provides resistance against length extension attacks without additional precautions; recommended for new designs where SHA-2 compatibility is not required;</li>
  <li><strong>BLAKE2</strong>: available as BLAKE2b (optimized for 64-bit platforms) and BLAKE2s (optimized for 8- to 32-bit platforms); provides performance superior to SHA-2 and SHA-3 in software implementations; supports keyed hashing (directly functioning as a MAC); includes built-in salt and personalization features;</li>
  <li><strong>Streebog (GOST R 34.11-2012)</strong>: Russian cryptographic hash function standard; available in two output sizes: 256 bits and 512 bits; based on the Streebog compression function which uses a 512-bit block cipher; approved for deployments requiring compliance with Russian cryptographic standards;</li>
  <li><strong>SM3 (Chinese National Standard GM/T 0004-2012)</strong>: Chinese cryptographic hash function standard; produces a 256-bit digest; based on a Merkle-Damgård construction with message padding and compression function; approved for deployments requiring compliance with Chinese cryptographic standards, used in conjunction with SM2 signatures and SM4 encryption.</li>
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

**Art. 6º** The following MAC constructions are approved for use in edgetk:

<ol type="I">
  <li><strong>HMAC (Hash-based Message Authentication Code)</strong>: constructed from a cryptographic hash function and a secret key; security reduces to the properties of the underlying hash function; approved combinations: HMAC-SHA-256 and HMAC-SHA-512; shall be used with keys of at least the output size of the underlying hash function;</li>
  <li><strong>CMAC (Cipher-based Message Authentication Code)</strong>: based on a block cipher, operating in a mode similar to CBC-MAC but with improved security for variable-length messages; uses the same block cipher keying material as the associated encryption operation when applicable; approved for use with AES as the underlying block cipher (AES-CMAC); provides authentication without requiring a hash function, suitable for hardware-constrained environments;</li>
  <li><strong>BLAKE2 as a keyed hash</strong>: BLAKE2 directly supports keyed operation without requiring the HMAC construction; provides higher performance than HMAC for the same security level; shall be used with keys of at least 128 bits for BLAKE2s and 256 bits for BLAKE2b;</li>
  <li><strong>Poly1305</strong>: a high-speed polynomial-based MAC designed for software implementation; requires a uniformly random 256-bit key; typically combined with ChaCha20 as part of ChaCha20-Poly1305 AEAD; may be used as a standalone MAC when appropriate keying material is available.</li>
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

**Art. 9º** The following KDFs for key expansion are approved for use in edgetk:

<ol type="I">
  <li><strong>HKDF (HMAC-based Key Derivation Function)</strong>: defined in RFC 5869, based on HMAC; consists of an extract phase (concentrating input entropy) and an expand phase (generating output keys); approved with HMAC-SHA-256 and HMAC-SHA-512 as underlying primitives; recommended for deriving keys from Diffie-Hellman shared secrets and other high-entropy sources;</li>
  <li><strong>Lyra2</strong>: a password-based key derivation function (PBKDF) designed for high memory hardness; provides resistance against GPU, FPGA, and ASIC brute-force attacks; supports configurable parameters for time cost, memory cost, and parallelism; approved for deriving cryptographic keys from both high-entropy secrets and passwords;</li>
  <li><strong>BLAKE3 as KDF</strong>: a cryptographic hash function with built-in keyed mode and extendable output (XOF); provides significantly higher performance than BLAKE2 and SHA-3 in software; supports arbitrary output length and parallelizable tree hashing; approved for use in edgetk as a high-performance KDF alternative for key expansion from high-entropy secrets.</li>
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

**Art. 11º** The following password hashing schemes are approved for use in edgetk:

<ol type="I">
  <li><strong>Argon2</strong>: winner of the Password Hashing Competition (PHC); available in three variants: Argon2d (resistant to GPU cracking), Argon2i (resistant to side-channel attacks), and Argon2id (combined approach); Argon2id shall be the default choice for password hashing; provides configurable parameters: memory size (m), number of iterations (t), and degree of parallelism (p); minimum parameters: memory of 64 MB, 3 iterations, parallelism of 1 for interactive systems; higher values are recommended for offline storage;</li>
  <li><strong>Scrypt</strong>: a memory-hard password hashing function designed to resist large-scale hardware attacks; requires configurable parameters: memory cost (N), block size (r), and parallelization factor (p); includes a cryptographically random salt of at least 128 bits; minimum memory cost (N) shall be 16384 (2¹⁴); block size (r) shall be 8; parallelization (p) shall be 1 for interactive systems; recommended for environments requiring memory hardness where Argon2 is not available;</li>
  <li><strong>PBKDF2 (Password-Based Key Derivation Function 2)</strong>: defined in RFC 8018, based on HMAC; provides configurable iteration count and output length; not memory-hard, making it less resistant to GPU and ASIC attacks than Argon2; approved only when Argon2 is unavailable; minimum iteration count shall be 600,000 for SHA-256; shall be used with HMAC-SHA-256 or HMAC-SHA-512, never with SHA-1 or MD5.</li>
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
  <li>use BLAKE2 in keyed mode for high-performance applications;</li>
  <li>use Poly1305 as part of AEAD (ChaCha20-Poly1305) or when a polynomial-based MAC is specifically required.</li>
</ol>

§ 3º **KDF selection**:

<ol type="I">
  <li>use HKDF with SHA3-256 as the default KDF for key expansion from high-entropy secrets;</li>
  <li>use password hashing schemes (Chapter V) exclusively for password-based key derivation.</li>
</ol>

§ 4º **Password hashing scheme selection**:

<ol type="I">
  <li>use Argon2id as the default password hashing scheme;</li>
  <li>use PBKDF2 only when neither Argon2 nor Scrypt is available, with appropriately high iteration counts;</li>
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

§ 2º **PBKDF2 parameter recommendations** (when used):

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

**Art. 16º** This Appendix enters into force upon its publication as part of the EDGE Toolkit Normative Codex.