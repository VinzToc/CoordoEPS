# CoordoEPS (v1.9.1)
Application du **coordonnateur EPS**, intégrée à MesAppsEPS Prof (identifiant d'application : `coordoeps`).
Elle organise l'année de toute l'équipe, puis la transmet à chaque enseignant, qui l'importe dans **SuiviProf EPS**.

**Sans élèves** : la programmation se prépare en fin d'année, avant les listes Pronote. Elle repose uniquement sur les noms de classes et de groupes prévus, les périodes, les cycles, les dates d'évaluation (fin de période, fin de cycle, CCF), les APSA et la répartition des installations. La liste des classes et des groupes d'enseignement est celle de tout l'établissement, saisie dans CoordoEPS : aucun import d'élèves ni reprise des classes depuis la liste d'un enseignant (barre commune chargée avec `data-import="non"`). Chaque entrée a un type `classe` ou `groupe` (👥, comme les groupes d'enseignement du portail) et peut être renommée (✎). Niveaux : collège, lycée GT et pro, CAP, Section sportive, AS (créneaux hors heures d'EPS du service, comptés par le forfait AS), Groupe projet, Autre. Une entrée de niveau « Section sportive » ou « Groupe projet » peut avoir jusqu'à deux co-responsables (`prof2`, `prof3`) ; les groupes d'enseignement gardent un seul enseignant (cohérence avec l'import des élèves) : heures de service, conflits, grille, planning, fichiers par enseignant, synthèse et import SuiviProf le prennent en compte. À la rentrée, SuiviProf EPS fait correspondre chaque nom prévu avec la classe Pronote réelle.

- **📅 Année** : « Préparer l'année suivante » (décale périodes, cycles et évaluations d'un nombre entier de semaines, efface interruptions et bascules A/B, recharge les vacances officielles, option : retirer les enseignants des classes).
   établissement, coordonnateur, rentrée et fin des cours, zone et vacances (calendrier officiel 2026-2027 intégré, mise à jour depuis data.education.gouv.fr), fériés (option Alsace-Moselle, Pentecôte), périodes interruptives par classe, trimestres/semestres, semaines A/B avec bascules. Mêmes règles que SuiviProf EPS.
- **👥 Équipe et installations** : enseignants (couleur, statut, ORS, forfait AS), installations (type, nombre de classes accueillies en même temps). Tableau des services : heures d'EPS par semaine (A/B comptés pour moitié), AS, total, écart à l'ORS (HSA ou heures à attribuer).
- **🗓️ Emplois du temps** : tuile unique « Créer les créneaux des classes / groupes » (sélection par niveau, classes, groupes ; liste de créneaux, chacun avec durée, fréquence, installation et jour/heure facultatifs ; bac ou placement direct) ; la tuile de la classe ne sert plus qu'à modifier ; création d'un créneau par sa durée et sa fréquence (toutes les semaines / 1 semaine sur 2), placement au glisser-déposer (Pointer Events : souris, stylet, tactile ; pas de 5 min) depuis le bac « à placer », déplacement dans la grille, retour au bac ; demi-colonne gauche = semaine A, droite = semaine B ; appui simple = fenêtre installation / enseignant / horaire. Créneau non placé : `jour:0`, `hd:''`, `dur` (minutes) — non exporté vers SuiviProf.
   classes et groupes saisis en bloc ou générés (« 2NDE 1, 2NDE 2… »), niveau deviné et modifiable, enseignant, créneaux (jour, horaires, A/B, installation, enseignant différent si besoin), évaluation T/S. Grille hebdomadaire filtrable (équipe, enseignant, installation, classe ; semaine A/B), imprimable. Conflits : enseignant sur deux créneaux, installation au-delà de sa capacité.
- **📚 Programmation** : cycles par classe (APSA et CA proposés, dates, créneaux, installation propre au cycle), nombre de séances et d'heures calculé, répartition de l'année en N cycles, copie d'une programmation vers les classes du même niveau. Planning annuel de l'équipe (classes × année, couleurs par CA, installation ou enseignant, vacances, aujourd'hui), imprimable. Évaluations par cycle (fin de cycle, CCF, CCF rattrapage, diagnostique, intermédiaire, épreuve ponctuelle) : losanges sur le planning, fins de période en pointillés, calendrier des évaluations imprimable. Contrôles : heures par CA, cycles sans évaluation, évaluation un jour sans séance, cycles sans dates/CA, séances hors cycle, séances partagées par deux cycles, installations en surnombre date par date.
- **📤 Partage** : fichier `.json` (format `CoordoEPS`) pour toute l'équipe ou par enseignant ; tableau de synthèse `.xlsx` (Programmation, Évaluations, Emplois du temps, Équipe et services, Installations, Heures par CA, Calendrier) ; enregistrement dans MesAppsEPS Prof en mode « lignes » (une ligne par cycle pour chaque élève : Date, Fin, Cycle, CA, Enseignant, Installation, Créneaux, Séances) ; sauvegarde/restauration.

## Format du fichier de partage
```json
{"format":"CoordoEPS","v":1,"etab":"…","auteur":"…","annee":"2026-2027","pour":"(id enseignant, si fichier individuel)",
 "org":{ calendrier identique à SuiviProf EPS : zone, debut, fin, vac, als, pent, ab, flip, inter, per },
 "profs":[{"id","nom","prenom","statut","ors","as","couleur"}],
 "inst":[{"id","nom","type","cap","rem"}],
 "classes":{"2NDE 1":{"type":"classe|groupe","niveau","prof","prof2","prof3" (sections sportives et groupes projets : co-responsables),"eval":"T|S","effectif",
   "cren":[{"id","jour":1-6,"hd":"08:00","hf":"10:00","sem":"AB|A|B","inst","prof"}],
   "cycles":[{"id","nom","ca","du","au","cren":[ids],"inst","evals":[{"type","date"}]}]}}}
```
Les identifiants des créneaux et des cycles sont stables : un nouvel import dans SuiviProf EPS met à jour les cycles déjà importés au lieu de les dupliquer.

Dépôt : `VinzToc/CoordoEPS`, publié sur https://vinztoc.github.io/CoordoEPS/ (GitHub Pages).
Ajouter la ligne de `apps.json-ligne.txt` dans `apps.json` du portail et `icons/icon-192-CoordoEPS.png` dans `icons/` du portail.

## Sauvegarde
- **Automatique** (Chrome / Edge sur ordinateur, File System Access API), même mécanisme que SuiviProf EPS : par défaut le dossier choisi dans MesAppsEPS Prof (base IndexedDB `MesAppsEPS_cfg`, clé `dossier`) ; dossier propre à CoordoEPS sous la clé `coordoeps_dossier` (`null` = désactivée). Écriture 1,5 s après chaque modification, toutes les minutes et à la fermeture : `CoordoEPS_programmation_auto.json` + `CoordoEPS_programmation_AAAA-MM-JJ.json` (7 jours).
- Contenu : sauvegarde complète au format `CoordoEPS` (`sauvegarde:true`, toutes les classes et groupes, créneaux non placés compris), restaurable par « Restaurer un fichier CoordoEPS ».
- Bouton orange « 💾 Sauvegarder » (fichier .json + écriture immédiate / réautorisation du dossier), bandeau sous l'en-tête quand le dossier est à choisir ou à réautoriser, proposition de restauration quand le navigateur est vide, alerte `beforeunload` si modifications non sauvegardées.

