# **Chapter 9 : Resilience and Physical Security**

## **1. Resilience & High Availability**

**Resilience** → capacité à résister aux pannes et à récupérer.

**Availability** → maintenir les systèmes accessibles.

**Redundancy** → utiliser plusieurs composants pour éviter une panne totale.

**SPOF (Single Point of Failure)** → un seul composant dont la panne peut arrêter tout le système.

|Concept|À retenir|
|---|---|
|**Load Balancing**|Répartir le trafic entre plusieurs serveurs|
|**Clustering**|Plusieurs serveurs fonctionnent ensemble|
|**Multipath**|Plusieurs chemins réseau|
|**Geographic Dispersion**|Datacenters dans plusieurs lieux|
|**Platform Diversity**|Différentes technologies ou fournisseurs|
|**Multi-Cloud**|Plusieurs fournisseurs cloud|
|**Continuity of Operations**|Maintenir les activités malgré un incident|

⚠️ Le livre cite une distance indicative de **90 miles** entre datacenters pour réduire les risques de catastrophe commune.

## **2. Scalability**

|Type|Fonction|
|---|---|
|**Vertical Scaling**|Ajouter CPU / RAM à un serveur|
|**Horizontal Scaling**|Ajouter davantage de serveurs|

**Vertical = Bigger**

**Horizontal = More**

Les architectures doivent également prendre en compte : Availability, Cost, Responsiveness, Ease of Deployment, Ease of Recovery, Patch Availability, Power et Compute.

**Risk Transference** → transférer une partie du risque par assurance ou contrat.

**Inability to Patch** → impossibilité de mettre à jour sans interruption.

## **3. RAID (Storage Resilience)**

|RAID|Fonction|Tolérance aux pannes|
|---|---|---|
|**RAID 0**|Striping|❌ Aucune|
|**RAID 1**|Mirroring|✅ Copie des données|
|**RAID 5**|Striping + Parity|✅ 1 disque|
|**RAID 10**|Mirroring + Striping|✅ Selon les disques défaillants|

### **À retenir**

**RAID 0** → performance, aucune protection.

**RAID 1** → données dupliquées.

**RAID 5** → minimum 3 disques, tolère 1 panne.

**RAID 10** → minimum 4 disques, performance + redondance.

⚠️ **RAID ≠ Backup.**

## **4. Backup Types**

|Backup|Sauvegarde|Restauration|
|---|---|---|
|**Full**|Toutes les données|Full uniquement|
|**Incremental**|Changements depuis la dernière sauvegarde|Full + tous les incrémentaux nécessaires|
|**Differential**|Changements depuis la dernière Full|Full + dernière Differential|

**Incremental** → sauvegarde rapide, restauration plus longue.

**Differential** → sauvegarde plus volumineuse, restauration plus rapide.

### **Recovery Objectives**

**RPO (Recovery Point Objective)** → quantité maximale de données qu'on accepte de perdre, exprimée en temps.

**RTO (Recovery Time Objective)** → durée maximale acceptable pour restaurer le service.

**RPO = Data Loss**

**RTO = Downtime**

## **5. Data Protection**

|Technologie|Fonction|
|---|---|
|**Snapshot**|État d'un système à un instant précis|
|**Image**|Copie complète d'un système|
|**Replication**|Copie des données vers un autre système|
|**Journaling**|Journal des modifications permettant une restauration|

**Synchronous Replication** → copie en temps réel.

**Asynchronous Replication** → copie avec décalage.

**Journaling** → rejouer les modifications pour récupérer un état antérieur.

⚠️ Snapshot et réplication ne remplacent pas systématiquement les backups indépendants.

### **Backup Storage**

|Type|Fonction|
|---|---|
|**Onsite**|Sauvegarde sur le site principal|
|**Offsite**|Sauvegarde dans un autre lieu|
|**Online**|Immédiatement accessible|
|**Offline**|Déconnectée, protège notamment contre certains ransomwares|
|**Nearline**|Accessible après un délai de récupération|

Supports : Tape, HDD/SSD, NAS/SAN, Cloud, Optical, Flash.

**Encryption at Rest + In Transit** → protéger les sauvegardes.

⚠️ Conserver les clés de chiffrement : sans elles, la restauration peut devenir impossible.

## **6. Disaster Recovery Sites**

|Site|État|Coût|Récupération|
|---|---|---|---|
|**Hot Site**|Équipements et données prêts|Élevé|Très rapide|
|**Warm Site**|Équipements présents, données à restaurer|Moyen|Intermédiaire|
|**Cold Site**|Local, électricité, réseau éventuel|Faible|Lente|

**EXAM :**

`Hot = Ready`

`Warm = Partially Ready`

`Cold = Empty Infrastructure`

### **Restoration Order**

Restaurer les systèmes selon leurs **dépendances et leur criticité**.

Exemple du livre :

1. Network + Bastion Host
    
2. Firewalls / IPS
    
3. Storage + Databases
    
4. Critical Servers
    
5. Logging / Monitoring
    
6. Other Services
    

### **Capacity Planning**

Prévoir suffisamment de :

- **People** → personnel compétent
    
- **Technology** → capacités techniques
    
- **Infrastructure** → réseau, stockage, équipements
    

## **7. Recovery & Testing**

### **Recovery Controls**

**Nonpersistence** → système recréé ou réinitialisé à un état connu.

**Last-Known Good Configuration** → revenir à la dernière configuration fonctionnelle.

**Live Boot Media** → démarrer un OS fiable depuis un USB/DVD pour réparer un système.

### **Recovery Testing**

|Test|Fonction|
|---|---|
|**Tabletop**|Discussion théorique d'un scénario|
|**Simulation**|Exercice simulant un incident|
|**Parallel Processing**|Tester le site secondaire en parallèle|
|**Failover**|Basculer réellement sur le système secondaire|

**Risque de perturbation croissant :**

Tabletop → Simulation → Parallel → Failover.

## **8. Power Protection**

|Technologie|Fonction|
|---|---|
|**UPS**|Alimentation immédiate et temporaire|
|**Generator**|Électricité pendant une coupure prolongée|
|**Dual Power Supply**|Deux alimentations pour un serveur|
|**PDU**|Distribution électrique aux équipements|

**UPS = Short-Term**

**Generator = Long-Term**

## **9. Physical Security Controls**

|Contrôle|Fonction|
|---|---|
|**Fencing**|Barrière contre les intrusions|
|**Bollards**|Empêcher l'accès des véhicules|
|**Lighting**|Dissuader et faciliter la surveillance|
|**Security Guards**|Surveillance humaine et intervention|
|**Access Badges**|Contrôler les entrées|
|**Mantrap / Vestibule**|Deux portes contrôlées pour limiter les entrées non autorisées|
|**CCTV**|Vidéosurveillance|
|**Locks**|Restreindre les accès physiques|
|**Visitor Logs**|Enregistrer les visiteurs|

### **Mantrap**

```
Door 1 → Controlled Area → Door 2
```

→ limite le **piggybacking / tailgating** (entrée en suivant une personne autorisée).

### **Security Cameras**

**PTZ** → Pan / Tilt / Zoom.

**Motion Detection** → détecte les mouvements.

**Object Detection** → détecte certains objets ou leurs déplacements.

## **10. Physical Sensors**

|Sensor|Détecte|
|---|---|
|**Infrared**|Chaleur / variations infrarouges|
|**Pressure**|Pression, passage ou déplacement|
|**Microwave**|Mouvement par variations des ondes|
|**Ultrasonic**|Mouvement / proximité via ultrasons|
|**Temperature**|Changements de température|
|**Moisture**|Humidité / fuites d'eau|
|**Noise**|Bruits|

**Microwave** → souvent plus sensible que l'infrarouge, mais davantage de fausses alertes possibles.

### **Fire Suppression**

|Type|Fonction|
|---|---|
|**Wet Sprinkler**|Tuyaux toujours remplis d'eau|
|**Dry Sprinkler**|Eau introduite lors du déclenchement|
|**Pre-Action**|Détection préalable avant remplissage|
|**Deluge**|Tous les diffuseurs ouverts, arrosage de la zone|
|**Gas / Chemical**|Agents extincteurs, notamment pour certains datacenters|

## **11. Physical Attacks**

|Attaque|Description|
|---|---|
|**Physical Brute Force**|Forcer porte, serrure ou barrière|
|**RFID Cloning**|Copier un badge RFID|
|**Environmental Attack**|Saboter chauffage, climatisation ou sprinklers|
|**Social Engineering**|Manipuler gardes ou employés pour entrer|

Les drones peuvent également servir à surveiller un site ou à perturber des équipements.

# **EXAM : ASSOCIATIONS À CONNAÎTRE**

|Situation|Réponse|
|---|---|
|Répartir le trafic|**Load Balancing**|
|Serveurs travaillant ensemble|**Clustering**|
|Augmenter CPU / RAM|**Vertical Scaling**|
|Ajouter des serveurs|**Horizontal Scaling**|
|Plusieurs chemins réseau|**Multipath**|
|Plusieurs fournisseurs cloud|**Multi-Cloud**|
|Plusieurs lieux géographiques|**Geographic Dispersion**|
|Disques sans redondance|**RAID 0**|
|Données dupliquées|**RAID 1**|
|Striping + Parity|**RAID 5**|
|Mirroring + Striping|**RAID 10**|
|Changements depuis dernière backup|**Incremental**|
|Changements depuis dernière Full|**Differential**|
|Perte de données acceptable|**RPO**|
|Temps de récupération acceptable|**RTO**|
|État d'un système à un instant T|**Snapshot**|
|Copie continue des données|**Replication**|
|Journal des modifications|**Journaling**|
|Site prêt immédiatement|**Hot Site**|
|Site partiellement préparé|**Warm Site**|
|Site sans systèmes installés|**Cold Site**|
|Test par discussion|**Tabletop**|
|Test par basculement réel|**Failover**|
|Alimentation courte durée|**UPS**|
|Alimentation longue durée|**Generator**|
|Bloquer les véhicules|**Bollards**|
|Deux portes sécurisées|**Mantrap**|
|Copier un badge|**RFID Cloning**|
|Détection de chaleur|**Infrared Sensor**|
|Détection de pression|**Pressure Sensor**|


