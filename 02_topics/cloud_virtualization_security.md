# **Chapter 10 : Cloud and Virtualization Security**

## **1. Cloud Computing**

**Cloud Computing = utiliser des ressources informatiques accessibles via Internet.**

Exemples : AWS, Microsoft Azure, Google Cloud.

### **Caractéristiques principales**

|Concept|À retenir|
|---|---|
|**On-Demand Self-Service**|Ressources disponibles à la demande|
|**Scalability**|Augmenter les capacités|
|**Elasticity**|Ajouter ou retirer automatiquement des ressources|
|**Measured Service**|Paiement selon l'utilisation|
|**Multitenancy**|Plusieurs clients partagent une infrastructure|
|**Agility**|Déploiement rapide des ressources|

### **Scalability**

**Vertical Scaling** → augmenter CPU / RAM d'un serveur.

**Horizontal Scaling** → ajouter plusieurs serveurs.

**Elasticity** → augmenter ou diminuer automatiquement les ressources selon les besoins.

**EXAM :**

`Scalability = Ability to Grow`

`Elasticity = Scale Up and Down`

`Multitenancy = Shared Infrastructure`

## **2. Cloud Service Models**

Les trois modèles les plus importants :

|Modèle|Fournit|Exemple|
|---|---|---|
|**IaaS**|Infrastructure virtuelle|AWS EC2|
|**PaaS**|Plateforme pour développer des applications|Environnement de développement cloud|
|**SaaS**|Application prête à utiliser|Gmail|

### **IaaS (Infrastructure as a Service)**

→ serveurs, stockage et réseau virtualisés.

Le client gère notamment l'OS, les applications et les données.

### **PaaS (Platform as a Service)**

→ plateforme permettant de développer et exécuter des applications.

Le fournisseur gère l'infrastructure et l'OS.

### **SaaS (Software as a Service)**

→ application entièrement gérée par le fournisseur.

Le client gère principalement ses données, ses utilisateurs et les contrôles d'accès disponibles.

### **FaaS (Function as a Service)**

→ exécuter des fonctions de code à la demande ou en réponse à des événements.

Exemple : AWS Lambda.

**Serverless** → le fournisseur gère les serveurs ; ils existent toujours, mais le client ne les administre pas directement.

**EXAM :**

`IaaS = Infrastructure`

`PaaS = Development Platform`

`SaaS = Ready-to-Use Software`

`FaaS = Execute Functions`

`Serverless = No Server Management`

## **3. Cloud Deployment Models**

|Modèle|Fonction|
|---|---|
|**Public Cloud**|Infrastructure partagée entre plusieurs clients|
|**Private Cloud**|Infrastructure réservée à une seule organisation|
|**Community Cloud**|Infrastructure partagée entre organisations ayant des besoins communs|
|**Hybrid Cloud**|Combinaison intégrée de plusieurs modèles cloud|

### **Hybrid Cloud**

Exemple :

**Private Cloud + Public Cloud**

→ les environnements fonctionnent ensemble.

**Cloud Bursting** → utiliser temporairement le cloud public lorsque le cloud privé manque de capacité.

### **Centralized vs Decentralized**

**Centralized** → ressources regroupées dans un environnement central.

**Decentralized** → ressources réparties entre plusieurs systèmes ou fournisseurs.

→ réduit certains **Single Points of Failure (SPOF)**.

**EXAM :**

`Public = Shared`

`Private = Dedicated`

`Community = Shared by Specific Organizations`

`Hybrid = Combined Cloud Environments`

## **4. Shared Responsibility Model**

**Shared Responsibility = la sécurité est partagée entre le fournisseur cloud et le client.**

|Élément|IaaS|PaaS|SaaS|
|---|---|---|---|
|Datacenter / Hardware|Provider|Provider|Provider|
|Operating System|Customer|Provider|Provider|
|Application|Customer|Shared|Provider|
|Data / Access Configuration|Customer|Customer|Customer|

### **À retenir**

**IaaS** → le client possède le plus de responsabilités.

**PaaS** → responsabilités intermédiaires.

**SaaS** → le fournisseur gère la majorité de l'environnement.

⚠️ Même avec SaaS, le client reste responsable de l'utilisation de ses données et de la configuration des accès.

**EXAM :**

`IaaS = Customer Secures OS`

`PaaS = Provider Secures OS`

`SaaS = Provider Secures Application`

## **5. Virtualization**

**Virtualization = exécuter plusieurs systèmes virtuels sur une même machine physique.**

### **Hypervisor**

Logiciel permettant de créer, exécuter et isoler des **Virtual Machines (VMs)**.

|Type|Fonction|
|---|---|
|**Type I (Bare Metal)**|Hyperviseur directement sur le matériel|
|**Type II (Hosted)**|Hyperviseur exécuté sur un OS existant|

### **Type I**

```
Hardware
   ↓
Hypervisor
   ↓
Virtual Machines
```

→ utilisé principalement dans les datacenters.

### **Type II**

```
Hardware
   ↓
Host Operating System
   ↓
Hypervisor
   ↓
Virtual Machines
```

→ souvent utilisé sur les ordinateurs personnels.

**EXAM :**

`Type I = Bare Metal`

`Type II = Hosted Hypervisor`

`Hypervisor = VM Isolation`

## **6. Containers vs Virtual Machines**

|Virtual Machine|Container|
|---|---|
|Possède son propre OS|Partage le noyau de l'OS hôte|
|Plus lourd|Plus léger|
|Virtualisation du système|Virtualisation au niveau de l'application|
|Isolation par hyperviseur|Isolation par mécanismes du système hôte|

### **Containerization**

→ regroupe une application et ses dépendances pour faciliter son exécution.

Exemple : **Docker**.

### **Container Security**

- isoler les containers
    
- utiliser des OS hôtes minimaux
    
- séparer les containers selon leur niveau de risque
    
- analyser leurs vulnérabilités
    

**EXAM :**

`VM = Full Operating System`

`Container = Application-Level Virtualization`

`Docker = Containerization`

## **7. Cloud Storage**

Deux types importants :

|Type|Fonction|Exemple|
|---|---|---|
|**Block Storage**|Stockage utilisé comme disque virtuel|AWS EBS|
|**Object Storage**|Fichiers stockés comme objets dans des buckets|AWS S3|

### **Block Storage**

→ capacité généralement allouée à l'avance.

### **Object Storage**

→ stockage d'objets accessibles via API ou web, généralement facturé selon l'utilisation.

### **Cloud Storage Security**

Trois protections principales :

1. **Permissions** → éviter les accès non autorisés.
    
2. **Encryption** → protéger les données.
    
3. **Replication / High Availability** → préserver leur disponibilité.
    

⚠️ Une mauvaise configuration des permissions d'un bucket peut exposer des fichiers sensibles sur Internet.

**EXAM :**

`EBS = Block Storage`

`S3 = Object Storage`

`Bucket = Object Storage Container`

## **8. Cloud Networking**

### **Security Groups**

**Security Groups = règles de pare-feu appliquées aux ressources cloud.**

→ contrôlent le trafic réseau autorisé.

### **VPC (Virtual Private Cloud)**

**VPC = réseau virtuel isolé dans le cloud.**

Permet de créer :

- **Public Subnets** → sous-réseaux pouvant être accessibles depuis Internet.
    
- **Private Subnets** → sous-réseaux sans accès entrant direct depuis Internet.
    

### **Autres technologies**

|Technologie|Fonction|
|---|---|
|**VPC**|Réseau virtuel isolé|
|**Security Group**|Firewall rules|
|**SDN**|Software-Defined Networking|
|**SDV**|Software-Defined Visibility|
|**VPC Endpoint**|Connexion privée à des services ou réseaux cloud|
|**Transit Gateway**|Interconnexion de réseaux cloud et hybrides|

**EXAM :**

`VPC = Network Segmentation`

`Security Group = Cloud Firewall`

`SDN = Software-Defined Networking`

## **9. DevOps & Infrastructure as Code**

### **DevOps**

**DevOps = Development + Operations**

→ développeurs et équipes d'exploitation travaillent ensemble.

Objectifs :

- automatiser les déploiements
    
- accélérer les mises à jour
    
- améliorer la collaboration
    

### **IaC (Infrastructure as Code)**

**IaC = créer et gérer l'infrastructure à l'aide de code.**

Exemple :

Créer automatiquement des serveurs, réseaux et ressources cloud.

Technologies citées :

- AWS CloudFormation
    
- JSON
    
- YAML
    
- Cloud APIs
    

### **Microservices**

**Microservices = application divisée en petits services indépendants.**

Ils communiquent généralement via des APIs.

**EXAM :**

`DevOps = Development + Operations`

`IaC = Infrastructure Managed by Code`

`API = Communication Between Services`

`Microservices = Small Independent Services`

## **10. Edge vs Fog Computing**

|Edge Computing|Fog Computing|
|---|---|
|Traitement directement sur l'appareil ou capteur|Traitement sur une passerelle proche des capteurs|
|Réduit les transmissions vers le cloud|Regroupe et prétraite les données localement|

Utilisés notamment avec les objets connectés (**IoT**).

**EXAM :**

`Edge = Processing on Device`

`Fog = Processing on Local Gateway`

## **11. Cloud Security Vulnerabilities**

|Vulnérabilité|Description|
|---|---|
|**VM Escape**|Une VM contourne son isolation et accède à d'autres ressources|
|**VM Sprawl**|Accumulation de VMs oubliées ou inutilisées|
|**Resource Reuse**|Données d'un ancien client potentiellement accessibles après réattribution du matériel|
|**Misconfiguration**|Mauvaise configuration des ressources ou permissions|
|**Availability Issues**|Interruption des services cloud|

### **VM Escape**

```
Compromised VM
      ↓
Hypervisor Isolation Bypass
      ↓
Access to Other Resources
```

### **VM Sprawl**

→ machines virtuelles oubliées.

Risques :

- coûts inutiles
    
- vulnérabilités non corrigées
    
- ressources difficiles à surveiller
    

### **Resource Reuse**

→ le fournisseur réattribue du matériel sans effacer correctement les anciennes données.

⚠️ **High Availability n'est pas automatiquement garantie dans le cloud.** Il faut parfois la configurer ou payer des services supplémentaires.

**EXAM :**

`VM Escape = Break VM Isolation`

`VM Sprawl = Too Many Unmanaged VMs`

`Resource Reuse = Residual Data Exposure`

## **12. Data Sovereignty**

**Data Sovereignty = les données sont soumises aux lois des juridictions où elles sont collectées, stockées ou traitées.**

Exemple :

Des données stockées dans un datacenter situé dans un autre pays peuvent être soumises à ses exigences légales.

### **Protections**

- choisir les régions de stockage
    
- vérifier les obligations légales
    
- utiliser le chiffrement
    
- garder le contrôle des clés lorsque nécessaire
    

**EXAM :**

`Data Sovereignty = Data Subject to Local Laws`

## **13. Cloud Security Controls**

### **CASB (Cloud Access Security Broker)**

**CASB = outil intermédiaire permettant de surveiller et appliquer des politiques de sécurité sur les services cloud.**

|Type|Fonction|
|---|---|
|**Inline CASB**|Analyse les requêtes et peut les bloquer avant leur arrivée au service|
|**API-Based CASB**|Surveille via API et détecte ou corrige les violations après leur occurrence|

### **HSM (Hardware Security Module)**

**HSM = équipement spécialisé pour protéger les clés cryptographiques et effectuer des opérations cryptographiques.**

→ permet de gérer les clés sans les exposer directement aux utilisateurs.

### **Resource Policies**

→ règles limitant les actions possibles sur les ressources cloud.

Exemples :

- interdire certaines régions
    
- limiter la taille des serveurs
    
- empêcher certaines actions
    

### **WAF vs SWG**

|Technologie|Fonction|
|---|---|
|**WAF**|Protège les applications web et inspecte les requêtes|
|**SWG**|Filtre et contrôle les requêtes web des utilisateurs|

**EXAM :**

`CASB = Cloud Security Policy Enforcement`

`Inline CASB = Can Block Requests`

`API CASB = Monitor / Remediate Afterward`

`HSM = Secure Cryptographic Keys`

`WAF = Protect Web Applications`

`SWG = Filter User Web Traffic`

## **14. Cloud Governance & Roles**

### **Cloud Roles**

|Rôle|Fonction|
|---|---|
|**Cloud Provider**|Fournit les services cloud|
|**Cloud Consumer**|Utilise les services|
|**Cloud Broker / Partner**|Facilite l'intégration des services|
|**Cloud Auditor**|Audite les services cloud|
|**Cloud Carrier**|Fournit la connectivité|

### **MSP vs MSSP**

**MSP (Managed Service Provider)** → gestion informatique externalisée.

**MSSP (Managed Security Service Provider)** → gestion de la cybersécurité externalisée.

### **Governance**

→ sélectionner, surveiller et auditer les fournisseurs.

Standards et organismes cités :

- **NIST SP 500-292** → Cloud Reference Architecture
    
- **CSA** → Cloud Security Alliance
    
- **CCM** → Cloud Controls Matrix
    

**EXAM :**

`MSP = Managed IT Services`

`MSSP = Managed Security Services`

`CSA CCM = Cloud Security Controls`

# **EXAM : ASSOCIATIONS À CONNAÎTRE**

|Situation|Réponse|
|---|---|
|Infrastructure virtuelle|**IaaS**|
|Plateforme de développement|**PaaS**|
|Application prête à utiliser|**SaaS**|
|Exécution de fonctions|**FaaS**|
|Sans gestion directe des serveurs|**Serverless**|
|Plusieurs clients partagent le matériel|**Multitenancy**|
|Ressources ajustées automatiquement|**Elasticity**|
|Cloud réservé à une entreprise|**Private Cloud**|
|Cloud partagé entre clients|**Public Cloud**|
|Plusieurs clouds intégrés|**Hybrid Cloud**|
|Responsabilités client / fournisseur|**Shared Responsibility**|
|Hyperviseur sur matériel|**Type I**|
|Hyperviseur sur OS|**Type II**|
|Virtualisation d'application|**Containers**|
|Disque virtuel|**Block Storage / EBS**|
|Fichiers dans des buckets|**Object Storage / S3**|
|Réseau cloud isolé|**VPC**|
|Pare-feu cloud|**Security Group**|
|Infrastructure créée par code|**IaC**|
|Application divisée en services|**Microservices**|
|Traitement sur appareil IoT|**Edge Computing**|
|Traitement sur passerelle IoT|**Fog Computing**|
|VM contourne son isolation|**VM Escape**|
|Accumulation de VMs|**VM Sprawl**|
|Données résiduelles après réutilisation|**Resource Reuse**|
|Lois applicables aux données|**Data Sovereignty**|
|Sécurité entre utilisateurs et cloud|**CASB**|
|CASB capable de bloquer avant envoi|**Inline CASB**|
|CASB surveillant via API|**API-Based CASB**|
|Protection des clés cryptographiques|**HSM**|
|Sécurité externalisée|**MSSP**|
|Matrice de contrôles cloud|**CSA CCM**|

**Priorité Security+ :** maîtrise surtout **IaaS / PaaS / SaaS**, **Shared Responsibility**, **Public / Private / Hybrid Cloud**, **Type I / Type II**, **VM Escape**, **Resource Reuse**, **VPC / Security Groups**, **IaC**, **Data Sovereignty** et **CASB**.

