# Contribution et regard critique

## Ma contribution au jalon 1

J’ai structuré les fichiers de départ du jalon dans le dépôt, dont le document de cadrage et les trames des fiches individuelles. J’ai également contribué à définir les grilles de lecture du paysage concurrentiel. À partir des retours du terrain, je propose d’évaluer UniTria sur le temps qu’il fait gagner et sur la charge de travail ressentie. Une ARC devrait pouvoir préparer ses visites et transmettre les tâches aux investigateurs et à la pharmacie plus rapidement qu’avec ses outils actuels, sans saisie en double supplémentaire.

## Ce que le terrain a changé dans notre cadrage

Au départ, nous pensions que la présélection manuelle des patients était la principale difficulté. Les retours nous ont amenées à donner la priorité à la coordination quotidienne. Les deux ARC interrogées suivent chacune plus de quinze essais actifs, et l’une demande un moyen d’organiser les tâches de la journée. Les informations sont dispersées entre le dossier patient informatisé (DPI), les outils des promoteurs (eCRF, IWRS, eTMF) et les supports de suivi du centre. Le gastroentérologue interrogé évoque un besoin de renforts humains et une ARC souligne le manque d’implication des investigateurs. J’en retiens qu’une échéance mieux partagée peut faciliter la coordination, dont l’efficacité dépend aussi du temps dont disposent les équipes pour agir. [Preuves terrain du J1](./README.md#2-preuves-terrain)

L’enquête repose sur un entretien informel et cinq réponses, principalement liées au GHEF de Meaux. Trois pharmaciens figurent parmi les six personnes citées dans le J1. Le README mentionne un questionnaire destiné à la DSI et ne présente aucun retour de cette fonction. Le nombre d’essais donne une indication de la charge des deux ARC. Le temps consacré à la planification et aux ressaisies, ainsi que les effets sur les retards de visite ou les inclusions, restent à mesurer. Je documenterais les résultats de façon à préserver la confidentialité des répondants et l’entretien avec l’accord de la personne interrogée. Interroger des professionnels d’un autre centre aiderait à distinguer les contraintes propres au GHEF des difficultés communes aux sites investigateurs.

## Ce que le positionnement doit encore démontrer

Les deux axes de la matrice, le niveau de coordination et le nombre d’essais couverts, correspondent aux difficultés décrites par les ARC. Excel, l’agenda et le papier constituent le premier point de comparaison, car ils font déjà partie des pratiques au GHEF. La valeur attendue d’UniTria tient au calcul des fenêtres de visite et à la visibilité des tâches pour les ARC, les investigateurs et la pharmacie. Sa place dans la matrice dépend encore de la capacité du prototype à apporter ces deux gains.

- **Créer UniTria ou adapter un outil existant.** Les outils des promoteurs et LibreClinica répondent surtout aux besoins d’un essai. Trello et Asana facilitent le partage des tâches, avec un paramétrage manuel des règles de visite. Phoenix CTMS, CRIO et EASYDORE couvrent un périmètre plus proche d’UniTria. Je vérifierais la licence d’EASYDORE, présenté comme open source dans le tableau et comme propriétaire dans le visuel. Sur un même scénario, je comparerais l’effort nécessaire pour adapter Phoenix CTMS et pour développer une application web dédiée, en tenant compte de la maintenance. [Tableau comparatif](./README.md#4-paysage-concurrentiel) · [Matrice de positionnement](./matrice-positionnement.png)
- **Clarifier les conditions de déploiement.** La carte met en évidence le rôle de l’établissement, de la DSI, du DPO et du RSSI. Avant tout pilote avec des données de patients, je définirais avec eux les informations strictement nécessaires et le mode d’hébergement. Des données de santé pseudonymisées restent des données personnelles. Le recours à la pseudonymisation ne change pas l’exigence de certification HDS lorsque celle-ci s’applique. [CNIL](https://www.cnil.fr/fr/identifier-les-donnees-personnelles) · [Agence du Numérique en Santé](https://esante.gouv.fr/faq/si-jheberge-des-donnees-de-sante-pseudonymisees-suis-je-soumis-lobligation-de-certification-hds)
- **Préciser qui finance et qui maintient l’outil.** Les ARC en seraient les utilisatrices principales, avec les investigateurs et la pharmacie comme utilisateurs associés et les patients comme bénéficiaires indirects. Le modèle open source laisse à préciser qui financerait, hébergerait et maintiendrait l’application. Les achats mutualisés du GHT, les financements MERRI et les surcoûts versés par les promoteurs figurent dans la carte. Leur mobilisation pour UniTria reste à vérifier. [Carte des parties prenantes](./carte-parties-prenantes.png)

## Ce que je testerais au jalon 2

Le principal risque est de créer un planning supplémentaire à tenir à jour alors que les outils des promoteurs restent obligatoires. Je propose trois vérifications pour le J2.

1. **Comparer le prototype aux outils actuels.** Sur deux ou trois schémas de visites et avec des données de patients fictives, je chronométrerais le paramétrage initial, la préparation du planning et la reprise du suivi par une autre ARC ou par la pharmacie. Je compterais les ressaisies et recueillerais le ressenti des participants après chaque scénario. Une visite reportée permettrait de vérifier le recalcul des échéances et la transmission des changements, y compris à la pharmacie lorsqu’une tâche la concerne.
2. **Interroger la DSI, le RSSI et le DPO.** Je leur présenterais le scénario et les informations que l’application devrait traiter afin de vérifier les options d’hébergement et les conditions d’un pilote. Je demanderais aussi qui pourrait assurer l’exploitation et la maintenance.
3. **Décider si un connecteur est prioritaire.** Les ressaisies observées pendant le test permettraient de déterminer si la vue partagée apporte déjà un gain suffisant. Si le principal doublon concerne la planification, je vérifierais la faisabilité d’un export calendrier `.ics` compatible avec l’agenda utilisé par le centre. Si l’effort vient surtout de la configuration des essais, j’étudierais l’import de trames de visites.

## Usage de l’IA

Le README décrit l’usage de Claude pour la recherche documentaire, la synthèse et les premières versions des livrables collectifs. Cette fiche individuelle a été élaborée et enrichie avec l’aide de ChatGPT. 

Les données et témoignages de terrain ont été recueillis par l’équipe. [Déclaration d’usage de l’IA du J1](./README.md#déclaration-dusage-de-lia)
