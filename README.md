# Maxime Lerinckx

**Élève-ingénieur en 2e année à l’[ENSEA](https://www.ensea.fr)**

## 🛠️ Compétences

| Domaine | Technologies et notions |
|---|---|
| **Développement & systèmes** | C, C++, Python, Java (POO, TDD, multi-threading), Rust (`no_std`), OCaml, SQL, Linux / POSIX |
| **Cybersécurité (SSI)** | Cryptographie (ECC, RSA, AES), *Security by Design*, sécurisation embarquée / IoT / SCADA, audit, *forensics* |
| **Signal & IA** | Traitement numérique du signal (RIF/RII, TFD), communications numériques, Machine Learning (SVM, réseaux de neurones) |
| **Embarqué & hardware** | STM32, ATtiny, VHDL / FPGA (Quartus), PCB (KiCad), I²C / SPI, MATLAB / Simulink, Git / CI |

## 🚀 Projets

### 🔐 [Cryptographie sur courbes elliptiques](https://github.com/Lerinckx/ECC-Cryptography-Python) · TIPE
`Python` `ECC` `AES`
- Bibliothèque orientée objet : arithmétique sur les courbes, racines carrées modulaires (Tonelli-Shanks).
- Échange de clés ECDH avec chiffrement AES-CBC, et chiffrement EC-ElGamal.
- Étude d’attaque sur le logarithme discret (Baby-step Giant-step).

### 🚢 [Bataille navale électronique](https://github.com/Harolove/Exploding_Battleship) · Projet 2A en équipe, *en cours*
`STM32 L476` `C` `KiCad` `I²C`
- Jeu physique sur grilles 8 × 8 : un bateau touché fait éclater un condensateur sur un module remplaçable.
- Architecture à plusieurs PCB reliés en I²C, affichage sur LED adressables, visée par encodeurs.
- Ma contribution comprend des travaux sur les PCB et la commande des composants.

### 🎲 Dé électronique basse consommation · Projet 1A
`ATtiny841` `C++` `KiCad`
- Routage d’une carte en composants CMS.
- Filtre analogique anti-rebond pour le capteur de vibration SW-18020P.
- Mode veille à très basse consommation.
