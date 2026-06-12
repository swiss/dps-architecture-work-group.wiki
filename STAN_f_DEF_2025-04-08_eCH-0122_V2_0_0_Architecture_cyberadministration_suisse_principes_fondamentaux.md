<table style="width:93%;">
<colgroup>
<col style="width: 26%" />
<col style="width: 66%" />
</colgroup>
<tbody>
<tr>
<td><strong>Nom</strong></td>
<td>Architecture de la cyberadministration suisse: principes fondamentaux</td>
</tr>
<tr>
<td><strong>eCH-nombre</strong></td>
<td>eCH-0122</td>
</tr>
<tr>
<td><strong>Catégorie</strong></td>
<td>Norme</td>
</tr>
<tr>
<td><strong>Stade</strong></td>
<td>Implémenté</td>
</tr>
<tr>
<td><strong>Version</strong></td>
<td>2.0.0</td>
</tr>
<tr>
<td><strong>Statut</strong></td>
<td>Approuvé</td>
</tr>
<tr>
<td><strong>Date de décision</strong></td>
<td>2025-02-03</td>
</tr>
<tr>
<td><strong>Date de publication</strong></td>
<td>2025-04-08</td>
</tr>
<tr>
<td><strong>Remplace la version</strong></td>
<td>1.0.0 – Major Change</td>
</tr>
<tr>
<td><strong>Conditions préalables</strong></td>
<td>Aucune</td>
</tr>
<tr>
<td><strong>Annexes</strong></td>
<td>Aucune</td>
</tr>
<tr>
<td><strong>Langues</strong></td>
<td>Allemand (original), français (traduction)</td>
</tr>
<tr>
<td><strong>Groupe spécialisé</strong></td>
<td>SEAC</td>
</tr>
<tr>
<td><strong>Éditeur / distribution</strong></td>
<td><p>Association eCH, Räffelstrasse 20, 8045 Zurich</p>
<p>T 044 388 74 64 / <a href="http://www.ech.ch"><u>www.ech.ch</u></a> / <a href="mailto:info@ech.ch"><u>info@ech.ch</u></a></p></td>
</tr>
</tbody>
</table>

Condensé

La présente norme fournit une vue d’ensemble concise du système suisse de cyberadministration et propose un modèle de conception d’architecture pour un système encadrant la fourniture, par les autorités, de prestations aux citoyennes et citoyens, entreprises et autres partenaires. Elle s’articule autour d’une cartographie des capacités d’affaires des autorités suisses. Cette norme a le mérite de faciliter la tâche au moment de développer des architectures d’entreprise et informatiques comme GfbUA (architecture d’entreprise basée sur les capacités d’affaires).

Les prestations, les processus d’affaires et les objets d’affaires sont reliés aux capacités d’affaires. Les exigences des parties prenantes (groupes d’intérêt) à l’égard du système de prestations sont enregistrées de façon systématique. L’interopérabilité constitue une exigence majeure. Cette norme est alignée sur le cadre d’interopérabilité européen (EIF) et reprend la terminologie qui y est utilisée. La norme EIRA ( architecture de référence de l’interopérabilité européenne) est elle aussi appliquée. Les modèles d’architecture courants, basés sur une distinction entre architecture d’affaires et d’application, sont agrémentés d’une dimension supplémentaire, la couche sémantique dotée de certaines propriétés gages d’interopérabilité au niveau organisationnel et technique. Avec la couche sémantique, nous présentons le vocabulaire des principaux services publics comme principal candidat pour la mise à disposition de définitions structurées et normalisées pouvant être utilisées sur les portails de cyberadministration.

Le mode de notation utilisé en priorité est ArchiMate 3. La sémantique claire et les catégories des éléments prédéfinies sur ArchiMate permettent le regroupement des concepts et facilitent la description des relations entre les éléments de l’architecture.

La norme eCH-0122 doit être vue comme le point de départ de tous les autres documents relatifs du groupe spécialisé eCH SEAC pour la description de l’architecture de la cyberadministration suisse. Elle est destinée aux personnes et services chargés de la mise en œuvre de la cyberadministration à tous les niveaux de l’administration, ainsi qu’à l’ensemble des groupes spécialisés eCH en lien avec la classification des résultats de leurs travaux dans le contexte global de l’architecture de la cyberadministration suisse.

Table des matières

[1 Introduction [6](#introduction)](#introduction)

[1.1 Statut [6](#statut)](#statut)

[1.2 Champ d’application [6](#champ-dapplication)](#champ-dapplication)

[1.3 Plan du document [7](#plan-du-document)](#plan-du-document)

[1.3.1 Personnes physiques et autorités: interopérabilité [7](#personnes-physiques-et-autorités-interopérabilité)](#personnes-physiques-et-autorités-interopérabilité)

[1.3.2 Interopérabilité sémantique [7](#interopérabilité-sémantique)](#interopérabilité-sémantique)

[1.3.3 Principe Once-Only [8](#principe-once-only)](#principe-once-only)

[1.3.4 Principe One-Stop-Shop [8](#principe-one-stop-shop)](#principe-one-stop-shop)

[1.3.5 Niveaux administratifs [8](#niveaux-administratifs)](#niveaux-administratifs)

[1.3.6 Couches de service [9](#couches-de-service)](#couches-de-service)

[1.3.7 Domaine [9](#domaine)](#domaine)

[1.4 Travail pertinent [9](#travail-pertinent)](#travail-pertinent)

[2 Mission Statement [10](#mission-statement)](#mission-statement)

[3 Système suisse de (cyber)administration [10](#système-suisse-de-cyberadministration)](#système-suisse-de-cyberadministration)

[3.1 Objet et définition [10](#objet-et-définition)](#objet-et-définition)

[3.2 Parties prenantes [11](#parties-prenantes)](#parties-prenantes)

[3.3 Fourniture de prestations [12](#fourniture-de-prestations)](#fourniture-de-prestations)

[3.4 Fourniture et utilisation de prestations à plusieurs niveaux administratifs [21](#fourniture-et-utilisation-de-prestations-à-plusieurs-niveaux-administratifs)](#fourniture-et-utilisation-de-prestations-à-plusieurs-niveaux-administratifs)

[3.5 Processus générique [23](#processus-générique)](#processus-générique)

[3.6 Modèle d’information [24](#modèle-dinformation)](#modèle-dinformation)

[4 Cartographie des capacités d’affaires des autorités suisses et de leurs partenaires [28](#cartographie-des-capacités-daffaires-des-autorités-suisses-et-de-leurs-partenaires)](#cartographie-des-capacités-daffaires-des-autorités-suisses-et-de-leurs-partenaires)

[4.1 Définition de la terminologie et méthodologie [28](#définition-de-la-terminologie-et-méthodologie)](#définition-de-la-terminologie-et-méthodologie)

[4.2 Exigences envers le bénéficiaire de prestations: exigences envers les capacités d’affaires [29](#exigences-envers-le-bénéficiaire-de-prestations-exigences-envers-les-capacités-daffaires)](#exigences-envers-le-bénéficiaire-de-prestations-exigences-envers-les-capacités-daffaires)

[4.3 Capacités d’affaires du système de prestations des autorités [30](#capacités-daffaires-du-système-de-prestations-des-autorités)](#capacités-daffaires-du-système-de-prestations-des-autorités)

[4.4 Indépendance temporelle des capacités d’affaires [34](#indépendance-temporelle-des-capacités-daffaires)](#indépendance-temporelle-des-capacités-daffaires)

[4.5 Volatilité (de la liste) des capacités d’affaires [34](#volatilité-de-la-liste-des-capacités-daffaires)](#volatilité-de-la-liste-des-capacités-daffaires)

[5 Conception du système de cyberadministration suisse (architecture théorique) [35](#conception-du-système-de-cyberadministration-suisse-architecture-théorique)](#conception-du-système-de-cyberadministration-suisse-architecture-théorique)

[5.1 Structure d’organisation [35](#structure-dorganisation)](#structure-dorganisation)

[5.2 Interopérabilité [35](#interopérabilité)](#interopérabilité)

[5.2.1 Principes [35](#principes)](#principes)

[5.2.2 Niveaux d’interopérabilité [37](#niveaux-dinteropérabilité)](#niveaux-dinteropérabilité)

[5.3 Vocabulaire des principaux services publics [38](#vocabulaire-des-principaux-services-publics)](#vocabulaire-des-principaux-services-publics)

[6 Modèles d’architecture recommandées pour le système de cyberadministration suisse [39](#modèles-darchitecture-recommandées-pour-le-système-de-cyberadministration-suisse)](#modèles-darchitecture-recommandées-pour-le-système-de-cyberadministration-suisse)

[6.1 Résumé des modèles d’architecture [39](#résumé-des-modèles-darchitecture)](#résumé-des-modèles-darchitecture)

[6.2 Modèles de collaboration [40](#modèles-de-collaboration)](#modèles-de-collaboration)

[6.2.1 Modèle Provider Consumer (fournisseur-consommateur) [41](#modèle-provider-consumer-fournisseur-consommateur)](#modèle-provider-consumer-fournisseur-consommateur)

[6.2.2 Modèle Loaned Asset [43](#modèle-loaned-asset)](#modèle-loaned-asset)

[6.2.3 Modèle fédéral [45](#modèle-fédéral)](#modèle-fédéral)

[**6.2.3.1** **Cas de base** [46](#_Toc195274575)](#_Toc195274575)

[6.2.3.2 Exigences et présentations d’informations spécialisées [49](#exigences-et-présentations-dinformations-spécialisées)](#exigences-et-présentations-dinformations-spécialisées)

[6.2.3.3 Environnements fédéraux imbriqués [51](#environnements-fédéraux-imbriqués)](#environnements-fédéraux-imbriqués)

[6.2.4 Normalisation des modèles de données [52](#normalisation-des-modèles-de-données)](#normalisation-des-modèles-de-données)

[6.2.5 Adaptateur [53](#adaptateur)](#adaptateur)

[6.2.6 Point de terminaison numérique de l’administration (passerelle API, point de terminaison du domaine) [54](#point-de-terminaison-numérique-de-ladministration-passerelle-api-point-de-terminaison-du-domaine)](#point-de-terminaison-numérique-de-ladministration-passerelle-api-point-de-terminaison-du-domaine)

[6.2.7 Services agnostiques [55](#services-agnostiques)](#services-agnostiques)

[6.2.8 Stratification des services [56](#stratification-des-services)](#stratification-des-services)

[6.2.9 Once-Only [57](#once-only)](#once-only)

[6.2.10 One-Stop-Shop [58](#one-stop-shop)](#one-stop-shop)

[6.3 Modèle de technologie [64](#modèle-de-technologie)](#modèle-de-technologie)

[6.3.1 Catalogues de données – centralisation des métadonnées [64](#catalogues-de-données-centralisation-des-métadonnées)](#catalogues-de-données-centralisation-des-métadonnées)

[6.3.2 Registre de services fédéré (Federated Service Registry) [65](#registre-de-services-fédéré-federated-service-registry)](#registre-de-services-fédéré-federated-service-registry)

[6.3.3 Expressions canoniques, conventions de dénomination courantes [66](#expressions-canoniques-conventions-de-dénomination-courantes)](#expressions-canoniques-conventions-de-dénomination-courantes)

[6.3.4 Opérations précises [66](#opérations-précises)](#opérations-précises)

[6.3.5 Interventions idempotentes [67](#interventions-idempotentes)](#interventions-idempotentes)

[6.3.6 Abstraction des processus [68](#abstraction-des-processus)](#abstraction-des-processus)

[6.3.7 Orchestration [68](#orchestration)](#orchestration)

[6.3.8 Events [69](#events)](#events)

[6.3.9 Stockage des données et modèles de réplication [69](#stockage-des-données-et-modèles-de-réplication)](#stockage-des-données-et-modèles-de-réplication)

[7 Sécurité [70](#sécurité)](#sécurité)

[8 Exclusion de responsabilité - droits de tiers [70](#exclusion-de-responsabilité---droits-de-tiers)](#exclusion-de-responsabilité---droits-de-tiers)

[9 Droits d’auteur [70](#droits-dauteur)](#droits-dauteur)

[Annexe A – Références et bibliographie [71](#annexe-a-références-et-bibliographie)](#annexe-a-références-et-bibliographie)

[Annexe B – Collaboration et vérification [72](#annexe-b-collaboration-et-vérification)](#annexe-b-collaboration-et-vérification)

[Annexe C – Abréviations et glossaire [72](#annexe-c-abréviations-et-glossaire)](#annexe-c-abréviations-et-glossaire)

[Annexe D – Modifications par rapport à la version précédente [75](#annexe-d-modifications-par-rapport-à-la-version-précédente)](#annexe-d-modifications-par-rapport-à-la-version-précédente)

[Annexe E – Liste des illustrations [76](#annexe-e-liste-des-illustrations)](#annexe-e-liste-des-illustrations)

[Annexe F – Liste des tableaux [77](#annexe-f-liste-des-tableaux)](#annexe-f-liste-des-tableaux)

[Annexe G – Capacités d’affaires pour le traitement des affaires [78](#annexe-g-capacités-daffaires-pour-le-traitement-des-affaires)](#annexe-g-capacités-daffaires-pour-le-traitement-des-affaires)

Remarque

La formulation employée dans le présent document pour désigner les personnes est basée sur un usage inclusif. Elle repose sur le [<u>guide</u>](https://www.bk.admin.ch/bk/de/home/dokumentation/sprachen/hilfsmittel-textredaktion/leitfaden-zum-geschlechtergerechten-formulieren.html) de la Chancellerie fédérale. On recourt, selon la situation, à des doublets intégraux (citoyens et citoyennes), à des formulations impersonnelles (personne assurée), à des formes neutres du point de vue du genre (les assurés) ou à des périphrases dépourvues de référence à la personne. L’utilisation du masculin générique (citoyens) n’est plus admise. Les formes intégrales sont employées dans les textes continus, autrement dit les textes constitués de phrases rédigées. Les formes abrégées sont acceptées dans les passages de texte concis, les tableaux par exemple. On utilise alors la forme courte avec barre oblique, toutefois sans tiret (référent/e). Les points médians et autres caractères similaires sont proscrits.

# Introduction

## Statut

Approuvé: le document a été approuvé par le Comité des experts. Il a pouvoir normatif pour le domaine d’utilisation défini dans le domaine de validité donné.

## Champ d’application

La stratégie suisse de cyberadministration a pour but déclaré la coopération numérique des autorités avec leurs partenaires \[stratégie\]. En conséquence, la Confédération, les cantons et les communes doivent être en mesure de créer, de façon autonome, des modules de solution qui, une fois assemblés, constituent une offre de cyberadministration opérationnelle, facilement accessible et utilisable de manière efficace par les clients. Les autorités entre elles devraient pouvoir échanger des informations par voie numérique et les traiter sans rupture de supports. Dès lors que cela s’avère possible et judicieux, les solutions proposées doivent être utilisées à plusieurs reprises et les erreurs de construction évitées.

<figure>
<img src="./media/0122-fr-image1.png" style="width:3.86614in;height:3.84667in" />
<figcaption><p><span id="_Toc195274605" class="anchor"></span>Figure 1: Champ d’application</p></figcaption>
</figure>

Le présent document s’adresse à tous ceux et toutes celles qui planifient et pilotent le développement de la cyberadministration en Suisse ou dirigent les projets de cyberadministration. Il fournit une vue d’ensemble concise du système suisse de cyberadministration et présente, dans les grandes lignes, les réalisations possibles et la façon de le concevoir afin de remplir les exigences de la stratégie suisse de cyberadministration.

Les quatre premiers chapitres du document exposent le vocabulaire, les concepts et leurs relations avec un niveau d’abstraction relatif. Au cœur de cette section du document se trouve une cartographie des capacités d’affaires des autorités suisses susceptible de servir de point d’orientation commun pour l’état des lieux, la planification et le pilotage de la mise en place et du développement du système suisse de cyberadministration. La priorité y est donnée au déroulement de la procédure administrative et aux capacités d’affaires fondamentales qui sont nécessaires.

Les deux chapitres suivants introduisent la définition formelle de l’interopérabilité des affaires et technique entre les autorités à tous les niveaux administratifs, ainsi qu’entre les autorités et des tiers. Ces deux chapitres proposent des modèles d’architecture propres à résoudre, à tous les niveaux, nombre de problèmes d’intégration des systèmes et des données dans l’administration. Cette partie est forcément de nature technique et impose à la personne qui la lit de se prévaloir, pour quelques-unes des rubriques abordées, d’un bagage technique certain. Il n’en reste pas moins que les concepts exposés dans ces pages peuvent également être rendus accessibles à un large public. La description générale de la façon dont les principes Once-Only et One-Stop-Shop sont pris en charge par les modèles présentés est sans conteste l’un des temps forts du chapitre en question.

## Plan du document

Les concepts et les modèles d’architecture présentés et décrits dans le présent document peuvent être regroupés dans une seule et même *storyline*.

### Personnes physiques et autorités: interopérabilité

De nombreux individus (personnes physiques) interagissent de différentes manières avec les autorités de l’État. Ces interactions couvrent l’échange d’informations entre les deux parties. Les personnes physiques fournissent leurs données à caractère personnel et les autorités fournissent les prestations de services.

Chaque interaction peut impliquer la participation de plusieurs autorités. Ceci suppose qu’il existe des interdépendances et des interactions entre les autorités et que ces dernières doivent être en mesure de prendre part avec succès à ces interactions; cette capacité est ce que l’on appelle l’interopérabilité. L’interopérabilité peut prendre plusieurs formes. Dans ce cas de figure, de l’interopérabilité organisationnelle entre les organisations dépend le succès de leurs interactions.

### Interopérabilité sémantique

Une autorité qui demande p. ex. un acte de naissance part du principe qu’une autre autorité est apte à le lui délivrer et les deux donnent le même sens à cet acte. Cet acte sert de certificat pour les informations qu’elle contient. La délivrance et l’acceptation de l’acte de naissance requièrent une forme d’interopérabilité organisationnelle. L’interprétation et l’attribution de sens aux informations ont lieu à un autre niveau, la couche sémantique. La capacité à produire des interprétations communes et cohérentes des informations échangées entre organisations est appelée interopérabilité sémantique.

Dans ce contexte, nous présentons brièvement la candidature du vocabulaire des principaux services publics à la dotation générique et technologiquement neutre du niveau sémantique pour tous les modèles de service nationaux, régionaux et locaux.

### Principe Once-Only

Le principe Once-Only stipule que les données (y c. données à caractère personnel) sont saisies une fois et peuvent être transmises entre autorités avec le consentement de la personne physique. L’interopérabilité sémantique devient nécessaire au moment d’utiliser les informations collectées.

Les données (y c. à caractère personnel) peuvent être saisies dans le registre de l’autorité compétente, puis réutilisées, partagées ou diffusées par les systèmes d’autres autorités, pour autant que des mécanismes appropriés de réutilisation, d’échange et de diffusion soient en place. Ces mécanismes imposent la mise en œuvre de l’interopérabilité sémantique et l’octroi de l’autorisation correspondante. L’autorisation est également conditionnée par une compréhension commune des informations relatives à l’interopérabilité sémantique. L’interopérabilité sémantique joue un rôle primordial pour tous les aspects des transactions de personnes morales avec des autorités et pour la mise en pratique du principe Once-Only.

### Principe One-Stop-Shop

Toutes les entreprises sont soumises à la réglementation de la filière dans laquelle elles opèrent. Les entreprises qui opèrent dans différents pays sont tenues de respecter les règles de chacun de ces pays. Le principe One-Stop-Shop permet aux entreprises de traiter avec une autorité unique dans leur pays d’origine. L’autorité en question est responsable de la collecte, de l’application et du contrôle des règles en vigueur dans les autres pays dans lesquels opère l’entreprise.

Pour que cette formalité puisse être accomplie, les données relatives à l’entreprise, à sa gestion, à son mode de fonctionnement, à ses produits, etc. doivent être échangées avec les autorités étrangères. L’interopérabilité sémantique est critique à cet égard. Qui plus est, la consolidation, l’interprétation et l’application des règles fixées par les autorités étrangères supposent une interopérabilité au niveau de l’organisation, mais aussi de la législation. Le projet ainsi proposé pour le One-Stop-Shop est une preuve évidente de l’application des principes et des modèles d’architecture aux personnes, organisations et processus à l’échelle mondiale et pas uniquement en Suisse.

### Niveaux administratifs

La problématique gagne en complexité lorsque la cyberadministration intervient en appui à différents niveaux administratifs et dans différentes interactions au niveau fédéral, cantonal et communal. Les autorités à ces niveaux peuvent interagir entre elles ou avec leurs homologues internationaux aux fins de la fourniture des prestations ou de la contribution de personnes physiques, d’entreprises et d’autres organisations.

L’interopérabilité fait appel à des mécanismes supplémentaires comme le déclenchement et la gestion d’événements et de notifications, flux de travail, transformations de données avec adaptateurs, etc. Tout cela est somme toute réalisé par des personnes pour des personnes: les autorités, les prestataires et les bénéficiaires de prestations sont des acteurs, et chacun des acteurs peut jouer un ou plusieurs rôles.

### Couches de service

Les prestations de service de l’administration publique reposent majoritairement sur des solutions informatiques et sont bien souvent proposées sous forme de services numériques en ligne. Le concept d’interopérabilité est naturellement étendu au niveau technique des services numériques et permet l’intégration correcte des systèmes informatiques et des autorités publiques.

Nous allons voir que les services numériques sont organisés en couches permettant de bien distinguer les compétences, de diminuer la complexité de l’intégration et de standardiser les solutions offertes par l’administration publique.

### Domaine

Un domaine est un groupe de personnes partageant la sémantique d’un modèle. Les objets du monde réel sont représentés sur les objets du modèle entre lesquels on établit des relations. L’interopérabilité entre les domaines, tant au niveau organisationnel que technique, repose sur le postulat selon lequel les modèles de domaine sont compatibles du point de vue sémantique et traduisibles. D’un point de vue technique, l’on a pour cela recours à des modèles de données de communication qui élaborent une compréhension commune des objets, attributs et relations comme modèle de données conceptuel. D’autres normes eCH se chargent déjà de formuler de tels modèles de données et d’informations au caractère normatif, qui sont repris dans eCH-0122.

## Travail pertinent

Dans ce document, nous nous attachons principalement à dresser la liste de l’éventail des fonctions d’affaires offertes et appuyées par les autorités publiques, ainsi que des modèles d’architecture requis pour parvenir à un niveau d’interopérabilité raisonnable pour les interactions entre les autorités publiques pour la fourniture de ces fonctions.

L’approche retenue dans le présent document est fondée sur le cadre d’interopérabilité européen (EIF), l’architecture de référence de l’interopérabilité européenne (EIRA), les principes de l’orientation service et de l’architecture d’entreprise, sans oublier la stratégie de cyberadministration de la Suisse. Les principes et modèles d’architecture exposés dans le présent document ont été élaborés en conformité avec les principes et directives de la version 3.1.0 ou ultérieure de l’EIRA. Les principes et modèles d’architecture sont relativement stables et demeurent immuables, en phase avec le progrès technologique. Ils restent en outre cohérents avec les versions les plus récentes de l’EIRA (V6.1.0 en vigueur).

La modélisation fait l’objet d’une notation dans ArchiMate, une norme industrielle de l’Open Group sur la modélisation des architectures d’affaires et informatiques. La terminologie repose sur l’EIF, l’EIRA ainsi que les principes et modèles de l’orientation service. Il n’est pas rare que le jargon technique français puise dans la terminologie anglaise. Lorsque c’est le cas, nous prenons soin d’indiquer à la fois les termes français et anglais.

D’autres normes eCH ont pu influer sur certains des concepts développés dans ce document. De tels croisements sont maintenus à un niveau minimal et conformes aux attentes, en raison de l’existence d’un continuum dans le développement des concepts en cyberadministration.

# Mission Statement

Le système de cyberadministration suisse repose sur une infrastructure fédérale éclatée. Cette dernière met les prestations des autorités à disposition, par voie numérique, des partenaires externes et favorise la coopération numérique des autorités entre elles. Ce faisant, les partenaires externes, ou tout au moins la population, se voient proposer différents canaux d’accès. Les objectifs fixés sont les suivants:

1.  L’économie gère les échanges avec les autorités de manière numérique.

2.  Les autorités interagissent les unes avec les autres ainsi qu’avec d’autres partenaires dans le cadre de processus numériques optimisés.

3.  La population effectue ses transactions avec les autorités par voie numérique.

Dans le présent document, nous fournissons

- le contexte d’affaires accompagné de la définition des capacités d’affaires de l’administration et

- le contexte technique, avec la représentation des modèles d’architecture obligatoires pour l’intégration des systèmes à différents niveaux de l’organisation.

Par la suite, d’autres normes eCH se chargeront de spécifier plus avant les éléments de tels contextes.

# Système suisse de (cyber)administration

## Objet et définition

Le présent chapitre a pour objet d’étude le système suisse de (cyber)administration. La norme IEEE 1471 définit le système comme un assemblage de composants organisés en vue de remplir une fonction spécifique ou un ensemble de fonctions \[IEEE 1471\]. Si le système décrit ci-dessous est bien valable pour l’ensemble de l’administration suisse, le présent document se concentre toutefois sur la cyberadministration. Le terme cyberadministration a également été retenu en conséquence.

## Parties prenantes

Les parties prenantes sont des individus ou organisations qui défendent les intérêts et préoccupations (concerns) relatifs à l’architecture d’un système et qui affichent une certaine vision de l’architecture.

<figure>
<img src="./media/0122-fr-image2.png" style="width:6.88958in;height:4.17361in" />
<figcaption><p><span id="_Toc195274606" class="anchor"></span>Figure 2: Parties prenantes dans le système de cyberadministration suisse.</p></figcaption>
</figure>

Le système de cyberadministration suisse établit une distinction en trois groupes de parties prenantes:

- Les **autorités** sont chargées de fournir des prestations et d’orchestrer le processus de fourniture des prestations. Les groupes de parties prenantes associés sont le **personnel** et les **fournisseurs** des autorités.

- Les **personnes et organisations concernées** sont des personnes physiques, mais aussi des entreprises, fédérations, associations et autres organisations nationales et internationales, ainsi que les autorités qui demandent ou reçoivent des prestations des autorités. Ces parties prenantes peuvent elles aussi être concernées dès lors qu’elles ont des obligations à remplir vis-à-vis de l’État et des autorités ou qu’elles sont l’objet d’actes officiels.

- Les **partenaires** sont des organisations qui, en qualité de prestataires de services, œuvrent à la fourniture de prestations pour les personnes et organisations concernées.

Cette classification est affinée et expliquée plus en détail dans les sections qui suivent.

## Fourniture de prestations

Le modèle de fourniture de prestations s’inspire de l’architecture de référence de l’interopérabilité européenne \[EIRA\] et du [Modèle d’information pour le déroulement d’une affaire dans une administration interconnectée en Suisse](https://www.ech.ch/index.php/de/standards/39596). La notation s’effectue dans ArchiMate.

L’EIRA considère une prestation des autorités comme un «Public Service». Les autorités sont des Business Actors (BA) qui, dans le cadre de leur Business Role (BR) de prestataire, proposent et produisent des prestations prescrites par mandat, avec le concours de partenaires et dans le cadre de leurs compétences. La prestation, modélisée comme Business Service (BS) et comprise comme prestation de cyberadministration, sert (représentée dans ArchiMate comme Serving Relationship) le bénéficiaire de prestations (BR). Les bénéficiaires de prestations peuvent être des personnes physiques ou morales.

Les fonctions techniques des autorités sont modélisées dans la couche organisationnelle sous forme de Business Transactions (BT). Les prestations des autorités sont réalisées par ces fonctions techniques. Une fonction technique contient les processus d’affaires (PA) au sens d’une agrégation. Une fonction technique accède en lecture et en écriture à des informations d’affaires au moyen d’interactions d’affaires (BI). Ces interactions d’affaires peuvent être des activités dans des processus d’affaires qui utilisent les informations d’affaires. Un objet d’affaires est une partie intégrante des informations d’affaires contenant de l’information sur un objet du monde réel.

Les objets d’affaires sont des éléments qui structurent les informations d’affaires. Les documents et les fonds constituent des représentations d’informations d’affaires. Cela signifie en d’autres termes que les objets d’affaires peuvent également être représentés par des documents et des fonds. Un formulaire est une spécialisation de document et peut, à ce titre, représenter également des objets d’affaires.

La numérisation permet de réaliser tout ou partie des prestations des autorités au moyen de services numériques (prestations numériques).

Le positionnement de la prestation numérique en appui de la prestation des autorités et des fonctions et processus d’affaires représente un aspect majeur de l’architecture. La figure 3 illustre les relations entre les principaux éléments de l’architecture.

<figure>
<img src="./media/0122-fr-image3.png" style="width:5.66929in;height:2.66441in" />
<figcaption><p><span id="_Toc195274607" class="anchor"></span>Figure 3: Objets d’information concernant la fourniture de prestations</p></figcaption>
</figure>

Les relations illustrées par la figure 3 sont expliquées par les points d’énumération suivants du texte:

1.  Les prestations des autorités sont réalisées au travers de fonctions d’affaires et de processus d’affaires.

<!-- -->

4.  Si les fonctions d’affaires sont servies par des processus, elles peuvent toutefois être également des composants (activités) à l’intérieur d’un processus. À chaque étape, des interactions et des échanges d’informations ont lieu entre les personnes et les équipes à différents niveaux des organisations et, éventuellement, avec différentes fonctions.

5.  Les fonctions d’affaires (et donc les processus d’affaires) peuvent être appuyées par d’autres prestations d’affaires ou numériques.

6.  Les prestations numériques peuvent être des réalisations de prestations des autorités.

7.  Les prestations numériques peuvent appuyer ou servir les fonctions d’affaires ou les processus d’affaires.

8.  Les prestations numériques peuvent appuyer ou servir d’autres prestations numériques.

9.  Le prestataire rend possible la fourniture et le fonctionnement de la prestation.

10. Le prestataire peut être responsable d’un service numérique.

11. Les informations d’affaires sont importantes à la bonne exécution d’une prestation.

12. Les processus d’affaires et les fonctions d’affaires ont accès aux informations d’affaires : les informations d’affaires sont créées et traitées dans le cadre de processus d’affaires.

13. Les informations d’affaires sont constituées d’objets d’affaires. Les objets d’affaires sont des unités conceptuelles qui revêtent une certaine importance dans le cadre des processus de prestations des autorités.

14. La principale représentation des informations d’affaires repose sur des documents et jeux de données. Les représentations de documents et de jeux de données englobent un large éventail de classifications, dont des formulaires, des publications, des feuilles de calcul, des organigrammes, etc.

15. Dans le monde numérique, tous les objets d’affaires et leurs représentations sont mis en œuvre comme données.

16. Tous les acteurs modélisés sont de potentiels utilisateurs des éléments qui prennent part à la fourniture de prestations. Les acteurs peuvent favoriser ou exécuter les prestations. Cette classification des acteurs n’est pas présentée de manière explicite dans le modèle; dans le reste du document, la distinction entre les deux catégories est néanmoins implicite.

Dans la description des relations introduites proposée ci-dessus, l’on constate l’existence de dépendances hiérarchiques et d’imbrications des processus et fonctions au cœur de l’administration publique (deuxième point). Un exemple simple tiré du secteur de la santé et de la finance offre une bonne illustration de ce cas de figure: les processus de gestion d’une pandémie par les autorités peuvent impliquer l’analyse de données statistiques en rapport avec la propagation de la maladie ou l’aide financière accordée aux entreprises en proie aux difficultés provoquées par la crise sanitaire. Ces fonctions sont assurées par d’autres processus et intègrent d’autres fonctions servant à collecter, vérifier, combiner, analyser, corriger, corréler et annoncer les données d’un cas ou à octroyer des crédits aux PME demandeuses d’un soutien financier. On retrouve des dépendances hiérarchiques semblables dans l’ensemble des domaines de l’administration publique, y compris la justice, la sécurité publique, l’éducation, la mobilité, etc.

Les futurs projets mettront à disposition des implémentations standardisées de manière concrète pour les prestations numériques pour l’administration, sur la base des relations évoquées précédemment. Les concepts sont définis dans le tableau ci-dessous. La première colonne présente le terme, la troisième colonne la définition de chacun de ces termes. La deuxième colonne contient un acronyme de l’élément ArchiMate utilisé pour le terme en question dans les modèles de ce document. Ainsi BA désigne un Business Actor, BR un Business Role, Rp une représentation, etc.

<table>
<caption><p><span id="_Toc195274646" class="anchor"></span>Tableau 1: Concepts mise en œuvre des prestations numériques</p></caption>
<colgroup>
<col style="width: 18%" />
<col style="width: 14%" />
<col style="width: 67%" />
</colgroup>
<thead>
<tr>
<th>Terme</th>
<th>Acronyme</th>
<th>Définition</th>
</tr>
</thead>
<tbody>
<tr>
<td><em>Autorité</em></td>
<td>BA</td>
<td>Organe de l’État (Confédération, canton) ou d’une entité administrative indépendante (district, commune) qui assume des tâches de l’administration publique de l’État ou de l’entité administrative et qui représente celle-ci à l’extérieur dans le domaine de compétence affecté. Les autorités sont des organisations établies juridiquement qui appartiennent au pouvoir législatif, exécutif ou judiciaire.</td>
</tr>
<tr>
<td><em>Personne physique</em></td>
<td>BA</td>
<td>Un <strong>sujet de droit</strong>, qui est un être humain qui exerce des droits civiques et remplit des devoirs civiques au sens des art. 6 et 9 Cst. et qui apparaît dans le traitement du cas d’affaires en qualité de sujet: une personne physique ayant des droits et des obligations, qui exerce une activité en qualité d’individu.</td>
</tr>
<tr>
<td><em>Entreprise</em></td>
<td>BA</td>
<td><p>Une <strong>organisation</strong> dont l’action est dictée par un objectif de gain commercial. Une entreprise représente la plus petite combinaison d’unités légales (unités ayant des droits et des obligations) qui produit des biens et des prestations de services et qui jouit d’une certaine liberté de décision quant à l’utilisation des ressources qu’on lui alloue.</p>
<p>Une entreprise exerce donc une activité. Les entreprises sont constituées d’une ou de plusieurs unités locales (entreprise principale et établissements).</p></td>
</tr>
<tr>
<td><em>Prestation / prestation des autorités</em></td>
<td>BS</td>
<td><p>Le résultat de l’action de l’État dans le domaine de l’administration publique de l’exécution, qu’une autorité chargée de l’exécution de tâches publiques ou un sujet habilité par cette autorité fournit à des bénéficiaires de prestations.</p>
<p>Une prestation, également appelée <strong>prestation publique, service</strong> ou <strong>produit</strong>, est une offre qu’une autorité fournit dans le cadre de ses compétences, conformément au mandat légal, à des personnes physiques, des entreprises ou la population et à l’économie suisse dans son ensemble.</p>
<p>Le terme <strong>produit</strong> est un quasi-synonyme principalement utilisé dans la gestion axée sur les résultats (GAR), la définition des produits correspondants n’étant généralement pas liée aux documents eCH déterminants pour la cyberadministration.</p></td>
</tr>
<tr>
<td><em>Prestataire</em></td>
<td>BR</td>
<td>Sujet impliqué dans le déroulement d’un cas d’affaires dans le rôle de producteur d’une prestation. Dans le système de cyberadministration suisse, ce sont les autorités et leurs partenaires.</td>
</tr>
<tr>
<td><em>Bénéficiaire de prestations</em></td>
<td>BR</td>
<td><p>Une personne physique ou une entreprise qui sollicite des prestations auprès des autorités publiques. Les sujets qui participent à l’exécution d’une transaction dans le rôle de bénéficiaire d’une prestation peuvent être eux-mêmes des autorités ou des personnes physiques ou morales externes.</p>
<p>Les bénéficiaires de prestations sont également appelés clients. La «métaphore du client» ne s’applique toutefois pas de manière appropriée aux bénéficiaires de prestations publiques lorsque l’obtention de prestations publiques est prescrite en vertu de droits et d’obligations sanctionnés. Cela signifie que pour certaines prestations, le bénéficiaire de prestations peut accepter le résultat de la prestation, tandis que pour d’autres, il doit l’accepter.</p>
<p>Aucune distinction n’est faite entre les deux cas dans la présente norme. L’architecture ne dépend pas de la finalité des prestations.</p></td>
</tr>
<tr>
<td><em>Partie prenante</em></td>
<td>MS</td>
<td><p>Une partie prenante est le rôle d’un individu, d’une équipe ou d’une organisation (ou de catégories de ces derniers) qui défend ses intérêts dans l’administration publique.</p>
<p>Une partie prenante s’intéresse à un ou plusieurs égards vis-à-vis de l’administration publique. Afin d’orienter les efforts vers de tels intérêts et préoccupations, les parties prenantes peuvent modifier, fixer ou souligner des objectifs.</p>
<p>Les parties prenantes peuvent également s’influencer mutuellement.</p>
<p>Le Conseil fédéral, le parlement, les administrations cantonales, les offices, les citoyennes et citoyens, les entreprises, les partenaires, etc. sont tous des exemples de parties prenantes.</p></td>
</tr>
<tr>
<td><em>Personnes concernées</em></td>
<td>MB</td>
<td>Les personnes concernées sont les parties prenantes qu’affectent les résultats des activités (ou de l’inactivité) de l’administration. Les bénéficiaires de prestations sont des parties prenantes concernées.</td>
</tr>
<tr>
<td><em>Objectif</em></td>
<td>MG</td>
<td><p>Un objectif représente une déclaration d’intention générale, une direction ou un état final souhaité pour l’administration publique et les groupes d’intérêt.</p>
<p>Un objectif peut par principe représenter tout ce qu’une partie prenante souhaite, comme un fait ou la valeur d’un service par exemple. Les exemples d’objectifs sont notamment: réduire les temps d’attente aux guichets, accorder des remises, lancer des services en ligne, etc.</p>
<p>Les objectifs sont atteints via des prestations ou des combinaisons de prestations.</p></td>
</tr>
<tr>
<td><em>Capacité d’affaires</em></td>
<td>BT</td>
<td><p>Une capacité d’affaires correspond à la capacité d’un système à donner des résultats (outcomes) qui servent à atteindre un objectif (goal) ou représentent une valeur (value) [ArchiMate], en réalisant une prestation (public service) [EIRA].</p>
<p>Les capacités d’affaires sont réalisées par les processus d’affaires et accèdent aux informations d’affaires (objets d’affaires). [GfbUA].</p></td>
</tr>
<tr>
<td><em>Fonction d’affaires, fonction<br />
technique</em></td>
<td>BT</td>
<td><p>Une fonction d’affaires ou technique est une compilation de comportements d’affaires reposant sur un jeu sélectionné de critères. Il est généralement question de ressources d’affaires et/ou de compétences requises. Une fonction d’affaires est étroitement liée à une organisation, sans qu’elle ne soit pour autant réglementée par l’organisation. Une fonction d’affaires regroupe des processus reposant sur les ressources d’affaires requises, les capacités, les compétences, les connaissances, etc. Il existe entre les processus d’affaires et les fonctions d’affaires une relation N-N potentielle.</p>
<p>Une fonction d’affaires apporte une valeur ajoutée du point de vue économique. Les unités d’organisation ou les applications peuvent coïncider avec les fonctions d’affaires en raison de leur regroupement spécifique d’activités d’affaires.</p></td>
</tr>
<tr>
<td><em>Processus d’affaires</em></td>
<td>BP</td>
<td><p>Un processus d’affaires représente l’enchaînement d’activités d’affaires qui aboutit à un résultat précis, tel un ensemble de produits ou de prestations [ArchiMate].</p>
<p>Des processus complexes comprennent des activités qui proposent différentes fonctions. Un processus d’affaires est constitué d’une série de fonctions d’affaires. Un processus est donc une structure dont les éléments sont des activités, des organismes exécutants, des prestations d’autres processus, des ressources matérielles et des informations, les activités étant alors associées par des relations de suivi. Leurs dimensions temporelles, spatiales et quantitatives sont en outre précisées. Un processus compte un événement initial et final définis. Le résultat («output») d’un processus est une prestation ou un produit.</p></td>
</tr>
<tr>
<td><em>Interaction d’affaires</em></td>
<td>BI</td>
<td>Une interaction d’affaires s’apparente à un processus d’affaires et/ou une fonction d’affaires. Un processus et/ou une fonction est réalisé/e par un seul rôle, une interaction est mise en œuvre par une collaboration entre plusieurs rôles.</td>
</tr>
<tr>
<td><em>Information d’affaires</em></td>
<td>BO</td>
<td>Données dont le contenu transmet une signification définie. Les informations spécifiques à une affaire sont limitées par le domaine de compétence de l’autorité concernée. Ce point est prévu par la loi.</td>
</tr>
<tr>
<td><em>Objet d’affaires</em></td>
<td>BO</td>
<td>Informations qui sont créées, traitées et communiquées comme entité du point de vue de l’affaire.</td>
</tr>
<tr>
<td><em>Document</em></td>
<td>Rp</td>
<td><p>Une collecte close, pouvant être traitée comme unité, de données préparées comme un tout, qui est présentée sous une forme intelligible pour les êtres humains, en y associant un modèle de données sémantique et un formatage. Les documents peuvent avoir plusieurs relations avec d’autres documents, dont des références, des traductions, des versions, des transformations de format, etc.</p>
<p>Les documents physiques au format papier ont également besoin d’une infrastructure informatique (imprimantes, scanners, etc.).</p></td>
</tr>
<tr>
<td><em>Formulaire</em></td>
<td>Rp</td>
<td>Un type particulier de documents préremplis ou pré-imprimés. Les formulaires peuvent également proposer des aides ou des instructions de remplissage pour des contextes d’affaires précis. De plus en plus souvent, des informations sont également transmises sous forme de données prévues uniquement pour être traitées de manière automatisée. Les données saisies dans les formulaires, censées être traitées automatiquement, doivent être extraites des formulaires.</td>
</tr>
<tr>
<td><em>Représentation numérique / fichier numérique</em></td>
<td>Rp</td>
<td><p>Les représentations (p. ex. messages ou documents) sont les supports perceptibles d’informations se rapportant à des objets d’affaires. Il existe plusieurs manières de classer les représentations, en fonction par exemple du support (électronique/numérique, papier, audio, etc.) ou du format (formulaire web, PDF, XML, etc.) ou encore du modèle et de la structure (hiérarchique, relationnel, etc.).</p>
<p>Un objet d’affaires peut avoir plusieurs représentations différentes. Une même représentation peut en outre prendre part à la réalisation d’un ou de plusieurs objets d’affaires.</p></td>
</tr>
<tr>
<td><em>Données / base de données</em></td>
<td>DO</td>
<td>Une quantité exhaustive de données gérées sous forme d’unité, prévue pour être traitée de manière automatisée. Les données brutes ne contiennent aucun formatage susceptible d’améliorer leur lisibilité.</td>
</tr>
<tr>
<td><em>Prestation numérique</em></td>
<td>DS</td>
<td><p>Une prestation numérique (service d’application dans ArchiMate) met à disposition la fonctionnalité des applications et des composants d’application de son environnement. Cette fonctionnalité est accessible via une ou plusieurs interfaces d’application.</p>
<p>Une prestation numérique est réalisée par une ou plusieurs fonctions d’application, qui sont exécutées par les composants d’application. Les prestations numériques demandent, utilisent et produisent des corpus de données.</p>
<p>Les prestations numériques ont une pertinence en matière d’affaires et servent des processus d’affaires, des fonctions techniques, des interactions d’affaires, etc.</p></td>
</tr>
<tr>
<td><em>Interface numérique</em></td>
<td>DI</td>
<td><p>Une interface numérique (interface d’application) représente un point d’accès où les services d’application sont mis à la disposition d’un utilisateur, d’un autre composant d’application ou d’un service technologique.</p>
<p>Une interface d’application spécifie comment l’on peut accéder à la fonctionnalité d’une application. Une interface d’application rend les prestations numériques (services numériques) disponibles pour l’environnement concerné. Une prestation numérique peut être fournie via différentes interfaces. L’inverse est également vrai: une interface peut servir à fournir plusieurs prestations numériques.</p></td>
</tr>
<tr>
<td><em>Service technologique</em></td>
<td>TS</td>
<td>Un service technologique fournit la fonctionnalité d’une plateforme technologique afin d’appuyer les applications logicielles. L’accès à cette fonctionnalité se fait via une ou plusieurs interfaces technologiques. Les plateformes technologiques sont constituées de composants matériels et logiciels qui se chargent de fournir les services technologiques. Un service technologique peut demander, utiliser et produire des artefacts techniques.</td>
</tr>
<tr>
<td><em>Artefact</em></td>
<td>TA</td>
<td><p>Un artefact représente un élément de données utilisé ou créé par le fonctionnement d’un système informatique.</p>
<p>De manière générale, les artefacts modélisent des fichiers, des messages et des produits logiciels comme des fichiers source, des scripts exécutables, des bases de données sous forme de tableaux, des documents, etc.</p></td>
</tr>
</tbody>
</table>

Les relations entre les parties prenantes et les personnes ou organisations concernées, avec leurs objectifs, leurs résultats et leurs effets, ainsi que leur mise en œuvre par les prestations et les rôles d’affaires correspondants, sont modélisées dans la [Figure 4](#_Ref171420145). Le modèle est représenté deux fois: la première instance du modèle est une forme étendue qui représente, de manière explicite, l’intégralité des relations entre les éléments. La seconde instance du modèle est sa forme compacte, dans laquelle les relations sont implicites dans les encapsulations spatiales. Dans la suite du document, c’est la forme compacte qui est suivie pour l’ensemble des modèles.

La figure 4 illustre un exemple concret tiré du secteur de la santé: des organisations partenaires (caisses-maladie) sont impliquées comme parties prenantes et des personnes physiques comme parties concernées (en qualité de patients par exemple).

<figure>
<img src="./media/0122-fr-image4.png" style="width:4.72441in;height:3.32166in" />
<figcaption><p><span id="_Ref171420145" class="anchor"></span>Figure 4 Parties prenantes, objectifs et personnes concernées</p></figcaption>
</figure>

<figure>
<img src="./media/0122-fr-image5.png" style="width:5.90551in;height:1.66748in" />
<figcaption><p><span id="_Toc195274609" class="anchor"></span>Figure 5 Parties prenantes, objectifs et personnes concernées: exemple Assurance-maladie</p></figcaption>
</figure>

## Fourniture et utilisation de prestations à plusieurs niveaux administratifs

Un autre exemple permet d’entrer dans les interactions et les flux de données entre les différents niveaux de l’administration publique.

<figure>
<img src="./media/0122-fr-image6.jpeg" style="width:6.88958in;height:4.15764in" />
<figcaption><p><span id="_Toc195274610" class="anchor"></span>Figure 6: Parties prenantes, objectifs et personnes et organisations concernées : processus de permis de construire</p></figcaption>
</figure>

Un processus de permis de construire avec, de façon schématique/à titre d’exemple, deux organismes spécialisés, le bureau local du registre foncier et l’office cantonal de l’environnement, tel qu’il est également simulé sur la figure 5, comporte par principe les étapes suivantes:

1.  Le requérant dépose une demande de construction auprès de l’autorité locale, qui comprend un formulaire de base et une liasse de documents pour l’accompagner.

2.  L’autorité locale de la construction de la commune s’assure que la documentation est bien complète. Elle répond elle-même localement à certaines questions relevant de la réglementation locale sur la construction et le plan de zone et transmet le dossier au bureau local du registre foncier.

3.  Le bureau local du registre foncier vérifie dans ses dossiers et informations l’existence de charges spécifiques ou d’un cadre juridique sur l’immeuble/le bien-fonds – il peut s’agir par exemple d’un droit de construction plus rapprochée d’un voisin. Ils en font part en retour au service local des bâtiments, qui prend ensuite en compte ces informations dans son évaluation subséquente de la demande.

4.  L’étape suivante du processus consiste à transmettre le dossier aux services spécialisés complémentaires, qui peuvent être locaux ou cantonaux, comme dans notre exemple (l’office de l’environnement). On trouve cependant aussi des organismes comme la Conférence des personnes handicapées (une association) ou, en présence d’une ligne à haute tension par exemple, des organismes nationaux comme Swissgrid.

5.  Ces organismes externes étudient la demande de permis de construire et font part au service local des bâtiments de leur évaluation et des conditions à remplir afin d’obtenir un permis.

6.  Le service local des bâtiments traite les retours collectés pour prendre une décision de construction aboutissant à un permis de construire.

7.  Le permis de construire est délivré au requérant et autorise la construction.

Il ressort clairement de ce modèle que les offices au sein de l’administration publique peuvent jouer à la fois le rôle de prestataire et de bénéficiaire de prestations. Dans cet exemple, la commune propose des prestations aux personnes et organisations concernées et consomme des prestations de l’administration cantonale.

Notre modèle peut être étendu à diverses catégories d’acteurs. On distingue deux types de personnes et organisations concernées. Le requérant (client primaire qui obtient ensuite l’autorisation de construire) et l’émetteur de la demande (personne ou organisation concernée par la construction, tel un voisin dont le service des bâtiments défend également les intérêts). Les processus ne suivent pas le même déroulement pour les deux bénéficiaires de prestations.

**Remarques:**

1.  Les éléments ArchiMate acteur d’affaires (Business Actor), rôle d’affaires (Business Role) et objet d’affaires (Business Object) sont utilisés au sens où l’entend ArchiMate. Les prestataires et les bénéficiaires de prestations sont des rôles d’affaires (Business Roles). Le prestataire correspond au rôle des acteurs d’affaires (Business Actors) «Autorité» et «Partenaire». La prestation est modélisée dans ArchiMate comme Business Service.

2.  Nous avons fait en sorte que la modélisation présentée ici soit compatible sur le plan sémantique avec le modèle EIRA ( architecture de référence de l’interopérabilité européenne).

## Processus générique

La fourniture de prestations des autorités peut être modélisée comme capacité d’affaires ou processus d’affaires.

Dans ce document, nous mettons à disposition le modèle qui pose les prestations de services comme réalisations des capacités d’affaires et des objectifs administratifs. Ces capacités d’affaires et objectifs administratifs sont définis par la législation. <img src="./media/0122-fr-image7.png" style="width:6.10236in;height:5.58495in" />

<span id="_Toc195274611" class="anchor"></span>Figure 7 Modèle de données du traitement des affaires

## Modèle d’information

Le modèle d’information représente un élément central de l’architecture de l’administration publique. La norme IAM \[eCH-0107\] introduit un modèle d’information conceptuel reposant sur UML. Concernant les objets d’affaires, l’on a recours au schéma de distinction suivant.

Les **objets du monde réel** sont des objets et des personnes qui existent réellement.

Les **entités virtuelles** sont des objets d’affaires UML ou Business Objects selon la terminologie ArchiMate, qui représentent des objets du monde réel.

Les **éléments d’information** sont les jeux de données qui décrivent les objets du monde réel.

Les **objets d’interface** sont des jeux de données qui sont échangés entre domaines et contiennent une vue des données de l’objet du monde réel pertinente dans tous les domaines concernés par la communication.

<figure>
<img src="./media/0122-fr-image8.png" style="width:6.30069in;height:1.97361in" />
<figcaption><p><span id="_Toc195274612" class="anchor"></span>Figure 8: Schéma de distinction</p></figcaption>
</figure>

**Exemple:**

Ce schéma de distinction peut être appliqué aux sujets.

<figure>
<img src="./media/0122-fr-image9.png" style="width:6.09375in;height:2.84028in" />
<figcaption><p><span id="_Toc195274613" class="anchor"></span>Figure 9: Modèle de coopération entre les organisations.</p></figcaption>
</figure>

Les sujets dans cet exemple sont des personnes physiques ayant une existence réelle et la capacité d’agir. Ces personnes possèdent des caractéristiques comme leur âge, leur sexe, leur taille ou la couleur de leurs yeux. Au niveau de la sémantique, à chaque sujet peuvent être attribuées une ou plusieurs identités numériques qui le représentent dans les différents systèmes informatiques. Les propriétés du sujet sont représentées comme attributs; les éléments d’information seraient les jeux de données correspondants dans les bases de données des systèmes informatiques. Au niveau de l’interface, l’identificateur d’une identité numérique garantit la singularité et l’attribution sans ambiguïté. La confirmation d’attribut (Attribute Assertion) permet de comparer les attributs avec les caractéristiques réelles à des fins d’authentification.

<table style="width:91%;">
<caption><p><span id="_Toc195274647" class="anchor"></span>Tableau 2: Modèle d’information</p></caption>
<colgroup>
<col style="width: 21%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr>
<th>Titre</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><em>Sujet</em></td>
<td>Un sujet est une unité d’affaires et peut englober des entités hors du périmètre de l’organisation proprement dite: des personnes physiques, des entreprises et des partenaires par exemple. Le personnel, les départements et les unités d’affaires sont autant d’exemples de sujets dans l’administration publique.</td>
</tr>
<tr>
<td><em>Organisation</em></td>
<td><p>Une personne physique ou morale qui bénéficie d’une prestation d’une autorité publique (certains parlent dans ce contexte de «clients») ou qui peut ou doit bénéficier d’une prestation publique d’une autorité en vertu de droits et obligations sanctionnés. Dans le cadre du devoir légal de collaborer, elle doit, dans certaines circonstances, prendre part à la production des prestations. Les partenaires sont:</p>
<p>Autorité</p>
<p>Partenaire externe – une personne physique ou morale, organisation ou autorité étrangère, qui sollicite des prestations auprès d’une autorité suisse.</p></td>
</tr>
<tr>
<td><em>Identité</em></td>
<td>Une prestation qu’une autorité fournit, dans le cadre de sa compétence conformément à leur mandat légal, à différents partenaires ou à la population et à l’économie suisse dans son ensemble.</td>
</tr>
<tr>
<td><em>Adresse</em></td>
<td><p>Définition de l’autorité responsable de la fourniture d’une prestation. En fonction des conditions-cadres (lieu de domicile de la personne concernée par exemple), différentes autorités peuvent se partager la compétence d’une même prestation.</p>
<p>L’adresse d’une personne physique est utilisée par les autorités selon différents niveaux d’abstraction ou de détail, en fonction de la portée de leurs processus.</p></td>
</tr>
<tr>
<td><em>Éléments actifs, passifs et comportementaux dans ArchiMate</em></td>
<td><p>Les éléments actifs dans ArchiΜate font référence aux entités qui structurent un système ou sont en mesure d’accomplir des choses.</p>
<p>Les éléments comportementaux renvoient à leurs actions ou à leur comportement.</p>
<p>Les éléments passifs indiquent que d’autres éléments peuvent utiliser les informations et leurs représentations.</p></td>
</tr>
</tbody>
</table>

***Remarque***

Le concept de Self Sovereign Identity (SSI) n’est pas traité dans ce document. Cependant, le modèle exposé dans le présent document peut servir à modéliser différentes architectures avec des identités numériques.

**Modélisation du mandat**

<figure>
<img src="./media/0122-fr-image10.png" style="width:6.85039in;height:5.20594in" />
<figcaption><p><span id="_Toc195274614" class="anchor"></span>Figure 10 Business et élément d’application du mandat</p></figcaption>
</figure>

Nous avons jusqu’à présent travaillé avec deux dimensions: l’une avec des éléments actifs, passifs et comportementaux (Behavior Elements) et l’autre avec des éléments d’affaires et d’application. La première de ces dimensions peut englober également des éléments de motivation et de stratégie de haut niveau afin de conjuguer les objectifs de gestion (élément de motivation) et les capacités d’affaires et la chaîne de création de valeur aux prestations d’affaires et numériques et aux acteurs d’affaires. Les éléments sont attribués à ces deux dimensions sur la base de critères syntaxiques: un élément actif dans un modèle l’est dans tous les modèles; un élément d’application dans un modèle l’est dans tous les modèles; et ainsi de suite pour les éléments passifs, les éléments d’affaires, etc.

Nous apportons à ce stade une troisième dimension visant à conférer aux éléments une certaine sémantique dans différents contextes architecturaux. Cela s’effectue par l’introduction d’une nouvelle couche, la couche sémantique.

Les éléments sémantiques revêtent une grande importance pour la modélisation et la vérification de l’interopérabilité des prestations d’affaires et numériques et de l’association souple entre prestations et systèmes. La couche sémantique peut contenir des éléments issus de l’affaire, de l’application et de l’infrastructure.

Il est important de noter que la couche sémantique couvre la sémantique et les représentations des informations d’affaires et des données d’application. Dès lors, la couche sémantique contient uniquement des éléments passifs. Nous pouvons ainsi gérer la portée du niveau sémantique pour en préserver la simplicité.

Ceux-ci, tous les éléments actifs ou comportementaux et le reste des éléments passifs font partie des autres couches. Certains éléments de motivation, comme les exigences (fonctionnelles et non fonctionnelles) et les conditions limites (constraints), peuvent également figurer dans la couche sémantique.

La couche sémantique peut contenir des objets d’affaires, des représentations, des données et des artefacts. Les processus, fonctions, services (Business et Digital), personnes, unités organisationnelles, composants, applications, etc. ne font pas partie de la couche sémantique.

<figure>
<img src="./media/0122-fr-image11.png" style="width:6.69291in;height:5.76768in" />
<figcaption><p><span id="_Toc195274615" class="anchor"></span>Figure 11 Couches sémantiques et techniques du document</p></figcaption>
</figure>

# Cartographie des capacités d’affaires des autorités suisses et de leurs partenaires

## Définition de la terminologie et méthodologie

Une capacité d’affaires est une aptitude que possède une organisation, une personne ou un système. Elle est habituellement mise en œuvre par toute une série de technologies, de processus (d’affaires) et d’équipes dans une ou plusieurs organisations (voir \[TOGAF\]). La description et l’analyse des capacités d’affaires constituent un point de départ idéal pour statuer sur les besoins des porteurs d’affaires en lien avec la réalisation dans le domaine de l’informatique et de la télécommunication (TIC).

Dans le cadre du développement du modèle d’architecture, les capacités d’affaires constituent des éléments centraux de réduction des dépendances et de la complexité. Les capacités d’affaires sont déduites des prestations et des processus d’affaires (cf. \[ArchGov\]).

Dans la suite du document, nous exposons les capacités d’affaires dont doivent se prévaloir les partenaires désireux d’utiliser les prestations des autorités, et une vue d’ensemble de l’intégralité des capacités devant être couvertes par les autorités suisses. Tous sont potentiellement concernés par l’objectif de la stratégie suisse de cyberadministration qui veut qu’à l’avenir, les autorités aient principalement recours à la voie numérique pour traiter leurs affaires avec leurs partenaires.

## Exigences envers le bénéficiaire de prestations: exigences envers les capacités d’affaires

Il est attendu du bénéficiaire de prestations qu’il

1.  trouve des informations concernant les prestations disponibles, leurs points d’accès et leurs canaux de mise à disposition,

<!-- -->

17. puisse déclencher le cas d’affaires, participer à son traitement et obtenir la prestation,

18. puisse effectuer des paiements,

19. puisse répondre aux exigences de conformité en matière de sécurité,

20. puisse se procurer une identité électronique et l’utiliser pour l’authentification, l’autorisation et la signature.

Ces activités doivent être soutenues par l’administration publique dans de multiples domaines. Par conséquent, l’introduction et l’extension des capacités d’affaires appropriées en devient une nécessité afin d’aider le bénéficiaire de prestations. L’architecture a vocation à définir des règles et des modèles pour la normalisation interdomaines des capacités d’affaires, des processus et des informations en vue de permettre la réalisation et l’application cohérentes des exigences précédemment évoquées.

## Capacités d’affaires du système de prestations des autorités

La [Figure 12](#_Ref168067479) offre une vue d’ensemble des capacités que doivent couvrir les autorités suisses. Les capacités d’affaires relatives au traitement des affaires revêtant une importance centrale, elles sont traitées séparément dans le chapitre suivant.

<figure>
<img src="./media/0122-fr-image12.png" style="width:6.88958in;height:7.27577in" />
<figcaption><p><span id="_Ref168067479" class="anchor"></span>Figure 12: Capacités d’affaires des autorités</p></figcaption>
</figure>

**\**

**Capacités d’affaires pour la direction**

Ce domaine couvre la gestion interne de chacune des différentes organisations (administration fédérale, canton, commune par exemple), mais également la gestion du système global des autorités suisses. Ce dernier nécessite des instruments de direction transversaux afin de permettre la prise de décisions conformes à la stratégie de cyberadministration et une mise en œuvre cohérente et bénéfique.

Ce domaine d’affaires comprend les principales capacités suivantes:

| Capacité d’affaires pour la direction | Description |
|----|----|
| *Stratégie* | Définition de la façon dont les objectifs (de cyberadministration) à moyen et long terme doivent être atteints. |
| *Planification* | Planification de l’affaire et de l’aménagement de l’organisation virtuelle éclatée des autorités suisses et leurs infrastructures. Gestion des programmes et projets. |
| *Controlling* | Fixation d’objectifs, mesure et contrôle à des fins de vérification de la réalisation des objectifs ainsi que la surveillance par l’analyse des écarts. |
| *Processus* | Conception, planification et surveillance des processus. |
| *Prestations* | Définition, description et catalogage des prestations. |
| *Qualité* | Contrôle, garantie et amélioration de la qualité des prestations et des processus des autorités. |
| *Organisation et architecture d’entreprise* | [Planification](http://de.wikipedia.org/wiki/Planung), [pilotage](http://de.wikipedia.org/wiki/Steuerung) et [contrôle](http://de.wikipedia.org/wiki/Kontrolle) de l’organisation des autorités et de leur interaction. |
| *Analytique* | Obtention, mise à disposition, évaluation et transmission des données à des fins de direction. |

<span id="_Toc195274648" class="anchor"></span>Tableau 3: Capacité d’affaires pour la direction

**Capacités d’affaires avec caractère d’exécution**

On parle ici des capacités d’affaires nécessaires à l’accomplissement des principales tâches des autorités suisses. Ces tâches principales correspondent aux tâches souveraines ayant caractère d’exécution que la Confédération, les cantons et les communes doivent accomplir dans le cadre de leur mandat légal. Elles sont structurées selon le système de classement de l’inventaire des prestations publiques dans la cyberadministration suisse \[eCH-0070\].

Les tâches principales ayant caractère obligatoire ont été séparées. Elles ont ceci de commun qu’elles couvrent non seulement des prestations pour les partenaires externes, mais jettent également les bases d’un ensemble complet d’autres tâches principales.

| Capacité d’affaires avec caractère d’exécution | Description |
|----|----|
| *Travail* | Permis de travail et autorisations professionnelles, assistance aux chômeurs et service de l’emploi, indépendance. |
| *Construction* | Permis de construire et d’approvisionnement en énergie, planification et aménagement du territoire. |
| *Éducation* | École obligatoire, gymnase, formation tertiaire, formation professionnelle, formation continue et formation des adultes, bourses, prêts, soutien scolaire, recherche. |
| *Relations extérieures* | Protection consulaire, coopération de développement, échanges culturels, collaboration au sein d’organisations internationales. |
| *Juridiction* | Système judiciaire global, y compris tenue du casier judiciaire. |
| *Société* | Aide sociale et sécurité sociale, soins, tutelle, protection des consommateurs, sports et loisirs. |
| *Activités politiques* | Participation démocratique et activité parlementaire. |
| *Culture* | Promotion culturelle, institutions culturelles, conservation des monuments historiques, médias, bibliothèques. |
| *Agriculture* | Agriculture et exploitation forestière, élevage, chasse, pêche, droit foncier et droit du bail à ferme. |
| *Infrastructure* | Eau, eaux usées, électricité, rues, réseau, etc. |
| *Sécurité* | Police, armée, service du feu, protection des frontières, protection civile, exécution des sanctions pénales. |
| *Impôts* | Impôts fédéraux, cantonaux et communaux, douanes. |
| *Environnement* | Déchets, air et climat, sol, paysage, assainissements. |
| *Santé* | Prévention, sécurité du travail, infrastructures médicales, contrôles alimentaires et sanitaires, handicap, produits et procédés médicaux. |
| *Économie* | Industrie, artisanat, commerce, banques/assurances, économie de l’énergie, tourisme, promotion et surveillance de l’économie. |
| *Mobilité* | Transports routiers et ferroviaires, aviation, téléphériques, remontées mécaniques, etc. |

<span id="_Toc195274649" class="anchor"></span>Tableau 4: Capacité d’affaires avec caractère d’exécution

**Capacités d’affaires ayant caractère obligatoire**

Les tâches principales ayant caractère obligatoire englobent non seulement les prestations destinées à des bénéficiaires externes, mais sont également nécessaires à l’exécution d’autres tâches principales. Il s’agit bien souvent de tenir des registres.

| Capacités d’affaire ayant caractère obligatoire | Description |
|----|----|
| *Habitants*[^1] | Enregistrement et renseignements concernant les données à caractère personnel sur les habitants de la Suisse (contrôle des habitants, état civil, étrangers, etc.). |
| *Entreprises* | Enregistrement et renseignements concernant les entreprises ayant leur siège ou des établissements en Suisse. |
| *Autorités* | Enregistrement et renseignements concernant les autorités suisses et leurs compétences. |
| *Bâtiments et biens-fonds* | Enregistrement et renseignements concernant les objets (p. ex. bâtiments et biens-fonds). |
| *Animaux* | Enregistrement et renseignements concernant les animaux gérés par les autorités. |
| *Informations géographiques* | Production d’informations de référence géographiques et mise à disposition de ces informations pour les partenaires. |
| *Recueil du droit* | Administration et mise à disposition du recueil des lois et renseignements à ce sujet. |

<span id="_Toc195274650" class="anchor"></span>Tableau 5: Capacités d’affaire ayant caractère obligatoire

**Capacités d’affaires support**

Les «fonctions de soutien» incluent les fonctions support «classiques» d’une entreprise: c’est dans ce domaine que se situe la capacité de traitement des affaires.

| Capacité d’affaires support | Description |
|----|----|
| *Finances* | Administration des finances d’une autorité. |
| *Personnel* | Recrutement et encadrement des employés d’une autorité. |
| *Informatique* | Planification, mise à disposition et exploitation d’applications, d’infrastructures informatique et de télécommunication. |
| *Traitement des affaires* | Mise à disposition de prestations et traitement de cas d’affaires. |
| *Logistique* | Planification, organisation, pilotage, traitement et contrôle, dans son ensemble, du flux de matériel et de marchandises des autorités. |
| *Immobilier* | Administration du parc immobilier des autorités. |
| *Information* | Information au public, p. ex. décisions pertinentes, événements, risques, dangers, etc. |

<span id="_Toc195274651" class="anchor"></span>Tableau 6: Capacité d’affaires support

Les capacités d’affaires relevant du traitement des affaires sont répertoriées à l’annexe D.

## Indépendance temporelle des capacités d’affaires

Les capacités d’affaires ne sont pas limitées dans le temps. Autrement dit, elles sont appliquées non seulement dans le présent, mais aussi dans le passé et le futur. Le mot «habitant», par exemple, fait référence aux personnes qui vivent actuellement en Suisse, qui y ont vécu par le passé ou qui y vivront à l’avenir. Peuvent également être concernés les autres membres de la famille ou, plus généralement, d’autres relations (p. ex. naissance, mariage, divorce, adoption, etc.).

## Volatilité (de la liste) des capacités d’affaires

D’un point de vue temporel, la liste des capacités d’affaires n’est pas gravée dans le marbre. Même dans une architecture aboutie, les capacités d’affaires peuvent faire l’objet de perfectionnements. Les capacités d’affaires sont tributaires des enjeux politiques nationaux et internationaux du moment, des progrès technologiques, de la stratégie à long terme, etc. De nouvelles priorités ou nouvelles technologies appellent de nouvelles capacités.

Le cas le plus évident de nouvelle priorité est la récente importance accordée aux capacités de production, de disponibilité, d’indépendance et de durabilité énergétiques ainsi qu’à la neutralité climatique, etc. Si l’énergie a toujours fait l’objet d’une attention particulière ces dernières décennies, elle était en général envisagée dans le cadre des capacités économiques. Face à la situation économique et politique internationale du moment ainsi qu’aux transformations technologiques, l’énergie doit être considérée comme une capacité à part entière. L’étendue de chaque capacité peut être mise à jour. Le champ des applications couvert par l’analytique, la statistique et les géodonnées est aujourd’hui bien plus vaste qu’il y a quelques décennies. Davantage d’éléments et de dimensions peuvent être définis et mesurés, tandis que les nouvelles technologies permettent d’élargir le champ d’application.

L’architecture doit rendre possible les modifications de la liste des capacités d’affaires et la réaffectation de processus, services, objets d’affaires et composants vers des capacités autres ou nouvelles. Cela implique également de créer de nouveaux processus, services, objets d’affaires et composants au niveau organisationnel et numérique. La décision d’ajouter une nouvelle capacité d’affaires ou d’étendre la portée d’une capacité existante est tributaire de conditions comme celles qui figurent ci-dessus.

# Conception du système de cyberadministration suisse (architecture théorique)

## Structure d’organisation

L’administration suisse est organisée selon une structure fédérale. Outre l’administration fédérale, les cantons et les communes, d’autres organisations présentant un caractère s’apparentant à une administration (les caisses de compensation AVS par exemple) et des organes de coordination transversale sont impliqués comme unités agissant de manière autonome dans le système global pour la fourniture de prestations d’État. Ce système dispose d’un ancrage dans un contexte international. Le principe de subsidiarité, qui stipule que les [institutions supérieures de l’État](https://de.wikipedia.org/wiki/Staat) n’ont le droit d’intervenir (ou ne doiventintervenir) au niveau [règlementaire](https://de.wikipedia.org/wiki/Regulativ) que lorsque les possibilités offertes par les niveaux hiérarchiques [inférieurs](https://de.wikipedia.org/wiki/Hierarchie) ne suffisent à remplir une tâche donnée, s’applique. La [compétence réglementaire](https://de.wikipedia.org/wiki/Kompetenz_(Organisation)) est attribuée au plus bas niveau hiérarchique possible.

Avec pour conséquence la nécessité de choisir des modèles de solution appropriés au moment de la conception de l’architecture du système éclaté pour soutenir la cyberadministration suisse.

Organes de coordination

- 

Communes (\>2100)

Cantons (26)

Confédération

Autres organisations

<span id="_Toc195274617" class="anchor"></span>Figure 13 Base organisationnelle de la cyberadministration.

## Interopérabilité

### Principes

La stratégie de cyberadministration donne la priorité au traitement numérique des affaires entre les partenaires impliqués. Le grand nombre d’acteurs du côté des autorités pose des défis particuliers à l’interaction de l’administration avec les partenaires externes ainsi qu’à la communication entre les autorités elles-mêmes. L’interopérabilité constitue un aspect central à cet égard. Wikipédia (en allemand) définit l’interopérabilité comme suit:

> L’interopérabilité désigne la capacité de coopérer de différents *[systèmes](http://de.wikipedia.org/wiki/System), [techniques](http://de.wikipedia.org/wiki/Technik) ou [organisations](http://de.wikipedia.org/wiki/Organisation)*. Cela passe en règle générale par le respect de *[normes](http://de.wikipedia.org/wiki/Standard) communes.*

L’interopérabilité est traitée en conformité avec le cadre d’interopérabilité européen (EIF), version du 23 mars 2017. \[EIF\]. L’EIF inclut les éléments suivants: un modèle, quatre couches d’interopérabilité, douze principes et 47 recommandations[^2].

<figure>
<img src="./media/0122-fr-image13.png" style="width:3.53103in;height:3.31307in" />
<figcaption><p><span id="_Toc195274618" class="anchor"></span>Figure 14 Composants EIF</p></figcaption>
</figure>

Les couches d’interopérabilité sont décrites plus en détail dans les sections suivantes. Les douze principes définis dans l’EIF sont les suivants:

1.  Subsidiarité et proportionnalité

2.  Ouverture

3.  Transparence

4.  Réutilisabilité

5.  Neutralité technologique et portabilité des données

6.  Orientation sur l’utilisateur

7.  Inclusion et accessibilité

8.  Sécurité et protection des données

9.  Plurilinguisme

10. Simplification administrative

11. Conservation des informations

12. Évaluation de l’efficacité et de l’efficience

L’architecture et les modèles d’ébauche définis dans la norme eCH-0122 s’articulent autour des douze principes. Il existe des modèles servant à gérer la réutilisabilité, la portabilité des données, etc. Ce document n’a pas vocation à établir une correspondance explicite entre les principes et les modèles d’ébauche. Les développeurs de systèmes pour l’administration publique doivent respecter les principes et adopter les modèles d’ébauche. L’utilisation du modèle conceptuel et des 47 recommandations est vivement conseillée.

### Niveaux d’interopérabilité

La coopération entre organisations, en particulier au moyen de systèmes numériques, passe inéluctablement par des accords et des réglementations. Compte tenu des 3000 acteurs actifs dans le contexte des autorités suisses, des accords bilatéraux ne sauraient suffire. Les autorités qui collaborent doivent au contraire se réunir en communautés d’interaction et instaurer l’interopérabilité au sein de cette communauté. L’\[EIF\] distingue 4 niveaux d’interopérabilité:

<figure>
<img src="./media/0122-fr-image14.png" style="width:5.01042in;height:2.55208in" />
<figcaption><p><span id="_Toc195274619" class="anchor"></span>Figure 15 Modèle d’interopérabilité</p></figcaption>
</figure>

Il y a interopérabilité aux différents niveaux dès lors que les conditions suivantes sont remplies:

- Interopérabilité juridique\
  Les bases juridiques ne stipulent aucune disposition rendant impossible ou entravant la coopération, mais posent plutôt le cadre et définissent les processus pour les interactions de ces acteurs.

- Interopérabilité organisationnelle\
  Les règles et processus d’affaires interorganisations sont définis.

- Interopérabilité sémantique\
  La communauté spécialisée concernée a défini un langage commun pour son domaine de compétence, langage qui stipule la sémantique et la syntaxe de la terminologie qu’il utilise et les relations entre ces différents termes. Les définitions offrent un niveau de précision suffisant pour permettre l’échange numérique de données sans intervention manuelle.

- Interopérabilité technique\
  L’infrastructure nécessaire à la coopération est disponible et opérationnelle. Les infrastructures locales sont reliées à l’infrastructure commune d’échange par des adaptateurs. Les adaptateurs sont des interfaces définies qui interagissent selon la règle de l’organisation d’interaction avec les partenaires affiliés et traduisent les données dans la langue locale dans celle de l’organisation d’interaction.

L’interopérabilité facilite non seulement une collaboration sans heurts entre les différentes parties, elle encourage par ailleurs l’agrégation, la coopération et la réutilisation des services et composants de nombreux processus et contribue à préserver la flexibilité du système dans son ensemble. La promotion systématique de l’interopérabilité entre les autorités doit donc être la priorité des travaux menés de façon transversale.

Le chapitre suivant propose quelques-uns des modèles majeurs pour l’interopérabilité sémantique, organisationnelle et technique.

## Vocabulaire des principaux services publics

Dans le cadre de cette norme, nous avons mis au point nos propres modèles visant à décrire les capacités d’affaires et les prestations publiques. Dans le prochain chapitre, nous allons élaborer des modèles pour la fédération et l’interopérabilité organisationnelles et numériques dans le secteur public. Nous ne développons toutefois pas de méthodologie propre visant à fournir ces modèles aux portails de cyberadministration.

Il n’existe à l’heure actuelle aucun dispositif simple qui permette de créer des descriptions de ces modèles qui soient structurées et lisibles par des machines, et devant être fournies aux portails de cyberadministration. Nous ne proposons pas non plus de méthodologie permettant l’agrégation des informations de service issues de systèmes d’information de cyberadministration cantonaux et locaux ou la combinaison des services existants en vue d’en créer de nouveaux. L’utilisation du vocabulaire des principaux services publics représente une solution prometteuse à ces problématiques [^3].

Le vocabulaire des principaux services publics cherche à proposer une représentation générique, non dépendante de la technologie, d’une prestation de l’administration publique.

Ce vocabulaire est appelé à devenir le dénominateur commun pour les modèles existants de prestations de services publics au niveau national, régional et local. Il doit fournir une langue de communication permettant d’échanger en toute transparence des services et des informations entre les différents systèmes de cyberadministration.

La pertinence dans notre architecture du vocabulaire des principaux services publics est très élevée, car il constitue un candidat pour le remplissage de la couche sémantique. Le vocabulaire peut ainsi faciliter la réalisation de l’interopérabilité sémantique en s’appuyant sur des définitions standardisées et réutilisables. Il est vivement conseillé aux architectes et développeurs de services numériques destinés à l’administration publique de tenir compte de l’application du vocabulaire au niveau sémantique de leur architecture.

# Modèles d’architecture recommandées pour le système de cyberadministration suisse

## Résumé des modèles d’architecture

Ce chapitre propose une présentation des principaux modèles d’architecture pour la construction de systèmes de cyberadministration. La mise en œuvre de l’interopérabilité des systèmes à différents niveaux au sein de l’administration publique avec des systèmes partenaires, ainsi que la compréhension et l’impact des principes Once-Only et One-Stop-Shop sont les raisons principales de l’adoption de ces modèles.

La première partie du présent chapitre s’attarde sur les modèles de collaboration et d’interaction raisonnables entre les systèmes en tenant compte des restrictions mentionnées ci-dessus. Deux modèles fondamentaux, le modèle Provider Consumer et le modèle Loaned Asset, sont tout d’abord présentés afin d’illustrer la portée de leur applicabilité aux niveaux organisationnel et technique et de permettre une première compréhension des interactions à l’œuvre entre les composants de différents niveaux.

Le modèle de fédération est fondamental pour la conception de systèmes interopérables efficaces et flexibles. Il recourt aux quatre couches d’interopérabilité. La description de ce modèle commence par une structure de base et s’étire progressivement vers des structures plus complexes, incluant différents niveaux d’organisation et de gestion. Ce modèle d’architecture requiert la mise en œuvre de l’interopérabilité sémantique entre les autorités. Les mises en œuvre des prestations doivent être compatibles avec l’interopérabilité à ce niveau. Une telle précaution est nécessaire afin que ces prestations puissent être impliquées dans des interactions plus complexes et prendre en charge les principes de base comme le principe Once-Only.

La normalisation des données et le modèle d’adaptateur favorisent le modèle de fédération en améliorant l’interopérabilité des systèmes existants et en leur permettant de participer à des interactions complexes sans pour autant en augmenter la complexité.

Le modèle pour les points finaux numériques et le modèle pour les services agnostiques représentent les composants majeurs du modèle de stratification des services. Ils rendent possible une communication structurée avec les systèmes de l’administration publique à différents niveaux. La structure hiérarchique et la communication de service décrites empêchent une trop grande complexité propre à d’autres modèles de communication plus naïfs.

Lors de la mise en œuvre des principes Once-Only et One-Stop-Shop, l’ensemble des modèles précédemment évoqués sont utilisés de concert. Ces principes sont décrits au moyen des modèles mis au point jusqu’à présent et les modèles examinés sont associés dans le cadre de la mise en œuvre de ces principes.

Dans une seconde partie, ce chapitre présente plusieurs modèles technologiques habituellement utilisés en appui ou en combinaison avec les modèles et principes précédemment décrits. L’enregistrement fédéré des services et la centralisation des métadonnées à l’aide de catalogues de données aident à reconnaître (discover) des données et services à différents niveaux de l’administration.

Les expressions canoniques constituent un outil important lors de la mise en œuvre de l’interopérabilité. Les opérations précises et les opérations idempotentes sont déterminantes pour la fiabilité des systèmes administratifs publics décentralisés qui sont impliqués dans une multitude de contextes et de processus.

Trois autres modèles, l’abstraction de processus, l’orchestration des services et la transmission de messages guidée par des événements (publish-subscribe), sont associés à la communication de services et de flux de données dans un environnement décentralisé. Une coexistence de ces trois modèles dans un environnement fondé sur la communication asynchrone est possible. Une telle combinaison permet l’évolution des services numériques de l’administration publique vers la prise en charge d’un nombre important de transactions dans des situations d’urgence (p. ex. en réponse à des épidémies comme le COVID-19), diminue le couplage entre systèmes et rend possible leur participation dans différents processus sans qu’aucune transformation majeure ne se produise. Au bout du compte, la réplication des données représente un modèle technique qui favorise le principe Once-Only dans un environnement fédéré assorti d’exigences de disponibilité élevées.

## Modèles de collaboration

Les modèles de collaboration (collaboration patterns) partent du principe selon lequel les systèmes qui doivent être interopérables partagent une structure conceptuelle de base. Dans la suite du document, on considère que les systèmes sont échelonnés sur trois niveaux où peut avoir lieu l’interaction: un niveau organisation, un niveau application et un niveau technologie.

La liste suivante est proposée à titre d’exemple et n’est nullement exhaustive. Les modèles de collaboration, qui sont présentés ici pour les domaines, peuvent être appliqués à la coopération entre organisations et partenaires (affiliates) de tout type. Reportez-vous au document auxiliaire eCH-0122 pour une explication de la notion de domaine. Les participants sont des acteurs d’affaires qui occupent des rôles d’affaires attribués, comme du personnel de l’administration publique en qualité de chargés de dossiers par exemple.

La normalisation est introduite dans chaque domaine de l’administration, autrement dit les services au sein d’une même administration ont recours aux mêmes représentations et normes pour les informations qu’ils échangent entre eux. Différents domaines sont susceptibles d’adopter des représentations et normes de données distinctes pour leurs services. Cela s’explique par le fait que ces différents domaines s’appuient sur des exigences de domaine qui ne sont pas identiques, et génèrent des informations différentes.

### Modèle Provider Consumer (fournisseur-consommateur)

Un partenaire (affiliate/autorité) utilise des Business Services, des services informatiques ou les infrastructures d’un autre partenaire.

Description:

Le partenaire (affiliate/autorité) A est le fournisseur d’une prestation A. La prestation A utilise la solution A. La solution A utilise l’infrastructure A. Le partenaire A met à disposition le service A ou la solution A ou l’infrastructure A.

<figure>
<img src="./media/0122-fr-image15.png" style="width:6.88958in;height:1.52197in" />
<figcaption><p><span id="_Toc195274620" class="anchor"></span>Figure 16 Provider Consumer</p></figcaption>
</figure>

Il y a trois façons pour le partenaire (affiliate/autorité) B d’être consommateur du partenaire A.

1.  Le partenaire B consomme la prestation du partenaire A.

<!-- -->

21. Le partenaire B fournit la prestation B. Cette prestation utilise la solution A du partenaire A.

22. Le partenaire B fournit la prestation B. Cette prestation utilise la solution B mise à disposition par le partenaire B. La solution B utilise l’infrastructure A mise à disposition par le partenaire A.

Comme cela a été évoqué dans les chapitres précédents, le prestataire peut mettre à disposition des prestations numériques directement sans proposer de prestations, quelles qu’elles soient, qui dépendent d’activités et de processus manuels. Dans ce cas, le prestataire peut mettre à disposition des prestations numériques au niveau de l’application et de l’infrastructure.

<figure>
<img src="./media/0122-fr-image16.png" style="width:6.69291in;height:2.3599in" />
<figcaption><p><span id="_Toc195274621" class="anchor"></span>Figure 17 Provider-Consumer de services numériques</p></figcaption>
</figure>

Dans le modèle Provider-Consumer, une autorité consomme les services (services d’affaires, numériques ou d’infrastructure) qui appartiennent à une autre autorité: une seule autorité possède les actifs consommés.

Plusieurs autorités peuvent être impliquées dans ce scénario. Par exemple, l’autorité A peut utiliser la prestation de l’autorité B, qui utilise la solution de l’autorité C, qui utilise l’infrastructure de l’autorité D, etc. Dans le modèle Provider Consumer, une autorité consomme les services (services d’affaires, numériques ou d’infrastructure) qui appartiennent à une autre autorité: une seule autorité possède les actifs consommés.

La figure 16 comporte une liste de plusieurs combinaisons courantes pour le modèle Provider Consumer:

- La prestation d’une autorité contribue à l’exécution de la prestation par une autre autorité.

- Une prestation numérique contribue à la mise en œuvre de la prestation d’une autorité.

  - p. ex un registre numérique aide à la délivrance d’actes de naissance.

- Une prestation numérique contribue à la mise en œuvre d’une autre prestation numérique.

- Un service technologique/infrastructurel contribue à la mise en œuvre d’une prestation numérique.

  - p. ex. un service de signature numérique prend en charge la signature de documents.

- Un service technologique/infrastructurel contribue à la mise en œuvre d’un autre service technologique/infrastructurel.

  - p. ex. un service de chiffrement favorise la signature numérique des documents.

<figure>
<img src="./media/0122-fr-image17.png" style="width:3.93701in;height:2.7265in" />
<figcaption><p><span id="_Toc195274622" class="anchor"></span>Figure 18 Quelques combinaisons Provider-Consumer importantes</p></figcaption>
</figure>

### Modèle Loaned Asset

Le modèle «Loaned Asset» consiste à séparer la propriété et l’utilisation d’une ressource. Il s’agit d’un modèle de gestion des ressources. Les ressources peuvent être situées au niveau des affaires (p. ex. le personnel d’une organisation, les institutions, etc.) ou au niveau de l’infrastructure technique numérique (p. ex. les centres de données, les nœuds informatiques, les équipements de stockage, etc.).

Il existe plusieurs exemples concrets d’un tel modèle.

- emprunter un livre à la bibliothèque

- location d’un appartement: le propriétaire autorise le locataire à vivre dans son bien et attend de ce dernier qu’il le libère au terme du bail; durant tout ce temps, le propriétaire reste responsable de l’entretien général de l’immeuble et de tout ce qui a été loué avec. Cet exemple illustre le caractère exclusif de cette règle, puisqu’un appartement ne peut être loué qu’à un seul locataire à la fois. La ressource (le logement en l’occurrence) est également limitée: elle ne peut être copiée ou habitée en même temps par plusieurs locataires, indépendamment les uns des autres. Chaque instance de cette ressource a un coût.

- le stationnement temporaire sur la voie publique (parcmètre)

- employés de l’organisation A embauchés temporairement par l’organisation B

- affecter temporairement à un projet des conseillers dans un domaine (pool d’experts)

- utilisation de mainframe

- pool de connexions de base de données. Un objet de connexion représente l’accès à la base de données; toutes les opérations d’accès aux données peuvent être réalisées via cette connexion. Établir des connexions est une activité onéreuse et leur nombre limité; une connexion n’appartient donc pas au code client, mais est prélevée dans un pool avant qu’une opération ne soit effectuée, puis réintroduite. Le pool de connexions est responsable de la gestion du cycle de vie de ses connexions et le code client obtient une autorisation temporaire de les utiliser. Des erreurs dans ce scénario sont signalées au client, mais leurs impacts sur la connexion en question sont gérés par le pool –ce dernier détient les connexions et en assure la surveillance.

- Ressources Cloud: la séparation entre possession et utilisation d’une ressource: ne pas être responsable des aspects de surveillance signifie pour l’utilisateur qu’il n’est pas obligé d’effectuer des tâches de surveillance ou de mettre en œuvre des mesures de récupération.

- Vues d’un tableau: les clients peuvent être intéressés par certaines parties des données (une gamme importante par exemple), sans pour autant pouvoir prétendre y apporter des modifications.

Les exemples montrent que le consommateur de ressources utilise une ressource pour une durée limitée. Le consommateur dispose aussi d’un accès à la ressource en exclusivité pendant la durée du prêt. Qui plus est, la propriété et la responsabilité de la ressource reviennent au fournisseur de ressources.

Les points suivants doivent être pris en compte au moment de mettre en œuvre ce modèle:

1.  Le fournisseur de ressources doit suivre les ressources prêtées aux différents consommateurs.

2.  Les ressources ayant tendance à être rares, la mise en place de mécanismes de vérification de leur disponibilité et de leur utilisation est recommandée. Il arrive que le fournisseur de ressources ait besoin de forcer la fin de l’utilisation de la ressource par les clients.

3.  L’emprunteur de ressources n’a pas forcément besoin de connaître les origines ou le lieu des ressources. Dans ce cas, les ressources sont mises à disposition via un proxy.

Dans le diagramme qui suit, nous proposons les modèles permettant de fournir un accès transitoire (temporaire) exclusif aux ressources d’affaires et d’infrastructure. Plusieurs autorités peuvent être impliquées dans ce scénario.

<figure>
<img src="./media/0122-fr-image18.png" style="width:6.69291in;height:2.15406in" />
<figcaption><p><span id="_Toc195274623" class="anchor"></span>Figure 19 Scénarios Loaned-Asset</p></figcaption>
</figure>

Le Loaned-Asset peut contenir des éléments tirés du niveau stratégique: plusieurs capacités d’affaires peuvent utiliser temporairement les ressources empruntées de manière exclusive.

Dans le diagramme suivant, nous mettons à disposition une liste d’exemples de ce type de relations dans ArchiMate.

<figure>
<img src="./media/0122-fr-image19.png" style="width:2.96801in;height:3.8in" />
<figcaption><p><span id="_Toc195274624" class="anchor"></span>Figure 20 Exemples de Loaned-Asset dans ArchiMate</p></figcaption>
</figure>

### Modèle fédéral

Question: comment différentes organisations autonomes autogérées peuvent-elles mettre en œuvre des exigences juridiques communes?

La description la plus courante d’un environnement fédéré parle d’une série de différentes unités d’organisation qui mettent en œuvre des exigences communes à leur manière et avec leurs propres ressources.

La Confédération peut par exemple déléguer aux cantons l’exécution de prestations visant à protéger la population. Les mises en œuvre par la police qui en résultent diffèrent d’un canton à l’autre. Dans quelques cas, il arrive que les différentes autorités de police soient amenées à collaborer afin de solutionner des problèmes difficiles à résoudre chacun de son côté, comme la criminalité financière ou le terrorisme. La Fédération est toujours bien plus que la somme de ses parties.

Autre exemple, l’enregistrement des habitants par les cantons. Toute personne dispose d’un domicile principal; l’enregistrement de cette personne est du ressort du canton correspondant. Chacun des cantons peut déléguer cette tâche aux communes. Chaque canton peut en outre imposer ses propres exigences concernant l’enregistrement des résidents.

Dans certains cas, différentes communes et cantons sont amenés à collaborer, par exemple lorsque des personnes déménagent d’une commune à une autre, voire dans un autre canton. Des exigences communes doivent également être réalisées pour les personnes arrivant dans un canton en provenance d’autres pays.

Des mécanismes similaires peuvent être mis en place pour la mise en œuvre des structures afférentes aux recettes de la Confédération et de ses membres. Chaque canton peut instaurer son propre système d’imposition, mais est tenu de respecter les exigences de la Confédération lui imposant de mettre une partie des recettes à la disposition de cette dernière. Par ailleurs, certains membres de la fédération peuvent choisir de déléguer la tâche des contributions à leurs communes.

Les exemples ci-dessus illustrent ce qui suit:

1.  Il existe différents échelons auxquels les exigences applicables peuvent être les mêmes dans toutes les unités d’organisation.

<!-- -->

23. Il existe divers degrés de conformité des différentes implémentations avec les exigences communes.

24. Les exigences peuvent en outre être regroupées en différents segments, chaque segment d’exigence pouvant être appliqué à un autre groupe de membres de la fédération.

Dans tous les cas de figure, toutes les organisations membres (unités d’organisation) apportent leurs propres mises en œuvre pour une partie commune des exigences.

Par souci de simplification de notre modélisation, nous examinons un seul jeu d’exigences communes qui sont mises en œuvre par les unités d’organisation concernées. Une telle simplification demeure réaliste, car elle couvre de nombreux aspects de l’administration publique. Les cas plus complexes se distinguent par l’application répétée d’un même modèle pour différents jeux d’exigences à des groupes identiques ou non d’unités d’organisation.

Une autre simplification dans notre modèle consiste pour nous à ne pas tenir compte des différents modèles de gouvernance et de collaboration pour les ressources internes et les mises en œuvre de ces organisations. Ceux-ci seront traités plus loin dans ce chapitre à partir d’autres modèles (fournisseur-consommateur, actifs empruntés, etc.).

1.  <span id="_Toc195274575" class="anchor"></span>**Cas de base**

Une autorité centrale instaure des exigences concernant les prestations à proposer par l’administration publique. C’est généralement le législateur qui se charge d’instaurer de telles exigences.

Un partenaire (affiliate/autorité) A met en œuvre les prestations requises en utilisant ses propres prestataires, déploie ses propres processus d’affaires et ses solutions et infrastructures techniques. Ces services sont utilisés par toute une série de bénéficiaires de prestations A.

Un partenaire (affiliate/autorité) B met en œuvre les prestations requises (les mêmes que le partenaire A, le cas échéant), en s’appuyant également sur ses propres fournisseurs, processus, applications et infrastructures techniques. Les prestations du partenaire B sont utilisées par une série de bénéficiaires de prestations B, qui peuvent différer de ceux du partenaire A.

Dans ce cas, les prestations des partenaires A et B constituent des réalisations des mêmes exigences (exigences mises à disposition par l’autorité centrale). Les deux partenaires A et B ont recours à une représentation commune et standardisée pour les informations que s’échangent leurs services. Il est à noter que les implémentations de processus internes et les solutions techniques de chaque partenaire peuvent, le cas échéant, utiliser leurs propres représentations internes pour ces informations. En d’autres termes, les informations échangées entre les partenaires partagent une même représentation, même si chacun des deux partenaires peut choisir d’utiliser une représentation qui lui est propre.

Les exigences relatives à la création et à la mise en œuvre des services de l’administration publique sont fixées par les autorités. Elles apparaissent dans une couche distincte, celle du cadre juridique. Ces exigences prennent généralement la forme de directives ou d’ordres juridiques, dont des lois, règlements, ordonnances, prescriptions administratives, directives, décisions judiciaires, approches, priorités de financement, etc. Ces directives et ordres juridiques sont représentés dans notre modèle par l’unité opérationnelle Réglementations.

<figure>
<img src="./media/0122-fr-image20.png" style="width:6.69291in;height:2.87364in" />
<figcaption><p><span id="_Toc195274625" class="anchor"></span>Figure 21 Fédération prestation d’affaires (cas de base)</p></figcaption>
</figure>

De plus, les partenaires A et B mettent à disposition des services numérisés comme partie de leur offre aux bénéficiaires de leurs prestations. Dans un environnement fédéré, l’autorité centralisée peut mettre à disposition des exigences pour les services numérisés. De manière générale, ces exigences couvrent les définitions de normes pour la communication entre les différents services numériques (voir modèles de normalisation). Les services numérisés peuvent avoir leur propre implémentation individuelle pour les exigences communes.

<figure>
<img src="./media/0122-fr-image21.png" style="width:6.85039in;height:3.0009in" />
<figcaption><p><span id="_Toc195274626" class="anchor"></span>Figure 22 Fédération prestation numérique (cas de base)</p></figcaption>
</figure>

Nous avons jusqu’à présent envisagé le dossier pour deux partenaires. Le modèle de fédération fonctionne selon le même mode quel que soit le nombre de partenaires (au moins deux). Les partenaires impliqués dans un environnement fédéré doivent échanger des informations via une représentation commune. En interne, chacun de ces partenaires peut utiliser sa propre représentation pour les informations. De même, les services numériques d’un nombre arbitraire de ces partenaires doivent être en mesure d’échanger des informations via une représentation commune et standardisée des données. Chaque service numérique est autorisé en interne à utiliser sa propre représentation.

Ce modèle s’applique dans plusieurs cas de figure de l’administration publique. Des cas d’applications sont présentés ci-après à titre d’exemple:

- Exigences communes pour l’aide aux entreprises avec des crédits transitoires COVID.

  - Différentes mises en œuvre proposées par les banques et les organismes de cautionnement qui accordent des crédits aux entreprises.

  - Normes communes pour l’échange d’informations nécessaires à l’évaluation des crédits transitoires.

- Exigences communes en matière d’offre éducative dans les écoles primaires et secondaires.

  - Mises en œuvre des exigences différentes d’un canton à l’autre, chacun se prévalant de ses propres programmes de formation, enseignants, systèmes pour le primaire et le secondaire, etc.

  - Différentes solutions informatiques dans chaque canton visant à soutenir les processus du système éducatif de chaque canton.

  - Les étudiants d’une même discipline dans chaque canton doivent acquérir et justifier de compétences, connaissances, etc. communes.

- Exigences communes en matière de mise à disposition numérique de données géographiques et à caractère personnel.

  - Pour la création et la tenue de telles données, les administrations cantonales s’appuient sur des solutions informatiques et des registres divers.

  - L’échange d’informations entre les cantons ainsi qu’entre les administrations cantonale et fédérale doit se faire au moyen de représentations communes.

Le modèle de fédération comporte généralement des exigences communes dans la couche juridique et des représentations communes pour les informations échangées dans la couche sémantique. Dans un environnement fédéré, nous pouvons, le cas échéant, avoir différentes mises en œuvre dans deux niveaux de notre architecture: le niveau organisationnel et le niveau technique. Dans la couche légale, on constate également des différences de mise en œuvre. Dans ce cas, il nous faut nous appuyer sur une couche sémantique commune pour espérer préserver la cohérence des systèmes juridiques. Ce cas de figure se trouve hors du champ d’application de la norme concernant les données.

En tout état de cause, une représentation commune dans la couche sémantique importe pour l’interopérabilité globale dans un environnement fédéré.

#### Exigences et présentations d’informations spécialisées

<figure>
<img src="./media/0122-fr-image22.png" style="width:6.69291in;height:3.29632in" />
<figcaption><p><span id="_Toc195274627" class="anchor"></span>Figure 23 Fédération prestation d’affaires (cas étendu)</p></figcaption>
</figure>

Il existe différentes façons d’étendre le modèle de base. Le cas où les membres de la fédération élargissent à leur manière les exigences légales de l’autorité centralisée est un cas typique d’extension. La représentation des informations traitées par chacun des membres peut elle aussi être élargie sur la base d’exigences légales supplémentaires.

<figure>
<img src="./media/0122-fr-image23.png" style="width:6.69291in;height:3.44004in" />
<figcaption><p><span id="_Toc195274628" class="anchor"></span>Figure 24 Fédération prestation numérique (cas étendu)</p></figcaption>
</figure>

Ce modèle est très répandu au sein de l’administration publique suisse. L’exemple suivant est tiré du domaine de l’éducation: le gouvernement fédéral pose un cadre délimité par un certain nombre de règles et réglementations pour l’éducation publique. La mise en œuvre de ce cadre relève de la responsabilité des cantons qui adoptent leurs propres règles et réglementations, avec forcément des modalités différentes. La maturité gymnasiale peut être obtenue de différentes manières selon le canton; il faut cependant que les qualifications requises pour l’admission dans une haute école fédérale et dans les universités de différents cantons correspondent d’un ou une élève à l’autre.

Il en va de même des autorisations médicales, des mesures contre la propagation des maladies (dont le COVID), etc.

La perception de l’impôt est régie par des règles issues des trois niveaux: la Confédération, les cantons et les communes, chacun superposant aux règles adoptées par le niveau du dessus de nouvelles dispositions.

Le modèle en résultant est davantage décentralisé. Nous présentons cela comme suit:

- Les représentations d’informations chez les membres sont des spécialisations de la représentation centrale commune d’informations.

- Les autorités fédérales peuvent reprendre la représentation centrale.

Bien que cela ne soit pas obligatoire dans tous les cas, la coopération ainsi rendue possible entre les membres de la fédération et les autorités centrales (autorités fédérales par exemple) s’en trouve facilitée. Une autre approche consisterait à définir des illustrations entre les représentations de chaque membre et les représentations centralisées.

#### Environnements fédéraux imbriqués

Les membres de la fédération définissent en interne leurs propres modèles de structure et de gouvernance. Il peut arriver que certains choisissent d’utiliser le modèle fédéré pour eux-mêmes. Dans ce cas, un environnement fédéré est créé au sein de chaque membre.

Les directives de l’administration fédérale sont reprises par l’administration cantonale et étoffées par des directives complémentaires ou spécialisées. Dans notre modèle, les unités d’affaires correspondantes de l’administration cantonale apportent une spécialisation aux unités d’affaires (réglementations) de la couche du cadre juridique de l’administration fédérale. La représentation standardisée au niveau sémantique de l’administration fédérale peut être étendue par l’administration cantonale. Il existe un rapport similaire entre les unités de la couche du cadre juridique et de la couche sémantique de l’administration cantonale et celles des communes. Notre modèle n’est pas cantonné aux cas précités. Il peut être utilisé pour toute hiérarchie ou stratification au sein d’une même organisation ou entre organisations.

De tels modèles recourent au modèle fédéré pour la structure interne en combinaison avec le modèle pour les représentations d’informations et les exigences spécialisées. Proposer des prestations de l’administration publique de cette manière est une pratique courante: la Confédération suisse est découpée en cantons faisant office de membres; les cantons sont constitués de communes dans lesquelles les services et prestations peuvent également être proposés au niveau local.

Toutefois, l’offre de services numériques séparément par chaque commune d’un canton est une pratique plutôt inhabituelle. Si les villes plus importantes peuvent choisir de proposer leurs propres services numériques, la majorité des communes de moindre taille préfèrent s’appuyer sur des services numériques fournis par le canton ou un fournisseur commun qui recourt à des modèles de coopération.

<figure>
<img src="./media/0122-fr-image24.png" style="width:6.07158in;height:3.78125in" />
<figcaption><p><span id="_Toc195274629" class="anchor"></span>Figure 25 Fédération prestation numérique (environnements fédéraux imbriqués)</p></figcaption>
</figure>

<figure>
<img src="./media/0122-fr-image25.png" style="width:6.69291in;height:4.15046in" />
<figcaption><p><span id="_Toc195274630" class="anchor"></span>Figure 26 Fédération prestation numérique (environnements fédéraux imbriqués II)</p></figcaption>
</figure>

### Normalisation des modèles de données

Tous les services numériques au sein d’une autorité disposent d’API ou d’interfaces standardisées qui permettent l’interopérabilité sémantique dont il est question dans le modèle de fédération. Ces API utilisent un modèle de données standardisé commun ainsi que des formats et protocoles standardisés pour l’échange de données.

Il existe également une normalisation similaire entre les services de différentes autorités travaillant sur le même domaine ou proposant des mises en œuvre pour la même capacité d’affaires de l’administration. Par exemple, tous les services d’échange de données de santé entre les administrations cantonales et fédérales doivent suivre des modèles de données communs. Pour l’échange de données routières ou l’échange de données géographiques, de données personnelles, etc., il doit également exister des modèles de données standardisés communs.

La normalisation est introduite dans chaque domaine de l’administration, autrement dit les services au sein d’une même administration ont recours aux mêmes représentations et normes pour les informations qu’ils échangent entre eux. Différents domaines sont susceptibles d’adopter des représentations et des normes de données distinctes pour leurs services. Cela s’explique par le fait que ces différents domaines s’appuient sur des exigences de domaine qui ne sont pas identiques, et génèrent des informations différentes.

<figure>
<img src="./media/0122-fr-image26.png" style="width:6.69291in;height:2.72704in" />
<figcaption><p><span id="_Toc195274631" class="anchor"></span>Figure 27 Normalisation des données</p></figcaption>
</figure>

### Adaptateur

Toutes les Service API d’un domaine doivent utiliser le modèle de données standardisé. Les modèles, formats et protocoles de données sont standardisés: l’accès direct aux anciens systèmes (Legacy Systems) dotés d’interfaces non standardisées ne devrait pas être possible en passant par des applications ou des services clients. L’accès aux systèmes existants est possible uniquement via des interfaces standardisées.

Par conséquent, l’adaptateur avec l’interface normalisée est placé entre l’ancien système et ses consommateurs. L’adaptateur reçoit les appels émanant des applications client et se charge des transformations appropriées pour permettre l’utilisation de l’ancien système. L’accès aux systèmes existants est possible uniquement via des interfaces standardisées. La communication entre les services ne nécessite pas d’intégration point-to-point.

<figure>
<img src="./media/0122-fr-image27.png" style="width:6.69291in;height:2.97088in" />
<figcaption><p><span id="_Toc195274632" class="anchor"></span>Figure 28 Adaptateur</p></figcaption>
</figure>

### Point de terminaison numérique de l’administration (passerelle API, point de terminaison du domaine)

Comment les systèmes et utilisateurs externes accèdent-ils aux services numériques de l’administration ou aux services numériques d’un office?

Les systèmes et utilisateurs externes (systèmes et utilisateurs d’autres organisations) accèdent aux services de l’administration par une série d’API et de services d’interaction spécifiques, le point de terminaison numérique. Les utilisateurs accèdent aux services d’interaction via les interfaces homme-machine (IHM, GUI p. ex.). Les applications et autres systèmes externes peuvent accéder aux services d’interaction via les interfaces de machine à machine (M2M) ou les API. Les services d’interaction peuvent accéder aux services internes au moyen de la logique d’affaires de l’administration. Les API et les services d’interaction employés pour l’accès externe aux services de l’administration constituent le point de terminaison numérique de l’administration.

Les systèmes et utilisateurs externes se voient seulement proposer un sous-ensemble de la fonctionnalité mise en œuvre dans un domaine. Cela signifie que les services d’interaction ne représentent qu’un sous-ensemble des services fournis par un domaine. Les utilisateurs internes du domaine peuvent, selon leurs rôles et leurs niveaux d’autorisation, disposer d’un plus large éventail de services internes.

Cette forme d’accès externe aux services internes peut aussi être utilisée dans différents niveaux et domaines de l’administration. Ainsi, les utilisateurs et systèmes des offices fédéraux ou cantonaux peuvent par exemple accéder (entre cantons) aux services d’autres offices fédéraux ou cantonaux via le point de terminaison numérique des offices concernés. La séparation des systèmes de gestion des identités (Identity Management System) doit être garantie pour les utilisateurs externes et internes.

NB: Les services de domaine n’accèdent pas à la passerelle API du même domaine. Autrement dit, les services de domaine n’accèdent pas aux services d’interaction de leur propre domaine.

<figure>
<img src="./media/0122-fr-image28.jpeg" style="width:5.13499in;height:3.15625in" alt="Ein Bild, das Text, Diagramm, Screenshot, Schrift enthält. KI-generierte Inhalte können fehlerhaft sein." />
<figcaption><p><span id="_Toc195274633" class="anchor"></span>Figure 29 Point de terminaison numérique</p></figcaption>
</figure>

Cela implique que les services d’interaction n’appellent aucun système externe: les services d’interaction n’impliquent pas de logique d’affaires pour traiter les demandes externes (Requests). Il nous faut un autre concept pour mener à bien ce type d’interaction.

### Services agnostiques

Plusieurs processus et services peuvent réutiliser des fonctions communes. L’accès aux données personnelles des habitantes et habitants ou aux plans d’un bâtiment peut par exemple être utilisé dans le cadre de différents processus de l’administration fédérale ou cantonale.

<figure>
<img src="./media/0122-fr-image29.png" style="width:2.99213in;height:2.79994in" />
<figcaption><p><span id="_Toc195274634" class="anchor"></span>Figure 30 Services agnostiques</p></figcaption>
</figure>

La fonctionnalité générale tend à être agnostique et indépendante de chaque processus et de toute implémentation de processus. Cette fonctionnalité est encapsulée dans des services agnostiques pour pouvoir être réutilisée à travers différents processus. La quantité de réutilisation augmente à mesure que des services agnostiques différents sont créés en grand nombre.

La fonctionnalité spécifique au processus est encapsulée dans des services non agnostiques spécifiques au processus. Les services spécifiques au processus mettent en œuvre la logique d’affaires en rapport avec un certain flux de travail de processus. L’inscription à un nouveau compte, par exemple, suit un processus en particulier. Ce processus est unique, il n’est identique à aucun autre processus. Les services de cette nature imposent de compiler d’autres services aux fins d’implémenter leflux de travail.

L’introduction de services agnostiques conduit à une stratification de l’architecture technique:

1.  Les services agnostiques peuvent certes accéder à d’autres services agnostiques, mais pas de services spécifiques à un processus.

<!-- -->

25. Les services spécifiques au processus peuvent accéder à des services agnostiques et d’autres services spécifiques au processus.

### Stratification des services

Les services ont des points communs.

- Certains services accèdent aux données relatives aux objets d’affaires. Ils peuvent par exemple accéder aux données à caractère personnel d’une personne, enregistrer la nouvelle adresse d’une entreprise ou consulter une partie des plans d’un bâtiment. Ces services sont des services d’inventaire.

- Certains services procèdent à des calculs sans accéder aux données. Un composant peut par exemple calculer l’impôt cantonal ou fédéral en partant des données figurant dans une déclaration d’impôts. Un autre composant de ce type peut s’appuyer sur plusieurs règles afin de valider les entités.

- Bien souvent, ces services sont mis en œuvre sous forme de règles exécutées par des Rule Engines. Ces services sont des services fonctionnels ou des services basés sur des règles (services de règles).

- Les services spécifiques aux processus sont répartis entre services de processus simples et complexes.

- D’ordinaire, les services de processus simples mettent en œuvre des transactions de courte durée selon une logique simple et accèdent à d’autres services en petit nombre.

- Les processus complexes peuvent être des transactions de longue durée impliquant, le cas échéant, un grand nombre de services, dont des flux de compensation. Ces services sont des services d’orchestration. Les services d’orchestration représentent le niveau le plus élevé des compositions de composants dans cette architecture.

- Il existe en outre des services dépourvus de logique d’affaires. Il s’agit des services utilitaires. Le service d’authentification, les éditeurs, etc. sont des exemples d’utilitaires ou de services.

Tous les services, hormis les services utilitaires, sont dotés d’une logique d’affaires. Autrement dit, la stratification des services est fondamentalement une structuration de la logique d’affaires dans notre architecture.

Ces catégories de services constituent une forme de stratification:

1.  Les services d’interaction peuvent être couplés à des services de n’importe quelle catégorie.

<!-- -->

26. Les services de processus doivent tout au plus être couplés entre eux ou avec des services agnostiques (services fonctionnels, d’inventaire et utilitaires).

27. Les services fonctionnels doivent tout au plus être couplés entre eux ou avec des services d’inventaire, de régulation et utilitaires.

28. Les services d’inventaire doivent tout au plus être couplés entre eux ou avec des services de régulation et utilitaires.

29. Les services utilitaires doivent tout au plus être couplés entre eux.

En règle générale, les services numériques des couches supérieures peuvent avoir accès à des combinaisons de services de plusieurs couches en dessous, y compris les services de même couche.

<figure>
<img src="./media/0122-fr-image30.jpeg" style="width:6.69291in;height:4.62115in" alt="Ein Bild, das Text, Screenshot, Diagramm, Plan enthält. KI-generierte Inhalte können fehlerhaft sein." />
<figcaption><p><span id="_Toc195274635" class="anchor"></span>Figure 31 Stratification des services</p></figcaption>
</figure>

### Once-Only

Dans le contexte de l’administration fédérale suisse, le principe Once-Only postule que les mêmes données puissent être utilisées à des fins différentes. Elles doivent pour ce faire être harmonisées et standardisées. Les individus comme les entreprises ne devraient avoir à fournir qu’une seule fois certains renseignements aux autorités.

Ce principe simple implique que les données soient partagées entre les unités administratives à différents niveaux, par-delà les frontières. Pour que les données puissent être utilisées à plusieurs reprises, toutes les autorités concernées, qui échangent les données, doivent remplir les exigences suivantes:

- introduire une couche sémantique standardisée,

- définir des catalogues de données,

- utiliser les catalogues de données et les métadonnées de manière cohérente.

Les modèles d’ébauche présentés dans ce chapitre peuvent être utilisés aux fins de la mise en œuvre du principe Once-Only. En particulier:

- Le modèle Provider Consumer est utilisé pour la définition des fournisseurs de données.

- Le modèle de fédération veille à l’harmonisation et à la normalisation des données dans l’ensemble des couches.

- Pour chaque cas d’application, les catalogues de données permettent de trouver les fournisseurs de données idoines.

- Les services agnostiques représentent la base de conception de fournisseurs de données agnostiques de processus qui peuvent être impliqués dans différents processus.

- La stratification des services permet de séparer de manière logique (voire même physique dans certains cas) les fournisseurs de données des autres services, de manière à pouvoir appliquer à la couche correspondante les exigences appropriées.

- Les fournisseurs de données mettent en œuvre des exigences spéciales en matière d’intégrité et de confidentialité des données, de création d’informations de vérification et de protocoles d’accès, etc.

- L’orchestration permet d’intégrer des processus de n’importe quel niveau de complexité et la State Management commune.

- etc.

On constate que le modèle Once-Only correspond à une combinaison de modèles plus généraux. Outre ces derniers, d’autres modèles et mécanismes de sécurité doivent être mis en place afin de garantir la conformité du flux d’informations, dans le cas notamment de données à caractère personnel. Les modèles de sécurité ne sont pas l’objet du présent document.

### One-Stop-Shop

Le principe One-Stop-Shop allège le fardeau administratif des entreprises opérant dans différents pays de l’UE et de l’AELE. Dans le contexte de la cyberadministration, le principe du One-Stop-Shop permet de définir des modèles d’interaction entre entreprises et autorités.

Dans ce document, nous expliquons l’architecture One-Stop-Shop en nous appuyant sur des cas d’application impliquant les pays de l’UE et la Suisse. Ce cas de figure, très général, couvre également les interactions entre les autorités de différents cantons en Suisse. Qui plus est, il arrive fréquemment que des entreprises suisses opèrent dans d’autres pays européens ou inversement. Cela peut aussi concerner l’interaction de l’administration publique avec celle d’autres pays, dont les autorités fiscales, le transfert de droits civils ou de documents délivrés par l’État (p. ex. permis de conduire), etc.

Une organisation ayant son siège dans un pays et opérant dans ce même pays (en vendant un produit ou une prestation de service à sa clientèle locale par exemple) est tenue de s’inscrire au registre de ce pays, de s’acquitter de la TVA auprès des autorités des contributions de ce pays, etc. Si l’organisation opère sur des marchés étrangers, elle doit traditionnellement prendre contact avec les autorités de ces pays afin de s’y inscrire, de s’acquitter de la TVA, etc. Ce modèle classique est illustré par la [Figure 32](#_Ref171427095).

<figure>
<img src="./media/0122-fr-image31.png" style="width:3.50394in;height:3.39938in" />
<figcaption><p><span id="_Ref171427095" class="anchor"></span>Figure 32: Entreprises sur les marchés et autorités nationaux et étrangers (simplifié)</p></figcaption>
</figure>

Les autorités à l’étranger peuvent avoir recours à différentes interfaces d’affaires et différents objets d’affaires pour les informations à caractère personnel et transactionnel; une situation illustrée par la [Figure 33](#_Ref128668169). La charge administrative et financière supplémentaire imposée par les autorités étrangères risque de dissuader l’entreprise d’opérer sur ces marchés.

<figure>
<img src="./media/0122-fr-image32.png" style="width:3.93701in;height:3.89116in" />
<figcaption><p><span id="_Ref128668169" class="anchor"></span>Figure 33 Entreprises sur les marchés et autorités nationaux et étrangers (interfaces et objets d’affaires)</p></figcaption>
</figure>

<figure>
<img src="./media/0122-fr-image33.png" style="width:3.46457in;height:3.44588in" />
<figcaption><p><span id="_Ref171427868" class="anchor"></span>Figure 34: One-Stop-Shop pour prestations de services d’entreprise</p></figcaption>
</figure>

Concernant la mise en œuvre du principe One-Stop-Shop au sein des pays de l’UE et de l’AELE, certaines des entraves administratives sont en passe d’être réduites ou supprimées. Les interactions de l’entreprise, qui opère sur d’autres marchés de l’UE et de l’AELE, sont limitées aux autorités du seul pays où elle a son siège. L’entreprise s’enregistre une seule fois auprès des autorités nationales, s’acquitte auprès des autorités fiscales du siège de l’entreprise de la taxe sur la valeur ajoutée sur les ventes réalisées sur les marchés des États membres de l’AELE et de l’UE, etc. Les autorités de ces pays assument la responsabilité de l’enregistrement dans les autres États membres, de la distribution de la taxe sur la valeur ajoutée en fonction du chiffre d’affaires.

Le One-Stop-Shop fonctionne selon un principe similaire lorsque l’entreprise propose des prestations numériques à des clients dans différents pays de l’AELE et de l’UE. Certaines autorités au sein des États membres de l’UE et de l’AELE peuvent en outre proposer des services numériques pour l’enregistrement, le règlement de la TVA, etc. (figure 33). Le modèle global du One-Stop-Shop avec des prestations numériques demeure le même que pour les prestations non numériques conventionnelles ([Figure 35](#_Ref128668350)).

Dans nos diagrammes, l’entreprise en question propose des prestations numériques à des clients sur le marché national et à des clients dans deux autres pays. La [Figure 34](#_Ref171427868) illustre la situation générale dans laquelle les prestations des autorités nationales et étrangères sont proposées dans un format numérique ou dans un format non numérique conventionnel (sur un autre marché étranger). Le One-Stop-Shop permet à l’entreprise de n’avoir affaire qu’aux services administratifs du pays qui abrite son siège. Il incombe aux autorités locales de recourir aux services appropriés (qu’ils soient numériques ou non) fournis par les autorités correspondantes dans les autres États membres dans lesquels l’entreprise fournit ses services numériques ([Figure 35](#_Ref128668350)).

Il peut s’agir d’une entreprise du secteur public ou privé. Elle peut en outre proposer plusieurs services soumis à des réglementations différentes. Cela signifie que les réglementations qui s’appliquent au One-Stop-Shop peuvent ne pas s’appliquer à l’ensemble des prestations et des processus de l’entreprise. Afin de marquer visuellement ce cas d’application dans les diagrammes, l’entreprise n’est que partiellement couverte par le champ d’application des règles administratives pertinentes.

<figure>
<img src="./media/0122-fr-image34.png" style="width:3.54331in;height:3.39522in" />
<figcaption><p><span id="_Ref128668350" class="anchor"></span>Figure 35: Prestation numérique sur les marchés et les autorités nationaux et étrangers</p></figcaption>
</figure>

<figure>
<img src="./media/0122-fr-image35.png" style="width:3.54331in;height:3.44988in" />
<figcaption><p><span id="_Ref128668344" class="anchor"></span>Figure 36 One-Stop-Shop pour prestations numériques</p></figcaption>
</figure>

<figure>
<img src="./media/0122-fr-image36.png" style="width:3.54331in;height:3.45026in" />
<figcaption><p><span id="_Ref128668477" class="anchor"></span>Figure 37 Exigences et autorité de surveillance pour les prestations numériques concernant les marchés nationaux et étrangers</p></figcaption>
</figure>

L’application du principe One-Stop-Shop aux réglementations en matière de gestion des données dans différents pays membres de l’UE représente un enjeu important à cet égard. Les services numériques proposés dans un pays sont soumis aux dispositions en matière de protection des données du pays concerné. La prestation de services numériques doit se faire en conformité avec les exigences légales de chaque pays dans lequel est mise à disposition la prestation. Dans le scénario classique, les autorités de surveillance dans chaque pays peuvent adresser des plaintes directement à l’entreprise ([Figure 36](#_Ref128668344)). Une situation qui peut se révéler un véritable cauchemar, propre à rendre impossible toute activité à l’étranger d’une organisation.

Avec le principe One-Stop-Shop à l’échelle de l’UE et de l’AELE, l’entreprise ne doit plus traiter qu’avec les autorités de réglementation et de surveillance de son pays d’origine. C’est à ces dernières qu’incombe la responsabilité de la vérification de la conformité auprès des autorités de surveillance des autres États membres de l’UE. En cas de manquements en matière de conformité, les autorités de surveillance des marchés étrangers peuvent introduire des plaintes auprès des autorités de contrôle du siège de l’entreprise (figure 36).

Les modèles relatifs au principe One-Stop-Shop font ressortir la dépendance vis-à-vis d’autres modèles:

- La stratification des services, le modèle de passerelle API et le modèle d’orchestration peuvent être mis à contribution à des fins de communication entre les autorités dans différents niveaux administratifs.

- Le modèle de fédération est important pour l’harmonisation des exigences envers les prestations numériques et l’utilisation d’interfaces numériques communes, d’objets d’affaires, de représentations et d’objets de données communs.

L’approche One-Stop-Shop a pour but de permettre aux organisations et aux individus de gérer, depuis leur lieu de résidence, la protection des données franchissant les frontières. Elle exige en outre un traitement cohérent de tels enjeux dans les pays de l’UE et de l’AELE.

<figure>
<img src="./media/0122-fr-image37.png" style="width:3.54331in;height:3.49987in" />
<figcaption><p><span id="_Toc195274642" class="anchor"></span>Figure 38: One-Stop-Shop pour les exigences et l’autorité de surveillance pour les prestations numériques</p></figcaption>
</figure>

Une organisation centralisée sur une plateforme inter-autorités, pour laquelle les entreprises ne sont pas obligées de savoir quelle autorité est compétente pour quelle prestation, peut ainsi être mise en place dans le pays d’origine. Cette organisation centralisée recueille et organise les exigences de tous les pays qui prennent part à cette solution. L’entreprise ou la personne physique qui opère dans d’autres pays se voit remettre toutes les exigences de cette organisation centrale et est contrôlée par cette même organisation, œuvrant pour le compte des organisations correspondantes dans les autres pays. La somme de ces exigences est appelée à impacter la conception du service numérique qui sera proposé aux clients de l’entreprise dans tous les pays concernés. Les données d’entreprise, qui sont régulièrement demandées, ne doivent plus être saisies qu’une seule fois ou peuvent être directement importées depuis des registres ou services du pays d’origine (principe Once-Only).

Il est important de noter que le principe One-Stop-Shop présuppose, dans la majorité des cas d’application importants, une mise en œuvre correcte du principe Once-Only et des modèles de fédération, dans la mesure où les informations, les données à caractère personnel et les transactions peuvent et doivent faire l’objet d’échanges entre les autorités de différents pays; l’harmonisation nécessaire des processus, des conditions aux limites et des réglementations s’inscrit également dans le modèle de fédération.

## Modèle de technologie

Dans ce chapitre, nous fournissons des descriptions de base des modèles d’architecture majeurs qui combinent les éléments et composants tirés des couches d’application et d’infrastructure, mais pas forcément de la couche sémantique.

Il est à noter que différentes organisations, à différents niveaux, peuvent prendre en charge différentes applications et différents produits pour leur infrastructure.

### Catalogues de données – centralisation des métadonnées

Différents types de données sont gérés par différents fournisseurs de données. Ces derniers doivent être faciles à identifier lorsque des exigences se posent quant à l’utilisation de leurs données. Les fournisseurs de données sont par conséquent agrémentés de métadonnées communicatives pour pouvoir les découvrir plus efficacement.

Un mécanisme de reconnaissance pour les fournisseurs de données, comme un catalogue de données par exemple, doit être intégré au paysage des services dans son ensemble. Les métadonnées de fournisseurs de services peuvent être publiées et gérées de façon centralisée dans un registre de métadonnées en vue de fournir un moyen formel d’enregistrer et de repérer les fournisseurs de données.

Le catalogue de données doit être présenté comme un élément central d’une architecture épaulée par des processus formels d’enregistrement et de reconnaissance. Le catalogue de données doit être suffisamment fiable: son utilisation et sa maintenance nécessaires doivent être intégrées aux processus de mise à disposition et de gouvernance des fournisseurs de données.

Sur la [Figure 39](#_Ref171428137), l’utilisateur d’une application a besoin d’accéder aux données B. L’application accède au catalogue de données afin de découvrir quelle prestation numérique met à disposition les données B. Les fournisseurs de données A et B ont déjà mis à disposition les métadonnées correspondantes dans le registre central des métadonnées. En cas de succès de la reconnaissance, l’application accède aux données du fournisseur de données B correspondant.

<figure>
<img src="./media/0122-fr-image38.png" style="width:5.47244in;height:3.5557in" />
<figcaption><p><span id="_Ref171428137" class="anchor"></span>Figure 39: Métadonnées centralisées</p></figcaption>
</figure>

### Registre de services fédéré (Federated Service Registry)

Toutes les prestations de services de l’administration publique doivent être publiées et réglementées. Les métadonnées de service doivent être publiées à l’endroit le plus central pour chaque unité d’organisation.

- Administration cantonale: chaque canton publie ses prestations de services dans un registre qui lui est propre.

- Administration fédérale: l’administration fédérale publie ses prestations dans un registre spécifique.

Un mécanisme de registre fédéral commun est établi entre les administrations cantonales et fédérales. Les registres des administrations cantonales permettent l’accès au registre de l’administration fédérale. Le registre de l’administration fédérale propose l’accès aux registres de l’administration cantonale.

Afin de faciliter l’interopérabilité des registres cantonaux et fédéraux avec d’autres services et applications numériques, nous avons recours au modèle de normalisation dans les interfaces de registre. Tous les registres de l’administration cantonale disposent d’une interface standardisée commune afin de permettre à un registre central d’y rechercher et d’y trouver les services publiés.

La transformation d’une interface d’enregistrement propriétaire en une interface standardisée peut être effectuée à l’aide du modèle d’adaptateur. Les modèles de fournisseur-consommateur et de ressources utilisées en commun peuvent être mis à contribution pour la mise en œuvre des registres de services dans les différentes unités administratives publiques. L’important est ici que les registres soient mis en œuvre par des produits arrivés à maturité et fiables.

Ce modèle est en interaction avec la stratification des services. Les services propres à un processus couvrent un cas d’application particulier. Plus généraux, les services agnostiques participent à plusieurs processus. Les personnes et partenaires ont souvent besoin d’un service spécifique au processus. Les processus internes de l’administration publique peuvent avoir besoin de services agnostiques. Cela signifie que la stratification des services exerce une influence sur l’organisation de l’enregistrement des services.

L’entretien du contenu des registres doit s’inscrire dans le cycle de vie de la mise à disposition de services. Les équipes d’architectes cantonales et fédérales doivent mettre à disposition des directives concernant la création de métadonnées sur les prestations, à publier dans les cahiers des charges.

### Expressions canoniques, conventions de dénomination courantes

Des interfaces de services différentes peuvent exprimer des services, des interventions, des messages et des structures de données semblables, mais avec des noms et des termes différents. Ces disparités de dénomination et de terminologie peuvent conduire à des incohérences et de la confusion dans les descriptions, qui peuvent nuire à une interprétation commune des services fournis. Un défaut d’interprétation commune peut prêter à confusion et entraver toute collaboration et interopérabilité dans un environnement fédéré.

Des conventions globales de dénomination sous forme de normes peuvent être imposées aux différents niveaux de l’administration cantonale. Les noms et expressions standardisés doivent être mis à disposition dans chaque langue en usage dans l’administration publique. Les exigences canoniques doivent prévaloir sur les différents niveaux de gouvernance de l’architecture.

### Opérations précises

Les services d’entité offrent généralement aux entités un accès sommaire. Dans de nombreux cas de figure, l’accès souhaité à une partie de l’adresse d’une personne renseigne sur toutes les coordonnées de la personne concernée. Nombre de bénéficiaires de services n’ont souvent besoin que d’une infime partie des informations collectées dans une entité. Par exemple, la commune ou le canton d’une personne suffisent dans bien des cas, les coordonnées complètes étant alors superflues. De même, certains services peuvent demander l’état civil sans s’intéresser au nom du compagnon/de la compagne ou à la tranche d’âge (personne de moins de 18 ans par exemple) sans préciser la date de naissance.

Bien que la réponse de l’entité complète fournisse les données requises, il n’est pas rare que le bénéficiaire de services ne soit pas habilité à accéder à toutes les données à caractère personnel, même si certains attributs ou caractéristiques comme la commune, la ville, le canton ou la tranche d’âge ne font pas forcément l’objet d’une telle restriction. Les services d’entités doivent donc proposer également une liste d’opérations précises qui fournissent des attributs ou des caractéristiques spécifiques. Ces opérations doivent s’inscrire dans l’interface standardisée des services.

Il est important de ne pas mettre à disposition de liste exhaustive d’opérations précises potentiellement superflues, sous peine d’entraîner des chevauchements de ressources et des problèmes de gouvernance.

### Interventions idempotentes

Plusieurs transactions sont susceptibles d’échouer du fait de problèmes de réseau, de matériel ou de logiciel. Autant d’erreurs qui peuvent se traduire par des situations dans lesquelles les consommateurs de services ignorent le statut de leurs demandes (requests). Ils peuvent émettre à nouveau les messages de demande, avec à la clé un éventuel comportement imprévisible ou indésirable du service lorsque celui-ci reçoit ou traite la même demande plusieurs fois.

L’idempotence garantit que les appels répétés d’une opération de service n’ont aucun effet imprévisible et indésirable. Les opérations Read Only (lecture seule) sont généralement idempotentes, sauf si chaque accès donne lieu à une facturation (frais de gestion pour certains accès aux données, etc.).

Les opérations qui modifient les données, comme les nouvelles inscriptions à un cours ou l’enregistrement d’un nouveau-né dans une commune par exemple, peuvent en revanche être à l’origine de comportements indésirables lorsqu’elles sont exécutées à plusieurs reprises en utilisant les mêmes données.

Chaque opération peut être rendue idempotente en incluant pour ce faire un identifiant de transaction unique comme un horodatage ou un identifiant de session, une valeur de hachage, etc. Grâce à l’utilisation d’identifiants de transaction, une application reconnaît qu’une demande répétée a déjà donné lieu à une transaction le cas échéant réussie. Dans ce cas, l’application peut inscrire les nouvelles demandes au protocole sans autres modifications des données.

Il est très important que chaque identifiant de transaction soit affecté à une modification précise. Les compositions de plusieurs services, qui mettent à jour plusieurs entités dans différentes transactions, doivent employer différents identifiants de transaction. Les services qui utilisent d’autres services doivent transmettre les identifiants de transaction. La création de nouveaux identifiants de transaction, plutôt que leur partage, peut être à l’origine d’un comportement indésirable si des chemins différents sont utilisés pour une seule et même transaction.

L’idempotence vaut également pour les transactions d’affaires. Un processus d’affaires est lancé par une annonce (inscription) avec son propre identifiant d’affaires. Toutes les sous-transactions d’affaires que les unités d’affaires mettent à jour ou créent dans cette opération d’affaires utilisent des identifiants qui dérivent de l’identifiant d’affaires commun.

Un cas d’affaires qui consiste en un enregistrement d’une famille à une nouvelle adresse génère par exemple une annonce pour cette inscription (enregistrement). Cette notification a une nouvelle identification. L’enregistrement de chacun des membres est effectué au moyen d’identifiants supplémentaires, par exemple:

- (Identifiant1, Membre1)

- (Identifiant1, Membre2)

- etc.

Nous nous assurons de cette manière que les transactions d’affaires idempotentes peuvent être décomposées en sous-transactions idempotentes.

### Abstraction des processus

La logique de processus d’affaires non agnostique est généralement établie après la définition des services utilitaires et d’entité agnostiques. Le taux de réutilisation dans notre architecture s’en trouve ainsi grandement accru.

Les concepteurs qui commencent par établir la logique non-agnostique tendent à intégrer la logique agnostique dans les services non-agnostiques.

### Orchestration

L’orchestration se fonde sur la définition d’une logique de processus d’affaires non agnostique et sur sa modélisation et son exécution en utilisant des normes, des outils et des systèmes spécifiques. Les normes de conception peuvent comprendre BPMN et l’outil (tool) repose sur la technologie BPM.

Concernant l’orchestration, la gestion des états intermédiaires dans les processus de longue haleine et la gestion des transactions est importante. Les états intermédiaires sont modélisés dans des entités spéciales, qui ne sont utilisées que dans le cadre du processus, et sont conservés temporairement dans un référentiel d’états. Lorsque l’exécution d’une instance de processus échoue, une nouvelle instance du même processus peut être relancée depuis le point où a été arrêtée l’instance ayant échoué. Ceci est rendu possible par l’état intermédiaire enregistré: la nouvelle instance de processus utilise l’état intermédiaire enregistré du processus défaillant.

Un échec des longs processus complexes est possible après la création et la mise à jour de l’état de plusieurs entités. Si l’erreur persiste, l’état en résultant risque d’être incomplet ou incohérent. Le processus doit par conséquent définir des procédures alternatives qui annulent ou compensent les transactions déjà réalisées: aucun retour en arrière n’est possible.

Les processus alternatifs exigent des analyses, des conceptions et des mises en œuvre supplémentaires. Dans certains cas, une intervention humaine peut aussi être nécessaire. Une personne est par exemple enregistrée pour une activité; à un moment donné dans le processus d’enregistrement, un document manque ou n’est pas correctement validé. Dans ce cas de figure, il peut arriver que la personne doive être informée du problème, qu’un processus alternatif doive annuler ou reporter l’enregistrement jusqu’à ce que le document ait été produit, la personne restant alors à un état intermédiaire. Il est également possible de demander un autre document, une intervention ou autre chose encore.

Toute piste alternative requiert une analyse d’affaires, une conception, une mise en œuvre, des essais et une mise à disposition appropriés, comme une nouvelle définition de processus.

### Events

Toutes les transactions avec l’administration publique reposent sur des événements asynchrones. Les personnes s’enregistrent dans une nouvelle commune, enregistrent leurs animaux de compagnie, demandent un permis de conduire ou une autorisation pour des activités ou manifestations publiques précises, déclarent leurs revenus, sollicitent des allocations chômage, etc.

Ces transactions demandent généralement un traitement fastidieux qui ne saurait être mis en œuvre de manière synchrone. C’est pourquoi les transactions sont effectuées en émettant des Events (notifications).

Ces Events établissent une communication unilatérale du bénéficiaire de prestations au prestataire et inversement.

Il est possible que le prestataire soit inconnu du bénéficiaire de prestations. Dans ce cas, le bénéficiaire de prestations crée un Event (événement) sur la base duquel l’autorité compétente peut prendre des mesures. Cela aboutit au modèle Publish-Subscribe.

Le consommateur de services est mis au courant des événements lorsque la demande est à nouveau clôturée. Une notification est émise par le prestataire et reçue de façon asynchrone par l’utilisateur du service, dans une boîte aux lettres par exemple. En suivant le même modèle, les autorités peuvent effectuer des demandes à des personnes, à des entreprises ou à d’autres autorités.

Du point de vue d’une personne ou d’un partenaire, la transaction peut paraître synchrone. Par exemple, une demande de compte de crédit conditionnel COVID-19 pour les PME peut donner lieu à un nouveau numéro de compte dans un délai court. Il ne s’agit toutefois que de la première étape du processus. Les étapes suivantes sont exécutées selon un intervalle de temps différent.

### Stockage des données et modèles de réplication

La combinaison des administrations fédérale et cantonale et la séparation des tâches entre différentes autorités au niveau local et fédéral s’accompagnent de multiples défis en matière de stockage et de réplication des données.

Le partitionnement des données (division de la mémoire pour les données en unités de moindre taille) et la réplication sont deux points importants concernant le stockage des données. Dans une architecture éclatée, l’indisponibilité temporelle des composants et services numériques est un enjeu qu’il convient de gérer: la gestion réussie de telles dépendances est rendue possible par une communication asynchrone. Par ailleurs, la réplication des données comprend la réplication Master-Slave, la Peer-to-Peer et les combinaisons de réplication avec le partitionnement des données.

Deux dimensions supplémentaires concernent a) la période au cours de laquelle les données doivent perdurer sans que leur intégrité ne soit compromise de quelque manière que ce soit (sauvegarde à long terme), et b) la prise en charge de différents formats pour les données non structurées (Schema-less Storage). L’abondance des systèmes, formats de données et représentations parmi les différentes autorités et la communication avec plusieurs partenaires distincts imposent un regroupement minutieux des interfaces servant à l’échange et au traitement des données.

Les architectes et les développeurs de la couche de données des prestations numériques doivent tenir compte de ces préoccupations dans leurs solutions et apporter la conception appropriée.

# Sécurité

Les fondements légaux en vigueur pour les unités administratives concernées doivent être pris en compte.

# Exclusion de responsabilité - droits de tiers

Les normes élaborées par l’Association **eCH** et mises gratuitement à la disposition des utilisatrices et utilisateurs ou référencées par **eCH** ont seulement valeur de recommandations. L’Association **eCH** ne peut en aucun cas être tenue pour responsable des décisions ou mesures prises par une utilisatrice ou un utilisateur sur la base des documents qu’elle met à disposition. L’utilisatrice ou utilisateur est tenu/e d’étudier attentivement les documents avant de les mettre en application et au besoin de procéder aux consultations appropriées. Les normes **eCH** ne remplacent en aucun cas les consultations techniques, organisationnelles ou juridiques appropriées dans un cas concret.

Les documents, méthodes, normes, procédés ou produits référencés dans les normes **eCH** peuvent le cas échéant être protégés par des dispositions légales sur les marques, les droits d’auteur ou les brevets. L’obtention des autorisations nécessaires auprès des personnes ou organisations détentrices des droits relève de la seule responsabilité de l’utilisatrice ou de l’utilisateur.

Bien que l’Association **eCH** mette tout en œuvre pour assurer la qualité des normes qu’elle publie, elle ne peut fournir aucune assurance ou garantie quant à l’absence d’erreur, l’actualité, l’exhaustivité et l’exactitude des documents et informations mis à disposition. La teneur des normes **eCH** peut être modifiée à tout moment sans préavis.

Toute responsabilité relative à des dommages que l’utilisatrice ou l’utilisateur pourrait subir par suite de l’utilisation des normes **eCH** est exclue dans les limites des réglementations applicables.

# Droits d’auteur

Quiconque élabore des normes **eCH** en conserve la propriété intellectuelle. Elle ou il s’engage toutefois à mettre gratuitement, et pour autant que ce soit possible, la propriété intellectuelle en question ou ses droits à une propriété intellectuelle de tiers à la disposition des groupes de spécialistes respectifs ainsi qu’à l’Association **eCH** pour une utilisation et un développement sans restriction dans le cadre des buts de l’association.

Les normes élaborées par les groupes de spécialistes peuvent, moyennant mention des autrices et auteurs **eCH** respectifs, être utilisées, développées et déployées gratuitement et sans restriction.

Les normes **eCH** sont complètement documentées et libres de toute restriction relevant du droit des brevets ou de droits de licence. La documentation correspondante peut être obtenue gratuitement.

Les présentes dispositions s’appliquent exclusivement aux normes élaborées par **eCH**, non aux normes ou produits de tiers auxquels il est fait référence dans les normes **eCH**. Les normes incluront les références appropriées aux droits de tiers.

# Annexe A – Références et bibliographie

<table style="width:96%;">
<colgroup>
<col style="width: 30%" />
<col style="width: 65%" />
</colgroup>
<thead>
<tr>
<th>[ArchGov]</th>
<th>Développement d’architecture avec TOGAF, guide pour les architectes d’entreprise dans l’administration publique. Architecture Board Confédération, 2009</th>
</tr>
</thead>
<tbody>
<tr>
<td>[ArchiMate]</td>
<td><p>ArchiMate® 31 Specification, <a href="https://pubs.opengroup.org/architecture/archimate3-doc/"><u>https://pubs.opengroup.org/architecture/archimate3-doc/</u></a></p>
<p>ArchiMate s’articule en trois couches centrales et deux couches d’extension. Les trois couches principales s’adaptent comme suit aux ADM de TOGAF:</p>
<ul>
<li><p>Couche des affaires – phase B</p></li>
<li><p>Couche d’application – phase C</p></li>
<li><p>Couche technologique – phase D</p></li>
</ul>
<p>Dans le modèle décrit dans le présent document, nous avons recours à un niveau d’extension attribué comme suit:</p>
<ul>
<li><p>Stratégie et motivation – Preliminary, phase A, gestion des exigences et partie de la phase H</p></li>
</ul></td>
</tr>
<tr>
<td>[Vocabulaire des principaux services publics]</td>
<td><a href="https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/solution/core-public-service-vocabulary/about"><u>https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/solution/core-public-service-vocabulary/about</u></a></td>
</tr>
<tr>
<td>[eCH-0070]</td>
<td>eCH-0070 Inventaire des prestations de l’administration publique suisse, version 4.0 12.04.2012.</td>
</tr>
<tr>
<td>[eCH-0107]</td>
<td>eCH-0107 Principes de conception pour la gestion de l’identité et de l’accès (IAM), version 3.0, 07.02.2019</td>
</tr>
<tr>
<td>[EIF]</td>
<td>Nouveau cadre d’interopérabilité européen, version du 27 mars 2017 <a href="https://ec.europa.eu/isa2/eif_">https://ec.europa.eu/isa2/eif_</a>fr</td>
</tr>
<tr>
<td>[IEEE 1471]</td>
<td>ANSI/IEEE 1471-2000. IEEE Recommended Practice for Architectural Description of Software-Intensive Systems. IEEE, 2007 (repris de ISO/IEC 42 010).</td>
</tr>
<tr>
<td>[Stratégie]</td>
<td>Stratégie suisse de cyberadministration. Adoptée par le Conseil fédéral le 24 janvier 2007.</td>
</tr>
<tr>
<td>[TOGAF]</td>
<td>TOGAF version 9. The Open Group Architecture Framework (TOGAF). The Open Group, 2009.</td>
</tr>
<tr>
<td>[Vocabulaire des principaux services publics]</td>
<td><a href="https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/solution/core-public-service-vocabulary/about"><u>https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/solution/core-public-service-vocabulary/about</u></a></td>
</tr>
</tbody>
</table>

# Annexe B – Collaboration et vérification

|                   |     |
|-------------------|-----|
| Filippos Santas   |     |
| Andreas Spichiger |     |
| Hubert Rötzer     |     |
| Marcel Matter     |     |

# Annexe C – Abréviations et glossaire

<table style="width:97%;">
<colgroup>
<col style="width: 24%" />
<col style="width: 72%" />
</colgroup>
<thead>
<tr>
<th>ArchiMate</th>
<th>ArchiMate 31 [<a href="https://en.wikipedia.org/wiki/ArchiMate"><u>https://en.wikipedia.org/wiki/ArchiMate</u></a>] est une norme de l’Open Group [<a href="https://www.opengroup.org/"><u>https://www.opengroup.org/</u></a>] reposant sur la norme IEEE Std 1471:2000 (ISO/IEC/IEEE 42010:2011, Ingénierie des systèmes et des logiciels — Description de l’architecture)<em><br />
</em></th>
</tr>
</thead>
<tbody>
<tr>
<td>EIF</td>
<td>Cadre d’interopérabilité européen</td>
</tr>
<tr>
<td>SEAC</td>
<td>Swiss E-Government Architecture Community</td>
</tr>
<tr>
<td>TOGAF</td>
<td>The Open Group Architecture Framework</td>
</tr>
</tbody>
</table>

Les notions sémantiques fondamentales et les objets d’information relatifs au traitement des affaires sont définis dans d’autres normes eCH. Pour les éléments de modélisation, on utilise les définitions selon \[ArchiMate\].

<table style="width:97%;">
<colgroup>
<col style="width: 24%" />
<col style="width: 72%" />
</colgroup>
<thead>
<tr>
<th>Acteur<br />
[Business Actor]</th>
<th>[ArchiMate] Un acteur est une personne ou une entité organisationnelle qui exerce des activités commerciales dans le cadre d’un rôle qu’elle assume.</th>
</tr>
</thead>
<tbody>
<tr>
<td>Attribut</td>
<td>Représentation sémantique d’une propriété attribuée à un sujet, qui décrit plus avant le sujet.</td>
</tr>
<tr>
<td>Tâche</td>
<td>Une fonction d’État dont est chargée une autorité par une disposition légale et dont elle s’acquitte au moyen de prestations.</td>
</tr>
<tr>
<td>Prestation<br />
[Business Service]</td>
<td><p>[ArchiMate] Un Business Service expose la fonctionnalité des Business Roles ou des des Business Collaborations par rapport à leur environnement. Cette fonctionnalité est accessible via une ou plusieurs interfaces d’affaires. Un Business Service est réalisé par un ou plusieurs Business Processes, Business Functions ou Business Interactions, qui sont exécutés par les Business Roles ou les Business Collaborations.</p>
<p>Dans le modèle concret, le Business Service est toujours la prestation publique à fournir par une autorité dans son rôle de prestataire.</p></td>
</tr>
<tr>
<td>Fonction,<br />
fonction d’affaires<br />
[Business Function]</td>
<td><p>[ArchiMate] Une fonction d’affaires est un regroupement de comportements d’affaires selon des critères sélectionnés (de façon caractéristique, les ressources et/ou compétences d’affaires requises) et alignés de façon fidèle sur une organisation, sans pour autant être nécessairement réglementés de manière explicite par l’organisation. Un processus d’affaires est constitué d’une série de fonctions d’affaires. Alors que les processus d’affaires décrivent le flux des activités, les fonctions d’affaires rassemblent les activités selon les compétences, les connaissances et les ressources nécessaires.</p>
<p>Une Business Function peut accéder à des objets d’affaires. Une Business Function peut réaliser un ou plusieurs Business Services et utiliser des Application Services ou Business Services (internes). Une Business Function peut être attribuée à un Business Role ou à un composant d’application.</p></td>
</tr>
<tr>
<td>Capacité d’affaires<br />
[Business Capability]</td>
<td><p>[ArchiMate] Une capacité d’affaires représente la capacité qu’a un élément structurel actif, par exemple un système, une personne ou une organisation, de produire des résultats [outcome] qui servent à atteindre un objectif [goal] ou représentent une valeur [value].</p>
<p>[GfbUA] Les capacités d’affaires comprennent des processus d’affaires et des objets d’affaires comme éléments centraux essentiels.</p></td>
</tr>
<tr>
<td>Objet d’affaires<br />
[Business Object]</td>
<td>[ArchiMate] Un objet d’affaires modélise un type d’objet (cf. une classe UML) qui peut exister en plusieurs instances.<br />
Les objets d’affaires sont passifs au sens où ils ne lancent ni n’exécutent aucun processus. Un objet d’affaires peut être réalisé par une <strong>représentation</strong> ou un <strong>objet de données</strong>.</td>
</tr>
<tr>
<td>Processus d’affaires<br />
[Business Process]</td>
<td>[ArchiMate] Un processus d’affaires représente un enchaînement d’activités d’affaires qui aboutit à un résultat précis, tel un ensemble de produits ou de prestations.<br />
Alias: Processus</td>
</tr>
<tr>
<td>Service d’affaires<br />
[Business Service]</td>
<td><p>[ArchiMate] Un service d’affaires représente un comportement explicitement défini qu’exerce un rôle, un acteur ou une collaboration d’affaires dans son environnement.</p>
<p>Un service d’affaires est défini comme la fonctionnalité visible de l’extérieur («logique») qui revêt une certaine importance pour l’environnement et qui est réalisée par un comportement d’affaires (processus d’affaires, fonction d’affaires ou interaction d’affaires).</p>
<p>Un service d’affaires met à disposition la fonctionnalité de rôles ou de collaborations de son environnement. Cette fonctionnalité est accessible via une ou plusieurs interfaces d’affaires. Un Business Service est réalisé par un ou plusieurs processus d’affaires, fonctions d’affaires ou interactions d’affaires, qui sont exécutés par les Business Roles ou les Business Collaborations.</p>
<p>Alias: Service ou prestation de service</p></td>
</tr>
<tr>
<td>Canal</td>
<td>Voie de transmission d’un envoi de l’expéditeur au destinataire, y compris le support, et autres caractéristiques pertinentes de la transmission.</td>
</tr>
<tr>
<td>Partenaire</td>
<td>Une personne physique ou morale qui prend part à la fourniture de prestations d’une autorité dans le cadre d’une collaboration.</td>
</tr>
<tr>
<td>Produit</td>
<td>[ArchiMate] Un produit est composé d’un ensemble de services et d’un contrat qui définit les caractéristiques, les droits et les exigences qui y sont associés.</td>
</tr>
<tr>
<td>Rôle<br />
[Business Role]</td>
<td>[ArchiMate] Un rôle représente la responsabilité d’un acteur dans un cas d’affaires ou un événement d’affaires d’assumer les activités d’affaires prévues pour le rôle.</td>
</tr>
<tr>
<td>Partie prenante</td>
<td>[ArchiMate] Les <strong>parties prenantes</strong> sont des individus, des groupes ou des organisations qui, dans leurs <strong>rôles</strong>, ont des intérêts et des préoccupations [Concerns] concernant l’architecture d’un système.</td>
</tr>
<tr>
<td>Sujet</td>
<td>Une personne physique, une organisation ou un service qui accède ou souhaite accéder à une ressource.</td>
</tr>
</tbody>
</table>

# Annexe D – Modifications par rapport à la version précédente

Cette version a été largement remaniée.

La version précédente était une Best Practice, alors que le présent document constitue une norme. Les connaissances sur le sujet ont beaucoup évolué entretemps. La diffusion du langage ArchiMate, plus directement compatible avec les concepts architecturaux qu’UML et BPMN, y a grandement contribué. ArchiMate est utilisé dans tout le présent document. La formalisation du contenu permet d’exprimer avec davantage de concision quels concepts sont standardisés et de quelle manière. Même si eCH-0122 conserve encore un niveau d’abstraction élevé, la conformité à eCH-0122 est bien plus facile à réaliser grâce à la modélisation des concepts.

Les quatre premiers chapitres du document exposent le vocabulaire, les concepts et leurs relations avec un niveau d’abstraction relatif.

Au cœur du document se trouve une cartographie des capacités d’affaires des autorités suisses susceptible de servir de point d’orientation commun pour l’état des lieux, la planification et le pilotage de la mise en place et du développement du système suisse de cyberadministration.

Les deux chapitres suivants introduisent la définition formelle de l’interopérabilité des affaires et technique entre les autorités à tous les niveaux administratifs, ainsi qu’entre les autorités et des tiers. Ces deux chapitres proposent des modèles d’architecture propres à résoudre, à tous les niveaux, nombre de problèmes d’intégration des systèmes et des données dans l’administration.

Certains de ces principes et modèles sont les suivants:

- Interopérabilité / interopérabilité sémantique

- Principe Once-Only

- Principe One-Stop-Shop

- Niveaux administratifs

- Couches de service

Le vocabulaire des principaux services publics se pose en candidat à la dotation du niveau sémantique pour tous les modèles de service nationaux, régionaux et locaux.

Plusieurs modèles technologiques habituellement utilisés en appui ou en combinaison avec les modèles et principes précédemment décrits sont présentés. Tous les principes et modèles sont modélisés dans Archimate et les descriptions contiennent des exemples repris de l’administration publique.

# Annexe E – Liste des illustrations

[Figure 1: Champ d’application [6](#_Toc195274605)](#_Toc195274605)

[Figure 2: Parties prenantes dans le système de cyberadministration suisse. [11](#_Toc195274606)](#_Toc195274606)

[Figure 3: Objets d’information concernant la fourniture de prestations [12](#_Toc195274607)](#_Toc195274607)

[Figure 4 Parties prenantes, objectifs et personnes concernées [20](#_Ref171420145)](#_Ref171420145)

[Figure 5 Parties prenantes, objectifs et personnes concernées: exemple Assurance-maladie [20](#_Toc195274609)](#_Toc195274609)

[Figure 6: Parties prenantes, objectifs et personnes et organisations concernées : processus de permis de construire [21](#_Toc195274610)](#_Toc195274610)

[Figure 7 Modèle de données du traitement des affaires [23](#_Toc195274611)](#_Toc195274611)

[Figure 8: Schéma de distinction [24](#_Toc195274612)](#_Toc195274612)

[Figure 9: Modèle de coopération entre les organisations. [24](#_Toc195274613)](#_Toc195274613)

[Figure 10 Business et élément d’application du mandat [26](#_Toc195274614)](#_Toc195274614)

[Figure 11 Couches sémantiques et techniques du document [28](#_Toc195274615)](#_Toc195274615)

[Figure 12: Capacités d’affaires des autorités [30](#_Ref168067479)](#_Ref168067479)

[Figure 13 Base organisationnelle de la cyberadministration. [35](#_Toc195274617)](#_Toc195274617)

[Figure 14 Composants EIF [36](#_Toc195274618)](#_Toc195274618)

[Figure 15 Modèle d’interopérabilité [37](#_Toc195274619)](#_Toc195274619)

[Figure 16 Provider Consumer [41](#_Toc195274620)](#_Toc195274620)

[Figure 17 Provider-Consumer de services numériques [41](#_Toc195274621)](#_Toc195274621)

[Figure 18 Quelques combinaisons Provider-Consumer importantes [42](#_Toc195274622)](#_Toc195274622)

[Figure 19 Scénarios Loaned-Asset [44](#_Toc195274623)](#_Toc195274623)

[Figure 20 Exemples de Loaned-Asset dans ArchiMate [45](#_Toc195274624)](#_Toc195274624)

[Figure 21 Fédération prestation d’affaires (cas de base) [47](#_Toc195274625)](#_Toc195274625)

[Figure 22 Fédération prestation numérique (cas de base) [48](#_Toc195274626)](#_Toc195274626)

[Figure 23 Fédération prestation d’affaires (cas étendu) [49](#_Toc195274627)](#_Toc195274627)

[Figure 24 Fédération prestation numérique (cas étendu) [50](#_Toc195274628)](#_Toc195274628)

[Figure 25 Fédération prestation numérique (environnements fédéraux imbriqués) [51](#_Toc195274629)](#_Toc195274629)

[Figure 26 Fédération prestation numérique (environnements fédéraux imbriqués II) [52](#_Toc195274630)](#_Toc195274630)

[Figure 27 Normalisation des données [53](#_Toc195274631)](#_Toc195274631)

[Figure 28 Adaptateur [53](#_Toc195274632)](#_Toc195274632)

[Figure 29 Point de terminaison numérique [54](#_Toc195274633)](#_Toc195274633)

[Figure 30 Services agnostiques [55](#_Toc195274634)](#_Toc195274634)

[Figure 31 Stratification des services [57](#_Toc195274635)](#_Toc195274635)

[Figure 32: Entreprises sur les marchés et autorités nationaux et étrangers (simplifié) [59](#_Ref171427095)](#_Ref171427095)

[Figure 33 Entreprises sur les marchés et autorités nationaux et étrangers (interfaces et objets d’affaires) [59](#_Ref128668169)](#_Ref128668169)

[Figure 34: One-Stop-Shop pour prestations de services d’entreprise [60](#_Ref171427868)](#_Ref171427868)

[Figure 35: Prestation numérique sur les marchés et les autorités nationaux et étrangers [61](#_Ref128668350)](#_Ref128668350)

[Figure 36 One-Stop-Shop pour prestations numériques [61](#_Ref128668344)](#_Ref128668344)

[Figure 37 Exigences et autorité de surveillance pour les prestations numériques concernant les marchés nationaux et étrangers [62](#_Ref128668477)](#_Ref128668477)

[Figure 38: One-Stop-Shop pour les exigences et l’autorité de surveillance pour les prestations numériques [63](#_Toc195274642)](#_Toc195274642)

[Figure 39: Métadonnées centralisées [65](#_Ref171428137)](#_Ref171428137)

[Figure 40: Value Chain et capacités de traitement des affaires [78](#_Toc195274644)](#_Toc195274644)

[Figure 41: Capacités d’affaires concernant le traitement des affaires (proposition d’utilisation) [78](#_Toc195274645)](#_Toc195274645)

# Annexe F – Liste des tableaux

[Tableau 1: Concepts mise en œuvre des prestations numériques [19](#_Toc195274646)](#_Toc195274646)

[Tableau 2: Modèle d’information [26](#_Toc195274647)](#_Toc195274647)

[Tableau 3: Capacité d’affaires pour la direction [31](#_Toc195274648)](#_Toc195274648)

[Tableau 4: Capacité d’affaires avec caractère d’exécution [32](#_Toc195274649)](#_Toc195274649)

[Tableau 5: Capacités d’affaire ayant caractère obligatoire [33](#_Toc195274650)](#_Toc195274650)

[Tableau 6: Capacité d’affaires support [34](#_Toc195274651)](#_Toc195274651)

# Annexe G – Capacités d’affaires pour le traitement des affaires

<figure>
<img src="./media/0122-fr-image39.png" style="width:6.69291in;height:3.03818in" />
<figcaption><p><span id="_Toc195274644" class="anchor"></span>Figure 40: Value Chain et capacités de traitement des affaires</p></figcaption>
</figure>

Dans la quasi-totalité des domaines, les capacités de traitement des affaires sont cruciales à la fourniture de prestations, et leur soutien numérique est donc prioritaire pour la cyberadministration. Les solutions nécessaires à cet effet présentent un potentiel considérable de réutilisations multiples.

L’illustration suivante est une proposition de structuration en huit capacités d’affaires.

<figure>
<img src="./media/0122-fr-image40.png" style="width:6.69291in;height:1.67486in" />
<figcaption><p><span id="_Toc195274645" class="anchor"></span>Figure 41: Capacités d’affaires concernant le traitement des affaires (proposition d’utilisation)</p></figcaption>
</figure>

Les capacités d’affaires nécessaires au traitement d’une affaire sont répertoriées et décrites en quelques mots ci-dessous.

**\**

**Fournir et utiliser des informations**.

> *Le bénéficiaire de prestations doit être en capacité d’accéder aux prestations de cyberadministration. En font partie:*

- Trouver la prestation: trouver des informations pertinentes concernant une prestation.

- Trouver un point d’accès: trouver le service compétent pour la prestation souhaitée.

> *Les autorités, en qualité de prestataire, doivent permettre aux partenaires l’accès aux prestations des autorités. En font partie:*

- Mettre à disposition l’infrastructure d’accès: mettre à disposition l’infrastructure pour permettre au partenaire d’accéder aux prestations.

- Publier les informations générales: mettre des informations générales à la disposition du public.

- Publier des informations sur les prestations: publier des informations sur le contenu et l’obtention des prestations des autorités.

- Rendre les prestations accessibles: mettre à disposition des moyens permettant au partenaire d’appeler une prestation (p. ex. formulaires).

- Gérer les prestations: cataloguer et gérer les prestations concernant plusieurs autorités.

- Publier les informations relatives aux autorités: publier les informations sur les autorités, leur offre de prestations et leurs compétences.

- Gérer les autorités: dresser et administrer la liste des autorités avec des informations détaillées.

- Publier les compétences: publier les compétences d’une autorité en un lieu approprié.

- Administrer les compétences: documenter en temps réel les compétences des autorités.

**Traiter un cas d’affaires**

> *Le bénéficiaire de prestations doit:*

- Initialiser le cas d’affaires: passer un ordre à l’autorité concernant une prestation.

- Contribuer au cas d’affaires: contribuer à l’exécution du cas d’affaires à la demande des autorités.

- Envoyer et recevoir des informations: échanger les informations nécessaires au cas d’affaires avec l’autorité.

- Suivre le cas d’affaires: obtenir des informations concernant le statut d’un cas d’affaires ou des paiements afférents.

- Vérifier le résultat: vérifier si le résultat obtenu répond bien aux attentes.

- Contester le résultat: contester le résultat dans le cas où il ne répond pas aux attentes.

> *Les autorités, en qualité de prestataires, doivent:*

- Ouvrir, traiter et documenter un cas d’affaires de manière intelligible.

- Accepter un ordre: accepter un ordre portant sur la fourniture d’une prestation.

- Initialiser le cas d’affaires: ouvrir un nouveau cas d’affaires et saisir les données afférentes.

- Vérifier un ordre: vérification des aspects techniques, syntaxiques, sémantiques et de sécurité d’un ordre.

- Affecter un cas d’affaires: assigner la transaction à un service ou à une autorité à des fins de traitement.

- Élaborer le résultat: préparer le résultat dans le cadre de la fourniture de prestations pour le cas d’affaires.

- Traiter les exceptions: autoriser et traiter les exceptions.

- Suivre le cas d’affaires: déterminer le statut et le service en charge du traitement d’un cas d’affaires.

- Documenter un cas d’affaires (Records Management): collecter et consigner l’ensemble des informations produites dans le cadre du cas d’affaires. Cette capacité d’affaires comprend:

> o Créer un plan d’enregistrement: préparer un plan d’enregistrement comme système de classement pour la documentation.
>
> o Gérer un dossier: créer et gérer des dossiers.
>
> o Déposer un document dans le dossier: ajouter des documents à un dossier et les enregistrer pour le dossier.
>
> o Retirer un dossier: une fois le cas d’affaires clos, archiver ou détruire le dossier.
>
> o Conserver un dossier: conserver le dossier pendant la durée de conservation prescrite.
>
> o Archiver un dossier: au terme de la période de conservation prescrite, proposer le dossier à l’archive compétente dans l’optique d’un archivage permanent.

**Produire et fournir une prestation**

> *Le prestataire doit apporter la capacité de produire, avec ses partenaires, une prestation demandée*.
>
> *Le prestataire doit avoir la capacité de fournir une prestation numérique. Cela inclut la capacité*

- de transmettre de manière fiable au bénéficiaire de prestations les envois contenant des documents ou des données.

- de déterminer le canal: déterminer si un partenaire est bien accessible via un canal sélectionné (courrier, e-mail, téléphone par exemple).

- de gérer une adresse: gérer les adresses des partenaires.

- de déterminer une adresse: déterminer l’adresse à laquelle un partenaire est accessible via le canal souhaité.

- de vérifier l’adresse: vérifier si une adresse est correcte du point de vue syntaxique et qu’elle existe bien.

- d’adresser un paquet d’informations: assigner au paquet l’adresse d’un destinataire, propre au canal (adresse postale, adresse e-mail par exemple).

- d’envoyer un paquet d’informations: fournir un paquet pour envoi via un canal sélectionné.

- de transporter le paquet d’informations: acheminer le paquet de l’expéditeur jusqu’au destinataire.

- de recevoir le paquet d’informations: recevoir une information en qualité de destinataire via un canal spécifique.

**Gérer des données et documents**

> Les autorités, en qualité de prestataire, ont la capacité d’élaborer et de gérer des documents.

- Créer et modifier un document: création et modification d’un document et des métainformations associées.

- Lire un document: lire le contenu et les métadonnées d’un document.

- Imprimer un document: imprimer des documents numériques.

- Numériser un document: transférer des documents papier vers une forme numérique.

- Convertir un document: créer, à partir d’un document, un autre document avec le même contenu, mais sous un autre format.

- Gérer le document: déposer un document et le guider à travers le cycle de vie des documents.

- Signer une information: confirmer une information en y apposant une signature.

**Organiser la coopération**

> *Les prestataires doivent avoir les capacités de collaboration suivantes entre eux et avec les bénéficiaires de prestations.*
>
> Capacité à traiter des cas d’affaires en commun.

- Parler aux partenaires: communication verbale avec les partenaires.

- Prendre rendez-vous: rechercher et convenir de rendez-vous communs.

- Réserver l’infrastructure: réserver l’infrastructure pour une utilisation sur une période donnée.

- Tenir une réunion: organiser des réunions ciblées et animées avec les partenaires.

- Obtenir du feedback: obtenir du feedback concernant les contenus créés par les partenaires.

- Organiser une concertation: organiser une concertation entre partenaires pour aboutir à une décision collective.

- Mener une enquête: obtenir des réponses à des questions concrètes de la part des partenaires et les évaluer.

- Modifier les documents conjointement: créer et modifier un document en collaboration avec d’autres personnes.

- Divulguer les informations à un groupe: communication d’informations à un groupe de partenaires.

**Gérer les identités et les autorisations**

> *Les autorités, en qualité de prestataires, doivent apporter les capacités suivantes:*
>
> Définition et vérification des autorisations pour l’obtention de prestations.

- Authentifier le sujet: vérifier si un sujet identifié est autorisé à accéder à une ressource avec les données d’identification correspondantes.

- Autoriser le sujet: vérifier si un sujet dispose bien des droits nécessaires à une opération demandée sur une ressource.

- Attribuer une identité: émettre un justificatif d’identité.

- Attribuer des données d’identification: émettre des informations authentifiantes.

- Enregistrer un attribut: documenter, de façon obligatoire, qu’une affirmation concernant un sujet est exacte («a 18 ans» par exemple).

- Confirmer l’attribut: confirmer ou infirmer qu’une affirmation concernant un sujet est exacte.

- Conférer un droit: accorder et retirer des autorisations d’accès à un sujet.

**Traiter un paiement**

> *Les bénéficiaires de prestations doivent apporter la capacité de payer une prestation ou de recevoir un paiement*.

- Recevoir une facture: recevoir et contrôler une facture

- Effectuer un paiement: transfert d’une somme d’argent à une autorité.

- Recevoir un paiement: recevoir une somme d’argent d’une autorité.

- Comptabiliser un paiement: enregistrer un paiement dans la comptabilité interne.

**Assurer la sécurité et la confidentialité**

> Le bénéficiaire de prestations doit avoir la capacité de respecter les exigences de sécurité en matière de cyberadministration.

- Se procurer un justificatif d’identité: se procurer un justificatif d’identité reconnu, un passeport ou un certificat par exemple.

- Justifier d’une identité: attester de son identité, sur demande, au moyen d’un justificatif d’identité.

- Vérifier un attribut: fournir aux autorités la preuve de la véracité d’une affirmation relative à un sujet.

- Signer un document: signer un document ou une information générale.

- Vérifier une signature: vérifier l’authenticité de la signature apposée sur un document ou une information générale.

- Éviter les faux: empêcher que le contenu d’une information soit modifié par un service qui n’y est pas habilité.

- Nommer un représentant: nommer un représentant habilité à traiter avec les autorités en son nom propre.

- Respecter les lois: connaître et respecter les lois et dispositions en matière de protection des données pertinentes pour un cas d’affaires.

[^1]: cf. «Personnel» dans \[eCH-0070\]

[^2]: The European Interoperability Framework in detail: https://joinup.ec.europa.eu/collection/nifo-national-interoperability-framework-observatory/european-interoperability-framework-detail

[^3]: Core-Public-Service-Vocabulary https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/solution/core-public-service-vocabulary/about
