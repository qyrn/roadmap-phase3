# Loghebdo S7 : du 23/11 au 27/11

## Stats
- Heures cyber : 14h sur 5 jours (le 26/11 actif mais sans durée notée : 4, 4, 3, ?, 3)
- Jours actifs : 5 / 5
- Moyenne Anki : 14 / 20 (5 jours testés / 5 actifs : 13, 15, 14, 12, 14)

## Topics couverts
- Python : projet Cyber Tool qui évolue, posté sur GitHub (github.com/qyrn/cyber-tool)
- Root-me : Perl - Command injection (faille `open(F, $file)`, injection via `|`, lecture du .passwd), Javascript - Source (mot de passe dans le code source de la page)
- CompTIA Security+ / Professor Messer : Secure Infrastructures (device placement, security zones, attack surface, connectivity), Intrusion Prevention (IDS vs IPS, fail open/closed, surveillance active/passive), Network Appliances (jump server, proxies forward/reverse/open, load balancing, sensors/collectors), Port Security (EAP, 802.1X), Firewall Types (network-based, UTM, NGFW, WAF), Data Types and Classifications (données régulées/propriétaires, PII, PHI, niveaux de classification), States of data (at rest, in transit, in use, data sovereignty, geolocation)
- LetsDefend : Malicious AutoIT (analyse de malware : hash MD5, entropie avec DIE, sections PE, AutoIT Reaper, décodage hex)
- Sybex : chapitres travaillés en début de semaine (23 et 24/11)
- Homelab : scan Nmap d'un contrôleur de domaine (ports AD classiques : 53, 88, 135, 139, 389, 445, 464, 593, 636, 5985), mise en place d'un lab Active Directory

## Quiz / validation
- Test hebdo (27/11) : 7/10 en solo, 8/10 avec sa mère

## Ce qui a marché
Le challenge Root-me Perl - Command injection résolu en analysant le code source et en exploitant le `|` pour exécuter des commandes. Projet Python Cyber Tool posté sur GitHub. Challenge LetsDefend Malicious AutoIT complété jusqu'au bout (DLL appelée identifiée). Premier vrai scan Nmap d'un contrôleur de domaine dans le homelab, avec les ports Active Directory bien reconnus.

## Ce qui a bloqué
Le 26/11 sur le homelab Active Directory : "je comprenais rien de base", a demandé à Claude un guide sans réponses pour avancer. Anki au plus bas de la semaine à 12/20 le 26/11 (10:08, le temps le plus long aussi). Le 26/11 reste le seul jour sans heures ni mood notés.

## Ajustement pour S8
Non précisé dans les notes.

## État général
5 / 5 (les 4 jours notés à 5/5 ; le 26/11 non noté)

## Note libre
Semaine orientée infrastructure réseau et classification des données côté Professor Messer, avec une vraie bascule vers le homelab Active Directory (scan Nmap d'un DC) qui marque une montée en pratique offensive/défensive par rapport aux semaines précédentes.
