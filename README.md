# Salut, je suis Med Amine Souaid 👋

**Étudiant en cybersécurité.**
Je publie ici mes labs et mes writeups : pentest, reverse engineering, analyse d'applications et développement.

- 🔐 **Pentest** : analyse statique et dynamique, contournement de protections (root, anti-debug, anti-Frida, SSL pinning)
- 🧩 **Reverse engineering** : code Java/Smali et binaires natifs (`.so`) avec JADX, apktool et Ghidra
- 🏁 **CTF** : writeups de challenges mobiles (PwnSec CTF 2024, OWASP MASTG Crackmes)
- 🛡️ **Sécurité réseau** : détection d'intrusions avec Suricata et des règles personnalisées
- 📱 **Développement Android** : Java, Kotlin, MVVM, stockage sécurisé, JNI (C++)

---

## ⭐ Projet phare : NIDS Platform

[**NIDS Platform**](https://github.com/med-pwd/NIDS) : une plateforme de détection d'intrusions réseau.

- **Suricata** avec 46 règles de détection personnalisées (brute-force, injections, C2, ransomware, DDoS, Kubernetes…)
- Chaîne d'alertes complète : **Suricata → MongoDB → API FastAPI (JWT) → dashboard React**
- Simulation de 4 scénarios d'attaque : APT, ransomware, DDoS, exfiltration
- Déploiement en une commande avec **Docker Compose**

---

## 🛠️ Compétences

**Langages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C++%20(JNI)-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Outils de sécurité**

| Domaine | Outils |
|---|---|
| Analyse statique | JADX, apktool, Ghidra, MobSF |
| Analyse dynamique | Frida, Objection, Medusa, Drozer |
| Détection d'intrusions | Suricata (règles personnalisées) |
| Interception réseau | Burp Suite, mitmproxy |
| Environnement | ADB, émulateur Android (AVD rooté), Magisk, Kali Linux, Mobexler, Docker |
| OSINT mobile | BeVigil, Yaazhini |

**Développement** : Android Studio, Gradle, Git, Docker, FastAPI, React, MongoDB

---

## 🔎 Writeups de sécurité

| Projet | Ce que j'ai fait | Outils |
|---|---|---|
| [**OWASP UnCrackable Level 3**](https://github.com/med-pwd/owasp-uncrackable-level3) | Contournement de la détection de root, de l'anti-debug (`ptrace`), de l'anti-Frida et des contrôles CRC, puis extraction du secret XOR depuis le code natif | Ghidra, apktool, JADX, Python |
| [**Snake : PwnSec CTF 2024 (Hard)**](https://github.com/med-pwd/pwnsec-ctf-2024-snake) | Contournement des détections root / émulateur / Frida, patch Smali et récupération du flag | apktool, JADX, uber-apk-signer |
| [**FireStorm : Frida & Firebase**](https://github.com/med-pwd/firestorm-frida-firebase) | Appel forcé d'une fonction cachée avec Frida, récupération du mot de passe, authentification Firebase et extraction du flag | Frida, JADX, Python |
| [**OWASP UnCrackable Level 2**](https://github.com/med-pwd/owasp-uncrackable-level2) | Recherche d'un secret caché dans une bibliothèque native | JADX, Ghidra |
| [**Surface d'attaque avec Drozer**](https://github.com/med-pwd/android-drozer-attack-surface) | Audit des composants exportés (activities, services, receivers, providers) et évaluation des risques | Drozer, ADB |
| [**Bypass du SSL pinning**](https://github.com/med-pwd/ssl-pinning-bypass-objection) | Inspection du trafic HTTPS d'une app Android après désactivation du pinning ([variante Frida](https://github.com/med-pwd/ssl-pinning-bypass-frida)) | Objection, Frida, Burp, mitmproxy |
| [**Bypass de la détection de root**](https://github.com/med-pwd/root-detection-bypass-techniques) | Hooks Java et natifs, comparaison de 4 approches ([Frida](https://github.com/med-pwd/root-detection-bypass-frida), [Medusa](https://github.com/med-pwd/root-detection-bypass-medusa), [Objection](https://github.com/med-pwd/root-detection-bypass-objection)) | Frida, Objection, Medusa, Magisk |
| [**Analyse avec MobSF**](https://github.com/med-pwd/mobsf-static-analysis) | Analyse statique d'un APK, puis [analyse dynamique](https://github.com/med-pwd/mobsf-dynamic-analysis) | MobSF, Docker |
| [**Pentest de DIVA**](https://github.com/med-pwd/diva-android-pentest) | Rooting d'un AVD, journalisation, injection SQL, accès à des URL web | ADB, Kali Linux |

<details>
<summary>Autres labs</summary>

- [Reverse engineering d'un APK : les bases](https://github.com/med-pwd/apk-reverse-engineering-basics)
- [Interception du trafic Android avec Burp Suite](https://github.com/med-pwd/android-burp-interception)
- [OSINT et posture de sécurité avec BeVigil et Yaazhini](https://github.com/med-pwd/mobile-osint-bevigil)
- [Instrumentation dynamique avec Frida](https://github.com/med-pwd/frida-android-instrumentation)

</details>

---

## 📱 Projets Android

| Projet | Description | Stack |
|---|---|---|
| [**JNI et protection anti-debug**](https://github.com/med-pwd/android-jni-anti-debug) | Code natif C++ appelé via JNI, avec une détection de debugger côté natif | Java, C++, NDK |
| [**Gestion d'étudiants Android + PHP**](https://github.com/med-pwd/android-php-student-crud) | CRUD complet : app Android connectée à des web services PHP et une base MySQL | Java, Volley, Gson, PHP, MySQL |
| [**Notes avec Room et MVVM**](https://github.com/med-pwd/android-room-mvvm-notes) | Persistance avec Room, architecture MVVM (ViewModel, Repository, DAO) | Java, Room, Jetpack |
| [**Stockage de données Android**](https://github.com/med-pwd/android-data-storage) | SharedPreferences classiques et chiffrées, fichiers internes et externes, cache, sérialisation JSON | Java, Kotlin |
| [**MVVM avec ViewModel et LiveData**](https://github.com/med-pwd/android-mvvm-livedata) | Compteur basé sur un ViewModel et LiveData (architecture MVVM) | Kotlin, Jetpack |
| [**Navigation Drawer et Fragments**](https://github.com/med-pwd/android-navigation-drawer) | Navigation multi-écrans avec fragments | Kotlin |
| [**Géolocalisation GPS**](https://github.com/med-pwd/android-gps-location) | Récupération et affichage de la position de l'utilisateur | Java |
| [**Pizza Recipes**](https://github.com/med-pwd/android-pizza-recipes) | Liste et détail de recettes avec RecyclerView, architecture DAO / Service | Java |

---

> ⚠️ Tous les tests présentés dans mes dépôts ont été réalisés dans des environnements autorisés (émulateurs, applications volontairement vulnérables, challenges CTF).
