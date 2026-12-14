---
title: "La gestion de processus"
description: "Comprendre la notion de processus sous Linux, explorer leur arborescence et savoir les gérer avec ps, top, htop, /proc et les signaux."
show_toc: true
---

## Introduction

Un des principaux objectifs d'un système d'exploitation, et de Linux en particulier, est de permettre à plusieurs programmes de s'exécuter *en même temps* sur la même architecture matérielle.  
Pour s'assurer que ce partage de ressources matérielles (Processeurs, mémoire, etc.) se fasse harmonieusement, le système d'exploitation met en œuvre des mécanismes de gestion de ce qu'on appelle des processus.

Cette ressource vise à approfondir la notion de processus, comment elle prend forme sous Linux et quels sont les outils d'administration pour les manipuler.

![](images/htop-affichage-processus.png)

## 🤓 Objectifs

- ✅ Comprendre la notion de processus.
- ✅ Explorer l'arborescence des processus Linux.
- ✅ Savoir gérer des processus sous Linux.

---

## 📖 Glossaire

- **Processus** : Tout programme en train de tourner sous Linux est un **processus**. Ton navigateur web, ton explorateur de fichiers, ton terminal... Mais aussi les processus plus ou moins visibles gérés par le système d'exploitation.
- **Daemon** : On appelle **daemon** un processus qui n'a pas d'interface utilisateur directe (ni CLI (Command Line Interface), ni GUI (Graphical User Interface)). Il travaille en tâche de fond et est, en général, lancé au démarrage du système. Par exemple, le [gestionnaire de session graphique](https://doc.ubuntu-fr.org/fenetre_de_connexion) ([LightDM](https://fr.wikipedia.org/wiki/LightDM), [KDM](https://fr.wikipedia.org/wiki/KDE_Display_Manager) ou [GDM](https://fr.wikipedia.org/wiki/GNOME_Display_Manager)) ou [cron](https://fr.wikipedia.org/wiki/Cron) sont des **daemon**.
- **Service** : Le terme **service** est souvent utilisé comme synonyme de **daemon**. On peut aussi l'utiliser pour qualifier spécifiquement les **daemons** dont le rôle est de répondre à des requêtes d'autres programmes. Ces requêtes peuvent être de plusieurs natures et s'appuyer sur de nombreux protocoles de communication inter-processus. NB: C'est ainsi qu'on nomme le travail fourni par un *serveur*... plutôt logique, non ?

## 📚 Les Processus

Comme expliqué dans le glossaire ci-dessus, tout programme en cours d'exécution dans un système est représenté par (au moins) un processus. Le système d'exploitation se charge de donner successivement à chacun de ces processus un temps où il contrôle le CPU (Central Processing Unit) pour exécuter ses tâches (c'est le travail de la partie du système d'exploitation qu'on appelle l'ordonnanceur ou *scheduler*). Le comportement par défaut du système permet d'avoir un fonctionnement qui convient à la plupart des utilisateurs sans action requise.

Ainsi, lors du lancement d'un programme (par exemple lié à un appel dans un shell ou à un clic sur une icône sur le bureau dans une interface graphique) le système d'exploitation crée un processus.  
Ce processus se traduit par des zones mémoires réservées par le système pour l'exécution de ce processus (et auxquelles les autres processus n'ont pas le droit d'accéder). Ces zones vont contenir le code du programme (qui est recopié depuis le disque) ainsi que les données avec lesquelles ce processus travaille.

Dans la pratique, la création d'un processus s'effectue à l'aide de l'appel système [fork](https://fr.wikipedia.org/wiki/Fork_(programmation)) qui duplique le processus exécutant le programme (donc typiquement le shell), suivi de l'appel système [execve](https://en.wikipedia.org/wiki/Exec_(system_call)) qui permet de remplacer le code d'un processus.

Les pages de man `man fork` et `man exec` peuvent te permettre de rentrer un peu plus dans les détails de ces appels systèmes.
{:.alert-info}

Chaque processus est donc l'enfant, par duplication d'un processus parent, dans lequel le code du parent a été remplacé par celui de l'enfant.

Le processus se traduit aussi par un ensemble de métadonnées permettant sa gestion par le système.

### Caractéristiques d'un processus

Un processus est doté de nombreux attributs, nous allons voir les principaux ici :

- le **Process IDentifier** (**PID**) : L'OS assigne à chaque processus un identifiant numérique unique pour identifier et différencier les différents programmes en train de tourner sur la machine. Les PID sont attribués automatiquement par le système à chaque création de processus en commençant par le PID 1.
- le **Parent Process IDentifier** (**PPID**) : Chaque processus est créé par un processus parent (mon terminal lance le processus `ls` lorsque je tape la commande du même nom, par exemple), et l'OS (ou l'administrateur) a souvent besoin de savoir quel processus a lancé un traitement.  
  NB: En toute logique il y a une exception à cette règle : il y a un processus initial, celui qui portera toujours le PID 1 et qui, par convention, porte le PPID 0 (et qui donc ne correspond à aucun processus). Historiquement, ce processus s'appelle **init**.
- l'**User IDentifier** et le **Group IDentifier** (**UID** & **GID**) : Un processus est exécuté comme appartenant à un utilisateur et à un groupe. Ces informations permettent de définir quels droits le processus possède. Sauf cas particuliers (utilisation de commandes type [sudo](https://fr.wikipedia.org/wiki/Sudo), [setuid/setgid](https://fr.wikipedia.org/wiki/Setuid), *etc.*) ces identifiants sont hérités du processus parent.
- l'**Espace Mémoire** (**Memory Space**, ou **memspace**) : Chaque processus dispose de son propre espace mémoire, isolé des autres processus pour éviter toute interférence ou fuite de données.
- un **État** (**state**) : Les processus disposent d'un état décrivant leur situation. Les principaux états sont :
  - *Running* : Le processus est en cours d'exécution
  - *Sleeping* : Le processus attend un évènement pour reprendre son exécution
  - *Stopped* : Le processus a été arrêté, par exemple via un signal
  - *Zombie* : Le processus a été arrêté, mais son parent a encore besoin de la valeur qu'il retourne
- une **Priorité** (parfois appelée **nice value**) : pour savoir si un processus devrait prendre le pas sur les autres en cas de ressources insuffisantes, ou plus couramment pour déterminer si un processus a le droit d'utiliser plus de ressources que les autres, l'OS utilise cette valeur comprise entre -20 (processus hyper prioritaire) et +19 (processus très basse priorité). NB: La plupart des processus sont lancés avec une priorité par défaut à 0, mais on peut la modifier au besoin grâce à la commande `renice`.

Il en existe d'autres, mais comprendre à quoi correspondent ces propriétés te permettra déjà de faire pas mal de choses avec les processus. D'ailleurs, en parlant de "faire"...  
Et si on passait à la pratique ?

**Les processus sous linux**

Cet article est un bon complément pour commencer à explorer la notion de processus sous Linux.

[https://www.it-connect.fr/les-processus-sous-linux/](https://www.it-connect.fr/les-processus-sous-linux/)
{:.alert-info}

### Commandes utiles

Nous allons maintenant voir plusieurs commandes relatives aux processus. Cette ressource te présentera les options les plus communes, je t'invite néanmoins à consulter la documentation de chaque commande avant de lancer une option que tu ne maîtrises pas (`man ps` pour la première par exemple).  
En effet, les options modifient le comportement des commandes et peuvent altérer le système d'une manière insoupçonnée et difficilement réversible !
{:.alert-warning}

#### La commande ps

La commande ps (process status) permet d'avoir des informations sur les processus en cours.

Lancée seule, elle n'affiche que les processus en cours lancés par l'utilisateur et depuis la console actuelle :

```bash
$ ps
PID  TTY          TIME CMD
1265 pts/0    00:00:00 bash
1268 pts/0    00:00:00 ps
```

Pour avoir plus d'informations, utilise le paramètre `-f` :

```bash
$ ps -f
UID          PID    PPID  C STIME TTY          TIME CMD
tech01      1265    1264  0 14:09 pts/0    00:00:00 -bash
tech01      1269    1265  0 14:13 pts/0    00:00:00 ps -f
```

`UID` : Utilisateur exécutant le processus  
`PID` : Numéro du processus (Process ID)  
`PPID` : Numéro du processus parent (Parent Process ID)  
`C` : Utilisation CPU  
`STIME` : Heure à laquelle le processus a démarré  
`TTY` : Terminal TTY qui contrôle ce processus  
`TIME` : Temps CPU accumulé  
`CMD` : Ligne de commande lancée

Le paramètre `-e` donne des informations sur tous les processus en cours :

```bash
$ ps -e
PID TTY          TIME CMD
  1 ?        00:00:00 systemd
  2 ?        00:00:00 kthreadd
  3 ?        00:00:00 rcu_gp
...
```

Tu peux aussi chaîner les options, avec par exemple :

```bash
$ ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 14:08 ?        00:00:00 /sbin/init
root           2       0  0 14:08 ?        00:00:00 [kthreadd]
root           3       2  0 14:08 ?        00:00:00 [rcu_gp]
...
root        1362       2  0 14:49 ?        00:00:00 [kworker/u256:1-events_unbound]
root        1363       2  0 14:49 ?        00:00:00 [kworker/u256:2]
tech01      1365    1265  0 14:50 pts/0    00:00:00 ps -ef
```

La sortie de cette commande classe les PID du + petit au + grand.

Une des options les + utilisées avec ps est `aux` (format BSD, les options ne sont pas préfixées par un tiret)

```bash
$ ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.6 167828 12340 ?        Ss   14:08   0:00 /sbin/init
root           2  0.0  0.0      0     0 ?        S    14:08   0:00 [kthreadd]
...
```

Le paramètre `-u` permet de préciser une liste d'un ou plusieurs utilisateurs séparés par une virgule. Le paramètre `-g` effectue la même chose mais pour les groupes, `-t` pour les terminaux et `-p` pour des PID précis.

```bash
$ ps -u tech01
    PID TTY          TIME CMD
   1244 ?        00:00:00 systemd
   1245 ?        00:00:00 (sd-pam)
   1264 ?        00:00:00 sshd
   1265 pts/0    00:00:00 bash
   1288 pts/0    00:00:00 ps
```

Le paramètre `-l` propose plus d'informations techniques :

```bash
$ ps -l
F S   UID     PID    PPID  C PRI  NI ADDR SZ WCHAN  TTY          TIME CMD
0 S  1000    1265    1264  0  80   0 -  1990 do_wai pts/0    00:00:00 bash
0 R  1000    1292    1265  0  80   0 -  2803 -      pts/0    00:00:00 ps
```

Voici le détail de quelques colonnes :

| Colonne | Définition |
| --- | --- |
| F | Drapeaux du processus |
| S | État du processus : S (Sleeping), R (Running), Z (Zombie) |
| UID | User ID |
| PID | Process ID |
| PPID | Parent Process ID |
| C | Facteur de priorité, plus la valeur est grande plus la priorité est élevée |
| PRI | Priorité du processus |
| NI | Nice, incrément pour le scheduler |
| TTY | Nom du terminal depuis lequel le processus a été lancé |
| TIME | Durée de traitement du processus |
| CMD | Commande exécutée |

#### Top et htop

`top` : fournit un rapport en "temps semi-réel" des processus en cours d'exécution.

Permet par exemple de constater qu'un processus met longtemps à stopper, ou que des processus parasitent le système. NB: taper "q" pour quitter le logiciel et revenir à l'invite de commande

`htop` ("Hicham top", du prénom de l'auteur) : est une version améliorée de `top`.  
Elle est moins souvent installée par défaut (Ex : Ubuntu 22.04 ne l'embarque pas) mais s'installe facilement et permet d'interagir avec la liste, notamment de couper des processus sans avoir à entrer leur PID (on en reparle ci-dessous)

![](images/htop-interface.png)

Les lignes affichées par la commande htop représentent les processus. Les colonnes retournent les informations suivantes :

| Colonne | Description |
| --- | --- |
| PID | PID du processus |
| USER | Utilisateur exécutant ce processus |
| PR | Priorité de la tâche |
| NI | Priorité d'ordonnancement du processus |
| VIRT | Quantité totale virtuelle utilisée par le processus |
| RES | Quantité de mémoire physique occupée par le processus |
| SHR | Quantité de mémoire virtuelle totale (VIRT) réellement partagée |
| S | Statut du processus : S (sleeping), D (uninterruptible sleep), R (running), Z (zombie), T (traced ou stopped) |
| %CPU | Charge processeur |
| %MEM | Charge mémoire |
| TIME+ | Temps total d'utilisation du processeur depuis son lancement |
| COMMAND | Nom de la commande qui a initié le processus |

Il en existe d'autres, répondant parfois à des besoins plus poussés comme `atop` mais ils sortent des besoins de cette ressource.  
N'hésite pas à chercher de la documentation dessus si tu trouves htop trop limité.

#### Répertoire proc

Une autre manière de se renseigner sur l'état de nos processus est d'aller directement voir dans le répertoire `/proc`.

Ce répertoire contient un dossier pour chaque processus actif. Leur nom est le PID du processus correspondant. Ces sous-répertoires contiennent eux-mêmes des fichiers représentant une tonne d'informations sur les processus.

Parmi les fichiers utiles, le fichier `status` est une mine d'informations.

## 📚 Les signaux

C'est bien beau de lister nos processus et de détecter lequel pose un souci, mais comment peut-on agir ensuite ? Les processus sont -par définition, ils ont été *pensés* pour ça- divers et variés. Difficile d'imaginer un moyen unique de communiquer avec eux... C'est là que vont entrer en jeu les **Signaux**, une mécanique pensée explicitement pour la communication inter-processus.

Il existe une liste normalisée des signaux que l'on peut envoyer à un processus, tu peux la retrouver en tapant la commande `man 7 signal`. Ces signaux sont (censés être) compris par tous les programmes et ont chacun une signification précise. *NB* : les signaux sont "censés" être compris et interprétés par les programmes mais ce sont les développeurs qui en ont la charge, il se peut donc que certains processus n'y répondent pas correctement.

Et si nous avons parlé ici des signaux, c'est bien parce qu'on peut les envoyer directement à des processus choisis. `kill -<SIGNAL> <PID>` (remplacer `<SIGNAL>` et `<PID>` par des valeurs valides) envoie un signal à un processus.

- `PID` peut être issu du retour d'une commande `ps aux` par exemple
- `SIGNAL` correspond à un signal de l'OS. Je t'invite à consulter [cette ressource](https://www-uxsup.csx.cam.ac.uk/courses/moved.Building/signals.pdf) pour en savoir plus sur les différentes possibilités

L'utilisation la plus courante est le `kill <PID>` qui envoie le signal SIGTERM au processus `PID`. Ce signal demande au processus de se terminer proprement.

Autre utilisation classique, quoiqu'un peu plus brutale, `kill -9 <PID>`, envoie le signal SIGKILL (le signal numéro 9) au processus. Particularité de SIGKILL, il ne peut être traité directement par le processus lui-même et c'est donc le système d'exploitation qui l'attrape et met fin au processus. Ce devrait être une solution de dernier recours : le processus n'a pas l'occasion de terminer "proprement" et il peut y avoir des conséquences imprévisibles.
{:.alert-warning}

## 🔎 Trouver le processus gourmand

Pour mettre en application les éléments abordés ici, installe un logiciel de stress sur ta machine Linux, puis utilise quelques commandes `ps` pour essayer de retrouver ce processus gourmand. Une fois le PID du processus trouvé, mets fin à celui-ci.

1. Installe le logiciel de stress depuis tes dépôts (ici Debian) :

   ```bash
   sudo apt install stress
   ```

2. Exécute la commande de stress suivante (en root) :

   ```bash
   stress --vm-bytes $(awk '/MemFree/ {printf "%d\n", $2 * 2;}' /proc/meminfo)k --vm-keep -m 1 &
   ```

3. Utilise les différentes commandes `ps` abordées dans la ressource : `ps`, `ps -f`, `ps -e`, `ps -ef`, `ps -u root`, `ps aux`. Essaie de trouver le **PID** de la commande de stress.

4. À l'aide de son **PID**, mets fin au processus.

5. Installe `htop` depuis tes dépôts, relance la commande de stress, observe tes processus avec la commande `htop` et repère ton processus de stress. Enfin, mets fin à celui-ci directement depuis **htop**.

---

## ☝️ Résumé

L'un des objectifs principaux d'un système d'exploitation est la gestion de processus, c'est-à-dire de programmes en cours d'exécution.

Sous Linux il est possible d'interagir avec ces processus pour récupérer des informations sur leur état et éventuellement terminer les processus problématiques.

---

## 📝 Quiz

{% capture quiz_data %}
[
  {"question": "Quel appel système permet de créer un nouveau processus ?", "options": ["CreateProcess", "fork", "execve"], "correct": 1},
  {"question": "Pour un processus, qu'est-ce qu'un ppid ?", "options": ["L'identifiant du processus ayant créé ce processus", "Son identifiant", "Son niveau de priorité pour l'ordonnanceur"], "correct": 0},
  {"question": "Qu'est-ce qu'un signal UNIX ?", "options": ["Un type de processus", "Un système de communication inter-processus", "Un mécanisme pour repérer les processus en panne"], "correct": 1},
  {"question": "À quoi correspond SIGTERM ?", "options": ["Un signal pour demander à un processus de s'arrêter", "Un signal pour demander au système de terminer un processus", "Un type de terminal Linux"], "correct": 0}
]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

Écris un script bash qui lorsqu'on l'exécute affiche la liste de ses ancêtres avec leur pid jusqu'au processus de pid 1.

L'affichage du script doit être de la forme :

```bash
wilder@host:~$ getancestor.sh
Name               PID
getancestor.sh     37509
bash               35793
[...]
systemd            1
wilder@host:~$
```

### 🧐 Critères d'acceptation

- Le script affiche bien la liste des processus et de leur pid depuis le processus courant jusqu'au processus 1 conformément au format d'affichage demandé. L'ordre est bien respecté et seul le processus courant et ses ancêtres sont affichés.
- Le script respecte les bonnes pratiques d'écriture de scripts bash.
