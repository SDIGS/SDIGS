# Hi, I'm Diego 👋

I'm an MSc student in Cybersecurity at the University of Turin. What I enjoy most is taking a cryptographic protocol that people actually use, or are meant to use, and asking two questions: does the design really give the guarantees it promises, and does the code do what the design says?

Right now that means applied cryptography, formal verification of security protocols and end-to-end encrypted (E2EE) systems. I finished my BSc in Computer Science in Turin in 2026 (110/110 cum laude) with a thesis on exactly this.

<div align="left">
  <img src="https://img.shields.io/badge/ProVerif-1F4E79?style=for-the-badge" alt="ProVerif" />
  <img src="https://img.shields.io/badge/Verifpal-6A1B9A?style=for-the-badge" alt="Verifpal" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white" alt="Arch Linux" />
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
</div>
<br>

---

### 🔬 What I've been working on

**[Stick Protocol: verification and analysis](https://github.com/SDIGS/stick-protocol)** · *coordinated disclosure in progress*

Stick is an E2EE protocol from the Signal family, built for social networks. Unlike Signal, it keeps encrypted content available to new followers and new devices. I wanted to understand what that choice costs, so I looked at it from both ends.

- **ProVerif.** I wrote 11 models, starting from the authors' Verifpal specifications and adding injective correspondences, guessing of low-entropy secrets, controlled ablations and concurrent sessions. The ablations showed that, once the long-term keys are compromised, the secrecy of the initial handshake hangs on the one-time prekey alone.
- **Verifpal.** The five published Verifpal models no longer ran under Verifpal 1.x, so I migrated them and recorded the verdicts with 1.6.7. One of them was flawed: its signature check stopped execution before the confidentiality query was ever reached, so its reported failure said nothing about Stick. I rewrote it.
- **The code.** I audited the implementation across Android (Java), iOS (Swift), the Django server and the TypeScript handlers, and reported what I found to the maintainer under a coordinated-disclosure window. The details stay private until it closes.

The biggest lesson: a model is only as good as your reading of it. A failed query can be a deliberate control, an artefact of the tool or a real weakness, and telling them apart is most of the work.

---

### ⚔️ Breaking things, for practice

- I solve challenges on [CryptoHack](https://cryptohack.org/user/sdigs/) (@sdigs): number theory, symmetric ciphers, public-key crypto.
- I completed the CyberChallenge.IT 2025/26 training programme, mostly on the cryptography and pwn side, and this year I'm back as a volunteer cryptography tutor at the University of Turin.
- Along the way I've written plenty of CTF-style exploits: attacks on RSA, AES and Diffie-Hellman, buffer overflows, some binary reversing.
- My everyday kit: `C`, `Python`, `x86_64 assembly`, `pwntools`, `GDB (pwndbg)`, `IDA`, `Burp Suite`, `Wireshark`.

---

### 🧭 Where I'm heading

- **Focus:** applied cryptography and protocol security, on the systems people actually rely on.
- **Formal methods, as a means:** `ProVerif` and `Verifpal` are the tools I know best; `Tamarin` may come later.
- **Learning:** game-based security proofs, the computational side that symbolic tools can't give you, and lattice-based cryptography (LWE).
- **Setup:** `Arch Linux` only, with a `zsh` + `starship` terminal I probably spend too much time tweaking.
