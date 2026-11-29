# Salut, je suis Med Amine Souaid 👋

**Étudiant en cybersécurité.**
Je publie ici mes labs et mes writeups : pentest, reverse engineering, analyse d'applications et développement.

- 🔐 **Pentest** : analyse statique et dynamique, contournement de protections (root, anti-debug, anti-Frida, SSL pinning)
- 🧩 **Reverse engineering** : code Java/Smali et binaires natifs (`.so`) avec JADX, apktool et Ghidra
- 🏁 **CTF** : writeups de challenges mobiles (PwnSec CTF 2024, OWASP MASTG Crackmes)
- 📱 **Développement Android** : Java, Kotlin, MVVM, stockage sécurisé, JNI (C++)

---

## 🛠️ Compétences

**Langages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C++%20(JNI)-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Outils de sécurité**

| Domaine | Outils |
|---|---|
| Analyse statique | JADX, apktool, Ghidra, MobSF |
| Analyse dynamique | Frida, Objection, Medusa, Drozer |
| Interception réseau | Burp Suite, mitmproxy |
| Environnement | ADB, émulateur Android (AVD rooté), Magisk, Kali Linux, Mobexler, Docker |
| OSINT mobile | BeVigil, Yaazhini |

**Développement** : Android Studio, Gradle, Git

---

## 🔎 Writeups de sécurité

| Projet | Ce que j'ai fait | Outils |
|---|---|---|
| [**OWASP UnCrackable Level 3**](https://github.com/med-pwd/lab17) | Contournement de la détection de root, de l'anti-debug (`ptrace`), de l'anti-Frida et des contrôles CRC, puis extraction du secret XOR depuis le code natif | Ghidra, apktool, JADX, Python |
| [**Snake : PwnSec CTF 2024 (Hard)**](https://github.com/med-pwd/lab19snake) | Contournement des détections root / émulateur / Frida, patch Smali et récupération du flag | apktool, JADX, uber-apk-signer |
| [**FireStorm : Frida & Firebase**](https://github.com/med-pwd/lab18) | Appel forcé d'une fonction cachée avec Frida, récupération du mot de passe, authentification Firebase et extraction du flag | Frida, JADX, Python |
| [**OWASP UnCrackable Level 2**](https://github.com/med-pwd/lab5) | Recherche d'un secret caché dans une bibliothèque native | JADX, Ghidra |
| [**Surface d'attaque avec Drozer**](https://github.com/med-pwd/lab9-sec) | Audit des composants exportés (activities, services, receivers, providers) et évaluation des risques | Drozer, ADB |
| [**Bypass du SSL pinning**](https://github.com/med-pwd/lab16-sec) | Inspection du trafic HTTPS d'une app Android après désactivation du pinning ([variante Frida](https://github.com/med-pwd/lab15analyse)) | Objection, Frida, Burp, mitmproxy |
| [**Bypass de la détection de root**](https://github.com/med-pwd/lab14bypass) | Hooks Java et natifs, comparaison de 4 approches ([Frida](https://github.com/med-pwd/lab11--bypass), [Medusa](https://github.com/med-pwd/lab12bypass), [Objection](https://github.com/med-pwd/lab13bypass)) | Frida, Objection, Medusa, Magisk |
| [**Analyse avec MobSF**](https://github.com/med-pwd/lab6) | Analyse statique d'un APK, puis [analyse dynamique](https://github.com/med-pwd/lab7) | MobSF, Docker |
| [**Pentest de DIVA**](https://github.com/med-pwd/mliaedu-lab2) | Rooting d'un AVD, journalisation, injection SQL, accès à des URL web | ADB, Kali Linux |

<details>
<summary>Autres labs</summary>

- [Reverse engineering d'un APK : les bases](https://github.com/med-pwd/lab4)
- [Interception du trafic Android avec Burp Suite](https://github.com/med-pwd/lab3)
- [OSINT et posture de sécurité avec BeVigil et Yaazhini](https://github.com/med-pwd/lab8)
- [Instrumentation dynamique avec Frida](https://github.com/med-pwd/lab10securite)

</details>

---

## 📱 Projets Android

| Projet | Description | Stack |
|---|---|---|
| [**Stockage de données Android**](https://github.com/med-pwd/lab14dev) | SharedPreferences classiques et chiffrées, fichiers internes et externes, cache, sérialisation JSON | Java, Kotlin |
| [**MVVM avec ViewModel et LiveData**](https://github.com/med-pwd/lab18dev) | Compteur basé sur un ViewModel et LiveData (architecture MVVM) | Kotlin, Jetpack |
| [**Navigation Drawer et Fragments**](https://github.com/med-pwd/lab10dev) | Navigation multi-écrans avec fragments | Kotlin |
| [**Géolocalisation GPS**](https://github.com/med-pwd/lab11-dev) | Récupération et affichage de la position de l'utilisateur | Java |
| [**Pizza Recipes**](https://github.com/med-pwd/lab6-pizza) | Liste et détail de recettes avec RecyclerView, architecture DAO / Service | Java |

---

> ⚠️ Tous les tests présentés dans mes dépôts ont été réalisés dans des environnements autorisés (émulateurs, applications volontairement vulnérables, challenges CTF).
