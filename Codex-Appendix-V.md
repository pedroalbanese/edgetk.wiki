# EDGE Toolkit: Normative

## APPENDIX V – DIGITAL SIGNATURES  
(Classical, Modern, Post-Quantum, Deterministic, and Stochastic Schemes)

### CHAPTER I — GENERAL PROVISIONS

**Art. 1º** This Appendix establishes the normative framework for Digital Signatures implemented in the EDGE Toolkit (edgetk), discerning between classical, modern, and post-quantum signature schemes, as well as between deterministic and stochastic (randomized) algorithms.

§ 1º Digital signatures are asymmetric cryptographic mechanisms used to ensure authenticity, integrity, and non-repudiation of digital data, as defined in the General Codex, Art. 7º.

§ 2º Digital signatures are organized according to the following classification axes:

<ol type="I">
  <li>the cryptographic era: classical, modern, or post-quantum;</li>
  <li>the signature generation method: deterministic (no randomness) or stochastic (randomized);</li>
  <li>the underlying hard problem: integer factorization, discrete logarithm, elliptic curve, lattice, hash-based, or multivariate.</li>
</ol>

§ 3º This Appendix complies with the concepts, classifications, and objectives set forth in the General Codex of edgetk, particularly Chapter III, Section I on Digital Signatures.

---

### CHAPTER II — CLASSICAL DIGITAL SIGNATURES

**Art. 2º** Classical digital signatures are schemes developed between the late 1970s and the early 1990s, primarily based on the hardness of integer factorization and the discrete logarithm problem in multiplicative groups of finite fields.

§ 1º Classical signatures are characterized by:

<ol type="I">
  <li>reliance on mathematical problems that are not known to be quantum-resistant;</li>
  <li>larger key and signature sizes compared to modern elliptic curve variants;</li>
  <li>widespread deployment in legacy systems and standards.</li>
</ol>

§ 2º The following classical signature schemes are recognized for historical and legacy purposes:

<ol type="I">
  <li><strong>RSA (Rivest–Shamir–Adleman)</strong>: based on the hardness of integer factorization; supports both deterministic (RSA-PKCS#1 v1.5) and stochastic (RSA-PSS) variants;</li>
  <li><strong>DSA (Digital Signature Algorithm)</strong>: based on the discrete logarithm problem in finite fields; inherently stochastic;</li>
  <li><strong>ElGamal Signature Scheme</strong>: the foundational discrete-logarithm signature scheme; stochastic.</li>
</ol>

§ 3º Classical signatures are **deprecated** in edgetk for new deployments, except for legacy compatibility. RSA with appropriate key lengths (minimum 3072 bits) may be used only when interoperability with legacy systems is required.

---

### CHAPTER III — MODERN DIGITAL SIGNATURES

**Art. 3º** Modern digital signatures are schemes developed from the mid-1990s onward, primarily based on elliptic curve cryptography (ECC), offering smaller key sizes, faster operations, and stronger security per bit compared to classical schemes.

§ 1º Modern signatures are characterized by:

<ol type="I">
  <li>reliance on the elliptic curve discrete logarithm problem (ECDLP);</li>
  <li>significantly smaller key and signature sizes than classical schemes;</li>
  <li>higher performance, particularly on constrained devices;</li>
  <li>resistance to all known classical cryptographic attacks.</li>
</ol>

§ 2º The following modern signature schemes are approved for use in edgetk:

<ol type="I">
  <li><strong>ECDSA (Elliptic Curve Digital Signature Algorithm)</strong>: a stochastic signature scheme based on ECDLP; approved with curves P-256, P-384, and others as specified in edgetk elliptic curve policy;</li>
  <li><strong>SM2</strong>: a stochastic signature scheme based on ECDLP, standardized by the Chinese government (GM/T 0003-2012); approved for deployments requiring compliance with Chinese cryptographic standards, using the SM3 hash function and recommended curves such as sm2p256v1;</li>
  <li><strong>GOST R 34.10-2012</strong>: a stochastic signature scheme based on ECDLP, standardized by the Russian government; approved for deployments requiring compliance with Russian cryptographic standards (GOST), using the Streebog hash function (GOST R 34.11-2012) and curves defined in GOST R 34.10-2012, including id-tc26-gost-3410-2012-256-paramSetA and id-tc26-gost-3410-2012-512-paramSetA;</li>
  <li><strong>Ed25519</strong>: a deterministic signature scheme based on Curve25519; approved as the default for general-purpose signing due to its high performance and security;</li>
  <li><strong>Ed448</strong>: a deterministic signature scheme based on Curve448; approved for high-security applications requiring 224-bit security level;</li>
  <li><strong>BLS (Boneh–Lynn–Shacham)</strong>: a deterministic signature scheme based on bilinear pairings; approved for applications requiring signature aggregation, such as blockchain consensus and threshold signatures.</li>
</ol>

---

#### SECTION I — DETERMINISTIC SIGNATURES

**Art. 4º** A deterministic signature scheme is one in which the signature generation process depends only on the private key and the message, without any source of randomness.

§ 1º Deterministic signatures provide the following properties:

<ol type="I">
  <li>identical messages signed with the same private key always produce the same signature;</li>
  <li>no randomness source is required, eliminating risks of weak random number generation;</li>
  <li>reproducibility enables deterministic verification and testing.</li>
</ol>

§ 2º The primary advantage of deterministic signatures is **security**: many historical vulnerabilities in stochastic signatures arose from flawed random number generators.

§ 3º The approved deterministic signature schemes in edgetk are:

<ol type="I">
  <li><strong>Ed25519</strong>: the default deterministic signature scheme, using SHA-512 as the deterministic nonce generator;</li>
  <li><strong>Ed448</strong>: deterministic signature scheme using SHAKE256 as the deterministic nonce generator;</li>
  <li><strong>BLS (Boneh–Lynn–Shacham)</strong>: deterministic signature scheme based on bilinear pairings, with no randomness in the signing process; approved for applications requiring signature aggregation;</li>
</ol>

---

#### SECTION II — STOCHASTIC (RANDOMIZED) SIGNATURES

**Art. 5º** A stochastic signature scheme is one in which the signature generation process incorporates a cryptographically secure random nonce or salt, producing different signatures for the same message signed with the same private key.

§ 1º Stochastic signatures provide the following properties:

<ol type="I">
  <li>identical messages signed with the same private key produce different signatures with overwhelming probability;</li>
  <li>requires a cryptographically secure random number generator (CSPRNG);</li>
  <li>provides additional security properties in certain contexts, such as resistance to certain side-channel attacks.</li>
</ol>

§ 2º The primary disadvantage of stochastic signatures is **vulnerability to nonce reuse**: if the same nonce is used twice with the same private key, the private key can be recovered.

§ 3º The approved stochastic signature schemes in edgetk are:

<ol type="I">
  <li><strong>ECDSA</strong>: inherently stochastic, requiring a fresh random nonce per signature;</li>
  <li><strong>SM2</strong>: inherently stochastic, requiring a fresh random nonce per signature;</li>
  <li><strong>GOST R 34.10-2012</strong>: inherently stochastic, requiring a fresh random nonce per signature;</li>
</ol>

§ 4º Stochastic signatures shall only be used when:

<ol type="I">
  <li>deterministic alternatives are not available or not interoperable; or</li>
  <li>the use case explicitly requires non-deterministic signatures (e.g., privacy-preserving protocols).</li>
</ol>

§ 5º When using stochastic signatures, implementations shall:

<ol type="I">
  <li>use a cryptographically secure random number generator conforming to the General Codex;</li>
  <li>ensure that nonces are generated uniformly at random over the entire space;</li>
  <li>never reuse nonces across different signatures with the same private key.</li>
</ol>

---

#### SECTION III — COMPARISON OF DETERMINISTIC AND STOCHASTIC SIGNATURES

**Art. 6º** The following comparative guidelines shall inform the selection between deterministic and stochastic signature schemes in edgetk.

| Criterion | Deterministic (Ed25519, Ed448) | Stochastic (ECDSA, SM2, GOST) |
|-----------|-------------------------------|----------------------------------|
| Randomness requirement | None | CSPRNG required |
| Signature reproducibility | Same message → same signature | Same message → different signatures |
| Risk of nonce reuse | Not applicable | Private key compromise |
| Side-channel resistance | Requires careful implementation | May offer better resistance with random blinding |
| Performance | Generally faster | Slightly slower due to random generation |
| Default recommendation | **Preferred** | Use only when necessary |

---

### CHAPTER IV — IDENTITY-BASED SIGNATURES (IBS)

**Art. 7º** Identity-Based Signatures (IBS) are digital signature schemes in which the signer's public key is derived directly from an identity string (e.g., email address, username, or digital identifier), eliminating the need for certificate authorities and public key directories.

§ 1º IBS is the signature analogue of Identity-Based Encryption (IBE), sharing the same key management infrastructure:

<ol type="I">
  <li>a trusted Private Key Generator (PKG) holds a master secret key;</li>
  <li>users obtain private keys from the PKG corresponding to their identity;</li>
  <li>any verifier can verify a signature using only the signer's identity and the system public parameters.</li>
</ol>

§ 2º IBS provides the following guarantees:

<ol type="I">
  <li>authenticity of the signer, as only the holder of the private key corresponding to the identity can produce valid signatures;</li>
  <li>integrity of the signed message;</li>
  <li>implicit certificate-less key management, reducing infrastructure complexity.</li>
</ol>

§ 3º IBS schemes are classified as **stochastic**, requiring random nonces in the signature generation process, as they typically rely on randomized constructions for security.

---

#### SECTION I — APPROVED IBS SCHEMES

**Art. 8º** The following Identity-Based Signature schemes are approved for use in edgetk.

§ 1º **Hess IBS (Florian Hess, 2003)** :

<ol type="I">
  <li>based on bilinear pairings (Weil or Tate pairing);</li>
  <li>provides short signatures and efficient verification;</li>
  <li>stochastic signature scheme requiring random nonces;</li>
  <li>approved for general-purpose IBS deployments.</li>
</ol>

§ 2º **Cha–Cheon IBS (Jae Choon Cha and Jung Hee Cheon, 2003)** :

<ol type="I">
  <li>based on the Gap Diffie-Hellman (GDH) groups;</li>
  <li>offers a simpler construction than Hess IBS;</li>
  <li>stochastic signature scheme requiring random nonces;</li>
  <li>approved for applications requiring compatibility with Cha–Cheon IBE systems.</li>
</ol>

§ 3º **Barreto et al. IBS (Paulo S. L. M. Barreto, Benoît Libert, Noel McCullagh, Jean-Jacques Quisquater, 2005)** :

<ol type="I">
  <li>based on bilinear pairings with optimized efficiency;</li>
  <li>provides shorter signatures than earlier schemes;</li>
  <li>stochastic signature scheme requiring random nonces;</li>
  <li>approved for high-performance IBS deployments.</li>
</ol>

§ 4º **SM9 (Chinese National Standard GM/T 0044-2016)** :

<ol type="I">
  <li>an Identity-Based Cryptographic standard established by the Chinese government, covering both encryption and signatures;</li>
  <li>based on bilinear pairings on elliptic curves;</li>
  <li>stochastic signature scheme requiring random nonces;</li>
  <li>approved for deployments requiring compliance with Chinese IBS standards, using the SM3 hash function and recommended pairing-friendly curves.</li>
</ol>

---

#### SECTION II — IBS SECURITY REQUIREMENTS

**Art. 9º** The secure operation of IBS within edgetk depends on the following mandatory requirements.

§ 1º The PKG master secret key shall be protected with the same security level as the master secret in IBE systems, as defined in Appendix II.

§ 2º All IBS schemes require bilinear pairings; implementations shall use constant-time pairing operations to mitigate side-channel attacks.

§ 3º Identity strings shall be canonicalized before hashing to prevent equivalence attacks (e.g., "user@example.com" vs "User@example.com").

§ 4º Revoked identities shall be published in the identity status directory (Appendix II, Art. 6º) and signatures from revoked identities shall be rejected.

---

#### SECTION III — COMPARISON WITH TRADITIONAL SIGNATURES

**Art. 10º** The following comparative guidelines inform the selection between IBS and traditional certificate-based signatures.

| Criterion | IBS | Traditional (Ed25519, ECDSA) |
|-----------|-----|------------------------------|
| Public key distribution | Identity string (no certificate) | Certificate or out-of-band |
| PKI infrastructure | PKG required | CA and certificate management |
| Key revocation | Identity directory | CRL or OCSP |
| Key escrow | PKG can derive all private keys | No escrow by design |
| Non-repudiation | Limited (PKG can forge) | Full (private key under user control) |
| Best suited for | Closed systems, email, IoT | Open systems, general-purpose |

§ 1º IBS is recommended for closed ecosystems where trust in the PKG is acceptable (e.g., enterprise email, military communications, IoT fleets).

§ 2º Traditional signatures are recommended for open systems where non-repudiation and absence of key escrow are required (e.g., public blockchain, software signing, legal documents).

---

### CHAPTER V — POST-QUANTUM DIGITAL SIGNATURES

**Art. 11º** Post-quantum digital signatures are cryptographic schemes designed to remain secure against attacks from both classical and quantum computers, specifically against Shor's algorithm and Grover's algorithm.

§ 1º Quantum computers pose a significant threat to classical and modern signature schemes:

<ol type="I">
  <li>Shor's algorithm efficiently solves integer factorization (breaking RSA) and discrete logarithms (breaking DSA, ECDSA, EdDSA);</li>
  <li>Grover's algorithm provides quadratic speedup for brute-force attacks, reducing effective key strength.</li>
</ol>

§ 2º Post-quantum signatures are based on hard mathematical problems believed to be resistant to quantum attacks, including:

<ol type="I">
  <li>lattice-based cryptography;</li>
  <li>hash-based cryptography;</li>
  <li>multivariate polynomial cryptography;</li>
  <li>code-based cryptography;</li>
  <li>isogeny-based cryptography (less mature).</li>
</ol>

---

#### SECTION I — APPROVED POST-QUANTUM SIGNATURE SCHEMES

**Art. 12º** The following post-quantum signature schemes are approved for use in edgetk, based on the NIST Post-Quantum Cryptography Standardization project outcomes.

§ 1º **ML-DSA (Module-Lattice Digital Signature Algorithm, formerly Dilithium)** :

<ol type="I">
  <li>based on the hardness of the Module Learning with Errors (MLWE) problem;</li>
  <li>provides strong security guarantees with efficient signing and verification;</li>
  <li>features relatively compact signatures (2-3 KB) and moderate key sizes;</li>
  <li>approved as the primary lattice-based signature scheme in edgetk;</li>
  <li>available in deterministic and stochastic variants; deterministic recommended.</li>
</ol>

§ 2º **LMS (Leighton-Micali Signature)** :

<ol type="I">
  <li>a stateful hash-based signature scheme standardized in RFC 8554;</li>
  <li>based solely on cryptographic hash functions, with no number-theoretic assumptions;</li>
  <li>provides post-quantum security with well-understood security proofs;</li>
  <li>requires careful state management: each private key shall be used exactly once to prevent security loss;</li>
  <li>approved for applications where stateful signatures can be safely managed, such as firmware signing and code signing.</li>
</ol>

§ 3º **SLH-DSA (Stateless Hash-Based Digital Signature Algorithm, formerly SPHINCS+)** :

<ol type="I">
  <li>based on cryptographic hash functions (no number-theoretic assumptions);</li>
  <li>provides the strongest security guarantees among post-quantum schemes;</li>
  <li>stateless, unlike older hash-based schemes (e.g., XMSS, LMS);</li>
  <li>features larger signatures (8-40 KB) and slower performance;</li>
  <li>approved for high-security applications where signature size is not constrained.</li>
</ol>

---

#### SECTION II — HYBRID AND MIGRATION STRATEGIES

**Art. 13º** For the transition period to post-quantum cryptography, edgetk shall support hybrid signature modes.

§ 1º A hybrid signature is defined as a combination of a classical/modern signature and a post-quantum signature applied to the same message.

§ 2º Hybrid signatures provide:

<ol type="I">
  <li>security that is at least as strong as the strongest component scheme;</li>
  <li>backward compatibility with systems not yet upgraded to post-quantum;</li>
  <li>defense-in-depth against unforeseen cryptanalysis.</li>
</ol>

§ 3º The approved hybrid combinations include:

<ol type="I">
  <li>Ed25519 + ML-DSA;</li>
  <li>ECDSA (P-256) + ML-DSA;</li>
  <li>RSA-2048 + SLH-DSA (for legacy systems).</li>
</ol>

§ 4º Hybrid signatures shall be implemented as concatenated signatures or using composite signature structures as defined in relevant standards.

---

### CHAPTER VI — COMPARATIVE GUIDELINES

**Art. 14º** The selection of the appropriate digital signature scheme in edgetk shall follow these normative guidelines.

§ 1º **Default recommendation**:

<ol type="I">
  <li>use <strong>Ed25519</strong> as the default signature scheme for general-purpose applications requiring modern security without post-quantum concerns;</li>
  <li>Ed25519 provides deterministic signatures, high performance, and 128-bit security level.</li>
</ol>

§ 2º **Post-quantum readiness**:

<ol type="I">
  <li>use <strong>ML-DSA</strong> as the default post-quantum signature scheme;</li>
  <li>use hybrid <strong>Ed25519 + ML-DSA</strong> when transition risk mitigation is required.</li>
</ol>

§ 3º **High-security applications**:

<ol type="I">
  <li>use <strong>Ed448</strong> for 224-bit security level with deterministic signatures;</li>
  <li>use <strong>SLH-DSA</strong> for maximum security without trust in number-theoretic assumptions.</li>
</ol>

§ 4º **Signature aggregation**:

<ol type="I">
  <li>use <strong>BLS</strong> for applications requiring signature aggregation (e.g., blockchain consensus, certificate transparency).</li>
</ol>

---

### CHAPTER VII — SECURITY REQUIREMENTS

**Art. 15º** The secure operation of digital signatures within edgetk depends on the following mandatory requirements.

§ 1º **For all signature schemes**:

<ol type="I">
  <li>private keys shall be generated using a cryptographically secure random number generator;</li>
  <li>private keys shall be stored in secure storage with appropriate access controls;</li>
  <li>signature verification shall be constant-time to avoid timing side channels;</li>
  <li>messages shall be hashed before signing using an approved hash function (SHA-256, SHA-512, or SHA-3).</li>
</ol>

§ 2º **For stochastic signatures (ECDSA, SM2)** :

<ol type="I">
  <li>nonces shall be generated using a CSPRNG with sufficient entropy;</li>
  <li>nonce reuse is strictly prohibited and shall be detected when possible.</li>
</ol>

§ 3º **For post-quantum signatures**:

<ol type="I">
  <li>implementations shall use the parameter sets recommended by NIST for each security level;</li>
  <li>hybrid signatures shall be validated as a composite before accepting either component as valid.</li>
</ol>

---

### CHAPTER VIII — PROHIBITED AND DEPRECATED SCHEMES

**Art. 16º** The following signature schemes are expressly prohibited or deprecated in edgetk.

§ 1º **Prohibited schemes**:

<ol type="I">
  <li>RSA with keys smaller than 2048 bits;</li>
  <li>ElGamal/Schnorr with keys smaller than 2048 bits or with group size smaller than 224 bits;</li>
  <li>any signature scheme using MD5 or SHA-1 as the underlying hash function;</li>
  <li>deterministic ECDSA without RFC 6979 compliance.</li>
</ol>

§ 2º **Deprecated schemes** (allowed only for legacy compatibility):

<ol type="I">
  <li>RSA-PKCS#1 v1.5 signatures (prefer RSA-PSS);</li>
  <li>ElGamal/Schnorr (prefer Ed25519 or ECDSA);</li>
  <li>RSA with 2048-bit keys (prefer 3072-bit or 4096-bit for new deployments).</li>
</ol>

---

### CHAPTER IX — FINAL PROVISIONS

**Art. 17º** This Appendix may be extended to include additional digital signature schemes, including new post-quantum candidates, threshold signature variants, and ring signatures, provided they conform to the classification framework established in this Appendix and the General Codex.

§ 1º Future extensions may include schemes such as XMSS, and additional NIST PQC finalists.

§ 2º Any proposed addition shall demonstrate resistance to known cryptanalytic attacks and provide clear security, performance, and implementation trade-offs.

**Art. 18º** This Appendix enters into force upon its publication as part of the EDGE Toolkit Normative Codex.