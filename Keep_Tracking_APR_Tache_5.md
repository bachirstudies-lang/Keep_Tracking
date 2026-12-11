# Keep Tracking — Analyse des risques radio

## Ce que j’ai étudié

Dans cette partie de l’APR, j’ai regardé ce qui se passe quand le traceur a du mal à se localiser ou à transmettre sa position. Un exemple simple est celui d’une moto stationnée dans un garage. Le traceur peut perdre la réception des satellites. Il peut aussi connaître sa position et ne plus réussir à l’envoyer. Pour le motard, le résultat se ressemble dans les deux cas. La carte ne se met plus à jour. C’est pour ça que je propose d’afficher l’heure de la dernière position reçue.

## Les points à vérifier avant de valider la radio

Pour la partie réglementaire, j’ai relevé dans la décision ANRT n° 07/21 une limite de 25 mW de puissance apparente rayonnée (PAR) pour la bande 868–869 MHz, à la ligne I.7. Il faudra comparer cette valeur à la puissance rayonnée par le traceur avec son antenne et son boîtier. La ligne I.7 ne donne pas de durée maximale d’émission chiffrée. Les éventuelles prescriptions complémentaires et les règles du réseau devront donc être vérifiées avec les paramètres retenus. Pour l’exposition du motard, il faudra aussi tenir compte de l’emplacement du boîtier et de sa distance par rapport à l’utilisateur.

Dans le classeur, la perte de position et la perte de liaison ont chacune une criticité de **8 avant mesures** et de **6 après mesures proposées**. Le score de 6 est une estimation. Pour vérifier ce que l’utilisateur verra, je propose deux essais séparés, un sans position GNSS et un sans liaison LoRa. Si le traceur devient injoignable, l’application peut le signaler. La seule absence de messages ne permet pas de savoir si la cause est un garage mal couvert ou un brouillage.

## Détail repris du classeur APR

Chaque score correspond à la gravité multipliée par la probabilité. La colonne « Après » reprend l’estimation du classeur une fois les mesures appliquées.

| ID | Événement redouté | Avant | Après, estimé | Vérification à réaliser |
|---|---|---|---|---|
| R061 | Émission sur des canaux non autorisés au Maroc | 2 × 3 = 6 | 2 × 1 = 2 | Comparer la liste des canaux effectivement programmés et leur largeur de bande aux conditions applicables. |
| R062 | Puissance supérieure à 25 mW p.a.r. | 2 × 3 = 6 | 2 × 1 = 2 | Mesurer la puissance rayonnée maximale avec l’antenne et le boîtier retenus. |
| R063 | Occupation excessive du canal | 2 × 2 = 4 | 2 × 1 = 2 | Calculer la durée cumulée d’émission en fonctionnement nominal et en rafale, retransmissions comprises. Comparer aux exigences applicables et aux règles du réseau. |
| R064 | Traceur non agréé par l'ANRT | 2 × 3 = 6 | 2 × 1 = 2 | Documenter le régime d’agrément applicable et joindre la décision ou le justificatif retenu. |
| R065 | Exposition du motard aux ondes au-delà des limites | 3 × 1 = 3 | 3 × 1 = 3 | Documenter antenne, position de montage, distance minimale et mode d’émission maximal. Faire vérifier l’exposition selon le référentiel applicable. |
| R066 | Pas de position | 2 × 4 = 8 | 2 × 3 = 6 | Simuler une absence de position GNSS. Vérifier l’horodatage de la dernière position et la reprise avec une position fraîche. |
| R067 | Aucune passerelle à portée | 2 × 4 = 8 | 2 × 3 = 6 | Simuler l’indisponibilité du réseau LoRa en conservant le GNSS. Vérifier la détection côté serveur et la reprise des transmissions. |
| R068 | START perdue | 2 × 3 = 6 | 2 × 2 = 4 | Simuler la perte de la première trame START. Vérifier que le scénario d’alerte reste détectable selon la stratégie retenue. |
| R069 | L'utilisateur se croit couvert partout | 2 × 3 = 6 | 2 × 1 = 2 | Vérifier que l’application et la notice expliquent la dépendance à la couverture et affichent l’âge de la position. |
| R070 | Le GNSS cherche sans fin | 2 × 3 = 6 | 2 × 1 = 2 | Maintenir une absence de position GNSS et mesurer le temps de recherche ainsi que la consommation. Vérifier la temporisation et le budget énergétique. |
| R071 | GPS brouillé | 2 × 3 = 6 | 2 × 2 = 4 | Injecter un état GNSS indisponible dans le logiciel de test. Vérifier que l’application indique l’indisponibilité et l’âge de la dernière position. |
| R072 | Aucune trame reçue | 2 × 2 = 4 | 2 × 2 = 4 | Interrompre la réception de trames dans le banc de test. Mesurer le délai avant l’indication traceur injoignable et la reprise. |
| R073 | Fausses positions | 2 × 1 = 2 | 2 × 1 = 2 | Injecter des positions synthétiques incohérentes dans le banc logiciel. Vérifier que leur affichage applique les contrôles de cohérence retenus. |
| R074 | Fausse alerte de brouillage | 2 × 2 = 4 | 2 × 1 = 2 | Reproduire une perte ordinaire en zone mal couverte ou par simulation. Vérifier que l’interface indique une indisponibilité sans attribuer automatiquement la cause à un brouillage. |

## Ce qu’il reste à faire sur le prototype

Avant les essais, il faudra noter la version du firmware, les canaux, la puissance configurée et la référence de l’antenne. L’équipe devra fixer le délai à partir duquel l’application annonce que le traceur est injoignable, le délai de reprise attendu et le budget énergétique de la recherche GNSS. Pendant chaque essai, on comparera le résultat observé au résultat attendu, avec les horaires de perte et de reprise. Ces résultats, avec les justificatifs de conformité radio et d’exposition, serviront à revoir les cotations résiduelles en équipe.

## Références

- [Issue APR n° 2](https://github.com/bachirstudies-lang/Keep_Tracking/issues/2)
- [Décision ANRT n° 07/21, annexe 1](https://anrt.ma/sites/default/files/documentation/decision_a2fp_-vf-_mod_07.05.2021.pdf#page=3)
- [Décision ANRT n° 16/24, modalités d’agrément](https://www.anrt.ma/sites/default/files/2025-04/Decision-Agrement-16-24-Ver-exploitable-FR.pdf)
- [Classeur APR v1.0](https://chatgpt.com/library?file_id=libfile_3ec56a57b00c8191a1c38228eab3fd6e&account_id=personal)
