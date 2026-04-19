# EDGE Toolkit: Normative

## APPENDIX I – PKI  
(X.509 Public Key Infrastructure – CRL, CSR, and Certificates)

### CHAPTER I — GENERAL PROVISIONS

**Art. 1º** This Appendix establishes the normative framework for the Public Key Infrastructure (PKI) implemented in the EDGE Toolkit (edgetk), based on the X.509 standard, covering digital certificates, Certificate Revocation Lists (CRLs), and Certificate Signing Requests (CSRs).

§ 1º The PKI within edgetk is designed to provide authenticity, integrity, and non-repudiation for operations in distributed and edge computing environments.

§ 2º This Appendix complies with the concepts, classifications, and objectives set forth in the General Codex of edgetk, particularly with respect to asymmetric cryptography.

---

### CHAPTER II — X.509 DIGITAL CERTIFICATES

**Art. 2º** An X.509 digital certificate is a digitally signed data structure that binds a public key to the identity of its holder.

§ 1º The primary objectives of an X.509 certificate are:

<ol type="I">
  <li>to establish a trusted association between an entity and its public key;</li>
  <li>to enable verification of digital signatures;</li>
  <li>to support authentication in secure communication protocols.</li>
</ol>

§ 2º Each X.509 certificate shall contain, at a minimum, the following fields:

<ol type="I">
  <li>serial number, uniquely assigned by the issuing Certificate Authority (CA);</li>
  <li>issuer distinguished name;</li>
  <li>subject distinguished name;</li>
  <li>subject public key information, including the public key algorithm and parameters;</li>
  <li>validity period, consisting of a not-before and a not-after date;</li>
  <li>digital signature of the issuing CA.</li>
</ol>

§ 3º The edgetk implementation shall support the following X.509 certificate versions:

<ol type="I">
  <li>version 1, for basic identity binding;</li>
  <li>version 3, which adds extensions for key usage, extended key usage, and subject alternative names.</li>
</ol>

§ 4º Certificate validation in edgetk shall include, at a minimum:

<ol type="I">
  <li>signature verification using the issuing CA's public key;</li>
  <li>validity period checking against the current system time;</li>
  <li>revocation status verification via CRL or OCSP;</li>
  <li>chain of trust verification up to a trusted root CA.</li>
</ol>

---

### CHAPTER III — CERTIFICATE REVOCATION LISTS (CRL)

**Art. 3º** The Certificate Revocation List (CRL) is a time-stamped data structure published by a Certificate Authority, listing digital certificates that have been revoked before their scheduled expiration date.

§ 1º The CRL is an irreversible mechanism in the sense that revoked certificates cannot be reinstated through the CRL itself; reinstatement requires issuance of a new certificate.

§ 2º Each CRL entry shall contain, at a minimum:

<ol type="I">
  <li>the serial number of the revoked certificate;</li>
  <li>the revocation date;</li>
  <li>the revocation reason code (optional but recommended).</li>
</ol>

§ 3º The CRL itself shall be signed by the issuing CA using its private key, ensuring authenticity and integrity.

§ 4º The edgetk implementation shall support the following CRL features:

<ol type="I">
  <li>CRL parsing and validation according to RFC 5280;</li>
  <li>checking of the nextUpdate field to determine CRL freshness;</li>
  <li>delta CRLs for incremental updates (optional).</li>
</ol>

§ 5º During certificate validation, the edgetk shall reject any certificate whose serial number appears in a valid and current CRL.

---

### CHAPTER IV — CERTIFICATE SIGNING REQUESTS (CSR)

**Art. 4º** The Certificate Signing Request (CSR) is a structured message sent by an applicant to a Certificate Authority for the purpose of obtaining an X.509 digital certificate.

§ 1º The CSR contains the applicant's public key and identity information, both of which are authenticated by the applicant's private key signature.

§ 2º A CSR shall contain the following mandatory elements:

<ol type="I">
  <li>the subject distinguished name requested for the certificate;</li>
  <li>the subject public key information;</li>
  <li>a digital signature generated using the corresponding private key.</li>
</ol>

§ 3º A CSR may optionally include:

<ol type="I">
  <li>challenge password, for later revocation confirmation;</li>
  <li>extension requests, such as key usage or extended key usage;</li>
  <li>attributes for additional identity proofing.</li>
</ol>

§ 4º Upon receiving a CSR, the edgetk implementation shall:

<ol type="I">
  <li>verify the integrity of the CSR by checking the applicant's signature;</li>
  <li>validate the consistency of requested fields with applicable policies;</li>
  <li>reject CSRs where the signature does not match the enclosed public key.</li>
</ol>

§ 5º The edgetk may generate CSRs for the following key types, as defined in the General Codex:

<ol type="I">
  <li>ECDSA (NIST P-256, P-384);</li>
  <li>Ed25519.</li>
</ol>

---

### CHAPTER V — PKI OPERATIONAL REQUIREMENTS

**Art. 5º** The secure operation of PKI within edgetk depends on the following mandatory requirements:

<ol type="I">
  <li>protection of CA private keys using hardware security modules or equivalent secure storage;</li>
  <li>regular publication and distribution of CRLs to all relying parties;</li>
  <li>immediate revocation of certificates upon compromise of the corresponding private key;</li>
  <li>rejection of expired or revoked certificates in all cryptographic operations.</li>
</ol>

§ 1º The validity period of certificates issued in edge environments should be kept short (e.g., days or weeks) to reduce reliance on revocation mechanisms.

§ 2º All CRLs shall be reissued at least once before the expiration of the nextUpdate field.

§ 3º The edgetk shall implement certificate path construction and validation according to the algorithms defined in RFC 5280.

---

### CHAPTER VI — FINAL PROVISIONS

**Art. 6º** This Appendix may be extended to include additional PKI-related mechanisms, including OCSP (Online Certificate Status Protocol), certificate policies, and automated certificate management protocols such as ACME.

§ 1º Future extensions shall maintain compatibility with the X.509 standard and the classification framework established in the General Codex.

§ 2º Any deviation from the normative requirements of this Appendix must be documented and justified as a security exception.

**Art. 7º** This Appendix enters into force upon its publication as part of the EDGE Toolkit Normative Codex.