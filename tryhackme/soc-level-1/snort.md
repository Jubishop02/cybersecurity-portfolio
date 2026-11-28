# Snort - TryHackMe SOC Level 1

**Domaine** : détection d'intrusion réseau (NIDS / NIPS)
**Outil** : Snort 2.9
**Room** : [Snort](https://tryhackme.com/room/snort)

---

## Contexte

Snort est un IDS/IPS open source : il analyse le trafic réseau et le compare à des **règles** pour lever des alertes, voire bloquer du trafic. Cette room couvre ses modes de fonctionnement, l'analyse de captures PCAP et l'écriture de règles de détection.

---

## IDS, IPS : de quoi parle-t-on ?

| | IDS | IPS |
|---|---|---|
| Position | Sur le côté : il reçoit une **copie** du trafic | **En coupure** : le trafic passe à travers lui |
| Action | **Alerte** | Alerte **et peut bloquer** |

Les grandes catégories d'IDS/IPS :
- **HIDS / HIPS** : installés sur une machine, ils surveillent ce qui s'y passe (Wazuh, par exemple) ;
- **NIDS / NIPS** : ils surveillent le trafic réseau ;
- **NBA** (Network Behaviour Analysis) : il détecte les écarts par rapport à un comportement normal appris.

**Snort est un NIDS/NIPS** : il travaille uniquement sur le trafic réseau.

---

## Les modes de Snort

### 1. Sniffer : afficher le trafic en direct

| Option | Ce qu'elle affiche | Usage |
|---|---|---|
| `-v` | En-têtes IP / TCP / UDP / ICMP | **Qui** parle à qui, sur quel port |
| `-d` | + contenu (payload) | **Quoi** est échangé |
| `-e` | + en-têtes Ethernet (adresses MAC) | **Quelle machine physique** |
| `-X` | Paquet complet en hexadécimal | Analyse octet par octet |

Ce mode n'est pas fait pour analyser beaucoup de trafic : le flot devient vite illisible. Pour le réduire : `-n <nombre>` (s'arrêter après N paquets) et les **filtres BPF** (`'host 10.10.10.5'`, `'tcp port 80'`).

### 2. Packet logger : enregistrer le trafic

```bash
sudo snort -dev -l .                       # enregistre le trafic dans le dossier courant
sudo snort -dev -K ASCII -l .              # même chose en texte lisible, rangé par adresse IP
sudo snort -r snort.log.<horodatage> -n 10 # relit les 10 premiers paquets d'un log
```

- Le fichier binaire `snort.log.<horodatage>` est au **format PCAP** : il s'ouvre aussi avec `tcpdump -r` ou Wireshark.
- Son nom dépend de l'heure de la capture : un fichier fourni par un exercice n'aura jamais le même nom qu'une capture faite soi-même.
- Les fichiers appartiennent à root : il faut `sudo` pour les lire ou les supprimer.

### 3. IDS / IPS : détecter avec des règles

```bash
sudo snort -c /etc/snort/snort.conf -T                 # teste la configuration et les règles, puis s'arrête
sudo snort -c /etc/snort/snort.conf -A console -q      # mode IDS, alertes affichées dans le terminal
```

| Option | Rôle |
|---|---|
| `-c <fichier>` | Charge la configuration ou un fichier de règles. **Indispensable dès qu'on veut des alertes**, inutile sinon. |
| `-T` | Vérifie la **syntaxe** (pas la logique) |
| `-A <mode>` | Mode d'alerte : `console`, `cmg` (à l'écran), `fast`, `full` (dans un fichier `alert`), `none` |
| `-l <dossier>` | Dossier où écrire le fichier `alert` et les logs |
| `-q` | Supprime la bannière de démarrage et le résumé final |
| `-D` | Lance Snort en arrière-plan |

**Mode IPS** : `sudo snort -c /etc/snort/snort.conf -q -Q --daq afpacket -i eth0:eth1 -A console`. Snort fait office de **pont** entre deux interfaces, ce qui lui permet de ne pas retransmettre un paquet. Seules les règles `drop` ou `reject` bloquent ; une règle `alert` se contente d'alerter, même en mode IPS.

Pour arrêter un Snort lancé en arrière-plan : `ps -ef | grep snort` pour trouver son PID, puis `sudo kill <PID>`, ou `kill -9` si le processus ne s'arrête pas.

### 4. Investigation PCAP : analyser des captures enregistrées

```bash
sudo snort -c /etc/snort/snort.conf -q -r capture.pcap -A console                       # un fichier
sudo snort -c /etc/snort/snort.conf -q --pcap-list="a.pcap b.pcap" -A console --pcap-show # plusieurs fichiers à la suite
```

`--pcap-show` affiche le nom de chaque fichier au début de son traitement : sans lui, impossible de savoir de quel PCAP vient une alerte.

---

## Lire une alerte

```
12/12-12:13:29.167955 [**] [1:10000001:0] ICMP Packet found [**] [Priority: 0] {ICMP} 192.168.175.129 -> 142.250.187.110
```

| Élément | Signification |
|---|---|
| `12/12-12:13:29.167955` | Date et heure du paquet |
| `[1:10000001:0]` | GID : **SID** (identifiant de la règle) : REV (version) |
| `ICMP Packet found` | Le `msg` de la règle |
| `{ICMP} ... -> ...` | Protocole, IP source → IP destination |

Ici, des échanges alternés entre une IP interne et une IP externe toutes les secondes : la signature d'un simple ping.

---

## Savoir où chercher dans la sortie

Une exécution de Snort produit des centaines de lignes, dont l'essentiel ne sert pas à l'analyse : chargement de la configuration, avertissements sur des règles en double… L'information utile tient à deux endroits.

**1. Le résumé final**

| Section | Ce qu'elle donne |
|---|---|
| `Packet I/O Totals` | Nombre de paquets analysés |
| `Breakdown by protocol` | Répartition TCP / UDP / ICMP / ARP |
| `Action Stats → Alerts` | Nombre d'alertes |

Il peut y avoir **plus d'alertes que de paquets** : un même paquet peut déclencher plusieurs règles.

```bash
sudo snort -c ... -r capture.pcap 2>&1 | tail -n 120    # n'affiche que la fin de la sortie, donc le résumé
```

**2. Le fichier d'alertes** (avec `-A full -l .`)

```bash
sudo grep -c -F "[**]" alert                         # nombre total d'alertes
sudo grep -F "[**]" alert | sort | uniq -c | sort -rn # chaque règle déclenchée et son nombre d'alertes
```

La seconde commande résume des centaines d'alertes en quelques lignes : quelles règles se sont déclenchées, et combien de fois.

Pour lire le **contenu** des paquets enregistrés : `sudo snort -r snort.log.<horodatage> -d`, ou `sudo strings snort.log.<horodatage> | grep <mot>` pour extraire directement le texte lisible du fichier binaire.

---

## Écrire une règle

```
action  protocole  IP_src  port_src  direction  IP_dst  port_dst  (options)
alert   icmp       any     any       <>         any     any       (msg:"ICMP détecté"; sid:1000001; rev:1;)
```

**En-tête**
- **Actions** : `alert`, `log`, `drop`, `reject`
- **Protocoles** (Snort 2) : `ip`, `tcp`, `udp`, `icmp` uniquement. Le HTTP se détecte via `tcp` + port 80.
- **IP** : `any`, une IP, un réseau CIDR, `!` pour exclure, `[a,b]` pour une liste
- **Ports** : `any`, `80`, `!80`, `1:1024`, `1025:`, `[21,23]`
- **Direction** : `->` ou `<>`. Il n'existe pas de `<-`.

**Options**
| Option | Rôle |
|---|---|
| `msg` | Texte de l'alerte (facultatif en théorie, indispensable en pratique) |
| `sid` | Identifiant unique, **obligatoire** ; ≥ 1 000 000 pour les règles personnelles |
| `rev` | Version de la règle |
| `content` | Chaîne recherchée dans le contenu, en texte ou en hexa : `content:"|47 45 54|";` |
| `nocase` | Rend `content` insensible à la casse |
| `id` | Champ IP ID |
| `flags` | Drapeaux TCP : `S`, `A`, `P`, `F`, `R`, `U` (`flags:PA;` = PUSH + ACK exactement) |
| `dsize` | Taille du contenu : `dsize:100<>300;` |
| `sameip` | IP source = IP destination |

Les règles personnelles vont dans `/etc/snort/rules/local.rules`. Le cycle de travail : écrire → tester la syntaxe (`-T`) → appliquer à un PCAP → vérifier les alertes → ajuster.

---

## Ce que mes erreurs m'ont appris

**Choisir le protocole selon le champ recherché.** Ma première règle pour un IP ID utilisait `tcp`, alors que le paquet recherché n'était pas forcément du TCP. Le champ IP ID est dans l'en-tête **IP**, présent sous TCP, UDP et ICMP : il fallait `ip`. À l'inverse, les drapeaux SYN ou PSH-ACK n'existent que dans TCP : là, `tcp` est le bon choix.

**Les ports d'une règle sont des conditions cumulées.** `alert tcp any 80 <> any 80` exige le port 80 des deux côtés à la fois, ce qui n'arrive jamais dans une connexion web (le client utilise un port aléatoire). Pour « tout le trafic vers ou depuis le port 80 », c'est `any any <> any 80`.

**Sans `-r`, Snort ne lit pas le fichier.** Oublier `-r` devant le nom d'un PCAP fait interpréter ce nom comme un filtre BPF, et Snort tente d'écouter l'interface réseau. L'erreur se lit en fin de sortie : `Can't set DAQ BPF filter`.

**Le fichier `alert` s'accumule.** Les nouvelles alertes s'ajoutent à l'ancien fichier : il faut le supprimer (`sudo rm -f alert snort.log.*`) avant chaque test, et commenter les anciennes règles (`#`), sous peine de mélanger les résultats.

---

## Fonctionnement interne de Snort 2

Un paquet traverse : **décodeur** → **préprocesseurs** (normalisation, réassemblage) → **moteur de détection** (application des règles) → **journalisation et alertes** → **plugins de sortie** (syslog, base de données, SIEM).

Dans `snort.conf`, la variable **`HOME_NET`** définit le réseau protégé. Les règles professionnelles s'écrivent avec des variables (`$EXTERNAL_NET any -> $HOME_NET 22`) plutôt qu'avec des IP en dur. Ces variables n'existent que si `snort.conf` est chargé : avec `-c local.rules` seul, il faut des valeurs explicites.

---

## En situation réelle (SOC)

- **Une alerte n'est qu'un point de départ** : l'analyste vérifie ensuite le contenu des paquets pour trancher entre vrai et faux positif.
- **On ne lit jamais le trafic brut en continu** : les règles et le SIEM font le tri, l'analyste n'ouvre les paquets que pour vérifier une alerte précise.
- **Une règle se teste avant d'être déployée**, sur une capture qui contient ce qu'on veut détecter et sur du trafic normal pour mesurer les faux positifs. `-T` ne vérifie que la syntaxe, pas la logique.
- **Une règle trop large noie l'analyste sous les alertes** (une règle « tout ICMP » alerte sur chaque ping) ; une règle trop précise laisse passer les variantes.
