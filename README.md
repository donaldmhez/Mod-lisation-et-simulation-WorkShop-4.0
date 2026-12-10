# Final Project Wood Workshop 4.0

<img src="assets/images/logo-1.png" alt="Logo institutionnel 1" width="230"> <img src="assets/images/logo-2.png" alt="Logo institutionnel 2" width="200">

**Université Catholique de Lille**  
Faculté de Gestion, Economie, Sciences  
Ecole du Numérique  
Année 2026-2027

**Rédigé par : Donald Mhez BAOUNA**  
Etudiant en Master 1 Jumeaux Numériques

Projet Final semestre 1  
Cours : Modélisation et de la Simulation  
Enseignant : Dr Jalal POSSIK

---

## Sommaire

- [INTRODUCTION](#introduction)
- [I. CONTEXTE, OBJECTIFS ET HYPOTHESES](#i-contexte-objectifs-et-hypotheses)
- [II. ARCHITECTURE DU MODELE](#ii-architecture-du-modele)
- [III. PROCESSUS ET CONTRAINTES DE CONTROLE](#iii-processus-et-contraintes-de-controle)
- [IV. VERIFICATION ET PROTOCOLE EXPERIMENTAL](#iv-verification-et-protocole-experimental)
- [V. DEFINITION DES CINQ SCENARIOS](#v-definition-des-cinq-scenarios)
- [VI. RESULTATS COMPARATIFS](#vi-resultats-comparatifs)
- [VII. INTERVALLES DE CONFIANCE ET ENCOURS](#vii-intervalles-de-confiance-et-encours)
- [VIII. FILES, RESSOURCES ET QUALITE](#viii-files-ressources-et-qualite)
- [IX. ANALYSE ET DECISION DE GESTION](#ix-analyse-et-decision-de-gestion)
- [X. REPONSES EXPLICITES AUX QUESTIONS DE L’ENONCE](#x-reponses-explicites-aux-questions-de-lenonce)
- [CONCLUSION ET RECOMMENDATION](#conclusion-et-recommendation)
- [Annexe A — Preuves de vérification](#annexe-a--preuves-de-vérification)
- [Annexe B — Synthèse des six tests](#annexe-b--synthèse-des-six-tests)
- [Annexe C — Vérification des fichiers sources](#annexe-c--vérification-des-fichiers-sources)

---

## INTRODUCTION

Ce projet étudie un atelier de fabrication de panneaux de bois à l’aide d’une simulation à événements discrets. Cinq scénarios sont comparés sur 20 réplications indépendantes, avec une période d’échauffement de 3 jours et une observation de 12 jours. L’objectif est de soutenir une décision d’investissement sous contrainte budgétaire (80 unités). Le scénario S4 retenu accélère les deux postes de peinture et ajoute un troisième peintre (coût total : 75 unités). Il comptabilise en moyenne 2 949 panneaux conformes sur la simulation complète (compteur non confirmé comme réinitialisé après échauffement), pour un temps de traversée de 147,07 minutes et un WIP moyen de 20,59 panneaux. Ces résultats doivent être lus comme des estimations issues du modèle, non comme des performances mesurées en usine.

**Problématique :** Comment absorber une demande portée à 200 panneaux/jour sans provoquer l’accumulation des encours ni des délais excessifs, tout en respectant le budget maximal de 80 unités ?

## I. CONTEXTE, OBJECTIFS ET HYPOTHESES

Le système représente l’arrivée des panneaux, la découpe, le tri par couleur, la palettisation, le transport, le déballage, la peinture, le contrôle qualité et, si nécessaire, une retouche unique avant expédition ou rejet.

- Deux couleurs : rouge (55 %) et vert (45 %) ; deux tailles : petite (60 %) et grande (40 %).

- Une palette contient cinq panneaux d’une seule couleur ; les indicateurs de production comptent des panneaux, pas des palettes.

- Découpe : loi uniforme de 1,2 à 2,4 min, un opérateur et une machine.

- Peinture initiale : rouge Uniforme(3,5) min ; verte Uniforme(4,6) min ; deux peintres polyvalents partagés.

- Contrôle : Uniforme(1,2) min ; probabilité de défaut de 8 % à chaque inspection ; une seule retouche autorisée.

- Transport : un chariot et un conducteur réservés conjointement, 4 min par palette.

- Horaires quotidiens : 08 h–12 h et 13 h–17 h, soit 8 h de production par jour.

## II. ARCHITECTURE DU MODELE

Les entités « panneau » portent leurs attributs de couleur, taille, nombre de retouches et heure d’arrivée. Les palettes regroupent temporairement cinq panneaux. Le flux se divise par couleur après la découpe et se rejoint au contrôle qualité.

JaamSim : EntityGenerator/NonStatExponentialDist et TimeSeries pour les arrivées ; Assign et Branch pour les attributs et les décisions ; Queue et EntityProcessor pour les postes ; ResourceUnit, Resource, Seize et Release pour les moyens ; Pack/Unpack pour les palettes ; ExpressionThreshold pour la limitation des files ; DowntimeEntity pour les arrêts ; EntityLogger, Graph et statistiques pour la traçabilité.

## III. PROCESSUS ET CONTRAINTES DE CONTROLE

Schéma logique du flux :

| Étape | Fonction | Sortie |
| --- | --- | --- |
| Arrivées → découpe | Création, convoyage, découpe FIFO | Panneau découpé |
| Tri → palettes | Séparation rouge/vert, regroupement par cinq | Palette monochrome |
| Transport → déballage | Chariot + conducteur, transfert puis libération | Panneaux individuels |
| Peinture | Cabine rouge ou verte + peintre partagé | Panneau peint |
| Inspection | Contrôle à 8 % de défaut | Conforme / retouche / rejet |
| Retouche | Retour direct à la peinture, une seule fois | Nouvelle inspection |

- Gestion des encours : Un ExpressionThreshold autorise le démarrage d’une nouvelle découpe uniquement si la somme des files de peinture rouge et verte est strictement inférieure à 12. Ce contrôle limite l’encombrement immédiatement avant peinture, mais ne borne pas directement les palettes en attente ni toutes les autres zones du système.

- Arrêts et maintenance : La cabine rouge subit des pannes aléatoires (temps entre pannes Weibull, forme 2, échelle 40 h) et des réparations Uniforme(0,5 ; 1,5) h. Un arrêt planifié d’une heure est prévu le cinquième jour à 11 h puis tous les cinq jours. Les mesures de disponibilité doivent distinguer les interruptions planifiées et imprévues lorsque les sorties nécessaires sont disponibles.

## IV. VERIFICATION ET PROTOCOLE EXPERIMENTAL

### Contrôles de cohérence à documenter

- Aucune palette ne mélange les couleurs ; une palette complète contient exactement cinq panneaux.

- Une non-conformité ne conduit au maximum qu’à une retouche ; un deuxième échec entraîne le rejet.

- Les ressources ne dépassent pas leur capacité ; chariot et conducteur sont mobilisés et libérés ensemble.

- Bilan matière : panneaux créés = expédiés + rejetés + présents dans le système, y compris dans les palettes.

L’énoncé demande au moins trois captures de tests avec conditions, résultat attendu et résultat observé. Les journaux et sorties disponibles ici ne suffisent pas à authentifier trois captures de vérification ; les images correspondantes doivent être ajoutées depuis JaamSim avant remise si elles ne figurent pas déjà dans les annexes du projet.

### Protocole statistique

InitializationDuration = 72 h : 72 h d’échauffement puis 288 h = 12 jours d’observation, pour 15 jours simulés au total. ATTENTION : le compteur cumulatif NumberDestroyed n’est pas démontré comme remis à zéro à 72 h. Les 2 949 sorties du S4 sont proches de 15 × 200 arrivées/jour et ne peuvent raisonnablement être interprétées comme 12 jours de débit (245,75/j dépasserait la demande). Les comptes sont donc affichés comme TOTAUX BRUTS sur 15 jours ; le débit conforme strictement post-échauffement reste NON DISPONIBLE sans compteur différentiel à 72 h et 360 h. Pour une variable mesurée sur 20 réplications, la moyenne est x̄  = (Σ xi)/20 ; l’intervalle de confiance à 95 % est x̄  ± t(0,975 ; 19) × s/√20. Un débit journalier valide sur 12 jours exigerait (compteur à 360 h − compteur à 72 h)/12 ; cette différence n’est pas disponible dans les sorties fournies. Diviser les compteurs cumulés par 12 surestimerait le débit. Les distributions de la configuration S4 possèdent des graines aléatoires définies explicitement. Les fichiers .dat fournissent les sorties par réplication, permettant de reproduire les statistiques. Le WIP provient de l’exploitation séparée des journaux WIP, après exclusion de l’échauffement.

## V. DEFINITION DES CINQ SCENARIOS

| Scénario | Modification principale | Coût |
| --- | --- | --- |
| S0 | Référence, 160 panneaux attendus/jour | 0 |
| S1 | Demande +25 %, 200 panneaux attendus/jour | 0 |
| S2 | S1 + troisième peintre | 15 |
| S3 | S1 + deuxième cabine rouge et troisième peintre | 65 |
| S4 | S1 + troisième peintre + peinture rouge et verte accélérées | 75 |

### Hypothèse du scénario s4

Le scénario S1 révèle une accumulation importante d’encours et des délais très élevés. L’ajout d’un peintre seul (S2) ne résout pas la contrainte de capacité des cabines. L’hypothèse S4 est qu’une réduction des durées de peinture sur les deux couleurs, avec un peintre supplémentaire, diminue simultanément le temps de traversée et le WIP, tout en préservant ou en améliorant le débit conforme.

### Investissement retenu

| Action autorisée | Coût |
| --- | --- |
| Ajouter un troisième peintre | 15 |
| Accélérer peinture rouge : Uniforme (2,5 ; 4) min | 30 |
| Accélérer peinture verte : Uniforme (3 ; 5) min | 30 |
| Total | 75 / 80 |

Le S4 est construit sur la demande de S1 et conserve une cabine rouge et une cabine verte. Il ne supprime ni inspection, ni retouche, ni panne, ni étape logistique. Les cinq unités budgétaires restantes ne sont pas dépensées.

## VI. RESULTATS COMPARATIFS

| Indicateur | S0 | S1 | S2 | S3 | S4 |
| --- | --- | --- | --- | --- | --- |
| Conformes / jour (après 72 h) | N.D. | N.D. | N.D. | N.D. | N.D. |
| Conformes cumulés (15 j) | 2355,10 | 2708,15 | 2708,15 | 2890,20 | 2949,00 |
| Traversée (min) | 163,82 | 1098,35 | 1098,35 | 437,39 | 147,07 |
| WIP (panneaux) | 18,30 | 153,29 | 153,29 | 61,26 | 20,59 |
| Attente rouge (min) | 55,77 | 77,60 | 77,60 | 11,84 | 42,71 |
| Attente verte (min) | 54,04 | 83,75 | 83,75 | 130,41 | 44,53 |
| Peintres (%) | 27,01 | 30,90 | 20,60 | 22,12 | 18,15 |
| Disponibilité rouge (%) | 98,22 | 98,10 | 98,10 | 98,54 | 98,20 |
| Rejet final (%) | 0,66 | 0,63 | 0,63 | 0,67 | 0,63 |
| Investissement (unités) | 0 | 0 | 15 | 65 | 75 |

| Scénario | Conformes (total brut) | Traversée (min) | WIP | Peintres (%) | Coût |
| --- | --- | --- | --- | --- | --- |
| S0 | 2355,10 | 163,82 | 18,30 | 27,01 | 0 |
| S1 | 2708,15 | 1098,35 | 153,29 | 30,90 | 0 |
| S2 | 2708,15 | 1098,35 | 153,29 | 20,60 | 15 |
| S3 | 2890,20 | 437,39 | 61,26 | 22,12 | 65 |
| S4 | 2949,00 | 147,07 | 20,59 | 18,15 | 75 |

Les panneaux conformes sont des totaux bruts cumulés sur l’exécution, pas des débits journaliers calculés sur les seuls 12 jours d’observation. Les indicateurs de traversée, de files et de WIP doivent être interprétés selon leurs fenêtres de mesure respectives ; la vérification du retrait effectif des 72 premières heures est indispensable pour certifier une comparaison post-échauffement complète.

![production conforme](assets/images/production-conforme.png)

![temps traversee](assets/images/temps-traversee.png)

## VII. INTERVALLES DE CONFIANCE ET ENCOURS

| Scénario | Total brut (IC 95 %) | Traversée min (IC 95 %) | WIP (IC 95 %) |
| --- | --- | --- | --- |
| S0 | 2335,57–2374,63 | 153,53–174,12 | 17,14–19,47 |
| S1 | 2688,27–2728,03 | 956,67–1240,04 | 132,79–173,78 |
| S2 | 2688,27–2728,03 | 956,67–1240,04 | 132,79–173,78 |
| S3 | 2868,20–2912,20 | 331,14–543,65 | 46,15–76,37 |
| S4 | 2924,12–2973,88 | 138,15–155,98 | 19,20–21,98 |

Les intervalles des comptes bruts et de traversée sont recalculés à partir des 20 valeurs de réplication des fichiers .dat. Les intervalles WIP reprennent les calculs des journaux WIP déjà validés lors de l’analyse préalable.

![wip moyen](assets/images/wip-moyen.png)

Le passage de S0 à S1 augmente la production, mais provoque une forte hausse du WIP et du temps de traversée. S2 ne modifie pratiquement pas ces deux indicateurs, tandis que S3 améliore le débit mais laisse un WIP encore élevé. S4 ramène le WIP près du niveau de référence, tout en absorbant la demande accrue.

## VIII. FILES, RESSOURCES ET QUALITE

| Scénario | File R (pann.) | File V (pann.) | Att. R (min) | Att. V (min) | Dispo. R (%) |
| --- | --- | --- | --- | --- | --- |
| S0 | 3,68 | 2,92 | 55,77 | 54,04 | 98,22 |
| S1 | 5,83 | 5,18 | 77,60 | 83,75 | 98,10 |
| S2 | 5,83 | 5,18 | 77,60 | 83,75 | 98,10 |
| S3 | 0,96 | 8,71 | 11,84 | 130,41 | 98,54 |
| S4 | 3,51 | 3,02 | 42,71 | 44,53 | 98,20 |

Lecture des files : S0 : 55,77/54,04 min ; S1 et S2 : 77,60/83,75 min ; S3 : 11,84/130,41 min ; S4 : 42,71/44,53 min (rouge/vert). S3 désengorge le rouge mais surcharge le vert. S4 réduit simultanément les deux attentes par rapport à S1.

« File R/V » représente la longueur moyenne des files de peinture en panneaux ; « Att. R/V » représente le temps moyen d’attente en minutes. Les attentes et la disponibilité de la cabine rouge ont été extraites des journaux JournalWIP, en utilisant la valeur finale de chaque réplication (360 h) puis la moyenne sur 20 réplications. Ces indicateurs ne remplacent pas une mesure spécifique strictement limitée à la période post-échauffement. La comparaison fait apparaître en S3 un report du goulot vers la peinture verte (130,41 min d’attente moyenne).

### Mesures complémentaires de S4

| Indicateur S4 | Moyenne |
| --- | --- |
| Utilisation des peintres | 18,15 % |
| Utilisation opérateur découpe | 24,98 % |
| Utilisation chariot / conducteur | 11,09 % |
| Disponibilité cabine rouge | 98,20 % |
| Attente file rouge | 42,71 min |
| Attente file verte | 44,53 min |
| Taux de rejet final | 0,63 % |

Le taux de rejet final de S4 (environ 0,63 %) est cohérent avec l’ordre de grandeur théorique 0,08² = 0,64 % pour deux contrôles indépendants. La fréquence de première retouche, les temps d’arrêt planifiés et imprévus séparés, le nombre de palettes transportées et leur attente ne sont pas directement disponibles dans les tableaux .dat analysés ; ils nécessitent des sorties ou journaux spécifiques.

## IX. ANALYSE ET DECISION DE GESTION

La demande accrue S1 conduit à 2 708,15 panneaux conformes comptabilisés en moyenne (total brut), mais à 1 098,35 minutes de traversée et 153,29 panneaux d’encours. S2 conserve les mêmes résultats : recruter sans augmenter la capacité des opérations contraintes n’élimine pas le goulot. S3 atteint 2 890,20 panneaux comptabilisés, mais son WIP reste à 61,26 et sa traversée à 437,39 minutes. S4 atteint 2 949,00 panneaux conformes comptabilisés (total brut), soit +8,90 % par rapport à S1 et +2,03 % par rapport à S3 sur ce même compteur. Son temps de traversée est inférieur d’environ 86,61 % à S1 et de 66,38 % à S3 ; son WIP est inférieur de 86,57 % à S1 et de 66,39 % à S3. Ces améliorations s’obtiennent pour 75 unités, sous le plafond de 80.

### Pourquoi la palettisation influence les délais ?

Le regroupement par cinq réduit les déplacements unitaires, mais introduit une attente de constitution de palette, particulièrement quand les arrivées d’une couleur sont espacées. Le WIP inclut également les panneaux contenus dans les palettes ; les seules files de peinture ne décrivent donc pas l’ensemble des encours.

### Rôle de la retouche

Une probabilité de défaut de 8 % crée des passages supplémentaires en peinture et en inspection. En première approximation, 8 % des panneaux inspectés au premier passage nécessitent une retouche ; 0,64 % sont rejetés après deux échecs indépendants. Le travail supplémentaire de retouche contribue à la charge des cabines et à leurs files.

### Limites

Les résultats reflètent les hypothèses du modèle, les durées de traitement, les horaires et les lois de probabilité imposées. La disponibilité détaillée, les statistiques logistiques et les preuves visuelles de vérification doivent être complétées si l’évaluation exige leur démonstration explicite. Une comparaison statistique formelle de différences appariées n’a pas été effectuée.

## X. REPONSES EXPLICITES AUX QUESTIONS DE L’ENONCE

### Quel est le goulot principal en S0 et en S1 ?

En S0, les files de peinture sont les principaux points de congestion visibles (rouge 3,68 panneaux ; verte 2,92), mais les sorties ne permettent pas d’identifier de manière formelle une unique ressource limitante. En S1, la peinture devient clairement le point critique du flux : les files augmentent (5,83 rouge ; 5,18 verte) et surtout le WIP et le temps de traversée explosent. Une confirmation précise du poste limitant demanderait l’utilisation détaillée de chaque cabine.

### Le troisième peintre en S2 augmente-t-il la capacité ?

Non, pas de façon mesurable dans ces sorties : le total conforme, le WIP et le temps de traversée restent identiques à S1. Le peintre supplémentaire réduit la charge moyenne par peintre, mais n’ajoute aucune cabine de peinture : la capacité du poste contraint ne change pas.

### Quel est l’effet des palettes sur le délai et le WIP ?

La formation de palettes monochromes de cinq panneaux impose d’attendre les autres panneaux de la même couleur avant le transport. Cela augmente potentiellement le délai et l’encours, même si le regroupement limite le nombre de trajets du chariot. Les panneaux présents dans une palette doivent être comptés dans le WIP.

### Quelle charge supplémentaire créent les retouches ?

Avec 8 % de défaut au premier contrôle, environ 8 panneaux sur 100 reviennent à la peinture et à l’inspection. En supposant deux contrôles indépendants de probabilité de défaut 8 %, le rejet théorique est 0,08 × 0,08 = 0,64 %, et la charge supplémentaire attendue est d’environ 8 passages de peinture et 8 inspections pour 100 panneaux initiaux. C’est une estimation théorique ; les taux observés exacts de retouche ne sont pas fournis.

### Quel problème S4 traite-t-il, et quelle preuve le soutient ?

S4 traite le manque de capacité effective en peinture sous demande S1. En accélérant les deux couleurs et en ajoutant un peintre, il réduit le WIP moyen de 153,29 à 20,59 et le temps de traversée de 1 098,35 à 147,07 min. Le compteur total de sorties conformes augmente de 2 708,15 à 2 949,00 ; la comparaison du débit post-échauffement exige toutefois une mesure différentielle.

### État des six vérifications obligatoires

| Test exigé | État de preuve |
| --- | --- |
| Palettes de cinq, couleur unique, déballage sans perte | Configuration confirmée : Pack par 5 et Unpack ; comptages observés (479 palettes / 2 395 panneaux). Unicité des couleurs et bilan complet à prouver. |
| Attributs couleur et taille préservés | Attribution couleur, taille, heure d’arrivée et compteur de retouche confirmée dans le fichier .cfg ; conservation dynamique à tester. |
| Capacités des ressources respectées | Chariot et conducteur réservés ensemble (1 unité chacun), puis libérés ensemble ; maxima d’utilisation à contrôler. |
| Une seule retouche puis rejet | Logique .cfg confirmée : première non-conformité → MarquerRetouche (nbRetouches=1), seconde → rejet. Test déterministe non joint. |
| Cabine rouge arrêtée puis redémarrée | Configuration des arrêts et réparations confirmée : maintenance 107 h puis 120 h, durée 1 h ; panne et réparation 0,5–1,5 h. Chronologie d’arrêt non jointe. |
| Bilan matière, palettes comprises | Conservation partielle cohérente : 479 palettes × 5 = 2 395 panneaux déballés. Bilan global à temps fixé non démontré. |

Aucune de ces six propriétés n’est présentée comme démontrée sans trace ou capture associée. L’énoncé exige au moins trois captures annotées (conditions, attendu, observé).

Référence principale : « Final Project — Wood Workshop 4.0 », sections 1 à 7 et annexes A–B. Sources expérimentales : fichiers .dat, .cfg et JournalWIP.log des scénarios S0 à S4. Les nombres du rapport proviennent de ces résultats et des calculs statistiques précédemment établis.

## CONCLUSION ET RECOMMENDATION

La réponse à la question B.4 est d’améliorer conjointement les deux lignes de peinture plutôt que de renforcer un seul poste. Sous la demande accrue, S1 présente un encours de 153,29 panneaux et un délai de 1 098,35 min. S2 ne réduit ni l’un ni l’autre. S3 réduit l’attente rouge à 11,84 min, mais porte l’attente verte à 130,41 min : la congestion se déplace vers le vert. S4 est la proposition recommandée parmi les scénarios testés : accélération rouge (30 unités), accélération verte (30) et troisième peintre (15), soit 75 sur 80. Par rapport à S1, le délai diminue de 86,61 % et le WIP de 86,57 %. Les attentes rouge et verte passent respectivement de 77,60 à 42,71 min et de 83,75 à 44,53 min. Les IC à 95 % du délai (138,15–155,98 min en S4 contre 956,67–1 240,04 en S1) et du WIP (19,20–21,98 contre 132,79–173,78) soutiennent cette amélioration. Le total conforme augmente de 8,90 %, sans constituer une preuve du débit journalier post-échauffement. Les deux files diminuent ; l’absence de tout nouveau goulot ailleurs n’est pas démontrée faute de mesures complètes. Limites et conditions de mise en œuvre. Les lois uniformes et Weibull sont imposées, non ajustées à des données industrielles. Les inspections indépendantes supposent une probabilité identique de défaut après retouche, alors que des défauts persistants peuvent être corrélés. Le profil de demande répété chaque jour ne représente pas les pics saisonniers ou les variations du mix de couleurs. Les pannes et maintenances simplifiées ne reproduisent pas toutes les indisponibilités réelles ; leur contribution séparée reste à mesurer. Les palettes monochromes de cinq réduisent les trajets mais imposent une attente de regroupement, particulièrement pour la couleur minoritaire. Enfin, le modèle ne mesure ni les coûts réels ni la faisabilité technique de l’accélération des cabines. Avant investissement, il faut calibrer les distributions sur des données d’usine, tester des profils de demande et de panne différents, vérifier les files de découpe, transport et inspection, et réaliser un essai pilote. La recommandation S4 est donc conditionnelle à ces validations et à la conformité du modèle.

### Traçabilité des sources

- Énoncé : JaamSim_Final_Project_Wood_Workshop_4_0_English.pdf, sections 1 à 7 et annexes.

- Fichiers de résultats : ProjetFinalWood1(1).dat ; ProjetFinalWood1S1(1).dat ; ProjetFinalWood1S2(1).dat ; ProjetFinalWood1S3(1).dat ; ProjetFinalWood1S4_Optimise(1).dat.

- Journaux JournalWIP et JournalSortieConforme des cinq scénarios, configuration ProjetFinalWood1S4_Optimise.cfg ; fichiers Resultats_100_replications_audites.csv et Debits_et_sorties_conformes_100_replications.csv. Les deux fichiers CSV concordent sur les 100 réplications.

- Méthode statistique : moyenne empirique et intervalle de confiance de Student à 95 %, n = 20.

Pièces à joindre au dossier : modèle JaamSim et fichiers de données externes, sorties par réplication, captures des tests de vérification et présentation orale de 10 minutes.

### Complément de vérification des fichiers sources

Configuration vérifiée dans le fichier .cfg : EmballageVert regroupe cinq panneaux ; PrendreRessourcesTransport réserve conjointement un chariot et un conducteur ; DeballagePalettes reconstitue les panneaux. Les comptages observés (479 palettes et 2 395 panneaux) sont cohérents avec le rapport 1:5, sans constituer une preuve du bilan matière complet.

La retouche unique est codée par DecisionRetouche (choix nbRetouches + 1) et MarquerRetouche (nbRetouches = 1). La cabine rouge est associée à la maintenance programmée (premier arrêt 107 h, périodicité 120 h, durée 1 h) et aux pannes aléatoires. La réparation uniforme utilise la ligne 6 du fichier externe : 0,5 à 1,5 h, moyenne théorique 1 h.

L’archive de livraison contient le .cfg et les deux fichiers de paramètres externes. Divergence à vérifier : ligne 2 de ParametresMatrice.txt = « 1 2 » dans l’archive, contre « 1 3 » dans la transcription communiquée. La ligne 6 est identique. Les preuves dynamiques (3 captures annotées, bilan global) et le débit conforme post-échauffement restent à fournir : les 2 949 conformes de S4 sont un total brut, non un débit sur 12 jours.

## Annexe A — Preuves de vérification

### A.1. Palettes monochromes et déballage

**Conditions :** essai S4, configuration nominale, simulation mise en pause. **Attendu :** cinq panneaux par palette et conservation au déballage. **Observé :** 35 palettes transportées, 175 panneaux ajoutés et traités par Unpack, aucun en cours. La séparation des couleurs est configurée par le Branch ; l’intérieur de chaque palette n’a pas été inspecté individuellement.

![a1a tri couleur](assets/images/a1a-tri-couleur.png)

*A.1a — TriCouleur : choix par attribut couleur.*

![a1b deballage](assets/images/a1b-deballage.png)

*A.1b — Déballage : 175 panneaux entrés et sortis, zéro en cours.*

### A.2. Conservation des attributs

**Conditions :** suivi du panneau 36 ; avant découpe et après déballage. **Attendu :** couleur et taille inchangées. **Observé :** couleur = 2, taille = 1, retouches = 0, arrivée = 9,65059 h sur les deux captures. Le journal S4 (réplication 1) retrouve ces mêmes caractéristiques à la sortie conforme à 10,521780 h. Le nom est fourni par l’observation de l’étudiant ; il n’est pas visible sur les deux captures.

![a2a avant decoupe](assets/images/a2a-avant-decoupe.png)

*A.2a — Avant découpe.*

![a2b apres deballage](assets/images/a2b-apres-deballage.png)

*A.2b — Après déballage.*

### A.3. Respect des capacités

**Conditions :** modèle S4, pause à 10,2987 h. **Attendu :** UnitsInUseMaximum ≤ Capacity. **Observé :** peintres 2/3 ; découpe 1/1 ; chariot 1/1 ; conducteur 1/1. Le chariot et son conducteur présentent chacun neuf réservations et huit libérations, avec une unité en cours. Le test porte sur la période observée.

![a3 capacites ressources](assets/images/a3-capacites-ressources.png)

*A.3 — Extraits des quatre Output Viewer (zones de capacité et d’utilisation).*

### A.4. Retouche unique et rejet

**Conditions :** probabilité nominale de défaut, simulation en pause après un rejet. **Attendu :** 0 retouche → MarquerRetouche ; 1 retouche → ProduitsRejetes. **Observé :** 7 passages dans DecisionRetouche, 6 dans MarquerRetouche, 1 rejet (panneau 73). La relation 7 = 6 + 1 est vérifiée ; le parcours complet de ce panneau n’a pas été suivi individuellement.

![a4a regle decision](assets/images/a4a-regle-decision.png)

*A.4a — Règle de décision selon nbRetouches.*

![a4b decision retouche](assets/images/a4b-decision-retouche.png)

*A.4b — DecisionRetouche : 7 décisions.*

![a4c marquage retouche](assets/images/a4c-marquage-retouche.png)

*A.4c — MarquerRetouche : 6 retouches.*

![a4d rejet](assets/images/a4d-rejet.png)

*A.4d — ProduitsRejetes : 1 rejet.*

### A.5. Panne et reprise de la cabine rouge

**Conditions :** pause automatique sur Breakdown, puis reprise sans réinitialisation. **Attendu :** interruption de la peinture pendant la panne, conservation du panneau en cours, puis reprise après réparation. **Observé :** Breakdown = true, Working = false, 749 traités et un panneau en cours (1905). Après réparation, 794 traités, 794 ajoutés, zéro en cours ; la cabine est alors fermée (Open = false). Le compteur augmente de 45 opérations. StateTimes indique 2 h de maintenance et 0,701554 h de panne cumulées sur cet essai.

![a5a panne cabine](assets/images/a5a-panne-cabine.png)

*A.5a — Panne : traitement interrompu, panneau 1905 encore présent.*

![a5b apres reparation](assets/images/a5b-apres-reparation.png)

*A.5b — Après réparation : 794 traités, durées d’arrêt séparées.*

### A.6. Bilan matière

**Conditions :** simulation en pause, relevés du générateur et des deux sorties. **Attendu :** créés = conformes + rejetés + encours réels, palettes incluses. **Observé :** 2 011 créés, 1 955 conformes, 12 rejetés ; encours théorique de 44. Le comptage visuel est compatible avec 44, mais les objets superposés et les palettes ne permettent pas une validation exhaustive indépendante. La formule de JournalWIP étant dérivée des compteurs, elle ne suffit pas seule à prouver la conservation.

![a6 panneaux crees](assets/images/a6-panneaux-crees.png)

*Créés : 2 011.*

![a6 panneaux conformes](assets/images/a6-panneaux-conformes.png)

*Conformes : 1 955.*

![a6 panneaux rejetes](assets/images/a6-panneaux-rejetes.png)

*Rejetés : 12.*

![a6 vue atelier](assets/images/a6-vue-atelier.png)

*A.6 — Vue de l’atelier au moment du relevé. Comptage visuel indicatif.*

## Annexe B — Synthèse des six tests

| Test exigé | État de preuve |
| --- | --- |
| Palettes de cinq, couleur unique, déballage sans perte | Tri par couleur et Pack par cinq configurés ; 35 palettes transportées, 175 panneaux déballés, aucun écart global. Homogénéité individuelle non inspectée (A.1). |
| Attributs couleur et taille préservés | Panneau 36 : couleur 2, taille 1, arrivée 9,65059 h avant et après déballage. Le journal S4, réplication 1, confirme ces attributs à la sortie conforme, t = 10,521780 h (A.2). |
| Capacités des ressources respectées | Peintres : maximum 2/3 ; découpe, chariot et conducteur : chacun 1/1. Aucun dépassement sur la période observée (A.3). |
| Une seule retouche puis rejet | Routage par nbRetouches + 1 ; 7 décisions de défaut = 6 retouches + 1 rejet. Pas de suivi complet des deux inspections du panneau rejeté (A.4). |
| Cabine rouge arrêtée puis redémarrée | Breakdown true, Working false, panneau 1905 conservé dans la cabine ; ensuite Breakdown false et compteur traité passé de 749 à 794. Absence de nouveaux départs pendant toute la panne non suivie en continu (A.5). |
| Bilan matière, palettes comprises | 2 011 créés = 1 955 conformes + 12 rejetés + 44 encours attendus. Comptage visuel compatible, mais présence de toutes les palettes à confirmer indépendamment (A.6). |

Les captures en annexe A documentent plus de trois tests, avec conditions, résultat attendu et observé. Les observations ne constituent pas une preuve exhaustive sur toutes les réplications.

### Matrice de conformité à l’énoncé

Cette matrice distingue les éléments documentés des livrables ou vérifications restant à joindre. Elle ne constitue pas une preuve supplémentaire de tests non réalisés.

| Exigence | État |
| --- | --- |
| Flux et attributs | Documenté ; attributs du panneau 36 suivis jusqu’à la sortie conforme. |
| Palettes de cinq monochromes | Configuration et bilan de 35 palettes documentés ; contenu individuel non inspecté. |
| Ressources et capacités | Captures des quatre maxima sur la période observée. |
| Retouche unique | Routage et compteurs concordants ; suivi individuel non effectué. |
| Arrêts rouge et maintenance | Arrêt et reprise observés ; durées séparées disponibles sur un essai, non sur 20 réplications. |
| Bilan matière complet | Égalité théorique et comptage visuel compatible ; comptage indépendant exhaustif non confirmé. |
| Entrées FileToVector et FileToMatrix | Liaison incomplète dans S4 : capacité peintres et bornes de peinture codées directement ; correction et validation nécessaires. |
| Débit post-échauffement | Calculé sur 20 réplications de chaque scénario, avec IC à 95 %. |
| Logistique : palettes et attente | Nombre de palettes illustré en test ; moyenne sur 20 réplications et attente non disponibles. |
| Captures des trois tests obligatoires | Captures et commentaires intégrés en annexe A. |

Référence principale : « Final Project — Wood Workshop 4.0 », sections 1 à 7 et annexes A–B. Sources expérimentales : fichiers .dat, .cfg et JournalWIP.log des scénarios S0 à S4. Les nombres du rapport proviennent de ces résultats et des calculs statistiques précédemment établis.

## Annexe C — Vérification des fichiers sources

Les tests complémentaires de palettisation, attributs, ressources, qualité, panne et bilan matière sont documentés en annexe A. Ils complètent la vérification statique de la configuration sans modifier les résultats expérimentaux antérieurs.

La retouche unique est codée par DecisionRetouche (choix nbRetouches + 1) et MarquerRetouche (nbRetouches = 1). La cabine rouge est associée à la maintenance programmée (premier arrêt 107 h, périodicité 120 h, durée 1 h) et aux pannes aléatoires. La réparation uniforme utilise la ligne 6 du fichier externe : 0,5 à 1,5 h, moyenne théorique 1 h.

L’archive S4 contient le .cfg et les deux fichiers externes. Toutefois, le .cfg fixe directement PeintrePolyvalents Capacity = 3 et les bornes de peinture (2,5–4 et 3–5 min), au lieu de les lire dans FileToMatrix comme exigé en §4.1. Pour corriger sans changer les paramètres expérimentaux, inscrire 1 3 en ligne 2, 2.5 4 en ligne 3 et 3 5 en ligne 4 de la matrice S4, puis relier la capacité et les quatre bornes aux cellules correspondantes. Cette correction n’a pas été exécutée ni validée dans JaamSim. Les preuves dynamiques sont en annexe A et le débit a été recalculé. La liaison de ces paramètres à FileToMatrix reste à corriger et à valider.
"# Mod-lisation-et-simulation-WorkShop-4.0" 
