# History of Cryptography (Under Construction)

**Albanese, Pedro F (2023).**

Cryptography is an area of cryptology that studies and practices principles and techniques for secure communication in the presence of adversaries. But generally, cryptography refers to the construction and analysis of protocols that prevent third parties, or the public, from reading private messages.

> "Lasciate ogni speranza, voi ch'entrate."

---

## Classical Cryptography

Classical cryptography refers to the methods and techniques used before the advent of modern computers, primarily relying on manual or mechanical processes. These techniques include substitution ciphers, such as the Caesar cipher, and transposition ciphers, like the Scytale. The security of these ciphers was often based on secrecy of the algorithm or key, and they were typically vulnerable to frequency analysis and other forms of cryptanalysis. Classical cryptography laid the groundwork for later advances but was limited by its manual nature and relatively simple mathematical foundations.

---

## Modern Cryptography

Modern cryptography emerged around the mid-20th century with the introduction of computers and rigorous mathematical foundations. A pivotal moment was the introduction of public-key cryptography in 1976 by Whitfield Diffie and Martin Hellman, which allowed secure communication without sharing a secret key in advance. Modern cryptography relies heavily on complex mathematical problems, such as integer factorization, discrete logarithms, and elliptic curve mathematics, to ensure security. Algorithms such as RSA, AES, and elliptic curve cryptography (ECC) exemplify this era. Modern cryptography also encompasses cryptographic hash functions, digital signatures, and secure protocols that protect data confidentiality, integrity, and authentication.

---

## Post-Modern Cryptography

Post-Quantum Cryptography (PQC) represents the latest phase in cryptographic research, focusing on developing algorithms resistant to attacks by quantum computers. Quantum computing threatens many classical cryptographic schemes, especially those based on factorization and discrete logarithm problems, because quantum algorithms like Shor's algorithm can efficiently solve them. PQC aims to create new cryptographic protocols based on problems believed to be hard even for quantum computers, such as lattice-based cryptography, code-based cryptography, and multivariate polynomial problems. The field also explores advanced concepts like zero-knowledge proofs and secure multi-party computation to enhance privacy and security in a post-quantum world. International bodies like NIST are actively standardizing PQC algorithms to prepare for a future where quantum attacks may be feasible.

---

## Timeline

### Classical Cryptography

| Year | Event |
|------|-------|
| **800 BC** | **Scytale** – An ancient Spartan tool using a transposition cipher by wrapping a strip of parchment around a cylinder. [Test here.](#) |
| | **Transposition Ciphers** – Techniques that rearranged letters in the plaintext without altering the letters themselves. |
| **500 BC** | **Atbash Cipher** – A monoalphabetic cipher used in Hebrew; it applies a fixed reversal of the alphabet (e.g., A↔Z, B↔Y). [Test here.](#) |
| | **Substitution Ciphers** – Techniques that replace each symbol in the plaintext with another symbol from the same alphabet, often based on a fixed or dynamic mapping. |
| **200 BC** | **Caesar Ciphers** – A simple shift cipher where letters are moved by a fixed number of positions in the alphabet. [Test here.](#) |
| **500 AD** | **Zu Chongzhi** calculated pi as between 3.1415926 and 3.1415927 – While not cryptographic, this reflects early mathematical advancements crucial for future number theory. |
| **750 AD** | **Al-Khalil** – Introduced early ideas on cryptographic permutations and frequency analysis in the Arabic world. |
| | **Permutation Ciphers** – Reordered symbols in a deterministic way based on a key. |
| **850 AD** | **Al-Kindi and the birth of cryptanalysis** – Introduced frequency analysis for breaking monoalphabetic ciphers. |
| | **Al-Khwarizmi and the birth of algebra** – Established algebraic foundations, vital for modern cryptographic algorithms. |
| | **Polyalphabetic Ciphers** – Use multiple substitution alphabets to disguise letter frequency. [Test here.](#) |
| | **Hindu-Arabic Decimal Numeral System** – Enabled positional arithmetic essential for cryptographic computation. |
| **1474 AD** | **Cicco Simonetta** – Authored cryptanalysis manuals on decrypting Italian and Latin ciphers. |
| **1499 AD** | **Abbot Johannes Trithemius: Steganographia** – A book on hiding messages using steganography and occult references. |
| | **Steganography** – The practice of concealing messages within non-secret text. |
| **1553 AD** | **Giovan Battista Bellaso: Vigenère Cipher** – A famous polyalphabetic cipher resistant to frequency analysis at the time. [Test here.](#) |
| **1605 AD** | **Baconian Cipher (Steganography)** – Encoded plaintext into patterns of "A" and "B" representing binary structures. [Test here.](#) |
| **1776 AD** | **Marie-Sophie Germain** – Contributed to number theory, which underpins many cryptographic systems. |
| | **Number Theory** – The mathematical study of integers and primes, essential for RSA and ECC. |
| **1795 AD** | **Joseph-Louis de Lagrange** – Introduced the interpolation formula now bearing his name, foundational in numerical analysis and error correction codes. [Test here.](#) |
| **1920** | **ChaoCipher** – A cipher machine that was kept secret until its algorithm was revealed in the 21st century. [Test here.](#) |
| | **Enigma (Gestapo)** – Electro-mechanical rotor cipher machines used by Nazi Germany during WWII. |
| **1933** | **Enigma fully broken by Marian Rejewski** – Used permutation and algebraic techniques to reconstruct rotor wiring. |
| | **Electro-mechanical Bomb** – A device to automate breaking Enigma messages, later improved by Alan Turing. |

---

### Modern Cryptography

| Year | Event |
|------|-------|
| **1948** | **Claude E. Shannon** – Published "A Mathematical Theory of Communication", laying the foundations of Information Theory. |
| | **Information Theory** – A mathematical framework for quantifying information, measuring entropy, and analyzing the limits of data compression and transmission. |
| **1949** | **Claude E. Shannon** – Published "Communication Theory of Secrecy Systems", founding modern cryptography. |
| **1961** | **W. Wesley Peterson: CRC** – Developed Cyclic Redundancy Check for error detection in digital networks. |
| **1971** | **Horst Feistel: Lucifer Block Cipher** – The first implementation of a Feistel Network. |
| | **Feistel Network Structure** – A symmetric structure reused in DES and many other block ciphers. |
| **1975** | **DES: Data Encryption Standard (NSA, USA)** – A widely used symmetric-key encryption standard. |
| | **GOST: GOvernment STandard (KGB, USSR)** – A Soviet block cipher with a Feistel-like structure. |
| **1976** | **Whitfield Diffie and Martin Hellman: Diffie–Hellman key exchange (DH)** – Introduced public-key cryptography. |
| | **Modular Exponentiation Algorithms** – Fundamental for DH, RSA, and other public-key systems. |
| | **Discrete Logarithm Problem (DLP)** – The hard problem underlying DH. |
| **1978** | **Merkle–Hellman knapsack cryptosystem** – An early public-key system based on the subset-sum problem. |
| | **Rivest–Shamir–Adleman Cryptosystem: RSA Public Key Algorithm** – Based on the difficulty of factoring large integers. |
| **1981** | **3DES Block Cipher (NSA)** – Triple encryption of DES to increase its effective key length. |
| **1982** | **Merkle–Hellman broken by Adi Shamir** – Used lattice reduction techniques to efficiently solve the underlying knapsack problem. |
| **1984** | **Adi Shamir: Identity-Based Cryptosystems and Signature Schemes (IBS/IBE Theory)**. |
| **1985** | **Tahir Al-Jamal: ElGamal Cryptosystem** – A public-key system based on discrete logarithms. [Test here.](#) |
| | **Neal Koblitz and Victor Miller: ECC and Koblitz Curves** – Introduced elliptic curve cryptography. |
| | **ECDH: Elliptic Curve Diffie-Hellman** – A secure key exchange method using elliptic curves. |
| | **Scalar Multiplication Algorithms** – Core operation in ECC, involving point addition and doubling. |
| **1987** | **RC2 Block Cipher** – A variable-key-size block cipher designed by Ron Rivest. |
| | **RC4 Stream Cipher** – A fast, lightweight stream cipher widely used in TLS and WEP. |
| **1988** | **MULTI2 Block cipher (Hitachi) (Feistel Network)** – Used in Japanese broadcasting security. |
| **1991** | **Claus-Peter Schnorr: Schnorr Signatures** – A digital signature scheme based on discrete logarithms. [Test here.](#) |
| | **DSA: Digital Signature Algorithm (NSA)** – U.S. government standard for digital signatures. |
| | **ECDSA: Elliptic Curve Digital Signature Algorithm (NSA)** – A variant of DSA using ECC. |
| | **IDEA: International Data Encryption Algorithm** – A block cipher resistant to differential cryptanalysis. |
| **1993** | **SHA-0 (NSA)** – The first member of the Secure Hash Algorithm family; later withdrawn due to flaws. |
| | **ISAAC Stream Cipher** – Cryptographically secure PRNG designed for high-speed encryption. |
| | **Message Digest Algorithms** – Used to generate fixed-size hashes from arbitrary-length input data. |
| **1994** | **RC4 code revealed by reverse engineering** – Revealed the algorithm's simplicity and vulnerabilities. |
| | **RC5 Block Cipher** – Featuring variable rounds, key size, and block size. |
| | **GOST 34.11-94 Message Digest Algorithm** – A Soviet cryptographic hash function. |
| | **Peter Shor** – Quantum algorithm for integer factorization; breaks RSA by factoring exponentially faster than classical methods. |
| **1995** | **Adler-32** – A checksum algorithm faster than CRC32, but less robust. |
| | **SHA-1 (NSA)** – Widely used hash function until collision vulnerabilities emerged. |
| **1996** | **CAST5 Block Cipher** – A symmetric block cipher used in PGP. |
| | **Tiger Message Digest Algorithm** – Designed for fast hashing on 64-bit processors. |
| | **Lov Grover** – Quantum search algorithm providing quadratic speedup for unstructured search problems; impacts symmetric cryptography. |
| **1997** | **LOKI97 Block Cipher (Feistel Network)** – An Australian-designed cipher submitted for AES competition. |
| **1998** | **RC6 Block Cipher (Feistel Network)** – An AES finalist supporting 128-bit blocks. |
| | **AES Block Cipher (Rijndael) (SPN)** – Selected as the Advanced Encryption Standard. |
| | **Serpent Block Cipher (SPN)** – A highly secure AES finalist cipher. |
| | **Substitution-Permutation Network Structure** – A cipher architecture combining S-boxes and P-boxes. |
| **1999** | **DES fully broken** – Brute-force attacks made DES insecure due to its short key length (56 bits). |
| | **Eiichiro Fujisaki, Tatsuaki Okamoto: Secure Integration of Asymmetric and Symmetric Encryption Schemes**. |
| **2000** | **Anubis and Whirlpool** – Cryptographic algorithms submitted to NESSIE for hashing and block encryption. |
| **2001** | **SHA-2 (NSA)** – A family of cryptographic hash functions (SHA-224, SHA-256, SHA-384, SHA-512) introduced to replace SHA-1 with improved collision resistance. |
| | **Dan Boneh, Ben Lynn, Hovav Shacham: Short Signatures from the Weil Pairing BLS (Boneh–Lynn–Shacham)**. |
| | **Dan Boneh, Matt Franklin: Identity-Based Encryption from the Weil Pairing (Boneh–Franklin IBE)**. |
| | **Bilinear Elliptic Curves** – Elliptic curves equipped with efficiently computable bilinear pairings, such as the Weil or Tate pairing, enabling advanced cryptographic protocols like identity-based encryption, short signatures, and attribute-based encryption. |
| **2002** | **Paulo S. L. M. Barreto, Hae Yong Kim, Ben Lynn, Michael Scott: Efficient Algorithms for Pairing-Based Cryptosystems (BLS curves)**. |
| **2003** | **Florian Hess: Efficient Identity Based Signature Schemes Based on Pairings (Hess IBS)**. |
| | **Jae Choon Cha, Jung Hee Cheon: An Identity-Based Signature from Gap Diffie‑Hellman Groups (Cha–Cheon IBS)**. |
| | **Ryuichi Sakai, Masao Kasahara: ID Based Cryptosystems with Pairing on Elliptic Curve (Sakai–Kasahara IBE)**. |
| **2004** | **Elliptic Curve25519 (Daniel J. Bernstein)** – A fast, secure elliptic curve for ECDH key exchange, using Montgomery form and resistant to side-channel attacks. |
| | **Salsa20 Stream Cipher** – A fast and secure stream cipher designed for high-speed encryption. |
| | **Antoine Joux: One Round Protocol for Tripartite Diffie–Hellman**. |
| | **Dan Boneh, Xavier Boyen: Identity-Based Encryption Without Random Oracles (Boneh–Boyen IBE)**. |
| **2005** | **Collision attacks on SHA-1** – Cryptanalysis breakthroughs show SHA-1 is vulnerable, urging migration to SHA-2. |
| | **GCM: Galois/Counter Mode** – A mode of operation combining encryption and authentication efficiently for block ciphers. |
| | **Paulo S. L. M. Barreto, Benoît Libert, Noel McCullagh and Jean-Jacques Quisquater: Barreto et al. IBS**. |
| | **Paulo S. L. M. Barreto, Michael Naehrig: BN256 pairing-friendly elliptic curve (Barreto–Naehrig)**. |
| **2007** | **Joan Daemen: Keccak** – A sponge construction-based cryptographic hash function, later selected as SHA-3 standard. |
| | **JP Aumasson: BLAKE** – A high-speed, secure hash function finalist for SHA-3, later evolved into BLAKE2 and BLAKE3. |
| | **Paulo S. L. M. Barreto and Marcos A. Simplício Jr.: Curupira Involutional SPN 96-bit block cipher**. |
| **2008** | **Bitcoin (Satoshi Nakamoto)** – Introduced blockchain technology and decentralized trust using SHA-256 and ECDSA for transactions and consensus. |
| **2013** | **BignV1** – Belarusian Schnorr-like Statal Digital Signature Standard STB 34.101.45-2013. [See also.](#) [Test here.](#) |
| | **Zcash protocol development begins** – Focused on adding Zero-Knowledge Proofs (zk-SNARKs) for private blockchain transactions. |
| | **Curve448 (Goldilocks Curve)** – A high-security elliptic curve alternative to Curve25519 for ECDH and Ed448. |
| | **Ed25519** – A digital signature scheme using Curve25519, optimized for speed and security with deterministic signatures. |

---

### Post-Modern Cryptography

> *This section was originally marked as `(TODO)` and has been expanded with the following entries.*

| Year | Event |
|------|-------|
| **2015** | **BLAKE2** – An improved version of BLAKE with better speed and simplicity, widely adopted in cryptographic libraries. |
| | **SPHINCS** – A stateless hash-based signature scheme designed for post-quantum security. |
| **2016** | **NIST Post-Quantum Cryptography Standardization process formally announced** – Call for proposals for quantum-resistant public-key cryptographic algorithms. |
| **2017** | **SHA-3 Standardized** – Keccak officially becomes SHA-3 family (SHA3-256, SHA3-512, etc.) by NIST. |
| | **zk-SNARKs** – Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge adopted in privacy-preserving cryptocurrencies. |
| | **BLS12-381** – A pairing-friendly elliptic curve, designed for 128-bit security and used in zk-SNARKs and BLS signatures. |
| **2018** | **NIST launches Post-Quantum Cryptography Standardization project (2nd round)** – A global effort to identify quantum-resistant algorithms. |
| | **Libra (Diem) cryptocurrency whitepaper released** – Used Move language and BLS signatures for validator consensus. |
| **2019** | **BLAKE3** – A fast, parallelizable cryptographic hash function designed as a successor to BLAKE2 and SHA-3. |
| | **STARKs** – Scalable Transparent ARguments of Knowledge, a type of ZKP that doesn't require a trusted setup. |
| | **Google deploys hybrid post-quantum key exchange in Chrome (CECPQ2)** – Early real-world testing of quantum-resistant algorithms. |
| **2020** | **Kyber** – A lattice-based key encapsulation mechanism, finalist in NIST PQC project; designed for public-key encryption and hybrid TLS. |
| | **Dilithium** – A lattice-based digital signature scheme and finalist in NIST PQC project. |
| | **Falcon** – A compact, fast post-quantum signature scheme based on NTRU lattices. |
| | **SIKE (Supersingular Isogeny Key Encapsulation)** – Alternate candidate in NIST PQC process based on isogeny problems. |
| **2021** | **Ethereum 2.0 (Phase 0) launches with BLS12-381 signatures** – BLS used for validator staking and consensus. |
| | **NIST selects Kyber for KEM standardization** – Narrowed down to Kyber as primary post-quantum KEM. |
| | **SPHINCS+ selected as NIST PQC finalist** – A stateless hash-based signature scheme for post-quantum security. |
| **2022** | **NIST selects Kyber, Dilithium, Falcon (and SPHINCS+)** – Finalists in the first standardization round of PQC algorithms. |
| | **Apple, Google, Microsoft announce cross-platform passkey support** – Using WebAuthn with ECDSA and FIDO2 standards. |
| | **OpenSSL 3.0 released with provider architecture** – Supporting modular inclusion of post-quantum algorithms. |
| **2023** | **zkEVMs** – Introduction of Zero-Knowledge Ethereum Virtual Machines for privacy-preserving smart contracts. |
| | **Account Abstraction (EIP-4337)** – Introduced in Ethereum to allow programmable account-level cryptography, including threshold sigs and multisig wallets. |
| | **Cloudflare deploys Kyber in TLS 1.3** – Real-world hybrid post-quantum key exchange for millions of websites. |
| | **NIST publishes draft FIPS for PQC standards (FIPS 203, 204, 205)** – Kyber (ML-KEM), Dilithium (ML-DSA), Falcon (FN-DSA). |
| **2024** | **Quantum Threat Models published** – NIST and NSA publish new models for cryptographic resilience against quantum adversaries. |
| | **NIST final PQC standards released** – Kyber (encryption) and Dilithium/Falcon/SPHINCS+ (signatures) formally standardized for post-quantum security. |
| | **Migration of U.S. federal systems to PQC mandated** – Deadlines established for government-wide post-quantum transition. |
| | **Ed448 and X448** – Increased adoption in DNSSEC and SSH for high-security environments. |
| **2025** | **Integration of PQC into TLS 1.3 and VPNs** – Real-world deployment of hybrid post-quantum algorithms in browsers, operating systems, and secure tunnels. |
| | **Expanded use of BLS signatures** – Used in Ethereum 2.0 staking, distributed consensus, and threshold cryptography systems. |
| | **Advances in Multi-Party Computation (MPC)** – Enhanced protocols for secure collaborative computation, used in privacy-preserving voting and custody systems. |
| | **Zero-Knowledge Machine Learning (ZKML)** – Techniques for running ML models with zero-knowledge proofs, ensuring privacy-preserving AI inference. |
| | **Hybrid PQC deployment becomes standard** – Most major browsers and cloud providers support hybrid KEMs (X25519+Kyber). |

---

### Ongoing...

The field of cryptography continues to evolve rapidly. Active research areas include:

- **Fully Homomorphic Encryption (FHE)** – Enabling computation on encrypted data without decryption.
- **Attribute-Based Encryption (ABE)** – Fine-grained access control based on user attributes.
- **Post-Quantum Cryptography standardization and migration** – Transitioning global infrastructure to quantum-resistant algorithms.
- **Zero-Knowledge Proofs scalability** – Improving efficiency of zk-SNARKs, zk-STARKs, and Bulletproofs.
- **Threshold Cryptography** – Distributing trust across multiple parties for signatures, decryption, and key generation.
- **Verifiable Random Functions (VRFs)** – Used in blockchain consensus and leader election.
- **Cryptography for AI/ML** – Privacy-preserving machine learning and secure aggregation.
- **Lightweight Cryptography** – Algorithms optimized for IoT and constrained devices (e.g., Ascon, SPARKLE).

---