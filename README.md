#  Mobile Security - Root Detection Bypass avec Medusa 




##  1. Contexte et Objectif
L'application **OWASP MSTG Uncrackable Level 2** (`sg.vantagepoint.uncrackable2` / `owasp.mstg.uncrackable2`) intègre des mécanismes d'autoprotection avancés. Dès son lancement, elle vérifie l'intégrité de son environnement d'exécution (détection de binaire `su`, répertoires spécifiques au root, propriétés système). Si un environnement rooté est détecté, l'application invoque un `System.exit()` pour stopper son exécution.

**L'objectif** de cette manipulation est d'utiliser l'instrumentation dynamique pour intercepter et modifier le comportement de ces fonctions de vérification à la volée, permettant ainsi de maintenir l'application ouverte pour poursuivre l'analyse (par exemple, la rétro-ingénierie du code natif ou l'analyse des flux réseau).

---

##  2. Architecture de l'Environnement de Test
* **Cible :** Application Android OWASP Uncrackable 2.
* **Environnement :** Émulateur Android (PID: emulator-5556).
* **Moteur d'instrumentation :** **Frida**. Le binaire `frida-server` a été impérativement exécuté avec les privilèges `root` via `su` sur l'émulateur afin de garantir les droits d'accès mémoire inter-processus (`ptrace`).
* **Framework d'exploitation :** **Medusa**, utilisé comme interface de commande pour automatiser l'injection des payloads Frida.

---

##  3. Méthodologie et Exécution

### Étape 3.1 : Sélection et Compilation du Payload d'Injection
Dans un premier temps, nous avons utilisé la console interactive de Medusa pour rechercher un module capable de neutraliser les vérifications système de l'application. 

Nous avons sélectionné le module `root_detection/universal_root_detection_bypass`. Ce script Frida est conçu pour "hooker" (intercepter) les appels standards de l'API Android utilisés pour vérifier l'état du système (comme les appels vérifiant la présence de bibliothèques anti-root classiques). Le module a ensuite été compilé pour être prêt à l'injection.

> **Preuve 1 : Préparation du module d'injection dans Medusa**
> *La capture ci-dessous montre la recherche du module (`search root`), sa sélection (`use`) et sa compilation en mémoire (`compile`).*
> 
<img width="905" height="303" alt="Screenshot 2026-06-05 002111" src="https://github.com/user-attachments/assets/ba69afa7-ed5f-4549-a260-09e6ce4e82db" />

### Étape 3.2 : Spawning et Interception à l'Exécution
Pour que le contournement soit efficace, l'injection doit se faire **avant** que l'application n'ait le temps d'exécuter ses routines de sécurité. 

Nous avons utilisé la commande `run -f owasp.mstg.uncrackable2`. Le flag `-f` (force start / spawn) demande à Frida de démarrer un nouveau processus (ici le PID `7245`) et de le suspendre immédiatement. Le script d'anti-détection est alors injecté dans la mémoire de l'application avant la reprise de l'exécution. 

L'analyse des logs révèle que malgré l'obfuscation de certaines classes de détection (comme `RootBeer` qui n'a pas été trouvée sous son nom standard), le hook universel s'est chargé avec succès et a bloqué la fermeture de l'application.

> **Preuve 2 : Logs d'exécution et d'injection de Medusa**
> *La capture illustre le "spawning" du processus et le chargement effectif du script ANTI-ROOT / ANTI-DEBUG en mémoire.*
> 

<img width="1475" height="282" alt="Screenshot 2026-06-05 002039" src="https://github.com/user-attachments/assets/f1d49b76-202b-4402-8e47-2da2645c44bf" />

### Étape 3.3 : Validation du Contournement
La manipulation est validée en observant l'interface graphique de l'émulateur. Normalement, l'application afficherait une boîte de dialogue d'alerte et se fermerait instantanément. Suite à notre injection, le flux d'exécution normal est préservé, et l'interface principale (demandant le "Secret String") devient totalement accessible.

> **Preuve 3 : Accès à l'interface de l'application**
> *L'application fonctionne normalement sur l'émulateur, prouvant que les mécanismes de sécurité ont été neutralisés.*
> 

<img width="421" height="823" alt="Screenshot 2026-06-05 002145" src="https://github.com/user-attachments/assets/a2dd645a-9ab3-4443-9693-545407bddb88" />

---

##  4. Conclusion
L'utilisation conjointe de Frida (avec les privilèges adéquats) et de Medusa en mode "spawn" a permis de contourner avec succès les protections statiques de l'environnement de l'application. L'application est maintenant dans un état vulnérable, prête pour l'analyse des algorithmes de chiffrement internes et la récupération de la chaîne de caractères secrète (Secret String).

---
**Auteur :** Othmane FATH
