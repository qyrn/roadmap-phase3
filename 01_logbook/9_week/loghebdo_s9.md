# Loghebdo S9 : du 07/12 au 13/12

## Stats
- Heures cyber : 17h sur 5 jours (07 au 11/12 : 4, 3, 4, 3, 3) ; heures réelles corrigées, +1h/jour par rapport aux notes et mardi 08/12 à 3h
- Jours actifs : 5 / 5 (lundi 7 au vendredi 11) ; samedi 12 et dimanche 13 non travaillés
- Moyenne Anki : 14 / 20 (5 jours testés : 14, 13, 15, 14, 16)

## Topics couverts
- CompTIA Security+ / Professor Messer (fin Domain 2 + début Domain 4) : Viruses and Worms, Spyware and Bloatware, Other Malware Types (keyloggers, logic bomb, rootkits), Physical Attacks (brute force physique, RFID cloning, environmental), Denial of Service et DDoS (reflection/amplification, DNS amplification `dig ANY` ~86x), DNS Attacks (DNS poisoning, domain hijacking, URL hijacking/typosquatting), Wireless Attacks (deauth, RF jamming), On-path Attacks (MITM, man-in-the-browser, ARP poisoning), Replay Attacks (cookies, session IDs, session hijacking), Malicious Code, Application Attacks (injections, buffer overflow, privilege escalation, CSRF, directory traversal), Cryptographic Attacks (birthday attack, downgrade/SSL stripping), Password Attacks (plaintext, hashing, spraying, brute force online/offline), Indicators of Compromise (impossible travel, missing logs, out-of-cycle logging, resource consumption), Segmentation and Access Control (ACL, allow/deny list), Hardening Techniques (EDR, host-based firewall, HIPS, open ports, default passwords), Secure Baselines, Hardening Targets (mobile, workstation, network devices, cloud, servers, SCADA/ICS, embedded, RTOS, IoT), Wireless Security Settings (WPA2 vs WPA3, GCMP, SAE/dragonfly, AAA, RADIUS, 802.1X, EAP), Application Security (input validation, fuzzing, secure cookies, SAST, code signing, sandboxing), Asset Management (acquisition, tracking, media sanitization, destruction, data retention), Securing Wireless and Mobile (site survey, heat map, MDM, BYOD/COPE/CYOD, cellular, Wi-Fi, Bluetooth)
- Sybex : chapitre 15 (Digital Forensics) et chapitre 16 (Security Governance and Compliance)
- Root-Me : JavaScript - Authentification 2 (mot de passe trouvé dans les sources et login.js), JavaScript - Native code (`.toString` à la place des `()` pour afficher le mot de passe)
- TryHackMe : room Neighbour (IDOR : la page identifie le user via l'URL, passage de `user=guest` à `user=admin`)
- Content : TikTok #4 publié (l'attaque sur Club Ciné, en ligne sur YouTube Shorts)

## Quiz / validation
- Test hebdo S9 (passé juste après la semaine) : 8/10 en solo, 9/10 à l'oral avec sa mère, soit 17/20 (85%)
- À revoir : SSL stripping et protection HSTS ; mitigation du directory traversal

## Ce qui a marché
Rythme régulier tenu du lundi au vendredi : Professor Messer + Sybex chaque jour, avec le Domain 2 complètement bouclé (malwares, attaques réseau/web/crypto/password, IOC, mitigation) et le début du Domain 4 (hardening, baselines, wireless et mobile, application security, asset management). Première room TryHackMe complétée (Neighbour), un IDOR exploité proprement en manipulant le paramètre `user` dans l'URL après avoir récupéré les identifiants guest dans le code source. Deux challenges Root-Me web résolus en lisant le code de la page. TikTok #4 publié.

## Ce qui a bloqué
Les heures notées au jour le jour étaient sous-évaluées (corrigées après coup : +1h/jour, mardi 08/12 à 3h). Anki le plus long de la semaine le 11/12 (12:13, le double du temps habituel) pour 16/20. Le test hebdo S9 n'a pas été fait pendant la semaine ; passé juste après (17/20). La vidéo Threat Intelligence (Messer 4.3) prévue vendredi n'apparaît pas dans les notes. L'article #2 EN, non publié pendant la semaine, a été mis en ligne juste après.

## Ajustement pour S10
Non précisé dans les notes.

## État général
4,5 / 5 (moods notés : 5, 4, 5, 4 ; les 07, 08, 09 et 11/12)

## Note libre
Semaine de bascule théorique : fin du Domain 2 côté Professor Messer et entrée dans le Domain 4, le plus gros de l'examen, pendant que Sybex clôt la partie forensic (ch.15) et gouvernance/conformité (ch.16). Pratique plus légère que la S8 côté homelab : une room TryHackMe (Neighbour, IDOR) et deux challenges Root-Me web plutôt que de l'analyse de logs, plus la sortie du TikTok #4. Le gros reste à faire sur la pratique défensive/SOC, mais la couverture théorique du programme est maintenant quasi complète.
