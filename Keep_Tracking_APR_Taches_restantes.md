# Keep Tracking — Suite de l’analyse préliminaire des risques

J’ai repris les points encore ouverts dans l’issue n° 2 pour voir ce qu’il reste à vérifier sur Keep Tracking. Par exemple, le risque lié au gonflement de la batterie figure déjà dans l’APR. La question qui reste ouverte, c’est de savoir si le boîtier laisse assez de place à la cellule retenue. Les cotations viennent du classeur APR v1.0. Pour les risques radio, le détail figure dans le rapport de la tâche 5.

## Tâches 1 à 4 — Ce qu’il reste à vérifier

J’ai déjà un tableau Excel qui relie chaque risque à une mesure proposée. Pour le boîtier, je vérifierai notamment deux choses sur le montage réel. La cellule doit avoir l’espace prévu et le traceur doit rester bien fixé sans gêner les freins ni les câbles. Le tableau précise les autres points à contrôler avant de clore ces tâches.

| Point | État du dossier | Critère de clôture proposé |
|---|---|---|
| T1 — Modèle Excel | Modèle renseigné dans l’onglet APR | Vérifier les colonnes, les références et les formules du classeur partagé avant de cocher la case. |
| T2 — Gonflement de la cellule · R009–R011 | Risques cotés et mesures proposées | Vérifier avec la cellule retenue que le logement prévoit la marge d’expansion et évite les contacts avec la carte et les arêtes. |
| T2 — Protections électriques | Revue de la rév. C documentée | Vérifier la couverture du fusible 3 A, la fenêtre thermique réelle de la NTC sur TS, le courant de fin de charge ITERM, la protection TVS du piézo et l’équilibrage ALD910025. Consigner les résultats par protection. |
| T3 — Polarité et mauvais branchement · R026–R028 | Analyse rédigée | Fixer le brochage, vérifier le détrompage et décider avec l’équipe si une protection dédiée est retenue. |
| T3 — Panne d’un composant critique · R033–R037 | Analyse rédigée | Vérifier l’indication d’un traceur silencieux, l’autotest du capteur et les contrôles de la protection secondaire de batterie. |
| T4 — Vibrations et chocs · R042–R046 | Scénarios cotés | Vérifier la tenue du montage et l’absence de desserrage, de dommages ou de perte de fonction après les essais définis par l’équipe. |
| T4 — Étanchéité · R047–R051 | Objectif IP67 à valider | Documenter l’essai sur le boîtier assemblé et traiter séparément la condensation et le lavage haute pression. |
| T4 — Températures · R052–R056 | Scénarios cotés | Fixer les limites d’installation et vérifier le comportement du traceur aux températures retenues pour les essais. |
| T4 — Fixation · R057–R060 | Scénarios cotés | Sur le montage réel, vérifier le dégagement des freins, des câbles et des pièces mobiles. |

## Tâche 6 — Logiciel et données

J’ai commencé par regarder qui peut consulter la position de la moto et ce qui peut empêcher une alerte d’arriver. Par exemple, si une mise à jour s’interrompt, le traceur risque de rester bloqué alors que le motard pense que la surveillance est toujours active. J’ai repris les mesures prévues dans l’APR pour vérifier les accès, la transmission des alertes et la reprise après une mise à jour interrompue.

| Risque | Événement | G × P → G′ × P′ | Mesure proposée | Exigences |
|---|---|---|---|---|
| R075 | Interception des positions par radio | 3 × 1 = 3 → 3 × 1 = 3 | Chiffrement AES-128 de LoRaWAN, clés uniques par carte | FW-04 |
| R076 | Positions lues en clair après déchiffrement | 3 × 3 = 9 → 3 × 1 = 3 | Chiffrement TLS et mot de passe sur toutes les liaisons, broker non exposé sur Internet, revue avant mise en production | APP-02 |
| R077 | Un utilisateur voit les positions d'un autre | 3 × 3 = 9 → 3 × 1 = 3 | Vérification des droits à chaque demande, identifiants non devinables, tests d'intrusion | APP-02 |
| R078 | Fuite de tout l'historique | 3 × 2 = 6 → 3 × 1 = 3 | Chiffrement au repos, sauvegardes chiffrées, historique limité dans le temps | APP-02 |
| R079 | Consultation abusive | 3 × 2 = 6 → 3 × 1 = 3 | Droits minimaux, journal des consultations, engagement de confidentialité | APP-02 |
| R080 | Position transmise à un tiers ou non-conformité à la loi 09-08 | 3 × 3 = 9 → 3 × 1 = 3 | Aucune position dans les notifications, déclaration CNDP, consentement, choix de l'hébergement | APP-02 ; ORG-05 |
| R081 | Rejeu de trames | 3 × 2 = 6 → 3 × 1 = 3 | Contrôle du compteur de trames, OTAA, version récente de LoRaWAN | FW-04 |
| R082 | Usurpation de trames | 3 × 2 = 6 → 3 × 1 = 3 | Signature (MIC) vérifiée, clés uniques et secrètes | FW-04 |
| R083 | Une carte compromise compromet tout le parc | 3 × 3 = 9 → 3 × 1 = 3 | Clé racine aléatoire et unique par carte, programmation sécurisée en production, clés côté serveur à accès restreint | FW-04 ; ORG-03 |
| R084 | Lecture des clés, clonage du traceur | 3 × 2 = 6 → 3 × 1 = 3 | Protection en lecture (RDP) activée en production, débogage désactivé | FW-04 |
| R085 | Rejeu rendu possible | 3 × 3 = 9 → 3 × 1 = 3 | OTAA obligatoire, compteurs conservés en mémoire non volatile, contrôle exigé et vérifié avant production | FW-04 |
| R086 | Programme bloqué | 2 × 3 = 6 → 2 × 1 = 2 | Watchdog indépendant, durée maximale pour chaque attente | FW-01 |
| R087 | Réveil perdu | 2 × 3 = 6 → 2 × 1 = 2 | Interruption mémorisée (latched), vérification avant la mise en veille, test de stress des réveils | FW-08 |
| R088 | Erreur de logique | 2 × 3 = 6 → 2 × 1 = 2 | Table de transitions écrite, test de chaque transition, revue de code | FW-01 |
| R089 | Débordement (bug des 49 jours) ou fuite de mémoire | 2 × 3 = 6 → 2 × 1 = 2 | Calculs de durée sûrs, tests d'endurance avec simulation du temps, analyse statique | FW-01 |
| R090 | Trame reçue mais aucune notification | 2 × 2 = 4 → 2 × 1 = 2 | Tests automatiques de bout en bout, supervision du serveur | APP-03 |
| R091 | Appareil bloqué | 2 × 3 = 6 → 2 × 1 = 2 | Double banque, bootloader protégé, mise à jour seulement si la batterie dépasse 50 % | FW-05 |
| R092 | Image incomplète ou corrompue | 2 × 3 = 6 → 2 × 1 = 2 | Contrôle d'intégrité avant la bascule, nouvel essai automatique | FW-05 |
| R093 | Image malveillante installée | 3 × 2 = 6 → 3 × 1 = 3 | Signature des images vérifiée par le bootloader, clé de signature hors ligne | FW-05 |
| R094 | Version boguée sur tout le parc | 2 × 3 = 6 → 2 × 1 = 2 | Auto-test d'une vraie fonction, retour arrière automatique, déploiement progressif | FW-05 |
| R095 | Alerte de vol retardée | 2 × 2 = 4 → 2 × 1 = 2 | Alertes toujours prioritaires, mise à jour seulement deux-roues immobile | FW-05 |
| R096 | Usage détourné pour suivre quelqu'un | 4 × 2 = 8 → 4 × 2 = 8 | Appairage avec preuve de propriété, conditions d'utilisation, signalement d'abus, journal des consultations, coopération avec les autorités | APP-06 |
| R097 | Accès conservé après une séparation | 4 × 2 = 8 → 4 × 1 = 4 | Liste visible des accès, révocation en un geste, notification à chaque nouveau partage, double authentification | APP-06 |
| R098 | L'ancien propriétaire suit le nouveau | 3 × 3 = 9 → 3 × 1 = 3 | Procédure de transfert, réinitialisation par le nouveau propriétaire, rappel si le traceur n'est plus consulté | APP-06 |
| R099 | Salarié suivi sans être informé | 3 × 2 = 6 → 3 × 1 = 3 | Conditions d'usage professionnel, information et consentement des personnes suivies | APP-06 ; ORG-05 |

Pour les essais, je propose d’utiliser des comptes de test et des positions fictives. On pourra vérifier qui a accès à la localisation, puis regarder comment le système réagit à un message reçu deux fois, à un traceur qui cesse de répondre et à une mise à jour interrompue.

## Tâche 7 — Utilisation du traceur

J’ai regardé les situations dans lesquelles le motard peut croire que la surveillance fonctionne alors qu’une alerte risque de lui échapper. C’est le cas, par exemple, si la batterie se vide sans avertissement. J’ai aussi étudié les fausses alertes de chute. Une pose incorrecte du boîtier fait partie des situations à vérifier.

| Risque | Événement | G × P → G′ × P′ | Mesure proposée | Exigences |
|---|---|---|---|---|
| R100 | Fausse alerte de chute en roulage | 2 × 4 = 8 → 2 × 2 = 4 | Quatre filtres (choc, deux-roues couché, immobilité, roulage juste avant), seuils réglés par essais, compte à rebours annulable | FW-07 |
| R101 | Renversement à l'arrêt pris pour une chute | 2 × 3 = 6 → 2 × 1 = 2 | Détection active seulement si le deux-roues roulait juste avant ; simple information « renversé » au propriétaire | FW-07 |
| R102 | Secours mobilisés inutilement | 3 × 2 = 6 → 3 × 1 = 3 | Pas d'appel automatique des secours, alerte aux proches qui décident, message « chute non confirmée » | APP-08 |
| R103 | Fonction chute désactivée par l'utilisateur | 3 × 3 = 9 → 3 × 2 = 6 | Réduction des fausses alertes, suivi du taux de fausses alertes, réglage des seuils par mise à jour | FW-07 |
| R104 | Chute réelle non détectée | 4 × 2 = 8 → 4 × 2 = 8 | Algorithme testé sur données réelles (issue n° 4, volet 6), taux de détection mesuré, avertissement « aide non certifiée » | FW-07 ; ORG-01 |
| R105 | Alerte de chute non transmise | 4 × 2 = 8 → 4 × 2 = 8 | Réémission, mémorisation, alertes batterie, indicateur de couverture, avertissement que la fonction dépend du réseau | FW-02 ; FW-06 ; APP-07 |
| R106 | Deux-roues non protégé | 2 × 3 = 6 → 2 × 1 = 2 | Alertes batterie à 20 % et 10 %, autonomie estimée affichée, alerte « boîtier silencieux » | FW-06 ; APP-03 |
| R107 | L'utilisateur ne recharge jamais | 2 × 3 = 6 → 2 × 1 = 2 | Gain du piézo mesuré avant toute promesse (issue n° 4, volet 2), message commercial honnête, rappel de recharge | ORG-08 ; APP-07 |
| R108 | Installation incorrecte | 3 × 3 = 9 → 3 × 1 = 3 | Notice illustrée, test guidé après la pose (position GNSS et trame reçue), pose par un revendeur proposée | ORG-01 ; APP-05 ; BOI-06 |
| R109 | Vol non détecté ou fausses alertes | 2 × 3 = 6 → 2 × 2 = 4 | Mode garé automatique après un arrêt, rappel dans l'application | FW-08 ; APP-05 |
| R110 | Distraction du conducteur | 4 × 2 = 8 → 4 × 1 = 4 | Aucune notification ni interaction demandée pendant le roulage, mode conduite automatique | APP-01 |
| R111 | Confrontation avec le voleur | 4 × 2 = 8 → 4 × 1 = 4 | Message « contactez la police », partage de la position avec les autorités | APP-04 |
| R112 | Échauffement pendant la charge | 4 × 2 = 8 → 4 × 1 = 4 | Protections d'entrée USB, consignes de charge dans la notice | SCH-07 ; ORG-01 |

Je propose de comparer des mouvements ordinaires et une chute simulée sur un montage d’essai. On pourra aussi observer ce que l’application affiche quand la batterie devient faible ou quand le traceur perd sa liaison. La notice de pose pourra être relue avec le montage sous les yeux.

## Tâche 8 — Ce que montrent les cotations

J’ai repris les 112 risques du classeur pour construire les deux matrices. Chaque case indique combien de risques ont la même combinaison de gravité et de probabilité. La seconde matrice reprend les scores estimés si les mesures proposées sont mises en place.

**Avant mesures**

| G / P | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| 1 | 0 | 1 | 0 | 0 |
| 2 | 3 | 17 | 31 | 3 |
| 3 | 2 | 11 | 15 | 0 |
| 4 | 1 | 27 | 1 | 0 |

**Après mesures proposées**

| G / P | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| 1 | 1 | 0 | 0 | 0 |
| 2 | 46 | 6 | 2 | 0 |
| 3 | 26 | 2 | 0 | 0 |
| 4 | 26 | 3 | 0 | 0 |

Trois risques restent à **8 après mesures proposées**. Il s’agit du suivi d’une personne sans son accord (R096), d’une chute qui passe inaperçue (R104) et d’une alerte de chute qui ne parvient pas au destinataire (R105). Je propose de revoir ces trois cas avec l’équipe et l’encadrant pour décider si les mesures prévues suffisent ou s’il faut revoir les fonctions concernées.

### Exigences à reporter dans GitHub

J’ai repris les 47 exigences du classeur avec la vérification associée à chacune. Pour le suivi GitHub, il reste à retrouver les issues qui existent déjà, à créer celles qui manquent et à reporter leurs numéros dans Excel.

| Réf. | Domaine | Exigence | Vérification |
|---|---|---|---|
| SCH-01 | Schéma | Charge bloquée hors de 0–45 °C : NTC 10 kΩ de la cellule sur la broche TS du BQ24074 ; fenêtre réelle vérifiée sur la datasheet avec la NTC achetée, corrigée par un réseau de résistances si besoin. | Essai en étuve : charge suspendue sous 0 °C et au-dessus de 45 °C |
| SCH-02 | Schéma | Double barrière contre la surcharge et le surcourant : BQ24074, puis S-8261 + AO8814, puis fusible rapide F2 3 A ; cellule avec protection intégrée (le câble cellule–J2 n'est protégé ni par F2 ni par la S-8261). | Test des seuils en fin de production |
| SCH-03 | Schéma | Fin de charge correcte : ITERM 60 mA (R33 = 3,01 kΩ) et minuteries de sécurité actives (R6). | Mesure du courant de fin de charge sur prototype |
| SCH-04 | Schéma | Entrée piézo protégée : TVS D2 SMAJ24CA + 2 × 1 kΩ anti-surge ; valeurs figées après mesure du piézo sur un deux-roues. | Mesure de la tension à vide, de la fréquence et de la puissance |
| SCH-05 | Schéma | Supercondensateurs : sortie LTC3588 à 3,6 V, équilibrage ALD910025, modèle qualifié pour la température maximale du profil de mission. | Tension par cellule mesurée à la température maximale |
| SCH-06 | Schéma | Aucun chemin de charge de la cellule hors du BQ24074 : 2 × LM66100 en blocage du courant inverse. | Essai : piézo actif, courant cellule nul quand la charge est interdite |
| SCH-07 | Schéma | Entrée USB-C protégée : TVS D1, PTC F1 1,5 A, coupure 10,5 V du BQ24074, ESD sur CC1/CC2, blindage 1 MΩ // 4,7 nF. | Essai ESD, essai avec chargeur hors norme |
| SCH-08 | Schéma | ESD ≤ 0,2 pF sur les deux entrées d'antenne (D5, D6). | Essai ESD sur les antennes |
| SCH-09 | Schéma | Connecteurs batterie et piézo détrompés et différents ; décision sur une protection contre l'inversion de polarité de la cellule. | Revue de conception |
| SCH-10 | Schéma | Rail 3,3 V stable pendant émission LoRa + GNSS, à 3,0 V de batterie et à −20 °C ; déclassement des passifs vérifié. | Mesure du rail pendant une émission, à froid |
| PCB-01 | PCB | Chargeur BQ24074 éloigné de la cellule, plan de cuivre et vias thermiques sous U1. | Mesure de température en charge, boîtier fermé, ambiance 45 °C |
| PCB-02 | PCB | Carte fixée aux 4 trous M3 ; composants fragiles (DSBGA, LGA, céramiques 1206) loin des bords et des trous ; supercondensateurs et connecteur batterie collés ou bridés ; condensateurs à terminaisons souples sur VBAT. | Essais de vibration et de choc |
| PCB-03 | PCB | Réseaux d'adaptation LoRa et GNSS accordés au VNA ; antenne GNSS loin des convertisseurs ; points de test VBAT, VSYS, VPZ accessibles. | Mesure au VNA, essai de réception moteur tournant |
| BOI-01 | Boîtier | IP67 + tenue au jet (IPX6 ou IPX9K) ; port USB-C étanche ou bouchon captif. | Essais d'étanchéité et de jet |
| BOI-02 | Boîtier | Membrane respirante et vernis de tropicalisation (connecteurs et antennes non vernis). | Cyclage chaud-humide |
| BOI-03 | Boîtier | Logement de batterie rigide, séparé de la carte, face lisse, sans vis traversante, avec marge d'expansion ; cellule calée. | Revue mécanique, essai de vibration |
| BOI-04 | Boîtier | Matériau anti-UV, autoextinguible (V-0 visé), non cassant à −20 °C ; joint silicone ou EPDM ; bords arrondis ; couleur claire. | Fiche matière, essais au froid et de vieillissement |
| BOI-05 | Boîtier | Fixation mécanique double, sans perçage, qui ne peut pas se détacher en roulage. | Essais d'arrachement et de vibration sur deux-roues |
| BOI-06 | Boîtier | Dimensions et zones de pose qui ne gênent jamais freins, câbles, direction, pièces mobiles ; loin du moteur et de l'échappement. | Pose d'essai sur 3 modèles, test guidon en butée et suspensions comprimées |
| BOI-08 | Boîtier | Câble du piézo court, gainé, torsadé, attaché, avec presse-étoupe et boucle d'égouttement, loin de la bobine d'allumage. | Revue de pose, essai d'étanchéité |
| FW-01 | Firmware | Watchdog indépendant ; durée maximale pour chaque attente ; table de transitions testée ; calculs de durée sûrs ; tests d'endurance. | Tests unitaires, blocage forcé, simulation de 50 jours |
| FW-02 | Firmware | START avec accusé de réception et réémission ; mémorisation et envoi différé ; dernière position connue ; temps maximal de recherche GNSS. | Essais en sous-sol et hors couverture |
| FW-03 | Firmware | Plan de fréquences limité à 868,1 / 868,3 / 868,5 + 869,525 MHz ; puissance ≤ 25 mW p.a.r. ; duty cycle 1 % ; plafond de trames. | Mesure en laboratoire |
| FW-04 | Firmware | OTAA, clés uniques et aléatoires par carte, compteur de trames contrôlé, RDP activé et débogage désactivé en production. | Revue de sécurité, essai de rejeu, tentative de lecture SWD |
| FW-05 | Firmware | Mise à jour en double banque, image signée, retour arrière automatique, batterie > 50 %, alertes prioritaires, déploiement progressif. | Essai de coupure pendant la mise à jour |
| FW-06 | Firmware | Alertes batterie 20 % et 10 %, alerte de vieillissement de la cellule, mode stockage, coupure en sous-tension. | Essai de décharge complète |
| FW-07 | Firmware | Détection de chute à quatre critères et compte à rebours d'annulation ; taux de détection et de fausses alertes mesurés. | Essais de chute simulée, dos-d'âne, deux-roues renversé à l'arrêt |
| FW-08 | Firmware | Interruption de mouvement mémorisée (latched), filtrage des réveils, mode garé automatique. | Test de stress des réveils, essais de poussée, levage, vent |
| FW-09 | Firmware | Indicateur de brouillage et d'usurpation GNSS dans la trame ; brouillage + mouvement = vol probable. | Essai avec générateur de bruit en chambre |
| FW-11 | Firmware | Auto-test périodique de l'accéléromètre, du GNSS et de la jauge ; résultat, version et compteur de redémarrages dans le heartbeat. | Essai de défaillance simulée |
| APP-01 | Application / serveur | Aucune notification ni interaction pendant le roulage. | Test utilisateur |
| APP-02 | Application / serveur | TLS et authentification sur toutes les liaisons (MQTT compris), contrôle des droits à chaque demande, base et sauvegardes chiffrées, conservation limitée, journal des accès, rien de sensible dans les notifications, déclaration CNDP. | Revue de sécurité, tests d'intrusion |
| APP-03 | Application / serveur | Supervision du serveur et des passerelles, double canal (notification + SMS), alerte « boîtier silencieux », tests de bout en bout. | Essai de panne serveur et de heartbeat manquant |
| APP-04 | Application / serveur | En cas de vol : « ne pas intervenir seul, contacter la police », partage de la position avec les autorités. | Revue de l'application |
| APP-05 | Application / serveur | Test guidé après la pose ; rappel et mode garé automatique. | Test utilisateur |
| APP-06 | Application / serveur | Appairage avec preuve de propriété, accès visibles et révocables, notification de partage, transfert à la revente, signalement d'abus. | Revue de sécurité et test utilisateur |
| APP-07 | Application / serveur | Carte de couverture, indicateur de dernier contact, autonomie estimée ; communication honnête sur la couverture et le piézo. | Revue de l'application et des supports commerciaux |
| APP-08 | Application / serveur | Alerte de chute envoyée aux proches choisis, pas d'appel automatique des secours, mention « chute non confirmée ». | Revue de l'application |
| ORG-01 | Notice / organisation | Notice : zones de pose autorisées et interdites, fixation sans perçage, charge 0–45 °C avec chargeur conforme, pas de charge mouillée, pas de jet, contrôle du gonflement, fonction chute non certifiée. | Relecture et test utilisateur |
| ORG-02 | Notice / organisation | Cellule certifiée (IEC 62133, UN38.3), transport à environ 30 % de charge, emballage conforme. | Certificats du fournisseur |
| ORG-03 | Notice / organisation | Assemblage : cellule pré-câblée, aucune soudure sur la cellule, R3 non montée, contrôle des seuils de protection et de la polarité en fin de ligne, programmation sécurisée des clés. | Procédure et fiche de contrôle |
| ORG-04 | Notice / organisation | Fin de vie : batterie démontable, marquage, filière de reprise. | Revue |
| ORG-05 | Réglementation / essais | Agrément ANRT, essais CEM émission et immunité, calcul d'exposition aux ondes, conformité loi 09-08 (CNDP). | Rapports d'essais, récépissé CNDP |
| ORG-06 | Notice / organisation | Brochage de la cellule imposé par plan coté, contrôle de polarité à la réception. | Contrôle d'entrée |
| ORG-07 | Essais | Mesure de la température sous la selle au soleil (Kénitra, été) : donnée d'entrée de la batterie, des supercondensateurs et du profil FIDES. | Enregistrement de température |
| ORG-08 | Essais | Mesure du piézo sur un deux-roues (tension à vide, fréquence, puissance) avant de figer la protection et toute promesse commerciale. | Mesure sur véhicule |
| ORG-09 | Essais | Campagne de mesure de couverture LoRaWAN à Salé, Kénitra et Rabat. | Taux de trames reçues par zone |

## Références

- [Issue APR n° 2](https://github.com/bachirstudies-lang/Keep_Tracking/issues/2)
- [Classeur APR v1.0](https://chatgpt.com/library?file_id=libfile_3ec56a57b00c8191a1c38228eab3fd6e&account_id=personal)
- [Tâche 5 — Risques radio](https://chatgpt.com/library?file_id=libfile_9af94385b7c88191b4be6b539a5f7201&account_id=personal)
