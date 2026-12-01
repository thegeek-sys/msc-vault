---
Class: "[[Security]]"
Sem: WiSe 26/27
---
---
## Index
- [[#Introduction|Introduction]]
	- [[#Introduction#Security primitives of trusted computing|Security primitives of trusted computing]]
- [[#Roots of trust|Roots of trust]]
- [[#Trusted Platform Module|Trusted Platform Module]]
	- [[#Trusted Platform Module#Functions|Functions]]
		- [[#Functions#Remote attestation|Remote attestation]]
	- [[#Trusted Platform Module#Applications|Applications]]
		- [[#Applications#Authenticated boot|Authenticated boot]]
- [[#Intel SGX|Intel SGX]]
	- [[#Intel SGX#Enclaves|Enclaves]]
		- [[#Enclaves#Limitations (background)|Limitations (background)]]
---
## Introduction
Existing platforms give insufficient protection in hardware and software (e.g. malware and software exploits; high complexity, large trusted computing base). Then trusted computing adds **hardware trust anchors** to help answer these.

### Security primitives of trusted computing
- **Measurement** → an (unforgeable) metric of code, configuration, and identity (e.g. a cryptographic hash of the loaded software)
- **Reporting** → authentically report those measurements to another party
- **Protected storage** → keep keys and data so software alone cannot extract them

These build on hardware that software cannot tamper with

---
## Roots of trust
A **root of trust** (*RoT*) is a component that must be trusted by assumption (it is the anchor, so if it is compromised, all guarantees collapse)

There are three classic roots:
- RoT for **Measurement** (RTM) → reliably measures the next component
- RoT for **Storage** (RTS) → protected repository for keys and measurements
- RoT for **Reporting** (RTR) → authentically reports stored measurements

>[!info]
>RoTs are the minimum security components that must be implicitly trusted

---
## Trusted Platform Module
The **TPM (Trusted Platform Module)** is a dedicated chip (or a version of it implemented in firmware) that acts as a computer's **hardware trust anchor**. It's cheap, passive and tamper-resistant. It's slow, so it's used to compute hashes and store keys, not to encrypt large amounts of data. The standard comes from the Trusted Computing Group, an industry consortium.

![[Pasted image 20261130204835.png|495]]

The TPM provides *RTS* and *RTR* (RTM is provided by CPU and firmware).

### Functions
- **cryptographic functions** → key and random number generation (RNG), signing, encryption and hashing.
- **PCRs (Platform Configuration Registers)** → registers that accumulate "measurements" (for example, hashes) of the loaded software. They can't be overwritten, only **extended**: `PCR ← H(PCR || new measurement)`. As a result, the final value depends on both the measurements and their order.
- **sealing** → encrypts data so that it can only be decrypted when the PCRs have specific values (e.g. “only release this key if the system booted the expected software“)
- **attestation** → signs the PCR values to prove to a remote verifier what state the machine is in. The verifier sends a nonce, which is signed along with the PCRs to guarantee that the response is fresh.

#### Remote attestation
![[Pasted image 20261130212154.png|center|553]]
**Remote attestation** lets a platform **prove its state to a remote verifier**. The verifier can then decide whether to trust it, for example before granting network access or releasing data.

How it works
1. the verifier sends a **nonce**, a fresh value used as a challenge.
2. the TPM **signs the PCR values and the nonce** with an **attestation key**.
3. the platform sends the result back.
4. the verifier checks that:
    - the signature is valid and the key is certified as belonging to a genuine root of trust;
    - the nonce is the one it just sent;
    - the PCR values match known-good values.

| Element    | Purpose                                                  |
| ---------- | -------------------------------------------------------- |
| PCR values | Show what was measured                                   |
| Signature  | Shows the report is authentic and hasn't been altered    |
| Nonce      | Prevents an attacker from replaying an old "good" report |

>[!tip]
>A valid signature alone **isn't enough**: a genuine TPM can correctly sign PCRs that show a modified system. The verifier still has to compare them with the expected values.

Requirements
- **complete coverage** → the attestation must cover everything that can affect the behavior being attested. Otherwise, an unmeasured component could subvert the system unnoticed.
- **a genuine, certified root of trust** → this relies on an **attestation identity key**.

However behind this there is a *privacy concern* as the naive attestation can identify the exact machine (mitigations: privacy CA and direct anonymous attestation). Nevertheless the major limitation of remote attestation is that it proves what booted, not that the running software is bug-free or hasn’t been exploited since.

### Applications
- **disk encryption** → the disk key is **sealed** to the boot state, so the TPM releases it only if the machine booted the expected software. For example, if an attacker modifies a measured bootloader, the PCR values no longer match and the sealed key stays locked.
- **password managers** → the **master key** is stored in the TPM, using its hardware protection instead of relying on software alone.
- **platform attestation** → a machine can **prove its configuration** to a company or network. For example, a company can check a laptop's PCR values before granting it network access.
- **hardware-protected key storage** → the TPM can protect keys used for **SSH** or **certificates**. This makes them much harder to steal, even if an attacker can read your files.

#### Authenticated boot
![[Pasted image 20261130211011.png|303]]

**Authenticated boot**, also called measured boot, answers one question: **did the system boot into a trustworthy state?** It does this by keeping a tamper-evident record of what was loaded.

The rule is **measure first, then hand over control**:
$$CRTM \to BIOS/UEFI \to bootloader \to OS \to applications$$

![[Pasted image 20261130211218.png|357]]

At each step, the current stage:
1. **hashes** the next component;
2. **extends** the hash into a PCR: `PCR ← H(PCR ∥ measurement)`;
3. **passes control** to that component.

The order matters, because each component is measured **before it gets a chance to run**. A malicious component therefore can't prevent its own measurement. And since PCRs can only be extended, it can't simply overwrite that record afterwards.

Every stage is measured by an earlier one, but nothing comes before the first. That's the **Core Root of Trust for Measurement (CRTM)**: **immutable** code that runs first at power-on. It's **trusted by assumption**, so if it's compromised, the later measurements can't be trusted. The TPM stores and reports the measurements, while the CPU and firmware provide the root of trust for measurement.

>[!info]
>Authenticated boot records the state; secure boot additionally blocks unsigned code
>
>Measured boot doesn't itself judge whether the state is good. That requires comparing the measurements with **expected values**. And even an expected component can still contain **bugs**.

---
## Intel SGX
**Intel SGX** (*Software Guard Extensions*) is a CPU feature that protects sensitive code and data, *even if the operating system is compromised*.

If you run code on someone else's machine, such as a cloud server, you normally have to trust their **whole stack**: OS, hypervisor and administrators, plus isolation from other tenants. You have no guarantee that the correct code runs or that your data stays confidential.

The solution for this are the **enclaves**.

### Enclaves

![[Pasted image 20261130214406.png|345]]

SGX creates **enclaves**, which are **isolated regions of code and data**. In this model, the C*PU is the trusted hardware*, so you don't need to trust the operating system or the hypervisor.

The contents of an enclave stay protected even from parts of the system that would normally have access to them: the OS, the hypervisor and even someone with physical access to memory can't read them. One of the mechanisms behind this is *transparent memory encryption* (data is automatically encrypted when it leaves the CPU).

Enclaves are isolated, but they still need to work with the rest of the system, and this comes with some restrictions:
- **limited privileges** → enclaves run in user mode, so creating one doesn't give code any extra power to harm the system.
- **no direct system calls** → for services such as file or network access, an enclave has to go through the untrusted host. Since the host isn't trusted, the enclave shouldn't blindly trust what it returns.

A remote party can verify that the **expected code is running in a genuine enclave**. It can then set up a secure channel and send it secrets. A TPM attestation based on boot measurements describes the platform's boot state, whereas SGX attestation focuses on a **specific enclave**.

>[!example] Protecting a password database
>A **pepper** is a secret key used in password hashing.
>
>![[Pasted image 20261130233243.png]]
>
>You can keep both the pepper and the keyed hashing **inside an enclave**, so the pepper never appears in normal memory. If the enclave's protections hold, stealing the database, even with root access, doesn't reveal it, so **offline brute force** isn't possible without the enclave. An attacker controlling the server might still send guesses to the enclave (this point goes beyond the slides).
>
>>[!info] Capiamo
>>![[bangdesk.gif]]
>>
>>Un utente fa il login su un server via Internet, inviando nome utente e password. Il server deve controllare che la password sia corretta. Nel database, per ogni utente, ci sono l'**hash della password** e il **salt**.
>>
>>L'obiettivo è che, **anche se l'attaccante compromette completamente il server** (accesso root, copia del database), non possa scoprire le password.
>>
>>**Il problema senza SGX**  
>>Se l'attaccante ruba il database, può fare un **brute force offline**: sul proprio computer prova milioni di password, calcola l'hash di ognuna e lo confronta con quelli rubati. Nessuno può fermarlo, perché tutto ciò che gli serve è nel database.
>>
>>**La soluzione: il pepper nell'enclave**  
>>Si aggiunge al calcolo dell'hash un **pepper**, una chiave segreta che **non sta nel database**:
>>
>>`hash = H(password, salt, pepper)`
>>
>>Il pepper, insieme al codice che calcola l'hash, viene messo **dentro un'enclave SGX**. Secondo il professore, l'enclave può stare anche **su un'altra macchina**, dedicata solo alla verifica delle password: nell'immagine è _Physical Server 2_ con _enclave'_.
>>
>>L'enclave offre un'**API minima**: riceve una password e un hash salvato, e risponde soltanto **"corrisponde" o "non corrisponde"**. Il pepper non esce mai.
>>
>>**I passaggi dell'immagine**
>>
>>1. **Login:** il client invia nome utente e password al server.
>>2. **Recupero:** il server prende dal database l'hash salvato e il salt di quell'utente.
>>3. **Verifica:** l'enclave ricalcola l'hash con il pepper e lo confronta con quello salvato. La freccia rossa indica che questa verifica può essere affidata all'enclave sull'altra macchina.
>>4. **Risultato:** il server comunica al client se il login è riuscito.
>>
>>**Cosa succede se l'attaccante compromette il server**
>>
>>- Ha il **database**, ma senza il pepper non può verificare i tentativi da solo: il **brute force offline diventa impossibile**.
>>- Non può **estrarre il pepper**, perché l'enclave lo protegge anche da un sistema operativo compromesso.
>>- Al massimo può **usare l'API** dell'enclave per provare password una alla volta. È molto più lento, e in teoria si può limitare o rilevare (quest'ultima parte va oltre la lezione).
>>
>>L'idea generale è **isolare la piccola parte critica** del sistema e tenere i segreti separati da tutto il resto.
>>
>>**Il legame con la teoria**
>>
>>- Il professore la chiama una **dynamic root of trust**: viene creata **a runtime**, mentre nel measured boot la catena di fiducia parte all'accensione.
>>- **Limite:** tutto si basa sul presupposto che la CPU sia affidabile. Gli attacchi **side-channel** hanno però dimostrato che si può far uscire il contenuto della memoria dall'enclave, quindi nella pratica la protezione non è assoluta.

#### Limitations (background)
- **side-channel attacks** → cache, timing and speculative-execution attacks, such as Foreshadow and LVI, have broken SGX confidentiality.
- **bugs** → vulnerable code is still vulnerable inside an enclave.
- **performance and memory** → trusted memory is limited, and entering or leaving an enclave has a cost.
- **availability of SGX** → Intel deprecated it on consumer CPUs, but it continues on server processors. The broader idea, confidential computing, is now mainstream, with technologies such as AMD SEV, Intel TDX and Arm CCA.

|                             | TPM                                            | SGX                                        |
| --------------------------- | ---------------------------------------------- | ------------------------------------------ |
| What it is                  | Dedicated chip or firmware TPM                 | CPU feature                                |
| Main purpose                | Protect keys, record and report platform state | Run code in isolation and protect its data |
| Runs your application code? | No                                             | Yes, inside enclaves                       |
