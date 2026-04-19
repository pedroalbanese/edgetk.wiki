# EDGE Toolkit: Normative

## APPENDIX II – IBC  
(Identity-Based Cryptography – IBE, Threshold IBE, and Key Management)

### CHAPTER I — GENERAL PROVISIONS

**Art. 1º** This Appendix establishes the normative framework for Identity-Based Cryptography (IBC) implemented in the EDGE Toolkit (edgetk), covering Identity-Based Encryption (IBE), Threshold IBE, and the associated Key Management System (KMS).

§ 1º Identity-Based Cryptography is defined as the class of cryptographic schemes in which a user's publicly known identity information — such as an email address, username, or digital identifier — serves as the public key.

§ 2º Unlike traditional asymmetric cryptography, IBE eliminates the need for public key directories and certificate authorities, as the recipient's identity itself enables encryption.

§ 3º This Appendix complies with the concepts, classifications, and objectives set forth in the General Codex of edgetk, particularly with respect to key management and asymmetric cryptography.

---

### CHAPTER II — IDENTITY-BASED ENCRYPTION (IBE)

**Art. 2º** Identity-Based Encryption (IBE) is a cryptographic scheme that enables a sender to encrypt a message using only the recipient's identity string, without requiring advance distribution of the recipient's public key.

§ 1º In an IBE system, decryption is performed by the recipient using a private key derived from the same identity by a trusted authority known as the Private Key Generator (PKG).

§ 2º IBE provides the following security guarantees:

<ol type="I">
  <li>confidentiality, ensuring that only the intended recipient can decrypt the message;</li>
  <li>authenticity of the ciphertext origin, when combined with digital signatures;</li>
  <li>implicit key authentication, as the identity itself binds the public key to the recipient.</li>
</ol>

§ 3º The IBE scheme implemented in edgetk shall be based on bilinear pairings over elliptic curves.

§ 4º IBE is particularly suitable for the following use cases:

<ol type="I">
  <li>decentralized and large-scale systems where public key distribution is impractical;</li>
  <li>secure email and messaging systems using human-readable addresses;</li>
  <li>time-based encryption, where the identity includes a validity period.</li>
</ol>

---

### CHAPTER III — IBE KEY MANAGEMENT SYSTEM (KMS)

**Art. 3º** The IBE Key Management System (KMS) is the set of entities, protocols, and secure channels responsible for the generation, distribution, storage, and revocation of identity-based private keys.

§ 1º The KMS architecture shall consist of the following functional entities:

<ol type="I">
  <li>Private Key Generator (PKG);</li>
  <li>Registration Authority (RA);</li>
  <li>Public Parameter Server (PPS);</li>
  <li>User Terminal Entity (User/Client).</li>
</ol>

§ 2º All communications between KMS entities involving secret material shall occur over cryptographically secured channels, as defined in the General Codex.

---

#### SECTION I — PRIVATE KEY GENERATOR (PKG)

**Art. 4º** The Private Key Generator (PKG) is the core trusted entity responsible for the generation of user private keys based on system master secrets.

§ 1º The PKG shall perform the following functions:

<ol type="I">
  <li>generation of the system master key pair, consisting of a master secret and a system public key;</li>
  <li>generation of global public parameters for the IBE system;</li>
  <li>derivation of user private keys from identity strings;</li>
  <li>provision of key management and query services to RAs.</li>
</ol>

§ 2º The PKG's master secret key shall be protected according to the highest security level defined in the General Codex, using hardware security modules or equivalent secure storage.

§ 3º The PKG shall not have access to user plaintext data; its function is limited to key derivation.

---

#### SECTION II — REGISTRATION AUTHORITY (RA)

**Art. 5º** The Registration Authority (RA) is the entity responsible for user identity authentication, key application registration, and secure delivery of private keys to user terminals.

§ 1º The RA shall perform the following functions:

<ol type="I">
  <li>user identity registration and authentication prior to key issuance;</li>
  <li>management of key application workflows and business communication with the PKG;</li>
  <li>provision of symmetric, asymmetric, and hash cryptographic services as defined in the General Codex;</li>
  <li>receipt of key material from the PKG and secure writing of such material into the user's key carrier or terminal.</li>
</ol>

§ 2º The RA shall establish a cryptographically secured channel with the PKG for all key material exchanges.

§ 3º The RA shall establish a separate secured channel with each User/Client for key download and distribution.

---

#### SECTION III — PUBLIC PARAMETER SERVER (PPS)

**Art. 6º** The Public Parameter Server (PPS) is an information service system that provides publicly accessible, authenticated distribution of IBE system parameters and policies.

§ 1º The PPS shall provide the following publicly accessible information:

<ol type="I">
  <li>system public parameters, including elliptic curve definitions and generator points;</li>
  <li>system public key;</li>
  <li>identity status directories, indicating which identities are active, suspended, or revoked;</li>
  <li>cryptographic policies and algorithm identifiers.</li>
</ol>

§ 2º All information served by the PPS shall be authenticated, either by digital signature or by secure transport, to prevent man-in-the-middle attacks.

§ 3º The PPS does not require confidentiality protections, as all parameters are inherently public.

---

#### SECTION IV — USER TERMINAL ENTITY (USER/CLIENT)

**Art. 7º** The User Terminal Entity is the endpoint system operated by the end user, responsible for key storage, cryptographic operations, and communication with KMS entities.

§ 1º The User/Client shall perform the following functions:

<ol type="I">
  <li>application for private keys, either directly to the PKG or through a local RA agent;</li>
  <li>secure storage of the user's own private keys;</li>
  <li>encryption of messages using recipient identities as public keys;</li>
  <li>decryption of incoming ciphertexts using the user's private key;</li>
  <li>verification of public parameters obtained from the PPS.</li>
</ol>

§ 2º The User/Client shall never expose the private key outside its secure storage boundary.

§ 3º The User/Client shall validate that the PPS public parameters are authentic before performing any IBE operation.

---

### CHAPTER IV — THRESHOLD IBE

**Art. 8º** Threshold IBE is an enhanced IBE scheme in which the master secret key is distributed across multiple independent servers, requiring collaboration of at least a minimum number of servers to extract any user private key.

§ 1º Threshold IBE mitigates single points of failure and strengthens resilience against key compromise, as no single server holds the complete master secret.

§ 2º The threshold IBE scheme implemented in edgetk shall be based on a distributed Private Key Generator (PKG) using secret sharing techniques.

§ 3º The following constructions are supported, provided that private key extraction involves only linear operations that enable threshold combination:

<ol type="I">
  <li>Boneh-Franklin IBE;</li>
  <li>Cha-Cheon IBE;</li>
  <li>Hess IBE/IBS.</li>
</ol>

---

#### SECTION I — THRESHOLD SETUP

**Art. 9º** The setup phase for Threshold IBE shall be executed by a Trusted Authority, which splits the master secret into multiple shares.

§ 1º The setup procedure shall consist of the following steps:

<ol type="I">
  <li>selection of a master secret by the Trusted Authority;</li>
  <li>generation of a random polynomial that encodes the master secret as its constant term;</li>
  <li>computation of partial secret shares, one for each server in the distributed PKG;</li>
  <li>secure distribution of each partial secret share to its respective server;</li>
  <li>computation and publication of the system public key derived from the master secret.</li>
</ol>

§ 2º After distribution, the Trusted Authority shall securely delete the master secret and the polynomial coefficients.

§ 3º The threshold parameters shall be chosen such that the number of servers required for key extraction exceeds half of the total number of servers, preventing malicious minority takeover.

---

#### SECTION II — PARTIAL KEY EXTRACTION

**Art. 10º** For each identity-based private key request, at least the minimum required number of threshold servers must collaborate.

§ 1º Each server shall independently compute its partial private key share by applying its partial secret to the requester's identity.

§ 2º Each server shall transmit its partial key share to the requesting user or client over an authenticated secure channel.

§ 3º No individual server shall have access to the complete private key.

---

#### SECTION III — KEY RECONSTRUCTION

**Art. 11º** The requesting user or client shall reconstruct the full private key from a sufficient number of valid partial key shares.

§ 1º Given a sufficient number of partial key shares from distinct servers, the user shall combine them using Lagrange interpolation to reconstruct the full private key.

§ 2º The reconstruction operation shall preserve the mathematical relationship between the private key and the corresponding identity.

§ 3º After reconstruction, the user shall verify the private key by checking that it correctly pairs with the system public key, confirming its validity.

---

### CHAPTER V — SECURITY REQUIREMENTS

**Art. 12º** The secure operation of IBE and Threshold IBE within edgetk depends on the following mandatory requirements:

<ol type="I">
  <li>all identity strings shall be canonicalized before hashing to prevent equivalence attacks;</li>
  <li>the PKG master secret shall be generated using a cryptographically secure random number generator conforming to the General Codex;</li>
  <li>bilinear pairings shall be implemented with constant-time execution to mitigate side-channel attacks;</li>
  <li>revoked identities shall be published on the PPS identity status directory;</li>
  <li>users shall obtain fresh public parameters from the PPS before each encryption operation.</li>
</ol>

§ 1º In Threshold IBE, the compromise of fewer than the minimum required number of servers shall not compromise the master secret or enable private key extraction.

§ 2º Secure channels between KMS entities shall use authenticated encryption (AEAD) as defined in the General Codex, Chapter II, Section I.

§ 3º Key escrow considerations: By design, the PKG can derive any user's private key. This property shall be disclosed to all users. For applications requiring non-escrow, Threshold IBE with distributed trust among mutually distrusting parties is recommended.

---

### CHAPTER VI — FINAL PROVISIONS

**Art. 13º** This Appendix may be extended to include additional IBC mechanisms, including Identity-Based Signatures (IBS), Hierarchical IBE (HIBE), and key revocation mechanisms based on time or identity updates.

§ 1º Future extensions shall maintain compatibility with the bilinear pairing framework established in this Appendix.

§ 2º Any implementation of IBE or Threshold IBE in edgetk shall conform to the normative requirements of this Appendix and the General Codex.

**Art. 14º** This Appendix enters into force upon its publication as part of the EDGE Toolkit Normative Codex.