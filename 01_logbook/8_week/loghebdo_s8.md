# Loghebdo S8 : du 30/11 au 04/12

## Stats
- Heures cyber : 13h30 sur 4 notes (02 et 03/12 regroupés) : 3, 4, 5, 1h30
- Jours actifs : 5 jours couverts par 4 notes (02 et 03/12 regroupés)
- Moyenne Anki : 15 / 20 (4 sessions : 15, 15, 17, 13)

## Topics couverts
- CompTIA Security+ / Professor Messer 3.2 a 3.4 (fin du Domain 3) : Secure Communication (SSL/TLS VPN vs IPsec, concentrator, SD-WAN, SASE), Protecting Data (chiffrement, hashing, obfuscation, masking, tokenization, segmentation, geofencing), Resiliency (HA active/active, clustering, load balancing, hot/warm/cold site, platform diversity, multi-cloud, COOP), Capacity Planning (people, technology, infrastructure), Power Resiliency (UPS, generateurs), Recovery Testing (tabletop, failover, simulation, parallel processing), Backups (onsite/offsite, frequency, snapshots, replication, journaling)
- Sybex : chapitre 13 (Wireless and Mobile Security) et chapitre 14 (Monitoring and Incident Response)
- Homelab : TP forensic SQLi sur ubuntu-lab (DVWA dans Docker), recuperation des logs Apache via docker logs, analyse de auth.log (SSH rates / reussi), decodage des payloads URL, construction d'une timeline croisee Apache + SSH
- Article #2 : plan et notes completes avec ses mots (brute force et password spraying dans les logs)
- Root-Me : 3 challenges Web (Weak password admin/admin, HTML disabled buttons, JavaScript Authentication)

## Quiz / validation
- Aucun test hebdo note cette semaine (le TEST HEBDO S8 prevu samedi n'apparait pas dans les notes)

## Ce qui a marche
Domain 3 boucle cote Messer, de Secure Communication jusqu'aux Backups. Premier vrai TP forensic : recuperation des logs d'un DVWA tournant dans Docker (logs envoyes vers /dev/stdout, recuperes avec docker logs), analyse de auth.log pour distinguer Invalid user, Failed password et Accepted publickey, puis reconstruction d'une timeline en croisant Apache et SSH. Plan de l'article #2 bien avance, reformule avec ses propres mots.

## Ce qui a bloque
Anki au plus bas de la semaine a 13/20 le 04/12, le jour le plus court (1h30). Dans le TP forensic, plusieurs champs restent "A completer" (hashs SHA-256, IP source, indicateurs, User-Agent) : l'analyse des fichiers n'est pas terminee. L'enumeration AD (enum4linux / rpcclient) reportee de la S7 n'a toujours pas ete faite.

## Ajustement pour S9
Non precise dans les notes.

## Etat general
4,5 / 5 (moods notes : 5, 4, 4, 5)

## Note libre
Semaine de cloture du Domain 3 cote theorie (Messer + Sybex ch.13 et 14), avec une vraie bascule vers la pratique forensic : le TP SQLi vu "apres coup" depuis les logs complete bien l'article detection deja en ligne. Le homelab passe de l'offensif (scans, AD) a l'analyse de traces cote SOC.
