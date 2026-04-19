# EDGE Toolkit: Normative

## APPENDIX III – BULK ENCRYPTION  
(Block Ciphers, Stream Ciphers, and AEAD Modes)

### CHAPTER I — GENERAL PROVISIONS

**Art. 1º** This Appendix establishes the normative framework for Bulk Encryption implemented in the EDGE Toolkit (edgetk), discerning between block ciphers and stream ciphers, and defining the approved Authenticated Encryption with Associated Data (AEAD) modes for each category.

§ 1º Bulk Encryption is defined as the class of symmetric cryptographic mechanisms in which ciphertext may be reverted to plaintext using the same secret key, primarily used for the protection of large volumes of data.

§ 2º Bulk encryption mechanisms are organized into two fundamental categories:

<ol type="I">
  <li>block ciphers, which process data in fixed-size chunks;</li>
  <li>stream ciphers, which process data continuously, bit by bit or byte by byte.</li>
</ol>

§ 3º This Appendix complies with the concepts, classifications, and objectives set forth in the General Codex of edgetk, particularly Chapter II, Section I on Bulk Encryption.

---

### CHAPTER II — FUNDAMENTAL DISTINCTION

**Art. 2º** The fundamental distinction between block ciphers and stream ciphers lies in how plaintext is transformed into ciphertext.

§ 1º A block cipher breaks plaintext messages into fixed-size blocks before converting them into ciphertext using a secret key. Each block is processed independently or in relation to previous blocks, depending on the mode of operation.

§ 2º A stream cipher breaks plaintext messages into individual bits or bytes, which are then converted into ciphertext by combining each unit with a pseudorandom keystream, typically using the XOR operation.

§ 3º To illustrate the distinction: encrypting a book one page at a time corresponds to a block cipher, whereas encrypting it one letter at a time corresponds to a stream cipher.

§ 4º Block ciphers mix plaintext bits together with key bits to produce ciphertext chunks of the same size, typically 128 bits. Stream ciphers, in contrast, generate pseudorandom bits from the key and encrypt the plaintext by combining it with those pseudorandom bits without mixing plaintext and key bits in reverse direction.

---

### CHAPTER III — BLOCK CIPHERS

**Art. 3º** A block cipher is a symmetric cryptographic primitive that encrypts plaintext in fixed-size blocks, producing ciphertext blocks of identical size.

§ 1º The block cipher implemented in edgetk shall operate on blocks of 128 bits.

§ 2º Block ciphers are deterministic: the same plaintext block, encrypted with the same key, always produces the same ciphertext block. This property necessitates careful selection of modes of operation to ensure semantic security.

§ 3º Block ciphers form the backbone of many cryptographic technologies in widespread use today, including network security protocols, disk encryption, and file protection systems.

---

#### SECTION I — BLOCK CIPHER MODES OF OPERATION

**Art. 4º** A mode of operation is an algorithm that describes how to repeatedly apply a block cipher's single-block encryption operation to transform plaintext longer than a single block.

§ 1º Modes of operation are classified into the following categories:

<ol type="I">
  <li>unauthenticated modes, which provide only confidentiality;</li>
  <li>authenticated modes (AEAD), which provide confidentiality, integrity, and authenticity simultaneously.</li>
</ol>

§ 2º The edgetk shall NOT implement unauthenticated modes (ECB, CBC, CFB, OFB, CTR) without an accompanying integrity mechanism, as they are vulnerable to various attacks including padding oracles, bit-flipping, and block rearrangement.

§ 3º All block cipher usage in edgetk shall employ an approved AEAD mode as defined in Chapter V of this Appendix.

---

##### SUBSECTION I — DIFFERENCES BETWEEN BLOCK CIPHER MODES

**Art. 5º** The following distinctions among block cipher modes of operation are normative for the correct selection and implementation in edgetk.

§ 1º **Electronic Codebook (ECB) – PROHIBITED**:

<ol type="I">
  <li>each plaintext block is encrypted independently with the same key;</li>
  <li>identical plaintext blocks produce identical ciphertext blocks, revealing patterns;</li>
  <li>ECB shall not be used under any circumstance in edgetk.</li>
</ol>

§ 2º **Cipher Block Chaining (CBC) – DEPRECATED**:

<ol type="I">
  <li>each plaintext block is XORed with the previous ciphertext block before encryption;</li>
  <li>requires an initialization vector (IV) that must be unpredictable;</li>
  <li>provides only confidentiality and is vulnerable to padding oracle attacks;</li>
  <li>CBC shall only be used for compatibility with legacy systems and must be combined with a separate HMAC for integrity.</li>
</ol>

§ 3º **Counter Mode (CTR) – APPROVED FOR AEAD COMBINATIONS**:

<ol type="I">
  <li>converts a block cipher into a stream cipher by encrypting successive counter values;</li>
  <li>the ciphertext is produced by XORing plaintext with the resulting keystream;</li>
  <li>provides only confidentiality but enables parallel encryption and decryption;</li>
  <li>CTR is approved only when combined with an authentication mechanism as part of an AEAD mode such as GCM.</li>
</ol>

§ 4º **Galois/Counter Mode (GCM) – APPROVED**:

<ol type="I">
  <li>combines CTR mode for confidentiality with Galois Message Authentication Code (GMAC) for integrity and authenticity;</li>
  <li>supports associated data that is authenticated but not encrypted;</li>
  <li>requires unique IVs for each encryption operation with the same key;</li>
  <li>GCM is approved for high-performance applications requiring parallelizable authentication.</li>
</ol>

§ 5º The essential difference among modes reduces to:

<ol type="I">
  <li>whether the mode provides authentication (ECB, CBC, CTR do not; GCM, CCM, MGM do);</li>
  <li>whether encryption can be parallelized (ECB, CTR, GCM can; CBC cannot);</li>
  <li>whether the mode is vulnerable to padding attacks (CBC is; CTR-based modes are not);</li>
  <li>whether the mode requires nonce uniqueness (GCM, CCM, MGM do; ECB does not, but is insecure).</li>
</ol>

---

### CHAPTER IV — STREAM CIPHERS

**Art. 6º** A stream cipher is a symmetric cryptographic primitive that encrypts plaintext continuously, bit by bit or byte by byte, by combining the plaintext with a pseudorandom keystream.

§ 1º Unlike block ciphers, stream ciphers do not mix plaintext and key bits. Instead, they generate a pseudorandom keystream from the secret key and combine it with the plaintext, typically using the XOR operation.

§ 2º Stream ciphers are characterized by:

<ol type="I">
  <li>no need for padding, as they operate on data of any length;</li>
  <li>low latency, as each bit or byte can be encrypted as it arrives;</li>
  <li>simplicity of implementation in hardware and software.</li>
</ol>

§ 3º Stream ciphers are particularly suitable for:

<ol type="I">
  <li>real-time communications where low latency is critical;</li>
  <li>environments with limited memory or processing resources;</li>
  <li>encryption of continuous data streams such as network traffic or audio/video streams.</li>
</ol>

§ 4º A critical requirement for all stream ciphers is that the same keystream shall never be reused for two different plaintexts. Each encryption operation requires a unique nonce or initialization vector.

---

### CHAPTER V — APPROVED AEAD MODES FOR BULK ENCRYPTION

**Art. 7º** The edgetk shall implement Authenticated Encryption with Associated Data (AEAD) for all bulk encryption operations. AEAD provides confidentiality, integrity, and authenticity in a single integrated mechanism.

§ 1º The following AEAD constructions are approved for use in edgetk, covering both block cipher-based and stream cipher-based designs.

---

#### SECTION I — AES-GCM

**Art. 8º** AES-GCM is an AEAD mode based on the Advanced Encryption Standard (AES) block cipher operating in Galois/Counter Mode.

§ 1º AES-GCM combines:

<ol type="I">
  <li>AES in CTR mode for confidentiality, converting the block cipher into a stream cipher;</li>
  <li>Galois Message Authentication Code (GMAC) for integrity and authenticity.</li>
</ol>

§ 2º AES-GCM provides the following characteristics:

<ol type="I">
  <li>high performance, particularly on hardware with AES and carryless multiplication instructions;</li>
  <li>parallelizable encryption and authentication;</li>
  <li>support for associated data that is authenticated but not encrypted.</li>
</ol>

§ 3º Security requirements for AES-GCM:

<ol type="I">
  <li>the IV shall be unique for each encryption operation with the same key;</li>
  <li>IVs shall not repeat; repetition catastrophically compromises security;</li>
  <li>the key shall be rotated after a maximum of 2³² encryptions.</li>
</ol>

§ 4º AES-GCM is approved for general-purpose bulk encryption in edgetk.

---

#### SECTION II — ChaCha20-Poly1305

**Art. 9º** ChaCha20-Poly1305 is an AEAD construction combining the ChaCha20 stream cipher with the Poly1305 message authentication code.

§ 1º ChaCha20-Poly1305 consists of:

<ol type="I">
  <li>ChaCha20, a stream cipher that generates a pseudorandom keystream using a 256-bit key and a 96-bit nonce;</li>
  <li>Poly1305, a high-speed polynomial-based message authentication code.</li>
</ol>

§ 2º ChaCha20-Poly1305 provides the following characteristics:

<ol type="I">
  <li>high performance in software without special hardware instructions;</li>
  <li>resistance to timing side-channel attacks due to its design using only additions, rotations, and XOR operations;</li>
  <li>simplicity of implementation with reduced risk of implementation errors.</li>
</ol>

§ 3º Security requirements for ChaCha20-Poly1305:

<ol type="I">
  <li>the nonce shall be unique for each encryption operation with the same key;</li>
  <li>nonce reuse compromises security in a similar manner to AES-GCM.</li>
</ol>

§ 4º ChaCha20-Poly1305 is approved for general-purpose bulk encryption in edgetk, particularly recommended for software-only implementations without hardware acceleration.

---

#### SECTION III — Ascon

**Art. 10º** Ascon is a family of lightweight authenticated encryption algorithms designed for constrained environments.

§ 1º Ascon is characterized by:

<ol type="I">
  <li>a sponge-based construction that can operate as both a block cipher-like and stream cipher-like design;</li>
  <li>low memory footprint, requiring minimal RAM and ROM;</li>
  <li>high performance on resource-constrained devices including microcontrollers and embedded systems;</li>
  <li>resistance to side-channel attacks.</li>
</ol>

§ 2º Ascon is particularly suitable for:

<ol type="I">
  <li>Internet of Things (IoT) devices;</li>
  <li>edge computing nodes with limited resources;</li>
  <li>wireless sensor networks;</li>
  <li>embedded systems without dedicated cryptographic hardware.</li>
</ol>

§ 3º Ascon was selected as the standard for lightweight cryptography by the National Institute of Standards and Technology (NIST).

§ 4º Ascon is approved for use in edgetk for resource-constrained environments where AES-GCM or ChaCha20-Poly1305 may be impractical.

---

#### SECTION IV — Kuznechik-MGM

**Art. 11º** Kuznechik-MGM is an AEAD mode combining the Kuznechik block cipher (GOST R 34.12-2015) with the Multilinear Galois Mode (MGM) of operation.

§ 1º Kuznechik-MGM consists of:

<ol type="I">
  <li>Kuznechik, a 128-bit block cipher defined by the Russian federal standard;</li>
  <li>MGM, an authenticated encryption mode based on counter mode with a polynomial hash function similar to GCM.</li>
</ol>

§ 2º Kuznechik-MGM provides the following characteristics:

<ol type="I">
  <li>parallelizable encryption and decryption;</li>
  <li>support for associated data;</li>
  <li>compliance with Russian cryptographic standards for regulated environments.</li>
</ol>

§ 3º Security requirements for Kuznechik-MGM:

<ol type="I">
  <li>the nonce shall be unique for each encryption operation with the same key;</li>
  <li>the same nonce shall not be reused for different plaintexts.</li>
</ol>

§ 4º Kuznechik-MGM is approved for use in edgetk exclusively for deployments requiring compliance with GOST standards. For general-purpose applications, AES-GCM or ChaCha20-Poly1305 are preferred.

---

### CHAPTER VI — COMPARATIVE GUIDELINES

**Art. 12º** The selection of the appropriate bulk encryption mechanism in edgetk shall follow these normative guidelines.

§ 1º **Block cipher vs. stream cipher selection**:

<ol type="I">
  <li>use block cipher-based AEAD (AES-GCM) when hardware acceleration is available and maximum performance is required;</li>
  <li>use stream cipher-based AEAD (ChaCha20-Poly1305) for software implementations without hardware acceleration or when resistance to timing attacks is critical;</li>
  <li>use lightweight AEAD (Ascon) for resource-constrained embedded devices;</li>
  <li>use Kuznechik-MGM only when regulatory compliance with Russian standards is mandatory.</li>
</ol>

§ 2º **Performance characteristics summary**:

<ol type="I">
  <li>AES-GCM: fastest on hardware with AES-NI and CLMUL instructions;</li>
  <li>ChaCha20-Poly1305: fastest in software on general-purpose CPUs;</li>
  <li>Ascon: lowest memory footprint and suitable for 8-bit and 16-bit microcontrollers;</li>
  <li>Kuznechik-MGM: comparable performance to AES-GCM on hardware supporting the Kuznechik cipher.</li>
</ol>

§ 3º **Security characteristics summary**:

<ol type="I">
  <li>all four approved AEAD modes provide strong confidentiality, integrity, and authenticity when used correctly;</li>
  <li>all four require unique nonces per encryption operation with the same key;</li>
  <li>none of the approved modes are known to be vulnerable to practical cryptanalytic attacks when properly implemented.</li>
</ol>

---

### CHAPTER VII — PROHIBITED AND DEPRECATED MECHANISMS

**Art. 13º** The following bulk encryption mechanisms are expressly prohibited or deprecated in edgetk.

§ 1º **Prohibited mechanisms**:

<ol type="I">
  <li>ECB mode (Electronic Codebook) for any purpose;</li>
  <li>RC4 stream cipher;</li>
  <li>any unauthenticated mode used without a separate integrity mechanism.</li>
</ol>

§ 2º **Deprecated mechanisms** (allowed only for legacy compatibility):

<ol type="I">
  <li>CBC mode without explicit HMAC;</li>
  <li>CTR mode without explicit HMAC;</li>
  <li>any cipher using less than 128-bit keys.</li>
</ol>

---

### CHAPTER VIII — FINAL PROVISIONS

**Art. 14º** This Appendix may be extended to include additional AEAD modes, block ciphers, or stream ciphers, provided they conform to the classification framework established in this Appendix and the General Codex.

§ 1º Future extensions may include modes such as CCM, OCB, or XChaCha20-Poly1305.

§ 2º Any proposed addition shall demonstrate resistance to known cryptanalytic attacks and provide clear performance and security trade-offs.

**Art. 15º** This Appendix enters into force upon its publication as part of the EDGE Toolkit Normative Codex.