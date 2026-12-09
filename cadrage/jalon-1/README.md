# Jalon 1 — Cadrage

> **Projet :** UniTria
>
> **Équipe :**
> * Dhiki Estelle KAFECHINA
> * Jess-Amélie SOLA
>
> **Rendu :** ven. 11 déc. 2026 • tag Git `jalon-1`

## Sommaire

1. [Énoncé en deux phrases](#1-énoncé-en-deux-phrases)
2. [Preuves terrain](#2-preuves-terrain)
3. [Carte des parties prenantes](#3-carte-des-parties-prenantes)
4. [Paysage concurrentiel](#4-paysage-concurrentiel)
5. [Contribution et regard critique](#contribution-et-regard-critique)
6. [Déclaration d'usage de l'IA](#déclaration-dusage-de-lia)

---

## 1. Énoncé en deux phrases

**Problème :** _[Qui]_ a du mal à _[quoi]_ parce que _[cause]_, ce qui lui coûte _[conséquence mesurable]_.

Les équipes de recherche clinique qui suivent plusieurs essais en parallèle (qui) ont du mal à savoir quels patients voir, quand, et quelles données saisir (quoi), parce que chaque essai impose son propre calendrier de visites et ses propres outils (eCRF, IWRS, eTMF, portail du promoteur) qui ne communiquent ni entre eux ni avec le DPI (cause), ce qui leur coûte du temps de ressaisie, des rendez-vous protocolaires difficiles à planifier et moins de temps pour inclure de nouveaux patients (conséquences).

**Solution :** _[Une phrase.]_

Unitria est une logiciel open source qui donne à chaque acteur une vue unique de tous ses essais : les visites à planifier dans leur fenêtre protocolaire, les tâches du jour par étude et les données à reporter, calculées à partir du schéma de visites de chaque protocole.


---

## 2. Preuves terrain

_[Paragraphe de synthèse des entretiens et/ou questionnaires.]_

| | |
|---|---|
| **Qui** | • Mme B., ARC Investigateur, GHEF Site de Meaux<br>• Mme S., ARC Investigateur, GHEF Site de Meaux<br>• M. M, Pharmacien PUI, LRS 02 mais les essais cliniques Ghef Meaux de 1990-2021 <br>• M. S.,  Pharmacien PUI, GHEF Meaux<br>• M. P., Pharmacien PUI, GHEF Meaux<br>• M. L., Gastroentérologue, GHEF Meaux   |
| **Combien** | 1 entretien informel · 5 réponses au questionnaire |
| **Ce que nous avons appris** | • Multiplicité des outils non connectés entre eux comme principale difficulté quotidienne. Les informations nécessaires au suivi d'un essai sont réparties entre plusieurs environnements. Les professionnels doivent donc passer d'un outil à l'autre pour retrouver, saisir ou vérifier les informations.<br>• Surcharge critique multi-protocoles chez les ARC. Les deux ARC gèrent plus de 15 essais cliniques actifs en parallèle. La complexité ne vient pas seulement de lire un dossier patient, mais de jongler mentalement entre 15+ protocoles différents.<br>• La coordination entre professionnels est un autre point de friction. Un essai clinique mobilise plusieurs acteurs dont les activités sont interdépendantes. Une difficulté rencontrée par un acteur peut avoir des conséquences sur les autres. La coordination fait partie intégrante du fonctionnement opérationnel des essais. |
| **Ce qui contredit nos hypothèses** | • "Le pré-screening manuel est le principal problème." -> Aucune réponse ne décrit précisément le pré-screening comme le principal goulot d'étranglement.<br>• "Les professionnels ont surtout besoin d'identifier plus rapidement les patients éligibles." -> Une ARC demande prioritairement un organisateur de tâches quotidiennes.	Le besoin peut être davantage opérationnel qu'analytique.<br>• "Les informations médicales sont difficiles à exploiter." -> Une ARC mentionne surtout la multiplicité des outils non connectés.	Le problème pourrait être l'interopérabilité plutôt que l'analyse des dossiers elle-même.<br>• "La recherche clinique est principalement un problème médical." -> Une ARC mentionne le manque d'implication des investigateurs et les promoteurs, mais les autres réponses évoquent aussi des difficultés logistiques, de coordination, organisationnelles et administratives.M. L. demande d'abord des renforts humains (IDEC, IPA) et Mme B. voit le goulot dans l'implication des investigateurs.

**Liens vers les preuves**

- Questionnaire : _[lien]_
- Résultats du questionnaire : _[lien]_
- Comptes rendus d'entretiens : _[liens — uniquement avec l'accord des personnes interrogées]_

---

## 3. Carte des parties prenantes

![Carte des parties prenantes](./carte-parties-prenantes.png)

---

## 4. Paysage concurrentiel

### Matrice de positionnement

![Matrice de positionnement](./matrice-positionnement.png)


**Axe Vertical — _[Coordination]_ :** Les frictions viennent des dépendances entre ARC, investigateurs et PUI ; un outil individuel ne les réduit pas, un espace partagé le peut.
<br>**Axe Horizontal — _[Périmètre couvert]_ :** La surcharge naît de la somme des protocoles, donc un outil qui ne voit qu'une étude (celui du promoteur) ne peut pas la résoudre ; il faut couvrir tout le portefeuille du centre.

### Tableau comparatif

| Alternative | Type | Connexion aux autres outils (eCRF, IWRS, DPI) | Forces | Faiblesses | Limites |
|---|---|---|---|---|---|
| Excel + agenda + classeur | Statu quo (bureautique et papier)  | Aucune : chaque date et chaque donnée sont recopiées à la main depuis le DPI, le protocole et le portail du promoteur | Gratuit ; déjà en place au GHEF (Excel et papier cités par 3 répondants) ; souple ; aucune validation DSI ni formation | Aucun calcul automatique des fenêtres de visite ; versions multiples du même fichier ; aucune traçabilité des modifications | C'est la source du problème : avec plus de 15 essais par ARC, le planning tient dans la tête et les fichiers d'une seule personne, invisibles pour l'investigateur et la PUI |
| EASYDORE (CHU) | Open source  - Logiciel institutionnel de suivi de la recherche (AP-HP, avec GFI et le CHU de Nantes)| Non documentée publiquement | Conçu en France pour les règles françaises : suivi réglementaire, budget, inclusions, schéma de visites, grilles de surcoûts, facturation ; déployé dans 18 CHU (2018)| Sources publiques datées de 2018; périmètre large, pensé pour une DRCI de CHU | Sert d'abord le pilotage administratif et financier de la DRCI; pas d'utilisation vérifiée dans un CH non universitaire |
| CRIO (US) | CTMS propriétaire de site, en SaaS | eSource/EDC intégré à l'outil | Réunit calendrier de visites, suivi multi-études, eSource et finances ; conçu pour les sites investigateurs ; à partir de 200 $ par mois, version gratuite | Interface et support en anglais ; tarif au mois en dollars ; propriétaire (dépendance à l'éditeur)| Hébergement hors de France, conformité RGPD et HDS non documentée : en l'état, un CH ne peut pas y mettre de données patients |
| Outils génériques (Trello, Asana…) | Outil générique de gestion de tâches | API généralistes ; aucune connexion aux eCRF, IWRS ou DPI | Très collaboratifs ; connus ; peu chers ou gratuits ; prise en main en quelques minutes | Aucune notion de protocole, de patient ou de fenêtre de visite ; tout se paramètre à la main, essai par essai | Inutilisables avec des données patients (pas d'hébergement HDS) ; recréent un « Excel partagé » |
| Phoenix CTMS | CTMS open source (LGPL-2.1)| eCRF intégré ; connexions externes non documentées | Open source et actif en 2026 ; gère personnel et ressources sur plusieurs essais ; conforme aux processus ICH-GCP selon son README ; installable par Docker | Large (CTMS, recrutement et eCRF en un seul bloc) ; installation de 1 à 2 h et serveur dédié ; documentation en anglais ; petite communauté (77 étoiles) | Trop lourd à exploiter pour la DSI d'un CH sans adaptation |
| LibreClinica (EDC) | EDC open source (LGPL/GPL-3.0), successeur d'OpenClinica | Échanges au format CDISC ODM hérités d'OpenClinica | Open source ; communauté européenne (RWTH Aachen, DKFZ, ReliaTec) ; base OpenClinica éprouvée | Interface et documentation en anglais ; déploiement Java côté serveur | Sert le promoteur académique pour saisir les données d'un essai, pas le centre pour coordonner plusieurs essais |

### Conclusion : créer un nouveau projet ou contribuer à un projet existant ?

<!-- 3 lignes maximum. -->

Les outils des promoteurs sont fermés et imposés essai par essai, et l'intégration au DPI est lourde (éditeur, DSI, sécurité). Unitria ne promet donc pas de « tout connecter » : c'est une vue unique et partagée, alimentée par le schéma de visites de chaque protocole, qui réduit les ressaisies entre acteurs. Des connecteurs (agenda du DPI, export vers l'eCRF) sont une hypothèse pour plus tard, à étudier en J2. Le concurrent à battre est Excel : gratuit, connu et sans intégration à faire.

---

## Contribution et regard critique

| Membre | Fiche |
|---|---|
| Dhiki Estelle Kafechina | [estelle-dhiki-kafechina-contribution-critique.md](./estelle-dhiki-kafechina-contribution-critique.md)
| Jess-Amélie Sola | [jess-amelie-sola-contribution-critique.md](./jess-amelie-sola-contribution-critique.md)

---

## Déclaration d'usage de l'IA

Claude (Anthropic, modèle Opus 5.5) a servi à rechercher et résumer les sources publiques sur les alternatives, à synthétiser les réponses au questionnaire et à produire une première version de ce README et des deux visuels. Le questionnaire a été conçu, diffusé et dépouillé par l'équipe ; l'IA n'a interrogé personne. L'équipe a relu, corrigé et reste responsable de l'ensemble. 
