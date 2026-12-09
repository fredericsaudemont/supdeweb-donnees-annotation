# Données et annotation : TP du 10 décembre 2026

Jeudi 10 décembre 2026, de 9h00 à 13h00, en binômes (un trinôme si vous êtes en nombre impair). Cinq étapes, chacune produit un livrable que vous rangez dans le dossier Drive de votre binôme.

## Liens

- Notebook de l'étape 1 : [ouvrir dans Colab](https://colab.research.google.com/github/fredericsaudemont/supdeweb-donnees-annotation/blob/main/notebooks/tp1_acquisition.ipynb)
- Textes à annoter : [textes-inception.zip](https://drive.google.com/file/d/1aziAxqoKXlJ6JZfoICLafDjbWKo5CIh9/view), un dossier par lot
- Lots : [Fiches de lot](https://docs.google.com/document/d/1DeIpiSIai3He0-v29e6M6WDdd4NLY6KV-x36Sr3vywg/edit)
- Gabarits (fiche corpus et guide) et Sheet d'accord : dans le dossier Drive de votre binôme
- Corrigé : [CORRIGE.md](CORRIGE.md)

## Tuto express INCEpTION

Chacun sur son poste, de préférence avant le cours : environ 350 Mo à télécharger.

**1. Installer INCEpTION 42.6**

- **Windows** : téléchargez l'[installateur MSI](https://github.com/eclipse-inception/inception/releases/download/inception-42.6/INCEpTION-42.6-x86_64.msi), lancez-le, puis ouvrez INCEpTION depuis le menu Démarrer.
- **Mac** : téléchargez le DMG [puce Apple](https://github.com/eclipse-inception/inception/releases/download/inception-42.6/INCEpTION-42.6-aarch64.dmg) ou [Intel](https://github.com/eclipse-inception/inception/releases/download/inception-42.6/INCEpTION-42.6-x86_64.dmg), ouvrez-le, glissez INCEpTION dans Applications, puis lancez-le.
- **Linux** : `sudo apt install openjdk-21-jdk`, téléchargez le [fichier JAR](https://github.com/eclipse-inception/inception/releases/download/inception-42.6/inception-app-webapp-42.6-standalone.jar), puis lancez `java -jar inception-app-webapp-42.6-standalone.jar`.
- INCEpTION s'ouvre dans le navigateur ; sinon, allez sur http://localhost:8080. Alerte de sécurité : sous Windows, Informations complémentaires puis Exécuter quand même ; sous Mac, Réglages Système, Confidentialité et sécurité, Ouvrir quand même.

**2. Se connecter** : au premier lancement, choisissez le mot de passe du compte admin, puis connectez-vous avec admin et ce mot de passe. Page des statistiques d'usage : Disabled, puis Save.

**3. Créer son projet** : la fenêtre Create new project s'ouvre seule à la première connexion, sinon cliquez sur New project.

- En bas de la fenêtre, désactivez Include example documents, puis cliquez sur le modèle Entity annotation.
- **Textes** : téléchargez et dézippez [textes-inception.zip](https://drive.google.com/file/d/1aziAxqoKXlJ6JZfoICLafDjbWKo5CIh9/view). Settings, Documents : icône dossier de Files to import, sélectionnez les 11 fichiers du dossier de votre lot (lot_A à lot_F), Format Plain text, Import.
- **Thème** : Settings, Layers, Create : nom Thème, type Document metadata, cochez Singleton, Save. À droite, Create : nom thème, type Primitive: String, Save.
- **Étiquette DATE** : Settings, Tagsets, Named Entity tags ; sous Tags, Create, nom DATE, Save (la liste fournie n'a pas de date).
- **Suggestions** : Settings, Recommenders : pour chacun des deux recommandeurs, décochez Enabled, puis Save, sinon INCEpTION propose des entités en gris.

**4. Annoter**

- Annotation, dans le menu du projet, puis choisissez un document.
- **Mode** : en haut à droite, cliquez sur le 3e bouton après l'ancre (Token-level au survol) : un span peut alors couvrir plusieurs tokens, comme Raymond Kopa. En Single tokens only, INCEpTION refuse les noms de plusieurs mots.
- **Entités** : sélectionnez les mots ; le span s'affiche avec (Named entity). À droite, ouvrez la liste du champ value (flèche) et choisissez PER, ORG, LOC ou DATE, aucune autre étiquette (ni OTH, ni deriv, ni part). Tout s'enregistre seul ; pour corriger, cliquez sur l'annotation, puis sur la corbeille rouge à droite.
- **Thème** : icône étiquettes à gauche (Document Metadata), puis tapez le thème et appuyez sur Entrée.
- **Texte terminé** : icône coche au-dessus du texte (Toggle state) ; le document passe en Read-only.

**Un ordinateur pour deux** : icône outils en haut à droite (Administration), Users, Create : Username, New password et Repeat password du second annotateur, Save ; puis, dans le projet, Settings, Users : Add users, choisissez-le, bouton +. Pour changer d'annotateur : Log out, en haut à droite.

## Avant de commencer

- Dans le dossier Drive de votre binôme : les gabarits (fiche corpus et guide) et une copie du Sheet "Accord entre annotateurs". Votre lot (A à F) est dans le document Fiches de lot.
- À 9h00, votre binôme reçoit son numéro, son lot et le lien de son dossier. Chacun installe INCEpTION sur son poste avec le [tuto](#tuto-express-inception), dès son arrivée s'il ne l'a pas fait avant.
- Chacun annote seul, dans son propre INCEpTION : l'accord entre annotateurs ne mesure le guide que si personne ne se concerte.
- Sur un seul poste, le moins à l'aise tient le clavier et l'autre lit l'énoncé ; échangez à chaque étape.
- Bloqué plus de 3 minutes : levez la main.

## Ce que vous rendez à 13h00

| Livrable | Étape |
| :---- | :---- |
| Fiche corpus | 1 |
| Ontologie (fichier .owl) | 2 |
| Guide d'annotation v1, puis v2 | 3 et 5 |
| 6 textes annotés par personne dans INCEpTION | 4 |
| Sheet d'accord rempli | 5 |

## Étape 1 : acquérir les données (9h10 à 9h45)

Objectif : savoir d'où viennent les textes, sous quelle licence, et ce qu'ils ne représentent pas.

**9h10, exposé (5 min).**

**9h15, notebook (15 min).** Ouvrez le [notebook tp1_acquisition.ipynb](https://colab.research.google.com/github/fredericsaudemont/supdeweb-donnees-annotation/blob/main/notebooks/tp1_acquisition.ipynb) dans Colab avec un compte Google, puis exécutez les cellules dans l'ordre (Maj + Entrée). Notez dans la fiche corpus le nombre de textes collectés, après nettoyage et après dédoublonnage, la répartition par thème et la licence affichée. Changez ensuite un paramètre (un thème ou la date de début), relancez et notez ce qui change. Sans compte Google, suivez sur le poste de votre binôme.

Pendant que le notebook tourne : créez votre projet INCEpTION (tuto, étape 3). N'annotez rien pour l'instant.

**9h30, fiche corpus de votre lot (15 min).** Ouvrez votre lot dans le document Fiches de lot et lisez 2 ou 3 textes. Remplissez la partie "lot" de la fiche corpus : source, licences des textes et des annotations, taille, période, deux biais avec leur raison, données personnelles.

*En avance : relancez le notebook sur une autre période ou d'autres thèmes et comparez la répartition.*

## Étape 2 : définir l'ontologie dans Protégé (9h45 à 10h30)

Objectif : décrire ce qu'on va annoter avant d'annoter, et laisser un raisonneur vérifier que cette description est cohérente.

**9h45, démo (5 min).**

**9h50, en binôme (30 min).** Dans Protégé, sur un seul poste :

1. **Classes** (onglet Entities, puis Classes) : sous owl:Thing, créez Entité, puis sous Entité les classes Personne, Organisation, Lieu et Date. Sélectionnez Lieu ; dans le panneau Description, cliquez sur + à côté de Disjoint With et choisissez Personne, Organisation et Date (Ctrl + clic).
2. **Raisonneur** : menu Reasoner, choisissez HermiT, puis Start reasoner. Aucune erreur ne doit apparaître.
3. **Reims** (Entities, puis Individuals) : créez l'individu Reims de type Lieu, ajoutez-lui aussi le type Organisation, puis Reasoner, Synchronize reasoner. Que dit Protégé ? Retirez ensuite le type Organisation et resynchronisez : sinon, tout ce qui suit reste incohérent.
4. Créez ensuite les classes **Article** et **Thème** sous owl:Thing.
5. **Propriétés** (Entities, puis Object properties) : aPourThème, avec Article dans Domains, Thème dans Ranges et la case Functional cochée ; mentionne, avec Article dans Domains et Entité dans Ranges.
6. **Individus** du pilote 004 : Sport (Thème), Article004 (Article), RaymondKopa (Personne), RealMadrid et StadeDeReims (Organisation). Dans Property assertions de Article004 : aPourThème Sport, et mentionne RaymondKopa, RealMadrid et StadeDeReims. Puis Reasoner, Synchronize reasoner : aucune erreur.
7. **10h15** : enregistrez, où que vous en soyez, au format RDF/XML (File, Save as) sous le nom binome-N.owl, N étant le numéro de votre binôme, et déposez le fichier dans votre dossier Drive.

**10h20, mise en commun (10 min).** Pourquoi le raisonneur refuse-t-il Reims ? Dans le pilote 004, "stade de Reims" désigne-t-il la ville ou le club ? Ce sera une question pour le guide.

*En avance : créez les cinq autres thèmes, puis déclarez les six thèmes différents les uns des autres (Different Individuals), donnez un second thème à Article004 et relancez le raisonneur.*

## Étape 3 : écrire le guide d'annotation (10h45 à 11h30)

Objectif : une page de règles qui permet à deux personnes d'annoter de la même façon.

Ce qu'on annote : les entités PER (personne), ORG (organisation), LOC (lieu) et DATE, et un thème par texte parmi Politique, Économie, Société, Sport, Culture, Sciences et environnement.

**10h45, exposé (3 min).**

**10h48, seul (10 min).** Dans INCEpTION, annotez les pilotes 001, 002 et 004 : les entités et le thème, sans les terminer. N'ouvrez pas le pilote 005, gardé pour le test du voisin.

**10h58, en binôme (10 min).** Côte à côte, chacun sur son écran, comparez et listez vos désaccords : le texte, le passage, vos deux choix.

**11h08, en binôme (15 min).** Écrivez le guide v1 dans le gabarit, sur une page : une définition par type, 3 règles tirées de vos désaccords, chacune avec un exemple entre crochets (on n'annote pas l'article : le \[Sénat : ORG\]), vos cas limites (dont "stade de Reims" : la ville ou le club ?) et la façon de choisir le thème.

**11h23, test du voisin (7 min).** Échangez le lien de votre guide avec un autre binôme : chacun annote le pilote 005 dans son INCEpTION avec la seule page de l'autre et écrit ses questions en commentaire dans ce guide. Celles reçues sur le vôtre sont vos pistes pour la v2.

*En avance : annotez le pilote 003, puis écrivez une règle pour la date qui ouvre chaque article ("5 mars 2017 .").*

## Étape 4 : annoter dans INCEpTION (11h30 à 12h15)

Objectif : annoter en suivant uniquement le guide v1, pour mesurer ensuite s'il suffit.

**11h30, démo (5 min).**

**11h35, seul et en silence (35 min).** Ouvrez votre projet INCEpTION, et votre guide v1 dans un autre onglet. Pour chacun des 6 textes de votre lot :

1. choisissez le thème d'après le titre et le premier paragraphe, dans le panneau latéral du document ;
2. annotez les entités : sélectionnez les mots, puis choisissez le type ;
3. relisez une fois, puis cliquez sur l'icône coche au-dessus du texte pour terminer le document.

Si le guide ne règle pas un cas, faites votre meilleur choix et notez sur papier le numéro du texte et la question.

**12h10, vérification (5 min).** Vos 6 textes sont terminés ; ne modifiez plus rien.

*En avance : notez les règles qui manquent au guide.*

## Étape 5 : évaluer (12h15 à 13h00)

Objectif : mesurer votre accord, comprendre vos désaccords et corriger le guide.

**12h15, exposé (5 min).**

**12h20, en binôme (10 min).** Ouvrez la copie du Sheet d'accord, onglet Thèmes. Saisissez les numéros de vos 6 textes, puis chacun choisit dans sa colonne le thème qu'il a donné dans INCEpTION. Lisez l'accord observé et le kappa : d'où vient l'écart entre les deux ? Trinôme : un onglet par paire (clic droit sur l'onglet, Dupliquer).

**12h30, en binôme (15 min).** Onglet Entités : asseyez-vous côte à côte, chacun ouvre le même texte sur son poste. Prenez le texte de vos questions notées sur papier, et un second si le temps le permet. Notez chaque désaccord, son type (frontière, type ou oubli) et si le guide v1 le tranche. Puis écrivez 2 règles v2, tirées des lignes "Non" de la colonne F, avec un exemple chacune dans le guide, et ajoutez la ligne v2 au journal des versions.

**12h45, restitution (10 min).** Une minute par binôme : votre kappa et une règle v2 avec son exemple.

**12h55, bilan (5 min).**

## Structure

```
supdeweb-donnees-annotation/
├── README.md                    # énoncé et tuto INCEpTION
├── CORRIGE.md                   # réponses attendues, publiées à la fin du cours
└── notebooks/
    └── tp1_acquisition.ipynb    # étape 1 : collecte d'articles Wikinews
```
