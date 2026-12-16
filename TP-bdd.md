# TP SQLite — Mise en place de l’environnement

- **Niveau** Plutôt ok
- **Évaluation** /20
- **Thème** Gestion des données en base

Vous utiliserez Python et Jupyter Notebook pour exécuter des requêtes SQLite sur un catalogue de jeux vidéo. Les exercices et les cellules à compléter sont dans [TP-bdd.ipynb](TP-bdd.ipynb).

## 1. Installer Python

Sous Windows et macOS, installez Python 3 depuis le site officiel. Sous Linux, utilisez le gestionnaire de paquets de votre distribution si Python 3 manque. [Télécharger Python](https://www.python.org/downloads/)

Ouvrez un nouveau terminal et vérifiez que la commande correspondant à votre système affiche une version de Python 3.

- Windows (PowerShell) — utilisez `py --version`. Si seul `python --version` fonctionne, remplacez `py` par `python` à l’étape 3.
- macOS et Linux — utilisez `python3 --version`.

## 2. Préparer le dossier du TP

Placez les deux fichiers fournis dans un dossier `bdd-jeux-video`. Ouvrez un terminal dans ce dossier ou utilisez `cd` suivi du chemin entre guillemets. Vérifiez que le notebook apparaît avec `dir` sous Windows ou `ls` sous macOS et Linux.

~~~
bdd-jeux-video/
├── TP-bdd.md       # Guide de mise en place
├── TP-bdd.ipynb    # Notebook à compléter
├── .venv/          # Créé à l’étape 3
└── games.db        # Créé par la cellule de connexion du notebook
~~~

Les données de départ sont intégrées au notebook.

## 3. Installer et lancer Jupyter Notebook

Dans le dossier `bdd-jeux-video`, exécutez les trois commandes de votre système, une par une. La première crée l’environnement virtuel `.venv`. Les suivantes utilisent son interpréteur Python pour installer et lancer Jupyter. SQLite est fourni par Python via le module `sqlite3`. [Documentation officielle de Jupyter](https://jupyter.org/install)

**Windows (PowerShell)**

~~~powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install notebook
.\.venv\Scripts\python.exe -m notebook
~~~

**macOS et Linux**

~~~bash
python3 -m venv .venv
./.venv/bin/python -m pip install notebook
./.venv/bin/python -m notebook
~~~

Sous Debian ou Ubuntu, si la création de l’environnement échoue parce qu’`ensurepip` est indisponible, exécutez `sudo apt install python3-venv`, puis relancez la création de l’environnement.

## 4. Ouvrir et tester le notebook

1. Gardez le terminal ouvert. Si le navigateur ne s’ouvre pas automatiquement, copiez dans sa barre d’adresse l’URL locale affichée dans le terminal.
2. Dans la liste des fichiers de Jupyter, ouvrez `TP-bdd.ipynb`. Si Jupyter vous demande un noyau, sélectionnez **Python 3**.
3. Cliquez sur la première cellule de code et appuyez sur `Maj + Entrée`. Le résultat attendu est **Environnement opérationnel** Ce test utilise une base SQLite en mémoire.
4. Exécutez ensuite la cellule `Connexion et outils fournis`. Elle crée `catalogue.db` dans le dossier du notebook et doit afficher **Clés étrangères activées.** Vous pouvez commencer à compléter les exercices.

## 5. Quelques informations utiles

Les exemples utilisent une base fictive d’ateliers municipaux. Une **table** contient des **lignes** et des **colonnes**. Dans `ateliers`, chaque ligne représente un atelier et chaque colonne décrit une information, comme son nom ou son tarif.

### 5.1. Créer une table et ajouter des données

`CREATE TABLE` crée une table. Pour chaque colonne, indiquez son nom puis son type. `INTEGER` sert aux entiers, `REAL` aux nombres décimaux et `TEXT` au texte. `PRIMARY KEY` indique la colonne qui identifie chaque ligne.

~~~sql
CREATE TABLE ateliers (
    id INTEGER PRIMARY KEY,
    nom TEXT,
    tarif REAL
);
~~~

`INSERT INTO` ajoute une ligne. Les valeurs sont dans le même ordre que les colonnes. En SQL, le texte s’écrit entre apostrophes et les décimales avec un point. SQLite attribue ici un identifiant si on omet la colonne `id`.

~~~sql
INSERT INTO ateliers (nom, tarif)
VALUES ('Poterie', 12.5);
~~~

Pour insérer plusieurs lignes, ajoutez un groupe de valeurs par ligne, séparé du précédent par une virgule.

~~~sql
INSERT INTO ateliers (nom, tarif)
VALUES ('Photographie', 18), ('Jardinage', 0), ('Dessin', 12.5);
~~~

### 5.2. Lire les données, puis affiner le résultat

Commencez par afficher toutes les colonnes. `FROM` indique la table et `*` signifie « toutes les colonnes ».

~~~sql
SELECT * FROM ateliers;
~~~

Remplacez `*` par les colonnes qui vous intéressent.

~~~sql
SELECT nom, tarif FROM ateliers;
~~~

Ajoutez `WHERE` pour filtrer les lignes. Les opérateurs `=`, `<>`, `>` et `>=` permettent de comparer des valeurs.

~~~sql
SELECT nom, tarif FROM ateliers
WHERE tarif <= 15;
~~~

Pour fixer une borne basse et une borne haute, utilisez `BETWEEN`, qui inclut les deux bornes. Ajoutez `AND` si une autre condition doit aussi être vraie.

~~~sql
SELECT nom, tarif FROM ateliers
WHERE tarif BETWEEN 0 AND 15 AND nom <> 'Jardinage';
~~~

Ajoutez maintenant `ORDER BY` pour trier. `ASC` indique l’ordre croissant et `DESC` l’ordre décroissant. Ici, à tarif égal, les noms sont triés par ordre alphabétique.

~~~sql
SELECT nom, tarif FROM ateliers
WHERE tarif BETWEEN 0 AND 15 AND nom <> 'Jardinage'
ORDER BY tarif DESC, nom ASC;
~~~

Ajoutez enfin `LIMIT` après le tri pour garder au maximum deux lignes.

~~~sql
SELECT nom, tarif FROM ateliers
WHERE tarif BETWEEN 0 AND 15 AND nom <> 'Jardinage'
ORDER BY tarif DESC, nom ASC
LIMIT 2;
~~~

### 5.3. Ajouter des règles et relier les tables

Ajoutons une table pour les participants. `NOT NULL` rend une valeur obligatoire et `UNIQUE` empêche les doublons. `IF NOT EXISTS` garde la table si elle existe déjà. On peut aussi imposer une condition avec `CHECK`, par exemple `CHECK (tarif >= 0)` sur un tarif.

~~~sql
CREATE TABLE IF NOT EXISTS participants (
    id INTEGER PRIMARY KEY,
    prenom TEXT NOT NULL,
    courriel TEXT NOT NULL UNIQUE
);
~~~

Insérez des personnes comme en 5.1. La ligne ajoutée à la fin ignore seulement les conflits d’unicité sur le courriel.

~~~sql
INSERT INTO participants (prenom, courriel)
VALUES ('Lina', 'lina@example.org'), ('Noé', 'noe@example.org')
ON CONFLICT (courriel) DO NOTHING;
~~~

Une personne peut participer à plusieurs ateliers et un atelier peut accueillir plusieurs personnes. La table `inscriptions` stocke une ligne par paire. Les clés étrangères `REFERENCES` exigent que les identifiants référencés existent. La clé primaire composée empêche d’inscrire deux fois la même personne au même atelier.

~~~sql
PRAGMA foreign_keys = ON;

CREATE TABLE inscriptions (
    participant_id INTEGER NOT NULL REFERENCES participants(id),
    atelier_id INTEGER NOT NULL REFERENCES ateliers(id) ON DELETE CASCADE,
    PRIMARY KEY (participant_id, atelier_id)
);
~~~

`PRAGMA foreign_keys = ON` active la vérification pour la connexion SQLite en cours. On peut aussi écrire une clé étrangère sous la forme `FOREIGN KEY (atelier_id) REFERENCES ateliers(id)`. Avec `ON DELETE CASCADE`, supprimer un atelier supprime aussi ses inscriptions. Les personnes restent dans `participants`.

~~~sql
INSERT INTO inscriptions (participant_id, atelier_id)
VALUES (1, 1), (2, 1), (2, 2);
~~~

### 5.4. Construire une jointure et faire des calculs

Commencez par relier les inscriptions aux participants avec `JOIN`. `ON` indique comment associer les lignes. `AS` donne un nom court à une table. Ainsi, `p.prenom` désigne la colonne `prenom` de `participants AS p`.

~~~sql
SELECT p.prenom, i.atelier_id
FROM participants AS p
JOIN inscriptions AS i ON i.participant_id = p.id;
~~~

Ajoutez une seconde jointure pour afficher le nom de l’atelier à la place de son identifiant.

~~~sql
SELECT p.prenom, a.nom AS atelier
FROM participants AS p
JOIN inscriptions AS i ON i.participant_id = p.id
JOIN ateliers AS a ON a.id = i.atelier_id;
~~~

`COUNT(*)` compte les lignes. `AVG` calcule la moyenne des valeurs présentes.

~~~sql
SELECT COUNT(*) AS nombre_inscriptions FROM inscriptions;
SELECT AVG(tarif) AS tarif_moyen FROM ateliers;
~~~

Ajoutez `GROUP BY` pour obtenir un total par atelier. `LEFT JOIN` conserve aussi les ateliers sans inscription. Dans ce cas, SQLite met `NULL` dans les colonnes de droite. `COUNT(i.participant_id)` ignore ces valeurs et donne donc zéro pour les ateliers vides.

~~~sql
SELECT a.nom, COUNT(i.participant_id) AS effectif
FROM ateliers AS a
LEFT JOIN inscriptions AS i ON i.atelier_id = a.id
GROUP BY a.id, a.nom;
~~~

Ajoutez `HAVING` pour garder les groupes dont l’effectif atteint deux. `WHERE` intervient avant le regroupement et `HAVING` après le calcul.

~~~sql
SELECT a.nom, COUNT(i.participant_id) AS effectif
FROM ateliers AS a
LEFT JOIN inscriptions AS i ON i.atelier_id = a.id
GROUP BY a.id, a.nom
HAVING COUNT(i.participant_id) >= 2;
~~~

### 5.5. Réutiliser le résultat d’une requête

Commencez par récupérer les identifiants des personnes inscrites à l’atelier 1.

~~~sql
SELECT participant_id FROM inscriptions WHERE atelier_id = 1;
~~~

Placez ensuite ce `SELECT` entre parenthèses dans une autre requête. `IN` teste si un identifiant figure dans le résultat et `NOT IN` teste s’il en est absent. Une sous-requête peut aussi renvoyer une seule valeur, par exemple avec `MIN(tarif)` pour le tarif le plus bas.

~~~sql
SELECT prenom FROM participants
WHERE id IN (SELECT participant_id FROM inscriptions WHERE atelier_id = 1);
~~~

### 5.6. Modifier et supprimer

`UPDATE ... SET` modifie une colonne. Vérifiez la condition avec un `SELECT` avant de l’utiliser dans `UPDATE`. Sans `WHERE`, la mise à jour cible toutes les lignes.

~~~sql
SELECT id, tarif FROM ateliers WHERE id = 1;

UPDATE ateliers SET tarif = 14 WHERE id = 1;

SELECT id, tarif FROM ateliers WHERE id = 1;
~~~

`RETURNING` permet d’obtenir directement les valeurs modifiées. L’opérateur `||` assemble deux chaînes de texte.

~~~sql
UPDATE ateliers SET nom = nom || ' en plein air'
WHERE id = 3
RETURNING id, nom;
~~~

`DELETE FROM` supprime les lignes ciblées par `WHERE`. Sans filtre, il vide la table. Encadrez la suppression par `BEGIN` et `ROLLBACK` pour observer le résultat puis annuler l’essai. `COMMIT` permettrait à la place d’enregistrer le changement.

~~~sql
BEGIN;
DELETE FROM inscriptions WHERE participant_id = 2 AND atelier_id = 1;
SELECT * FROM inscriptions;
ROLLBACK;
~~~
