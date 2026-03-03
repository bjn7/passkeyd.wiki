*This is intended as a preliminary read specifically for contributors.*

Basically, when an `authenticatorMakeCredential` command is received, **passkeyd** uses the TSS (TPM Software Stack), which is developed by the Trusted Computing Group. This organization leads the development and specification of TPM standards.

The TSS stack has three layers: **SAPI**, **ESAPI**, and **FAPI**.

* **SAPI** is very low-level.
* **ESAPI** sits in the middle, providing a balance between low-level control and ease of use.
* **FAPI** is higher-level and more abstracted.

For comparison, writing something In SAPI might require a three page, for same thning ESAPI may require just one page, while FASPI can reduce that to just a few lines. `passkeyd` uses **ESAPI**

---

Now, back to the main topic.

`passkeyd` creates a handler for the **SRK (Storage Root Key)**. Slightly off-topic: a TPM has several pre-installed or primary keys, including the **Endorsement Key (EK)**, **Storage Root Key (SRK)**, Platform Key, and Ephemeral Keys.

`passkeyd` uses the SRK as a master key. Directly storing private keys inside the TPM is not ideal because the TPM has very limited storage capacity. Instead, `passkeyd` creates an SRK handle and instructs the TPM to generate a public/private key pair bound to **PCR 7 policy**.

PCRs (Platform Configuration Registers) are measurements recorded by the TPM during system booting. PCR 7 refers to Secure Boot state, meaning Secure Boot must be enabled for the key to be usable.

The TPM only releases the **public key**. The private key is encrypted using the SRK, turning it into what appears to be random data. This is called a **wrapped private key**. The TPM returns the public key and the wrapped private key. In this sense, the actual private key never leaves the TPM.

---

After that, `passkeyd` performs post-process, such as generating a **credential ID** (a random identifier) and storing the relevant information, such as website domain, public key, and wrapped private key in a file.

It then responds with the public key and other required metadata. The browser (e.g., Chromium) processes this data and sends it to the website, which stores the public key.

---

Later, when the website sends an `authenticatorGetAssertion` request with a random challenge, `passkeyd` retrieves the stored information and sends the wrapped private key and challenge to the TPM. The TPM unwraps (decrypts) the private key,  this requires Secure Boot to still be enabled because of the PCR 7 binding.

Once the private key is recovered internally, the TPM signs the challenge and returns the signature to passkeyd. The TPM then destroys the recovered private key again. Passkeyd converts the signature into the expected format and sends it back to the browser, which forwards it to the website.

The website then verifies the signature using the previously stored public key. If the signature is valid, the authentication succeeds. If not, the authentication fails.