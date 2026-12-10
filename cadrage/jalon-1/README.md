# Jalon 1 — Problème, terrain et marché

> **Projet :** UniTria
>
> **Équipe :**
> * Dhiki Estelle KAFECHINA
> * Jess-Amélie SOLA
>
> **Rendu :** vendredi 11 décembre 2026 • Tag Git `jalon-1`

## Sommaire

1. [Énoncé en deux phrases](#1-énoncé-en-deux-phrases)
2. [Preuves terrain](#2-preuves-terrain)
3. [Carte des parties prenantes](#3-carte-des-parties-prenantes)
4. [Paysage concurrentiel](#4-paysage-concurrentiel)
5. [Déclaration d'usage de l'IA](#déclaration-dusage-de-lia)
6. [Contribution et regard critique](#contribution-et-regard-critique)

---

## 1. Énoncé en deux phrases

**Problème :** _[Qui]_ a du mal à _[quoi]_ parce que _[cause]_, ce qui lui coûte _[conséquence mesurable]_.

Les équipes de recherche clinique qui suivent plusieurs essais en parallèle (qui) ont du mal à savoir quels patients voir, quand, et quelles données saisir (quoi), parce que chaque essai impose son propre calendrier de visites et ses propres outils (eCRF, IWRS, eTMF, portail du promoteur) qui ne communiquent ni entre eux ni avec le DPI (cause), ce qui leur coûte du temps de ressaisie, des rendez-vous protocolaires difficiles à planifier et moins de temps pour inclure de nouveaux patients (conséquences).

**Solution :** _[Une phrase.]_

UniTria est un projet open source et une application web qui simplifie le quotidien des équipes de recherche clinique en regroupant, dans un même espace, les informations et les tâches de leurs différents essais, calculées de façon déterministe à partir des règles de chaque protocole, l'IA restant une option que l'utilisateur active s'il le souhaite.

---

## 2. Preuves terrain

Pour mieux comprendre le quotidien des professionnels de la recherche clinique, nous avons recueilli leurs retours.
Ces premiers échanges nous ont permis de mieux cerner les difficultés rencontrées sur le terrain et, surtout, de confronter nos premières idées à la réalité des pratiques.

| | |
|---|---|
| **Qui** | • B.  — ARC Investigateur, GHEF Site de Meaux<br>• S. —  ARC Investigateur, GHEF Site de Meaux<br>• M.  —  Pharmacien PUI, LRS 02 mais les essais cliniques Ghef Meaux de 1990-2021 <br>• S. — Pharmacien PUI, GHEF Meaux<br>• P.  — Pharmacien PUI, GHEF Meaux<br>• L.  — Gastroentérologue, GHEF Meaux |
| **Combien** | 1 entretien informel · 5 réponses au questionnaire |
| **Ce que nous avons appris** | • Des outils nombreux et peu connectés. Les informations nécessaires au suivi d'un essai sont réparties entre plusieurs outils. Les professionnels doivent régulièrement passer de l'un à l'autre pour retrouver, saisir ou vérifier des informations.<br>• Une charge importante pour les ARC. Les deux ARC interrogées suivent chacune plus de 15 essais cliniques actifs en parallèle. La difficulté ne consiste donc pas uniquement à suivre les dossiers, mais aussi à jongler avec les exigences et les calendriers de nombreux protocoles.<br>• Une coordination essentielle entre les acteurs. Un essai clinique implique plusieurs professionnels dont les activités sont étroitement liées. Une difficulté rencontrée par l'un peut avoir des conséquences sur le travail des autres. La coordination est donc un enjeu important du quotidien. |
| **Ce qui contredit nos hypothèses** | • Le pré-screening n'est pas nécessairement le principal problème. Aucune des réponses recueillies ne désigne clairement l'analyse manuelle des dossiers comme le principal frein au quotidien.<br>• Le besoin ne concerne pas uniquement l'identification des patients éligibles. Une ARC exprime notamment le besoin d'un outil permettant de mieux organiser les tâches quotidiennes. Le besoin pourrait donc être davantage organisationnel qu'analytique.<br>• La difficulté ne vient pas uniquement des données médicales. La multiplicité des outils et leur manque de connexion ressortent davantage que les difficultés d'analyse des dossiers.<br>• Les difficultés dépassent le cadre médical. Les retours évoquent également des problèmes de coordination, d'organisation et de disponibilité des professionnels. L. souligne notamment le besoin de renforts humains (IDEC, IPA), tandis que B. met en avant le manque d'implication des investigateurs.

**Liens vers les preuves**

- Questionnaires : 
<br>ARC : https://forms.gle/5ip93shuJzLpxPae8
<br>PUI : https://forms.gle/AVsNkXZGpusoxu1V7
<br>Praticiens : https://forms.gle/qjxbvHVF4cZp5QNV6
<br>DSI : https://forms.gle/yWDitNNYGCLaRSz26 
- Résultats du questionnaire : [ici](./reponses_questionnaires-essais_cliniques.xlsx)
- Comptes rendus d'entretiens : [ici](./compte-rendu-entretiens.md)

---

## 3. Carte des parties prenantes

![Carte des parties prenantes](./parties-prenantes.png)

---

## 4. Paysage concurrentiel

### Matrice de positionnement

![Matrice de positionnement](./matrice-positionnement.png)


**Axe vertical — _[Niveau de coordination]_ :** les difficultés rencontrées ne concernent pas uniquement un professionnel. Elles impliquent souvent plusieurs acteurs (ARC, investigateurs, PUI). Un outil partagé peut faciliter les échanges et améliorer la coordination entre eux.
<br>**Axe horizontal — _[Périmètre couvert]_ :** les professionnels doivent gérer plusieurs essais simultanément. Un outil limité à un seul protocole ne permet pas d'avoir une vision globale de l'activité du centre. Il est donc important de pouvoir suivre l'ensemble des essais au même endroit.

### Tableau comparatif des alternatives

| Alternative | Type | Connexion aux autres outils (eCRF, IWRS, DPI) | Forces | Faiblesses | Limites |
|---|---|---|---|---|---|
| Excel + agenda + classeur | Statu quo (bureautique et papier)  | Aucune : chaque date et chaque donnée sont recopiées à la main depuis le DPI, le protocole et le portail du promoteur | Gratuit ; déjà en place au GHEF (Excel et papier cités par 3 répondants) ; souple ; aucune validation DSI ni formation | Aucun calcul automatique des fenêtres de visite ; versions multiples du même fichier ; aucune traçabilité des modifications | C'est la source du problème : avec plus de 15 essais par ARC, le planning tient dans la tête et les fichiers d'une seule personne, invisibles pour l'investigateur et la PUI |
| EASYDORE (CHU) | Open source  - Logiciel institutionnel de suivi de la recherche (AP-HP, avec GFI et le CHU de Nantes)| Non documentée publiquement | Conçu en France pour les règles françaises : suivi réglementaire, budget, inclusions, schéma de visites, grilles de surcoûts, facturation ; déployé dans 18 CHU (2018)| Sources publiques datées de 2018; périmètre large, pensé pour une DRCI de CHU | Sert d'abord le pilotage administratif et financier de la DRCI; pas d'utilisation vérifiée dans un CH non universitaire |
| CRIO (US) | CTMS propriétaire de site, en SaaS | eSource/EDC intégré à l'outil | Réunit calendrier de visites, suivi multi-études, eSource et finances ; conçu pour les sites investigateurs ; à partir de 200 $ par mois, version gratuite | Interface et support en anglais ; tarif au mois en dollars ; propriétaire (dépendance à l'éditeur)| Hébergement hors de France, conformité RGPD et HDS non documentée : en l'état, un CH ne peut pas y mettre de données patients |
| Outils génériques (Trello, Asana…) | Outil générique de gestion de tâches | API généralistes ; aucune connexion aux eCRF, IWRS ou DPI | Très collaboratifs ; connus ; peu chers ou gratuits ; prise en main en quelques minutes | Aucune notion de protocole, de patient ou de fenêtre de visite ; tout se paramètre à la main, essai par essai | Inutilisables avec des données patients (pas d'hébergement HDS) ; recréent un « Excel partagé » |
| Phoenix CTMS | CTMS open source (LGPL-2.1)| eCRF intégré ; connexions externes non documentées | Open source et actif en 2026 ; gère personnel et ressources sur plusieurs essais ; conforme aux processus ICH-GCP selon son README ; installable par Docker | Large (CTMS, recrutement et eCRF en un seul bloc) ; installation de 1 à 2 h et serveur dédié ; documentation en anglais ; petite communauté (77 étoiles) | Trop lourd à exploiter pour la DSI d'un CH sans adaptation |
| LibreClinica (EDC) | EDC open source (LGPL/GPL-3.0), successeur d'OpenClinica | Échanges au format CDISC ODM hérités d'OpenClinica | Open source ; communauté européenne (RWTH Aachen, DKFZ, ReliaTec) ; base OpenClinica éprouvée | Interface et documentation en anglais ; déploiement Java côté serveur | Sert le promoteur académique pour saisir les données d'un essai, pas le centre pour coordonner plusieurs essais |

### Conclusion : créer un nouveau projet ou contribuer à un projet existant ?

Les outils des promoteurs sont fermés et imposés essai par essai, et l'intégration au DPI est lourde (éditeur, DSI, sécurité). UniTria ne promet donc pas de « tout connecter » : c'est une vue unique et partagée, alimentée par le schéma de visites de chaque protocole, qui réduit les ressaisies entre acteurs. Son fonctionnement est déterministe : les fenêtres de visite et les tâches sont calculées à partir de règles explicites, ce qui rend chaque résultat prévisible et vérifiable, une exigence en recherche clinique. L'IA (aide à la lecture d'un protocole ou au pré-screening, par exemple) n'est pas nécessaire au fonctionnement : l'utilisateur l'active s'il le souhaite. Des connecteurs (agenda du DPI, export vers l'eCRF) sont une hypothèse pour plus tard, à étudier en J2. Le concurrent à battre est Excel : gratuit, connu et sans intégration à faire.



## Déclaration d'usage de l'IA

Nous avons utilisé Claude (Anthropic, modèle Opus 5.5) comme outil d'aide au travail, notamment pour :

- Rechercher et synthétiser des informations publiques sur les solutions existantes.
- Organiser et synthétiser les réponses au questionnaire.
- Préparer une première version de ce README et des supports visuels.

Le questionnaire a été conçu, diffusé et analysé par notre équipe. L'intelligence artificielle n'a participé ni aux échanges avec les professionnels ni au recueil des témoignages.

Tous les contenus produits avec son aide ont été relus et corrigés par l'équipe. Nous restons pleinement responsables des informations présentées et des choix effectués dans le cadre de ce projet.

---

## Contribution et regard critique

| Membre | Fiche |
|---|---|
| Dhiki Estelle Kafechina | [kafechina-dhiki-estelle-contribution-critique.md](./kafechina-dhiki-estelle-contribution-critique.md)
| Jess-Amélie Sola | [jess-amelie-sola-contribution-critique.md](./jess-amelie-sola-contribution-critique.md)

---