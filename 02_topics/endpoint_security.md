# **Chapter 11 : Endpoint Security**

## **1. OS & Hardware Vulnerabilities**

**Endpoint** → appareil connecté au réseau : ordinateur, serveur, smartphone, objet connecté.

|Vulnérabilité|Signification|
|---|---|
|**OS-Based**|Faille du système d'exploitation|
|**Insecure Defaults**|Paramètres par défaut non sécurisés|
|**Misconfiguration**|Erreur de configuration|
|**Firmware**|Vulnérabilité du logiciel intégré au matériel|
|**End-of-Life (EOL)**|Équipement en fin de vie|
|**Legacy**|Ancien système, généralement non supporté|
|**End-of-Support (EOS)**|Fin des mises à jour et du support|

⚠️ Un malware installé dans le **firmware** peut survivre à une réinstallation de l'OS.

Pour les systèmes qui ne peuvent plus être corrigés → **Compensating Controls** (contrôles compensatoires), isolation ou remplacement.

## **2. Boot Integrity**

Objectif : garantir que le système démarre dans un état fiable.

**UEFI** → successeur du BIOS traditionnel.

|Technologie|Fonction|
|---|---|
|**Secure Boot**|Autorise uniquement les composants de démarrage dont les signatures sont approuvées|
|**Measured Boot**|Calcule les hashes des composants du démarrage et enregistre les mesures dans le TPM|
|**Trusted Boot**|L'OS vérifie l'intégrité de ses composants de démarrage|
|**Hardware Root of Trust**|Base matérielle de confiance pour la sécurité|

**Secure Boot** → empêche le démarrage de composants non approuvés.

**Measured Boot** → mesure et permet de vérifier l'état du démarrage, notamment à distance.

## **3. TPM / HSM / KMS / Secure Enclave**

|Technologie|Fonction|
|---|---|
|**TPM (Trusted Platform Module)**|Puce sécurisant un appareil et ses clés|
|**HSM (Hardware Security Module)**|Création, stockage et gestion sécurisée des clés cryptographiques|
|**KMS (Key Management System)**|Gestion centralisée des clés et certificats|
|**Secure Enclave**|Composant matériel isolé protégeant les clés cryptographiques|
|**PUF (Physically Unclonable Function)**|Empreinte matérielle unique d'un appareil|

### **Les 3 fonctions du TPM**

- **Remote Attestation** → vérifier à distance l'état matériel et logiciel.
    
- **Binding** → chiffrer des données à l'aide d'une clé liée au TPM.
    
- **Sealing** → permettre le déchiffrement uniquement si l'état du système respecte certaines conditions.
    

**EXAM :**

`TPM = Individual System Security`

`HSM = Hardware Cryptographic Key Protection`

`KMS = Centralized Key Management`

`Secure Enclave = Isolated Secure Hardware`

## **4. Antivirus & Antimalware**

|Méthode|Fonction|
|---|---|
|**Signature-Based**|Détecte les malwares connus grâce à leur signature|
|**Heuristic-Based**|Détecte les comportements suspects|
|**AI / Machine Learning**|Analyse les données pour identifier des menaces|
|**Sandboxing**|Exécute un programme suspect dans un environnement isolé|

**Polymorphic Malware** → modifie sa signature pour échapper à la détection.

### **Allow List vs Deny List**

|Allow List|Deny List / Block List|
|---|---|
|Autorise uniquement les logiciels approuvés|Bloque les logiciels interdits|
|Default Deny|Default Allow|
|Plus restrictive|Plus flexible|

## **5. EDR / XDR / DLP**

|Technologie|Fonction|
|---|---|
|**EDR (Endpoint Detection and Response)**|Détection, surveillance, investigation et réponse sur les endpoints|
|**XDR (Extended Detection and Response)**|Étend la détection aux endpoints, réseaux, cloud, e-mails et autres services|
|**DLP (Data Loss Prevention)**|Empêche les fuites de données accidentelles ou intentionnelles|

### **EDR vs XDR**

**EDR** → Endpoint-focused.

**XDR** → Entire technology environment.

Les deux peuvent analyser les **IoCs (Indicators of Compromise)** et les comportements anormaux.

### **DLP**

Fonctions principales : Data Classification, Labeling, Policy Enforcement, Monitoring et Reporting.

Exemple : empêcher l'envoi d'un document confidentiel vers une adresse e-mail externe.

⚠️ Le DLP ne garantit pas l'absence totale de fuite de données.

## **6. Host-Based Network Defenses**

|Technologie|Fonction|
|---|---|
|**Host-Based Firewall**|Autorise ou bloque le trafic réseau d'un appareil|
|**HIDS (Host Intrusion Detection System)**|Détecte et alerte|
|**HIPS (Host Intrusion Prevention System)**|Détecte et bloque les activités malveillantes|

**HIDS = Detection**

**HIPS = Prevention**

⚠️ Un HIPS mal configuré peut bloquer du trafic légitime et provoquer une interruption de service.

Contrairement aux protections réseau classiques, les protections host-based peuvent également protéger les communications entre appareils situés sur un même segment réseau.

## **7. Hardening**

**Hardening = renforcer la sécurité d'un système en réduisant son Attack Surface.**

Techniques à connaître :

- **Encryption** → chiffrer les données.
    
- **Endpoint Protection** → antivirus, EDR, HIPS.
    
- **Host-Based Firewall** → filtrer le trafic.
    
- **Disable Ports / Protocols** → désactiver les services inutiles.
    
- **Change Default Passwords** → modifier les mots de passe par défaut.
    
- **Remove Unnecessary Software** → supprimer les logiciels inutiles.
    
- **Patching** → corriger les vulnérabilités.
    
- **Network Segmentation** → isoler les appareils avec des VLANs.
    

⚠️ Désactiver un service inutile est préférable à simplement bloquer son port.

### **Common Ports**

|Port|Protocole|
|---|---|
|**22**|SSH|
|**53**|DNS|
|**80**|HTTP|
|**137–139**|NetBIOS|
|**389**|LDAP|
|**443**|HTTPS|
|**3389**|RDP|

## **8. Windows & Linux Hardening**

|Technologie|Fonction|
|---|---|
|**Group Policy**|Gestion des paramètres de sécurité Windows|
|**GPO (Group Policy Object)**|Ensemble de règles de configuration Windows|
|**SELinux (Security-Enhanced Linux)**|Module de sécurité Linux utilisant le MAC|
|**AppArmor**|Autre mécanisme de contrôle d'accès obligatoire sous Linux|
|**CIS Benchmarks**|Recommandations de configuration sécurisée|
|**Microsoft SCT**|Comparer et appliquer les baselines Microsoft|

### **Windows Registry**

Le registre Windows peut être utilisé par des malwares, notamment pour maintenir leur persistance.

Protection : restreindre les permissions, l'accès distant et l'utilisation de `regedit`.

### **SELinux**

**SELinux = Mandatory Access Control (MAC) + Least Privilege.**

Applique des politiques de sécurité aux utilisateurs, fichiers, services et ressources réseau.

**EXAM :**

`Windows = Group Policy / GPO`

`Linux = SELinux / MAC`

`CIS Benchmarks = Security Hardening Standards`

## **9. Secure Baselines & Patching**

**Security Baseline = configuration de sécurité standardisée.**

### **Trois étapes**

|Étape|Fonction|
|---|---|
|**Establish**|Définir la configuration sécurisée|
|**Deploy**|Appliquer la configuration|
|**Maintain**|Surveiller, maintenir et corriger les écarts|

**Configuration Enforcement** → maintenir automatiquement les paramètres conformes à la baseline.

### **Patch Management**

→ gérer, tester, déployer et surveiller les mises à jour.

⚠️ Un patch peut introduire de nouveaux problèmes. Il faut équilibrer le risque lié à son installation et celui de laisser une vulnérabilité non corrigée.

## **10. Disk Encryption**

|Technologie|Fonction|
|---|---|
|**FDE (Full-Disk Encryption)**|Chiffre le disque entier|
|**Volume Encryption**|Chiffre un volume spécifique|
|**File / Folder Encryption**|Chiffre certains fichiers ou dossiers|
|**SED (Self-Encrypting Drive)**|Chiffrement intégré au matériel du disque|
|**Transparent Encryption**|Chiffrement et déchiffrement automatiques pendant l'utilisation|

⚠️ Deux limites importantes :

- Si le disque est déjà déverrouillé, les données peuvent être accessibles.
    
- Si la clé est perdue, les données peuvent devenir irrécupérables.
    

**FDE protège principalement les Data at Rest.**

## **11. Embedded Systems & RTOS**

**Embedded System = système informatique intégré dans un autre appareil.**

Exemples : imprimantes, voitures, équipements médicaux, caméras, compteurs intelligents, téléphones VoIP.

### **RTOS (Real-Time Operating System)**

→ système d'exploitation conçu pour répondre dans des délais prévisibles.

Utilisé notamment dans les systèmes industriels.

### **Security Constraints**

|Limitation|Conséquence|
|---|---|
|Limited CPU / RAM|Difficulté à utiliser des outils de sécurité|
|Limited Storage|Peu de place pour les logiciels|
|Limited Connectivity|Difficulté à surveiller et appliquer les patches|
|Long Lifespan|Technologies anciennes et vulnérables|
|High Replacement Cost|Remplacement difficile|
|Weak Authentication|Accès insuffisamment protégé|

**Implied Trust** → supposer qu'une personne ayant physiquement accès à l'appareil est autorisée à l'utiliser.

**Protection principale :** isolation, segmentation et contrôles compensatoires.

## **12. ICS / SCADA**

|Technologie|Fonction|
|---|---|
|**ICS (Industrial Control Systems)**|Contrôle et automatisation des systèmes industriels|
|**SCADA (Supervisory Control and Data Acquisition)**|Supervision, collecte de données et contrôle des processus industriels|
|**PLC (Programmable Logic Controller)**|Contrôle programmable des machines|
|**RTU (Remote Terminal/Telemetry Unit)**|Collecte et transmission de données ou contrôle à distance|
|**HVAC**|Chauffage, ventilation et climatisation|

```
Sensors / Industrial Machines
           ↕
        PLC / RTU
           ↕
          SCADA
           ↕
         Operator
```

Exemples : centrales électriques, usines, distribution d'eau.

⚠️ Les systèmes industriels sont souvent difficiles à patcher et n'ont pas toujours été conçus avec la sécurité en tête.

Les protections doivent préserver leur **Availability, Safety et Operational Functionality**.

**EXAM :**

`ICS = Industrial Automation`

`SCADA = Supervisory Monitoring and Control`

`PLC = Controls Machines`

`RTU = Remote Data Collection`

`RTOS = Predictable Response Time`

## **13. IoT (Internet of Things)**

**IoT = appareils connectés au réseau réalisant des tâches spécifiques.**

### **Risques principaux**

|Risque|Exemple|
|---|---|
|**Weak Authentication**|Identifiants faibles|
|**Default Credentials**|Mots de passe par défaut|
|**Lack of Encryption**|Communications non chiffrées|
|**Short Support Lifespan**|Absence de mises à jour|
|**Privacy Issues**|Collecte et divulgation de données|
|**Exposed Services**|Services réseau vulnérables|

### **Communication Protocols**

|Technologie|Fonction|
|---|---|
|**Zigbee**|Communication sans fil à faible consommation|
|**Z-Wave**|Communication sans fil pour objets connectés|
|**LTE / 5G**|Connectivité via réseau cellulaire|
|**CAN Bus**|Communication entre composants d'un véhicule|

**Protection :** VLAN dédié, segmentation, chiffrement, changement des identifiants par défaut et mises à jour disponibles.

## **14. Asset Management**

**Asset Management = gérer les actifs matériels, logiciels et données durant tout leur cycle de vie.**

|Étape|Fonction|
|---|---|
|**Acquisition / Procurement**|Acquisition et évaluation de la sécurité|
|**Assignment**|Attribution à un utilisateur ou responsable|
|**Ownership**|Identifier le propriétaire responsable|
|**Classification**|Déterminer la sensibilité de l'actif|
|**Inventory**|Maintenir une liste des actifs|
|**Enumeration**|Identifier les actifs, notamment par des scans|
|**Asset Tracking**|Suivre les actifs durant leur utilisation|
|**Decommissioning**|Retirer définitivement un actif du service|

```
Acquisition
     ↓
Assignment / Classification
     ↓
Inventory / Monitoring
     ↓
Decommissioning / Disposal
```

## **15. Data Sanitization & Destruction**

**Sanitization = rendre les anciennes données irrécupérables avant la réutilisation ou la destruction d'un support.**

|Méthode|Fonction|
|---|---|
|**Wiping / Overwriting**|Écraser les données|
|**Degaussing**|Effacer les supports magnétiques par champ électromagnétique|
|**Secure Erase**|Effacement sécurisé intégré au disque|
|**Cryptographic Erasure**|Détruire les clés de chiffrement|
|**Shredding**|Broyer physiquement le support|
|**Pulverizing**|Réduire le support en fragments|
|**Incineration**|Détruire par combustion|

### **HDD vs SSD**

**HDD** → Overwriting / Degaussing / Destruction.

**SSD** → Secure Erase / Cryptographic Erasure / Destruction.

⚠️ Le **Wear Leveling** des SSD peut laisser des données dans des zones inaccessibles aux outils d'écrasement classiques.

**Data Remanence** → données résiduelles encore présentes après un effacement.

**Certificate of Destruction** → preuve que le support a été correctement détruit.

### **Data Retention**

**Retention = conserver les données pendant une durée définie.**

Raisons : obligations légales, conformité, audit, besoins professionnels.

**Legal Hold** → obligation de conserver des données liées à une procédure judiciaire.

⚠️ Conserver des données inutilement augmente également les risques de fuite.

# **EXAM : ASSOCIATIONS À CONNAÎTRE**

|Situation|Réponse|
|---|---|
|Malware survivant à une réinstallation de l'OS|**Firmware Malware**|
|Matériel qui n'est plus supporté|**Legacy / EOS**|
|Vérifier les signatures au démarrage|**Secure Boot**|
|Enregistrer les hashes du démarrage|**Measured Boot**|
|Puce cryptographique d'un ordinateur|**TPM**|
|Déchiffrement conditionné à l'état du système|**Sealing**|
|Gestion matérielle sécurisée des clés|**HSM**|
|Gestion centralisée des clés|**KMS**|
|Composant cryptographique isolé|**Secure Enclave**|
|Détection par empreinte connue|**Signature-Based**|
|Détection par comportement|**Heuristic-Based**|
|Exécuter un malware dans un environnement isolé|**Sandboxing**|
|Autoriser uniquement les logiciels approuvés|**Allow List**|
|Détection et réponse sur les endpoints|**EDR**|
|Détection étendue au cloud, réseau, e-mail|**XDR**|
|Empêcher les fuites de données|**DLP**|
|Détecter sans bloquer|**HIDS**|
|Détecter et bloquer|**HIPS**|
|Réduire l'Attack Surface|**Hardening**|
|Configuration centralisée Windows|**GPO**|
|Mandatory Access Control sous Linux|**SELinux**|
|Standards de configuration sécurisée|**CIS Benchmarks**|
|Establish / Deploy / Maintain|**Secure Baseline**|
|Chiffrement matériel du disque|**SED**|
|Contrôle industriel|**ICS**|
|Supervision industrielle|**SCADA**|
|Contrôle des machines|**PLC**|
|OS à temps de réponse prévisible|**RTOS**|
|Identifier les actifs par scan|**Enumeration**|
|Retirer un équipement du service|**Decommissioning**|
|Effacement par champ magnétique|**Degaussing**|
|Données résiduelles|**Data Remanence**|
|Destruction de la clé de chiffrement|**Cryptographic Erasure**|
|Preuve de destruction|**Certificate of Destruction**|
|Conservation pour procédure judiciaire|**Legal Hold**|

**Priorité Security+ :** TPM/HSM/KMS, Secure Boot vs Measured Boot, EDR/XDR/DLP, HIDS/HIPS, Hardening, Secure Baselines, GPO/SELinux, ICS/SCADA/RTOS, Asset Management et Data Sanitization.
