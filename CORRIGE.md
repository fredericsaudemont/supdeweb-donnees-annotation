# Corrigé : données et annotation

Réponses attendues des étapes 1, 2, 3 et 5, publiées à la fin du cours.

## Étape 1 : réponses attendues

**Notebook**, exécuté le 08/12/2026 (les chiffres bougent avec Wikinews) : 64 textes collectés, 52 après nettoyage, 48 après dédoublonnage ; Politique 42 %, Sport 25 %, Économie 21 %, Environnement 12 % ; articles du 13/01/2024 au 02/02/2026 ; licence affichée : CC BY-SA 4.0. Avec Culture en plus et un début au 01/01/2025 : 44, 42 et 38 textes, Politique 50 %. Corpus de secours, si Wikinews ne répond pas : 14, 13 et 12 textes. Une période 2016 à 2018 ne renvoie aucun texte : ne pas la proposer.  
**Fiche du lot**

| Rubrique | Réponse attendue |
| :---- | :---- |
| Source | WiNER-fr (github.com/YoannDupont/WiNER-fr) : 1 191 articles de Wikinews en français, de 2016 à 2018, annotés en entités nommées ; lot de 12 textes tiré selon la méthode de la fiche de lot. |
| Licences | Textes : CC BY 2.5, la licence de Wikinews en français à leur publication. Annotations : CC BY 4.0 (WiNER-fr). Citer les contributeurs de Wikinews et WiNER-fr, nommer les licences, signaler les modifications. Erreur fréquente : recopier le CC BY-SA 4.0 affiché aujourd'hui par Wikinews. |
| Taille et période | Voir le tableau ci-dessous. |
| Biais | Peu de contributeurs, donc le style et les sujets d'un petit groupe ; trois années seulement ; style de dépêche, loin des réseaux sociaux ; sujets surtout francophones et occidentaux ; thèmes équilibrés par construction (2 par thème), alors que Wikinews publie surtout de la politique (42 % dans le notebook). |
| Données personnelles | Personnalités publiques citées par leur nom ; personnes privées possibles dans les faits divers (accidents, attentats) ; les opinions politiques, l'appartenance syndicale et la santé sont des données sensibles au sens du RGPD (article 9), même publiées. |

 

| Lot | 12 textes | 6 textes annotés |
| :---- | :---- | :---- |
| A | 1 889 mots, du 14/06/2016 au 12/02/2018 | 893 mots, du 14/06/2016 au 22/02/2017 |
| B | 1 700 mots, du 05/04/2016 au 19/07/2018 | 803 mots, du 05/04/2016 au 19/04/2017 |
| C | 1 849 mots, du 09/02/2016 au 22/10/2018 | 930 mots, du 09/02/2016 au 16/10/2016 |
| D | 1 810 mots, du 25/01/2016 au 28/08/2018 | 923 mots, du 25/01/2016 au 17/04/2018 |
| E | 1 931 mots, du 14/01/2016 au 01/10/2018 | 906 mots, du 14/01/2016 au 08/01/2017 |
| F | 1 742 mots, du 13/02/2016 au 13/03/2018 | 845 mots, du 13/02/2016 au 09/02/2017 |

Indices : "Regardez les dates de votre lot : quelle licence avait Wikinews à cette date ?" ; "Qui écrit sur Wikinews, et sur quoi ?"

## Étape 2 : ontologie attendue

- Classes : Entité, avec Personne, Organisation, Lieu et Date, Lieu disjoint des trois autres ; Article ; Thème, avec l'individu Sport, les cinq autres thèmes étant en avance.  
- Propriétés : aPourThème (d'Article vers Thème, fonctionnelle) ; mentionne (d'Article vers Entité).  
- Individus : Article004 aPourThème Sport et mentionne RaymondKopa (Personne), RealMadrid et StadeDeReims (Organisation) ; Reims (Lieu).  
- Résultat attendu : typer Reims à la fois Lieu et Organisation rend l'ontologie incohérente, puisque les deux classes sont disjointes. À faire dire : l'ontologie fixe ce qui ne peut pas être les deux à la fois, le guide dit quand "Reims" est la ville et quand c'est le club. Dans le pilote 004, "joué pour le stade de Reims" désigne le club : réponse attendue ORG. WiNER y annote pourtant "Reims" en LOC, puis "Stade de Reims" en ORG : une incohérence de la référence, à montrer comme telle, car même la référence a besoin d'un guide. La vraie ambiguïté est la métonymie : "Reims a battu Nîmes".  
- Question probable : deux thèmes pour Article004 ne déclenchent pas d'incohérence. OWL ne suppose pas que deux noms désignent deux individus distincts : le raisonneur conclut que Sport et Politique sont le même individu. L'incohérence n'apparaît qu'après avoir déclaré les thèmes différents (Different Individuals).  
- Pannes fréquentes : Disjoint With oublié (aucune incohérence) ; raisonneur pas resynchronisé après une modification ; domaine et portée inversés ; type Organisation laissé sur Reims, qui rend incohérent tout ce qui suit.

## Étape 3 : pilotes et guide de référence

| Pilote | Thème attendu | Cas à discuter |
| :---- | :---- | :---- |
| 001 Ubisoft | Culture (jeu vidéo) ; Économie défendable | "The Division" (œuvre) et "E3 2018" (événement) non annotés ; "Ubisoft Annecy" en une seule ORG |
| 002 Burundi | Politique (liberté de la presse) ; Culture (médias) défendable | "Washington, D.C." en un seul LOC ; "SOS Media Burundi" en une seule ORG ; "WhatsApp" (produit) non annoté ; "AFP" et "RFI" en ORG |
| 003 Maubert | Culture (nécrologie d'un homme de médias) ; le thème indicatif du corpus est Société | La liste des chaînes en ORG ; les émissions ("C à vous") non annotées ; "16 jours plus tôt" : durée ou date ? |
| 004 Kopa | Sport | "stade de Reims" : le club, ORG, malgré le LOC de WiNER ; "l'équipe de France" ; "Coupe du monde 1958" (événement) et "1958" ; "France Dimanche" en ORG |
| 005 Île-du-Prince-Édouard | Économie (mission commerciale) ; Politique défendable | "Université de l'Île-du-Prince-Édouard" en une seule ORG ; "M. MacLauchlan" sans la civilité ; "indien" non annoté. WiNER se trompe ici ("Édouard" en PER dans le nom de l'île) : une différence avec WiNER n'est pas toujours une erreur du binôme. |

 

| Type | Définition | Exemple |
| :---- | :---- | :---- |
| PER | Personne réelle désignée par son nom, son prénom ou son surnom | \[Sophie Martin : PER\] a démissionné |
| ORG | Groupe organisé qui agit : entreprise, parti, syndicat, administration, gouvernement, club, média | le syndicat \[CGT : ORG\] |
| LOC | Lieu géographique ou site nommé : pays, région, ville, rue, bâtiment | à \[Montpellier : LOC\] |
| DATE | Expression qui situe dans le temps : date, jour, mois, année, expression relative | le \[3 mars 2021 : DATE\] |

1. Article et préposition exclus : le \[Sénat : ORG\], à \[Lyon : LOC\].  
2. Titre, fonction et civilité exclus : la ministre \[Anne Durand : PER\], M. \[MacLauchlan : PER\]. Une fonction seule n'est pas annotée.  
3. Une date en une seule annotation, expression relative comprise : le \[3 mars 2021 : DATE\], \[mardi dernier : DATE\]. Pas les durées ("pendant trois jours"). La date qui ouvre chaque article est annotée.  
4. Métonymie, selon le rôle dans la phrase : \[Paris : ORG\] a signé l'accord, il habite à \[Paris : LOC\], \[Reims : ORG\] a battu \[Nîmes : ORG\].  
5. Lieu dans un nom d'organisation : l'organisation entière, sans annotation à l'intérieur : \[Stade de Reims : ORG\], \[Banque de France : ORG\].  
6. Événements, heures, produits et œuvres non annotés : "le Tour de France", "à 14 h", "un iPhone", "C à vous".

Thème : on le lit dans le titre et le premier paragraphe ; un texte qui touche deux thèmes prend celui du sujet du titre ; on classe selon le sujet, pas selon le lieu ni les personnes citées. Cas limites : nécrologie, domaine du défunt ; guerre ou conflit armé, Politique ; attentat, Société ; catastrophe naturelle, Sciences et environnement ; accident, Société ; numérique, selon l'enjeu (entreprise : Économie, censure : Politique, jeu vidéo : Culture).

## Étape 5 : kappa, désaccords et règles v2

Exemple du cours (onglet "Exemple du cours" du Sheet) : 9 textes d'accord sur 12, soit 0,75 ; accord attendu par hasard (3 × 4 \+ 3 × 2 \+ 3 × 3 \+ 3 × 3\) / 144 \= 0,25 ; kappa \= (0,75 \- 0,25) / (1 \- 0,25) \= 0,67.  
Ordres de grandeur sur 6 textes : un seul désaccord fait passer l'accord observé de 1 à 0,83 et le kappa de 1 à 0,8 environ. Une classe dominante trompe l'accord brut : 95 % d'accord quand chacun met 95 % des textes dans la même classe donne un hasard de 0,905 et un kappa de 0,47.

| Désaccord typique | Type | Règle v2 |
| :---- | :---- | :---- |
| "\[président Macron : PER\]" contre "président \[Macron : PER\]" | Frontière | Le titre ou la fonction n'est jamais inclus. |
| "Reims" tantôt LOC, tantôt ORG | Type | On remplace par "le club de Reims" ou "la ville de Reims" : celui qui garde le sens donne le type. |
| La date en tête d'article annotée par un seul | Oubli | La date qui ouvre l'article est toujours une DATE. |
| "le gouvernement" seul, annoté par un seul | Oubli ou type | Annoté en ORG seulement si le texte a déjà dit de quel pays. |
| Nécrologie : thème du défunt ou Société | Thème | Le domaine du défunt. |
| Catastrophe : Société ou Sciences et environnement | Thème | Catastrophe naturelle : Sciences et environnement ; accident ou incendie d'immeuble : Société. |

Indices : "Comptez d'abord les textes d'accord." ; "Frontière, type ou oubli ?" ; "Une règle, c'est un cas, une décision et un exemple entre crochets." Un accord bas ne dit pas qui a tort : il dit que le guide laisse trop de place à l'interprétation.
