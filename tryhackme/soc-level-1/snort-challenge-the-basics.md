# Snort Challenge - The Basics (TryHackMe)

Room : https://tryhackme.com/room/snortchallenges1
Parcours : SOC Level 1

Suite de la room Snort. Ici on ne suit plus un cours : chaque exercice donne un PCAP et une consigne, et il faut écrire soi-même la règle qui permet de répondre. L'exercice sur Log4j a son propre write-up.

Méthode que j'ai suivie à chaque fois :

```bash
sudo rm -f alert snort.log.*                            # repartir d'un dossier propre
sudo nano local.rules                                   # écrire la règle, commenter les anciennes avec #
sudo snort -c local.rules -A full -l . -r fichier.pcap  # appliquer la règle au PCAP
sudo grep -c -F "[**]" alert                            # compter les alertes
```

Le nettoyage au début est important : le fichier `alert` ne se remet pas à zéro tout seul, les nouvelles alertes s'ajoutent aux anciennes.

---

## HTTP : tout le trafic TCP vers ou depuis le port 80

Ma première règle était fausse :

```
alert tcp any 80 <> any 80 (msg:"TCP port 80"; sid:1000001; rev:1;)
```

Elle demande le port 80 des deux côtés en même temps. Dans une connexion web, le client utilise un port aléatoire et seul le serveur est sur le 80, donc cette règle ne voit presque rien. La bonne version :

```
alert tcp any any <> any 80 (msg:"TCP port 80"; sid:1000001; rev:1;)
```

Avec `<>`, la règle prend les deux sens : les requêtes vers le port 80 et les réponses qui en partent.

Pour vérifier mon résultat, j'ai compté les mêmes paquets sans règle, avec un filtre BPF :

```bash
sudo snort -r fichier.pcap 'tcp port 80'
```

Si le nombre de paquets reçus est égal au nombre d'alertes, la règle fait bien ce qu'on lui demande.

---

## FTP : bannière et tentatives de connexion

Même logique que pour HTTP, avec le port 21 :

```
alert tcp any any <> any 21 (msg:"TCP port 21"; sid:1000001; rev:1;)
```

Pour trouver le nom du service FTP, il faut lire le contenu des paquets, pas seulement les en-têtes. Le serveur s'annonce avec une bannière qui commence par le code `220`. Le fichier de log est binaire, donc un `grep` simple répond juste "Binary file matches". Deux façons de contourner ça :

```bash
sudo strings snort.log.* | grep 220   # extraire le texte lisible puis filtrer
sudo grep -a 220 snort.log.*          # -a : traiter le binaire comme du texte
```

Ensuite les questions portent sur les connexions. Le serveur FTP répond par des codes à trois chiffres :

- 220 : bannière de bienvenue
- 331 : nom d'utilisateur reçu, mot de passe attendu
- 230 : connexion réussie
- 530 : connexion refusée

Un échec de connexion, c'est donc une réponse du serveur qui contient `530`. Comme c'est le serveur qui répond, le trafic part du port 21 :

```
alert tcp any 21 -> any any (msg:"FTP failed login"; content:"530 User"; sid:1000002; rev:1;)
```

Pareil pour les connexions avec un nom d'utilisateur valide mais sans mot de passe encore saisi, avec `content:"331 User"`.

La question sur le compte Administrator m'a posé problème. J'avais écrit `content:"331 Administrator"`, mais dans le paquet il y a du texte entre le code et le nom d'utilisateur, donc cette chaîne exacte n'existe pas. J'avais aussi inversé la direction. La solution, c'est deux `content` séparés : Snort exige alors que les deux soient présents, n'importe où dans le paquet.

```
alert tcp any 21 -> any any (msg:"FTP Administrator, password pending"; content:"331"; content:"Administrator"; sid:1000003; rev:1;)
```

Plusieurs `content` dans une même règle, c'est un ET.

---

## PNG et GIF : reconnaître un fichier à sa signature

Chaque format de fichier commence par une suite d'octets fixe, qu'on appelle souvent "magic bytes". Le nom ou l'extension peuvent mentir, pas la signature. Pour un PNG : `89 50 4E 47 0D 0A 1A 0A`.

Plusieurs de ces octets ne sont pas des caractères imprimables, donc on écrit le `content` en hexadécimal, entre deux barres :

```
alert tcp any any <> any any (msg:"PNG file"; content:"|89 50 4E 47 0D 0A 1A 0A|"; sid:1000001; rev:1;)
```

Pour retrouver le logiciel qui a créé l'image, `strings` sur le log suffit : les métadonnées de l'image sont stockées en texte lisible.

Au passage, j'ai lancé une fois Snort sans `-r` devant le nom du PCAP. Snort a pris le nom du fichier pour un filtre BPF et a essayé d'écouter l'interface réseau. L'erreur à la fin de la sortie l'explique : `Can't set DAQ BPF filter`.

Pour le GIF, j'ai d'abord mis les deux signatures possibles dans la même règle :

```
content:"|47 49 46 38 37 61|"; content:"|47 49 46 38 39 61|";
```

Ça ne peut rien détecter, puisque c'est un ET : un fichier est soit GIF87a, soit GIF89a, jamais les deux. J'avais deux options : chercher la partie commune (`GIF8`), ou faire deux règles séparées. J'ai choisi deux règles, parce que le `msg` indique directement quelle version a été trouvée :

```
alert tcp any any <> any any (msg:"GIF87a file"; content:"GIF87a"; sid:1000002; rev:1;)
alert tcp any any <> any any (msg:"GIF89a file"; content:"GIF89a"; sid:1000003; rev:1;)
```

Ici le texte suffit, puisque tous les octets de la signature GIF sont lisibles. Pour un OU, il faut plusieurs règles.

---

## Torrent

Pour détecter un fichier torrent qui transite, j'ai cherché l'extension dans le contenu :

```
alert tcp any any <> any any (msg:"Torrent metafile"; content:".torrent"; sid:1000001; rev:1;)
```

Le reste des réponses se trouve dans les en-têtes HTTP de la requête, lisibles avec `strings` :

- `Host:` donne le serveur contacté
- `Content-Type:` / `Accept:` donnent le type MIME, c'est-à-dire le type de contenu échangé

```bash
sudo strings snort.log.* | grep -i "application/"   # -i : ignore les majuscules
```

Dans une entreprise, du trafic BitTorrent est en général interdit par la politique de sécurité : téléchargements illégaux, logiciels piratés qui cachent des malwares, consommation de bande passante.

---

## Troubleshooting : corriger des règles

Ici les règles étaient fournies, mais avec des erreurs. Celle qui m'a le plus appris :

```
alert tcp any 80 <> any any (msg:"GET Request Found"; content:"|67 65 74|"; sid:1000001; rev:1;)
```

Elle se charge sans erreur, mais `67 65 74` correspond à `get` en minuscules, alors que la méthode HTTP s'écrit `GET` (`47 45 54`). Et `content` est sensible à la casse. La correction : ajouter `nocase`, ou corriger les octets.

Ce que j'en retiens : `-T` vérifie la syntaxe d'une règle, pas sa logique. Une règle peut se charger parfaitement et ne rien détecter. Il faut la tester sur une capture dont on connaît le contenu.

---

## MS17-010 (EternalBlue)

MS17-010 est le bulletin de sécurité Microsoft de mars 2017 qui corrige des failles critiques dans SMBv1 (port 445). L'exploit EternalBlue, qui les utilise, a fuité en avril 2017 et a servi peu après aux rançongiciels WannaCry et NotPetya.

Pour cet exercice, les règles étaient fournies, comme dans un vrai SOC où on utilise des jeux de règles publiés pour les menaces connues. Je les ai lues avant de les lancer, c'est un bon moyen de voir comment sont écrites des règles faites par des professionnels.

Il fallait ensuite écrire une règle qui détecte `\IPC$`, un partage caché de Windows souvent utilisé lors de l'exploitation de SMB. Le piège est la barre oblique inverse : dans un `content`, `\` sert à échapper d'autres caractères. Pour chercher un vrai `\`, il faut le doubler :

```
alert tcp any any <> any 445 (msg:"IPC$ access"; content:"\\IPC$"; sid:1000001; rev:1;)
```

Même chose pour `;` et `"`, qu'il faut écrire `\;` et `\"`.

Pour la gravité, le score CVSS se trouve sur la NVD (CVE-2017-0144 pour EternalBlue). Il faut faire attention à la version de CVSS demandée, les notes v2 et v3 ne sont pas les mêmes.

---

## Ce que je retiens du challenge

- Le protocole d'une règle se choisit selon le champ recherché : `ip` pour un champ de l'en-tête IP ou quand on ne connaît pas le protocole, `tcp` pour les ports TCP et les drapeaux.
- Plusieurs `content` dans une règle, c'est un ET. Pour un OU, on fait plusieurs règles.
- Une règle qui se charge n'est pas forcément une règle qui marche. On la teste, et quand c'est possible on recoupe le résultat avec une autre méthode (un filtre BPF par exemple).
- `strings` et `grep -a` sont très pratiques pour lire rapidement le contenu d'un log binaire.
