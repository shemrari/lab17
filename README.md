# LAB 17 : Cracker OWASP Uncrackable Android Level 3

UnCrackable-Level3 - Solution

## Table des matières
- Description du défi
- Protections contournées
- Outils utilisés
- Déroulé de la solution
- Structure des fichiers
- Test rapide
- Retours / apprentissages clés
- Références

---

## Description du défi

Ce dépôt contient une **solution complète** pour le **OWASP MSTG Crackme Level 3**.

L’application est un crackme Android qui :
- Vérifie un **code secret de 24 caractères**
- Implémente la logique de validation dans du **code natif** (`libfoo.so`)
- Utilise plusieurs protections **anti-tampering**
- Stocke le secret au format **XOR encodé**

**Objectif :** extraire le code secret en contournant l’ensemble des protections.

---

## Protections contournées

| Protection | Implémentation | Méthode de contournement |
|------------|----------------|---------------------------|
| **Détection Root** | 3 méthodes différentes `checkRoot()` | Correctif Smali (`return-void`) |
| **Anti-Debug** | Appels système `ptrace` | Correctif d’instruction `RET` |
| **Anti-Frida** | Scan de `/proc/self/maps` | Correctif d’instruction `RET` |
| **Vérifications d’intégrité** | CRC de `.so` et `classes.dex` | Redéfinition de variable Smali |
| **Obfuscation du code** | Chaînes LCG + `malloc` dans le code natif | Analyse statique de `.rodata` |
| **Encodage XOR** | Secret stocké encodé en mémoire | Déchiffrement XOR avec la clé trouvée |

---

## Outils utilisés

| Outil | Rôle | Version |
|------|------|---------|
| **jadx-gui** | Décompilation du bytecode Java | 1.5.0+ |
| **apktool** | Décompilation / reconstruction d’APK | 3.0.1 |
| **Ghidra** | Analyse binaire natif & patching | 11.0+ |
| **apksigner** | Signature d’APK pour installation | build-tools 36.1.0 |
| **adb** | Communication émulateur / périphérique | Latest |
| **Python** | Script de déchiffrement XOR | 3.x |

---

## Descriptions des images

<img width="880" height="292" alt="verifyLibs1" src="https://github.com/user-attachments/assets/e0cb41ab-349f-424f-9a3c-7d1b7abf7ae3" />

**Figure 1 :** Vérification / contrôle des bibliothèques utilisées par l’application (étape liée aux contrôles d’intégrité).

<img width="943" height="212" alt="FUN" src="https://github.com/user-attachments/assets/acb9ac22-c891-4276-8f0f-081544a96272" />

**Figure 2 :** Extrait de la logique analysée (fonction/chemin de contrôle) dans le code décompilé.

<img width="447" height="59" alt="ret" src="https://github.com/user-attachments/assets/3c00b3df-2a95-45ad-a8d9-34fe7b9c3287" />

**Figure 3 :** Patch au niveau de l’instruction `RET` (utilisé pour neutraliser des comportements anti-debug/anti-frida).

<img width="202" height="395" alt="mdp" src="https://github.com/user-attachments/assets/3f438552-264d-45b7-8e15-836808dd31ed" />

**Figure 4 :** Sortie / affichage du secret (code déchiffré ou étape menant à la récupération du mot de passe).

<img width="178" height="293" alt="correctt" src="https://github.com/user-attachments/assets/812e9fe0-af38-4580-b27c-79dc777e8c3a" />

**Figure 5 :** Confirmation de la validation : affichage d’un état “correct” après saisie du code.

---

## Conclusion

Cette solution montre comment contourner méthodiquement les protections d’un crackme Android (détection root, anti-debug, anti-Frida, vérifications d’intégrité et obfuscation) afin d’extraire le **code secret XOR encodé**. Les étapes combinent analyse statique (Smali/native) et patching ciblé pour neutraliser les mécanismes de contrôle, puis déchiffrage pour obtenir le résultat final.

