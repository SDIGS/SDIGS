# Diego Bertola
**MSc Cybersecurity student · Applied cryptography & protocol security**

<div align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white" alt="Arch Linux" />
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
</div>
<br>

I am an MSc student in Cybersecurity at the University of Turin, working on **applied cryptography**, **formal verification of security protocols** and the security of **end-to-end encrypted (E2EE)** systems. My work connects symbolic protocol models with source-level auditing of their implementations.

I hold a BSc in Computer Science from the University of Turin (110/110 cum laude), with a thesis on the formal verification and security audit of an E2EE protocol.

---

### 🔬 Featured Research

**[Verification and Analysis of Stick Protocol (Signal-based E2EE)](https://github.com/SDIGS/stick-protocol)** *(Coordinated disclosure in progress)*  
Formal verification and source-level security audit of an E2EE protocol designed for social networks (BSc thesis).
- **Formal methods:** 11 **ProVerif** models, translated from the authors' Verifpal models and extended (injective correspondences, guessing of low-entropy secrets, controlled ablations, concurrent sessions) under a Dolev-Yao attacker. The ablations show that the forward secrecy of the initial handshake rests on the one-time prekey alone.
- **Verifpal migration:** the five published Verifpal models, which no longer ran under Verifpal 1.x, migrated and re-run.
- **Code audit:** cryptographic implementation reviewed across Android (Java), iOS (Swift), server (Python/Django) and client-side handlers (TypeScript). Findings reported to the maintainer under a coordinated-disclosure window; technical detail withheld until it closes.

---

### ⚔️ Offensive Security & Cryptanalysis
- **Applied cryptanalysis:** solving challenges on [CryptoHack (@sdigs)](https://cryptohack.org/user/sdigs/) in mathematics, symmetric ciphers and public-key cryptography.
- **CyberChallenge.IT 2025/26:** completed Italy's national cybersecurity training programme, with a focus on cryptography and binary exploitation (pwn).
- **Exploit scripts:** CTF-style attacks on RSA, AES and Diffie-Hellman, buffer overflows and binary reversing.
- **Core stack:** `C`, `Python`, `x86_64 Assembly`, `Pwntools`, `GDB (pwndbg)`, `IDA`, `Burp Suite`, `Wireshark`.

---

### ⚙️ Current Focus & Tooling
- **Formal verification:** `ProVerif` now; `Tamarin Prover` next, for state-aware modelling.
- **Learning:** game-based security proofs and lattice-based cryptography (PQC / LWE).
- **Environment:** `Arch Linux`, customised CLI workflow (`Zsh`, `Starship`).
