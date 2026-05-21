# LAB 11 : Bypass de la Détection de Root Android avec Frida  
## Hooks Java & Natif

**Réalisé par : HAMDI Maroua**  
**Cours : Sécurité des applications mobiles**

---

## Objectif du lab

Ce laboratoire a pour objectif de comprendre comment certaines applications Android détectent un environnement rooté, puis de tester une méthode de contournement contrôlée à l’aide de **Frida**.

Les objectifs principaux sont :

- Comprendre les techniques de détection de root dans une application Android.
- Vérifier l’installation de Frida sur Windows.
- Vérifier la connexion entre le PC et l’émulateur Android.
- Identifier le package de l’application cible.
- Lancer l’application avec Frida.
- Charger des scripts de hooks Java et natifs.
- Observer le contournement de certaines vérifications root.

> Ce lab est réalisé uniquement dans un cadre pédagogique, sur un environnement de test autorisé.

---


## 1. Présentation du lab

La première capture montre la page principale du lab avec les objectifs et les étapes à réaliser.

<img width="630" height="109" alt="pic01" src="https://github.com/user-attachments/assets/d1863ffc-7ed8-4cf1-8579-1b8d7dbdc517" />

**Image à mettre ici :** `pic01.png`

Cette étape permet de comprendre le contexte général du travail demandé. Le lab porte sur le bypass de la détection de root Android avec Frida, en utilisant des hooks Java et natifs.

---

## 2. Vérification de l’installation de Frida

Avant de commencer l’analyse de l’application Android, il faut vérifier que Frida est correctement installé sur la machine Windows.

Commande utilisée :

    frida --version

Résultat obtenu :

    17.9.1

Une deuxième vérification est réalisée avec Python :

    python -c "import frida; print(frida.__version__)"

Résultat obtenu :

    17.9.1

<img width="392" height="73" alt="pic02" src="https://github.com/user-attachments/assets/7eef85bf-c153-4837-ace9-3234e0f7d093" />


**Image à mettre ici :** `pic02.png`

Cette capture confirme que Frida est bien installé et accessible depuis le terminal Windows.

---

## 3. Vérification de la connexion avec l’émulateur Android

Après avoir vérifié Frida, il faut confirmer que l’émulateur Android est bien détecté par ADB.

Commande utilisée :

    adb devices

Résultat obtenu :

    List of devices attached
    emulator-5554   device
<img width="654" height="719" alt="pic03" src="https://github.com/user-attachments/assets/d9bf89f9-2dd8-4d48-ab62-fda816723f92" />


**Image à mettre ici :** `pic03.png`

Cette étape confirme que l’émulateur Android est bien connecté et prêt pour l’instrumentation avec Frida.

---

## 4. Identification du package de l’application cible

Pour lancer Frida sur une application Android, il faut connaître le nom exact de son package.

Commande utilisée :

    frida-ps -Uai

Cette commande affiche les applications installées ou en cours d’exécution sur l’émulateur Android.

Dans la liste affichée, l’application cible identifiée est :

    owasp.mstg.uncrackable2
<img width="754" height="310" alt="pic04" src="https://github.com/user-attachments/assets/ac5dc0f8-e9a8-4c4c-b3d8-43ae6391f530" />


**Image à mettre ici :** `pic04.png`

Cette capture montre la liste des applications détectées par Frida, avec leurs noms et leurs identifiants de package.

---

## 5. Lancement de l’application avec Frida

Une fois le package identifié, l’application est lancée avec Frida en chargeant les scripts de bypass.

Commande utilisée :

    frida -U -f owasp.mstg.uncrackable2 -l bypass_root.js -l bypass_native.js

Explication de la commande :

- `frida` : outil utilisé pour l’instrumentation dynamique.
- `-U` : permet de cibler l’appareil Android connecté ou l’émulateur.
- `-f owasp.mstg.uncrackable2` : lance l’application cible à partir de son package.
- `-l bypass_root.js` : charge le script de bypass des vérifications root côté Java.
- `-l bypass_native.js` : charge le script de bypass des vérifications natives.
- Les scripts permettent d’intercepter certaines fonctions appelées par l’application.

Pendant l’exécution, Frida affiche plusieurs messages indiquant que les hooks ont été chargés.

Exemples observés :

    Script root bypass loaded
    Runtime.exec hooked
    Root bypass fully loaded
    Blocking file check: /system/bin/su
    Blocking file check: /system/xbin/su

<img width="381" height="780" alt="pic05" src="https://github.com/user-attachments/assets/c8f907bb-2c55-4c6d-9ecf-1600d05fd448" />


**Image à mettre ici :** `pic05.png`

Cette capture montre que Frida a bien lancé l’application et que les scripts de bypass sont chargés correctement.

---

## 6. Résultat obtenu

Après le lancement avec Frida, l’application cible s’ouvre correctement sur l’émulateur Android.

L’interface affiche :

- le nom de l’application ;
- un champ de saisie ;
- un bouton de vérification.

Cela montre que l’application est lancée dans l’environnement de test et que l’instrumentation Frida est active.

---

## 8. Conclusion

Ce lab a permis de mettre en pratique l’utilisation de Frida dans un environnement Android contrôlé.

Les étapes réalisées sont :

- vérification de l’installation de Frida ;
- vérification de la connexion de l’émulateur Android ;
- identification du package de l’application cible ;
- lancement de l’application avec Frida ;
- chargement de scripts de hooks Java et natifs ;
- observation du contournement de certaines vérifications liées au root.

Ce travail permet de mieux comprendre les mécanismes de détection de root dans les applications Android ainsi que les méthodes d’analyse dynamique utilisées en sécurité mobile.
