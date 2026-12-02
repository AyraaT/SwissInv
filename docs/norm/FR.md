# Introduction

## But et objectifs

Swiss Inv est un standard de données pour la saisie et la description harmonisées d'éléments de construction présentant un potentiel de réemploi ainsi que pour l'échange des informations correspondantes. Son objectif est de créer une base de données commune aux différents acteurs et actrices du processus de réemploi. Les informations sur les éléments doivent ainsi pouvoir être saisies, transmises et utilisées plus facilement dans différentes applications numériques.

## Champ d'application et publics cibles

Le Swiss Inv traite en particulier la saisie d'éléments de réemploi dans le cadre de l'audit de réemploi ainsi que les exigences relatives à l'échange des informations ainsi recueillies. Les autres étapes du processus de réemploi, notamment le placement, la logistique, la planification et la documentation, sont prises en compte par certains champs de données harmonisés, sans toutefois être réglées de manière méthodique et exhaustive.

Le document s'adresse à tous les acteurs qui recueillent, traitent, vérifient, gèrent ou transmettent des informations sur des éléments de réemploi. Il s'agit en particulier des maîtres d'ouvrage, des auditeurs et auditrices de réemploi, des planificateurs, des bourses aux matériaux ainsi que des développeurs et exploitants de plateformes de placement et d'autres applications numériques.

## Structure et utilisation du document

Le document comprend la définition de la prestation «audit de réemploi», les exigences relatives aux interfaces numériques ainsi qu'un répertoire des champs de données. Le format commun à ces domaines d'application est le passeport d'élément.

## Développement

Avec Swiss Inv 2.0, la structure de données publiée en 2024 est développée. La révision actuelle porte principalement sur l'harmonisation de l'audit de réemploi, la refonte du répertoire des champs de données ainsi que sur les exigences envers les applications numériques.

Les termes et définitions utilisés dans le présent document correspondent à l'état actuel des connaissances techniques et peuvent être adaptés au fil du développement de Swiss Inv ainsi qu'en raison de futures exigences normatives et réglementaires.

# Passeport d'élément et continuité des données

Dans le contexte de Swiss Inv, un **passeport d'élément** désigne un jeu de données structuré relatif à un élément ou à des éléments regroupés. Les informations peuvent comprendre des données, des photos et des annexes pertinentes pour le processus de réemploi: de la saisie dans les bâtiments sources au placement et à la logistique, jusqu'à la planification, l'évaluation et la documentation dans les bâtiments de destination. Les informations des passeports d'élément doivent pouvoir être reprises et adaptées par les responsables des différentes étapes du processus de réemploi.

La structuration et le niveau d'observation des éléments regroupés dans un passeport d'élément ne sont pas encore prescrits de manière uniforme par le Swiss Inv. Ils doivent être choisis en fonction de l'étape du processus ainsi que de la complexité et de l'étendue des éléments considérés. Les informations peuvent ainsi être regroupées par exemple pour des éléments individuels, pour des groupes d'éléments identiques ou selon une structuration plus grossière. Une modification de la structuration ou du niveau d'observation peut être judicieuse au cours du processus de réemploi.

Jusqu'à présent, Swiss Inv met l'accent sur l'harmonisation de la saisie des éléments au moyen de l'audit de réemploi et du jeu de données de base du répertoire des champs de données. Les autres étapes du processus ne sont encore prises en compte que ponctuellement par des champs de données harmonisés. La transmission et l'accessibilité aussi durable que possible des informations ainsi que la paternité partagée des acteurs impliqués doivent favoriser l'utilisation des passeports d'élément tout au long du processus de réemploi. Swiss Inv ne règle ni l'obligation de fournir des données ou leur confidentialité, ni les questions de souveraineté des données et de responsabilité.

Alors que le Digital Product Passport (DPP) fixe des exigences précises quant à l'étendue et à la qualité des informations, se concentre sur le niveau du produit de construction et prescrit des droits d'accès, le passeport d'élément permet aux acteurs impliqués de définir de manière flexible la structuration, le niveau d'observation, l'étendue, la qualité et l'accessibilité des informations sur les éléments, selon l'avancement, les ressources et la complexité du processus de réemploi.

La définition du terme «passeport d'élément» peut être adaptée au fil du développement du Swiss Inv, en particulier en raison de futures exigences réglementaires, par exemple de la SIA.

# Audit de réemploi

<!-- Les tableaux entre GENERIERT:START et GENERIERT:ENDE sont générés par tools/build.py à partir de data/core/audits/. Les modifier là-bas, pas ici. Le reste du texte est rédigé à la main. -->
## But et étendue

L'audit de réemploi sert à relever les éléments de construction existants qui sont concernés par une transformation ou une déconstruction et dont le réemploi doit être examiné.

À cette fin, un rapport recense les données du projet, des bâtiments et des éléments. Ces données doivent servir de base pour choisir les éléments dont le placement auprès de repreneurs internes ou externes doit être visé.

Si nécessaire, le relevé peut se faire en deux niveaux. Le niveau I est une estimation sommaire visant à déterminer si la substance bâtie considérée se prête à un réemploi et donc à un relevé approfondi au niveau II. Il délimite en outre les groupes d'éléments pour lesquels un relevé approfondi au niveau II est recommandé.

Le niveau II est un relevé approfondi des éléments. Il peut être choisi sur la base de la recommandation du niveau I ou sans examen préalable. Le niveau II a pour but de sélectionner les éléments appropriés en vue de leur placement auprès de repreneurs.

## Niveau d'observation et structuration

Pour structurer l'audit de réemploi, il faut définir comment le projet est subdivisé en projets, bâtiments et inventaires d'éléments.

Il convient d'abord de communiquer aussi précisément que possible le périmètre de la substance bâtie concernée, y compris les espaces extérieurs environnants et, le cas échéant, les étapes de construction.

Regrouper plusieurs bâtiments en un seul projet est par exemple judicieux lorsque les bâtiments sont déconstruits ou transformés durant la même période et qu'un inventaire d'éléments commun peut être considéré pour l'ensemble des objets.

Pour chaque projet, les données du projet et les intervenants sont à saisir une seule fois selon les [champs de données Projet](../dictionary/FR.md#champs-de-données-projet).

Pour tous les bâtiments d'un projet, les données des bâtiments sont à saisir selon les [champs de données Bâtiments sources](../dictionary/FR.md#champs-de-données-bâtiments-sources). Pour des bâtiments identiques ou reliés, par exemple, elles peuvent être regroupées et indiquées une seule fois. Les coordonnées ne sont pas obligatoires.

L'étendue de la saisie des données des éléments diffère entre les niveaux I et II de l'audit de réemploi et ressort des sections suivantes. La structuration et les niveaux d'observation des éléments ne sont pas prescrits par le Swiss Inv. Pour plus d'informations, voir le chapitre «Passeport d'élément et continuité des données».

## Audit de réemploi niveau I: but et démarche

L'audit de réemploi niveau I sert à estimer sommairement le potentiel de réemploi de l'inventaire des éléments d'un bâtiment source. Il permet une première appréciation de l'opportunité et de l'étendue d'un examen approfondi. Il s'agit en particulier de délimiter les groupes d'éléments pertinents pour un examen approfondi. Pour un relevé adapté aux besoins, les objectifs du mandant ainsi que le périmètre de la substance bâtie concernée par la déconstruction devraient être communiqués au mandataire avant la visite.

Au terme de l'audit, le mandant reçoit un rapport qui sert de base de décision pour les questions suivantes:

- Faut-il réaliser un audit de réemploi niveau II pour le bâtiment source examiné?
- Quels groupes d'éléments doivent être relevés et évalués de manière approfondie dans le cadre de l'audit de réemploi niveau II?

Une fois le rapport terminé, les résultats devraient être confrontés aux objectifs et aux ressources du mandant afin de décider de la suite des opérations.

## Audit de réemploi niveau I: format et étendue

L'audit de réemploi niveau I comprend les sections suivantes:

- Données du projet: indications sur le projet et sur les intervenants
- Introduction: description du projet, objectifs, délais, périmètre, bases (p. ex. plans / rapport sur les polluants) ainsi que démarche du mandataire
- Données des bâtiments: indications sur les bâtiments sources considérés
- Inventaire des éléments: relevé sommaire des éléments par groupes d'éléments, y compris la recommandation pour ou contre un relevé approfondi pour chaque groupe d'éléments
- Conclusion: recommandation pour ou contre un audit de réemploi niveau II des bâtiments sources considérés, avec justification

Le format de remise est à convenir entre le mandant et le mandataire. Il est recommandé de remettre l'ensemble du rapport au format PDF.

Les données du projet et des bâtiments sont à saisir selon la section «Niveau d'observation et structuration». Pour le projet et les bâtiments sources, il faut saisir au minimum les informations du tableau suivant.

<!-- GENERIERT:START profil=stage-1 bereich=projekt -->
**Tableau: informations à saisir sur le projet et les bâtiments sources dans l'Audit de réemploi niveau I**

| Information | Obligation | Champ | Clé | Format |
| --- | --- | --- | --- | --- |
| Nom du projet | Obligatoire | Nom du projet | `projectName` | Texte libre (une ligne) |
| Propriétaire, mandant et mandataire | Obligatoire | Propriétaire | `projectOwner` | Contact |
|  |  | Mandant | `projectAuditClient` | Contact |
|  |  | Mandataire | `projectAuditor` | Contact |
| Adresse du bâtiment source | Obligatoire | Rue | `donorBuildingStreet` | Texte libre (une ligne) |
|  |  | Numéro | `donorBuildingHouseNumber` | Texte libre (une ligne) |
|  |  | Code postal | `donorBuildingPostalCode` | Code postal |
|  |  | Localité | `donorBuildingCity` | Texte libre (une ligne) |
| Pays du bâtiment source | Recommandé | Pays | `donorBuildingCountry` | Code pays selon ISO 3166 |
| Données du bâtiment selon le RegBL et mode de construction | Recommandé | Classe d'ouvrage | `donorBuildingGklas` | Liste de sélection |
|  |  | Type d'utilisation | `donorBuildingGkat` | Liste de sélection |
|  |  | Epoque de construction | `donorBuildingGbaup` | Liste de sélection |
|  |  | Mode de construction | `donorBuildingConstructionType` | Liste de sélection |
|  |  | Année de construction | `donorBuildingGbauj` | AAAA |
|  |  | Volume du bâtiment | `donorBuildingGvol` | Valeur numérique [m³] |
|  |  | Surface de plancher | `donorBuildingGarea` | Valeur numérique [m²] |
|  |  | Nombre d'étages complets | `donorBuildingGastw` | Valeur numérique |
<!-- GENERIERT:ENDE -->

Comme la structuration et les informations saisies dans l'inventaire des éléments sont sommaires dans l'audit de réemploi niveau I, les jeux de données des éléments regroupés sont appelés ci-après **groupe d'éléments** et non passeport d'élément.

Pour chaque groupe d'éléments, il faut saisir au minimum les informations qui figurent comme «Obligatoire» dans la colonne «Obligation» du tableau suivant. La colonne «Champ» recommande des champs appropriés parmi les [champs de données Éléments de réemploi](../dictionary/FR.md#champs-de-données-éléments-de-réemploi), qu'il convient d'utiliser pour indiquer ces informations.

L'**indication de la quantité** des groupes d'éléments peut être donnée de manière approximative sous forme de plage. Pour garantir la lisibilité automatique des limites inférieure et supérieure, les champs «Quantité (min)» et «Quantité (max)» doivent être saisis sous forme de valeurs numériques. Une quantité vérifiée peut être signalée en inscrivant la même quantité dans les deux champs.

Une **évaluation de la pollution** en vue du réemploi ne fait pas partie des exigences minimales des audits de réemploi niveau I. Le mandataire doit indiquer dans le champ «Diagnostic polluants» si un diagnostic polluants existe pour le bâtiment source du groupe d'éléments. Les indications complémentaires sur l'auteur et la date du diagnostic polluants ainsi que sur le type et le degré de pollution sont facultatives. Les conséquences d'un diagnostic polluants pour le réemploi d'un élément ne peuvent être interprétées que par des spécialistes des polluants.

Les **autres caractéristiques** des groupes d'éléments doivent être saisies sous forme de texte dans le champ «Informations complémentaires» ou dans d'autres champs appropriés. Pour un échange de données optimal, il convient de privilégier les champs standardisés du répertoire des champs de données.

<!-- GENERIERT:START profil=stage-1 bereich=bauteile -->
**Tableau: informations à saisir par groupe d'éléments dans l'Audit de réemploi niveau I**

| Information | Obligation | Champ | Clé | Format |
| --- | --- | --- | --- | --- |
| Désignation courte | Obligatoire | Désignation | `name` | Texte libre (une ligne) |
| eCCC-Bât | Obligatoire | Code eCCC-Bât | `ebkphCode` | Liste de sélection |
|  |  | Désignation eCCC-Bât | `ebkphLabel` | Texte libre (une ligne) |
| Quantité, le cas échéant approximative, avec indication de l'imprécision | Obligatoire | Quantité (min) | `quantityMin` | Valeur numérique |
|  |  | Quantité (max) | `quantityMax` | Valeur numérique |
|  |  | Unité | `unit` | Liste de sélection |
| Au moins une catégorie de matériau | Obligatoire | Catégorie de matériau | `material` | Liste de sélection (choix multiple) |
| Informations complémentaires | Recommandé | Informations complémentaires | `details` | Texte libre (plusieurs lignes) |
| Un diagnostic polluants est-il disponible? | Obligatoire | Diagnostic polluants | `pollutantReport` | Liste de sélection |
| Recommandation pour ou contre un relevé approfondi | Obligatoire | Recommandation relevé détaillé | `recommendationDetailedAssessment` | Liste de sélection |
<!-- GENERIERT:ENDE -->

Les définitions et formats des champs de données figurent dans le [répertoire des champs de données](../dictionary/FR.md).

## Audit de réemploi niveau II: but et démarche

L'audit de réemploi niveau II sert à préparer le placement des éléments auprès de repreneurs internes ou externes. Pour un relevé adapté aux besoins, les objectifs du mandant ainsi que le périmètre de la substance bâtie concernée devraient être communiqués au mandataire avant la visite.

Au terme de l'audit, le mandant reçoit un rapport comprenant un inventaire des éléments, sur la base duquel il peut choisir les éléments à rendre visibles en vue de leur placement. Les informations saisies doivent pouvoir être réutilisées au minimum pour une clarification informelle des besoins auprès de repreneurs potentiels. Selon les stratégies et les canaux de placement, des clarifications détaillées supplémentaires sur certains éléments peuvent être nécessaires.

L'élaboration des stratégies de placement, la gestion des canaux de placement ainsi que les clarifications complémentaires en vue du placement ne font pas partie de l'audit de réemploi niveau II. Ces prestations complémentaires ne sont pas standardisées par le Swiss Inv.

Une fois le rapport terminé, les résultats devraient être confrontés aux objectifs et aux ressources du mandant afin de décider de la suite des opérations.

## Audit de réemploi niveau II: format et étendue

L'audit de réemploi niveau II comprend les sections suivantes:

- Données du projet: indications sur le projet et sur les intervenants
- Introduction: description du projet, objectifs, délais, périmètre, bases (p. ex. plans / rapport sur les polluants) ainsi que démarche du mandataire
- Données des bâtiments: indications sur les bâtiments sources considérés
- Inventaire des éléments: relevé approfondi de tous les éléments dans des passeports d'élément, y compris la recommandation pour ou contre un placement pour chaque passeport d'élément
- Conclusion: synthèse des résultats

Le format de remise est à convenir entre le mandant et le mandataire. Il est recommandé de remettre l'ensemble du rapport au format PDF, l'inventaire des éléments relevés dans un format de données tabulaire ainsi que les fichiers image des bâtiments et des éléments.

Les données du projet et des bâtiments sont à saisir selon la section «Niveau d'observation et structuration». Pour le projet et les bâtiments sources, il faut saisir au minimum les informations du tableau suivant.

<!-- GENERIERT:START profil=stage-2 bereich=projekt -->
**Tableau: informations à saisir sur le projet et les bâtiments sources dans l'Audit de réemploi niveau II**

| Information | Obligation | Champ | Clé | Format |
| --- | --- | --- | --- | --- |
| Nom du projet | Obligatoire | Nom du projet | `projectName` | Texte libre (une ligne) |
| Propriétaire, mandant et mandataire | Obligatoire | Propriétaire | `projectOwner` | Contact |
|  |  | Mandant | `projectAuditClient` | Contact |
|  |  | Mandataire | `projectAuditor` | Contact |
| Adresse du bâtiment source | Obligatoire | Rue | `donorBuildingStreet` | Texte libre (une ligne) |
|  |  | Numéro | `donorBuildingHouseNumber` | Texte libre (une ligne) |
|  |  | Code postal | `donorBuildingPostalCode` | Code postal |
|  |  | Localité | `donorBuildingCity` | Texte libre (une ligne) |
| Pays du bâtiment source | Recommandé | Pays | `donorBuildingCountry` | Code pays selon ISO 3166 |
| Données du bâtiment selon le RegBL et mode de construction | Recommandé | Classe d'ouvrage | `donorBuildingGklas` | Liste de sélection |
|  |  | Type d'utilisation | `donorBuildingGkat` | Liste de sélection |
|  |  | Epoque de construction | `donorBuildingGbaup` | Liste de sélection |
|  |  | Mode de construction | `donorBuildingConstructionType` | Liste de sélection |
|  |  | Année de construction | `donorBuildingGbauj` | AAAA |
|  |  | Volume du bâtiment | `donorBuildingGvol` | Valeur numérique [m³] |
|  |  | Surface de plancher | `donorBuildingGarea` | Valeur numérique [m²] |
|  |  | Nombre d'étages complets | `donorBuildingGastw` | Valeur numérique |
| EGID et EGRID | Obligatoire | EGID | `donorBuildingEgid` | Texte libre (une ligne) |
|  |  | EGRID | `donorBuildingEgrid` | Texte libre (une ligne) |
| Accès | Obligatoire | Accès | `donorBuildingAccess` | Texte libre (plusieurs lignes) |
<!-- GENERIERT:ENDE -->

Pour chaque passeport d'élément, il faut saisir au minimum les informations qui figurent comme «Obligatoire» dans la colonne «Obligation» du tableau suivant. La colonne «Champ» recommande des champs appropriés parmi les [champs de données Éléments de réemploi](../dictionary/FR.md#champs-de-données-éléments-de-réemploi), qu'il convient d'utiliser pour indiquer ces informations.

La **quantité** des éléments doit être indiquée de manière précise. Une quantité vérifiée peut être signalée en inscrivant la même valeur dans «Quantité (min)» et «Quantité (max)».

Une **évaluation de la pollution** en vue du réemploi des éléments ne fait pas partie des exigences minimales des audits de réemploi niveau II. Le mandataire doit indiquer, dans chaque passeport d'élément, dans le champ «Diagnostic polluants» s'il existe pour les éléments concernés une évaluation de la pollution par un diagnostic polluants. Les indications complémentaires sur l'auteur et la date du diagnostic polluants ainsi que sur le type et le degré de pollution sont facultatives. Les conséquences d'un diagnostic polluants pour le réemploi d'un élément ne peuvent être interprétées que par des spécialistes des polluants.

Chaque passeport d'élément doit comporter au moins une **photo principale**. En outre, au moins deux autres photos devraient être prises pour compléter les informations utiles par des vues de détail ou d'ensemble. L'attribution des photos ou des autres annexes aux passeports d'élément correspondants devrait être assurée par une dénomination appropriée des fichiers.

Outre les champs obligatoires, d'**autres caractéristiques** peuvent être saisies dans des champs supplémentaires appropriés. Pour un échange de données optimal, il convient de privilégier les champs standardisés du répertoire des champs de données.

<!-- GENERIERT:START profil=stage-2 bereich=bauteile -->
**Tableau: informations à saisir par passeport d'élément dans l'Audit de réemploi niveau II**

| Information | Obligation | Champ | Clé | Format |
| --- | --- | --- | --- | --- |
| Désignation courte | Obligatoire | Désignation | `name` | Texte libre (une ligne) |
| ID de l'élément | Obligatoire | ID de l'élément | `componentId` | Texte libre (une ligne) |
| eCCC-Bât | Obligatoire | Code eCCC-Bât | `ebkphCode` | Liste de sélection |
|  |  | Désignation eCCC-Bât | `ebkphLabel` | Texte libre (une ligne) |
| Localisation dans le bâtiment source | Recommandé | Localisation dans le bâtiment source | `positionInDonorBuilding` | Texte libre (plusieurs lignes) |
| Indication précise de la quantité | Obligatoire | Quantité (min) | `quantityMin` | Valeur numérique |
|  |  | Quantité (max) | `quantityMax` | Valeur numérique |
|  |  | Unité | `unit` | Liste de sélection |
| Dimensions extérieures de l'élément ou dimensions pertinentes propres à la catégorie | Obligatoire | Dimension extérieure hauteur | `dimensionZ` | Valeur numérique [cm] |
|  |  | Dimension extérieure largeur | `dimensionY` | Valeur numérique [cm] |
|  |  | Dimension extérieure profondeur / longueur | `dimensionX` | Valeur numérique [cm] |
|  |  | Indications libres sur les dimensions | `dimensionNotes` | Texte libre (plusieurs lignes) |
| Au moins une catégorie de matériau | Obligatoire | Catégorie de matériau | `material` | Liste de sélection (choix multiple) |
| Autres indications sur le matériau | Obligatoire | Informations complémentaires sur le matériau | `materialNotes` | Texte libre (plusieurs lignes) |
| Informations complémentaires | Recommandé | Informations complémentaires | `details` | Texte libre (plusieurs lignes) |
| Un diagnostic polluants est-il disponible? | Obligatoire | Diagnostic polluants | `pollutantReport` | Liste de sélection |
| Évaluation de l'état | Obligatoire | État visuel | `visualCondition` | Liste de sélection |
|  |  | État fonctionnel | `functionalCondition` | Liste de sélection |
| Estimation de l'effort de démontage | Obligatoire | Effort de démontage | `demountability` | Liste de sélection |
| Recommandation pour ou contre un placement | Obligatoire | Recommandation placement | `recommendationDistribution` | Liste de sélection |
| Justification de la recommandation | Recommandé | Explication de la recommandation | `recommendationNotes` | Texte libre (plusieurs lignes) |
| Photo principale de l'élément | Obligatoire | Les fichiers d'images et autres annexes ne figurent pas dans le format de données tabulaire; ils sont à remettre séparément |  |  |
| Au moins deux autres photos d'ensemble ou de détail | Recommandé | Les fichiers d'images et autres annexes ne figurent pas dans le format de données tabulaire; ils sont à remettre séparément |  |  |
<!-- GENERIERT:ENDE -->

Les définitions et formats des champs de données figurent dans le [répertoire des champs de données](../dictionary/FR.md).

# Exigences relatives aux interfaces numériques

## But et champ d'application

Les exigences relatives aux interfaces numériques décrivent les conditions d'un échange de données standardisé entre différentes applications numériques ainsi qu'entre les acteurs impliqués dans le processus de réemploi.

L'objectif est un flux de données continu tout au long du processus de réemploi: de la saisie des éléments de réemploi dans les bâtiments sources au placement et à la logistique, jusqu'à la planification et à la documentation dans les bâtiments de destination.

Jusqu'à présent, le Swiss Inv met l'accent sur l'harmonisation de la saisie des éléments de réemploi au moyen de l'audit de réemploi et du jeu de données de base correspondant. Les autres étapes du processus, comme le placement, la logistique et la documentation, ne sont encore prises en compte que partiellement par des champs de données harmonisés dans le répertoire.

Les exigences peuvent être adaptées au fil du développement du Swiss Inv et des standards numériques ainsi qu'en raison d'exigences réglementaires. Cela concerne en particulier le développement des Digital Product Passports (DPP) ainsi que l'intégration dans le BIM.

## Exigences minimales et recommandations complémentaires

Une application numérique peut qualifier une interface de données de «compatible Swiss Inv» si elle remplit les exigences minimales du tableau suivant. En outre, une liste non exhaustive de mesures est recommandée pour une compatibilité étendue.

**Tableau: comparaison des exigences minimales et étendues relatives aux interfaces numériques**

| Thème | Exigences minimales | Compatibilité étendue |
| --- | --- | --- |
| Étendue des données | Import et export de tous les champs du jeu de données de base du Swiss Inv relatifs aux éléments de réemploi | Prise en charge d'autres champs standardisés du [répertoire des champs de données](../dictionary/FR.md) du Swiss Inv |
| Structure des données | L'import et l'export doivent être possibles au minimum sous la forme d'un tableau plat au format CSV selon RFC 4180 (virgule comme séparateur), prenant en charge les caractères accentués allemands et français (p. ex. codage UTF-8); les champs contenant des virgules, des guillemets ou des retours à la ligne sont placés entre guillemets doubles; la première ligne contient les titres uniques des champs (clés); l'étendue des champs exportés du jeu de données de base peut être réduite jusqu'à l'identification du passeport d'élément (ID de l'élément ou désignation); l'ordre des colonnes est libre; chaque ligne suivante correspond à un passeport d'élément | Pour un flux de données continu, une interface directe avec Excel ou IFC peut être judicieuse; pour garantir une identification univoque entre les systèmes, il est recommandé d'attribuer un UUID à chaque passeport d'élément; les champs relatifs aux bâtiments ou aux contacts peuvent être indiqués pour chaque passeport d'élément |
| Langue | Les clés définies dans le répertoire des champs de données doivent être prises en charge à l'import et à l'export; la prise en charge des traductions n'est pas requise | Les traductions allemandes et françaises des champs et des valeurs des listes de sélection peuvent être lues et écrites à l'import et à l'export; cela améliore la lisibilité humaine des données échangées, en plus de leur traitement automatique |
| Champs libres | Ne font pas partie des exigences minimales | Des champs supplémentaires non standardisés peuvent être ajoutés; ils devraient si possible suivre les conventions de nommage des clés; pour éviter des pertes de données lorsqu'une structure de données étendue est réduite au jeu de données de base, un mapping des informations d'autres champs vers des champs appropriés du jeu de données de base peut être pris en charge; par exemple, les informations des champs «Couleur» ou «Poids» peuvent être regroupées dans le champ «Informations complémentaires» |

# Répertoire des champs de données

## But et étendue

Le répertoire des champs de données définit les champs harmonisés dans Swiss Inv pour la description des éléments de réemploi dans les passeports d'élément. Il fixe pour chaque champ une clé technique unique (key), une traduction allemande et française, une définition ainsi que le format et, le cas échéant, les listes de sélection admises.

Le répertoire des champs de données constitue la base d'une saisie uniforme et d'un échange standardisé d'informations entre différents acteurs et applications numériques.

Il comprend des champs relatifs aux éléments ainsi qu'à d'autres objets de référence, par exemple les bâtiments sources ou les intervenants du projet. Le répertoire comprend un jeu de données de base et d'autres champs. Le jeu de données de base doit rester aussi constant que possible au fil du développement du Swiss Inv, tandis que les autres champs peuvent, le cas échéant, être révisés et étendus par petites étapes.

Les champs et définitions du répertoire servent à l'harmonisation. Ils ne déterminent pas dans tous les cas quand ou par qui une information doit être recueillie au cours du processus de réemploi. Le caractère contraignant et le domaine d'application de chaque champ découlent des exigences et des profils d'application respectifs de Swiss Inv.

Le [répertoire des champs de données](../dictionary/FR.md) complet, avec tous les champs et listes de sélection, est généré à partir des données de ce dépôt. Les champs du jeu de données de base y sont désignés comme «Noyau», les autres champs comme «Extension».

## Types de format

Les types de format indiqués dans le répertoire des champs de données sont expliqués dans la section [Formats](../dictionary/FR.md#formats) du répertoire.

## Conventions de nommage des clés

La structure du répertoire des champs de données suit des règles qui devraient être reprises pour l'extension ultérieure des champs ainsi que pour l'ajout libre d'attributs non standardisés.

- Chaque champ et chaque valeur d'une liste de sélection est identifié par une clé unique. La clé est en anglais et formatée en camel case.
- Chaque champ dispose d'une traduction allemande et française. Les traductions commencent par une majuscule, à l'exception des noms propres comme «eBKP-H», des unités comme «m²» et autres cas semblables.
- La clé d'un champ qui ajoute des informations ou des explications à un autre champ et qui admet du texte libre sur plusieurs lignes est formée de la clé du champ concerné et du suffixe «Notes».
- L'attribution d'un champ à une entité est indiquée par un préfixe. En l'absence de préfixe, le champ se rapporte à l'élément.

Exemples:

| Champ | Clé |
| --- | --- |
| Catégorie de matériau | `material` |
| Informations complémentaires sur le matériau | `materialNotes` |
| Nom de l'élément | `name` |
| Nom du projet | `projectName` |
| Nom du propriétaire du projet | `projectOwnerName` |
| Nom du propriétaire du bâtiment de destination | `receivingBuildingOwnerName` |

Liste non exhaustive de préfixes possibles:

| Entité | Préfixe |
| --- | --- |
| Projet | `project` |
| Bâtiment source | `donorBuilding` |
| Bâtiment de destination | `receivingBuilding` |
| Dépôt | `location` |
| Propriétaire | `owner` |
| Planificateur | `planner` |
| Mandant de l'audit de réemploi | `projectAuditClient` |
| Mandataire de l'audit de réemploi | `projectAuditor` |
| Position principale d'un élément | `parent` |
