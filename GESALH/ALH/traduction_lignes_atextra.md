# Sage X3 — Guide de traduction ligne par ligne des données dans les requêtes (`GESALH`)

* **Auteur :** BKV
* **Date :** 16/12/26
* **Périmètre :** Traduction dynamique des valeurs de colonnes (hors menus locaux `APLSTD`) lors de l'exécution d'une requête `GESALH` (ex. `YRAL`).

---

## 1. Principe de fonctionnement dans Sage X3

Dans Sage X3, les libellés traduisibles des enregistrements de base (désignations articles, noms de pays, libellés de tables diverses, conditions de paiement, modes de règlement, etc.) sont stockés dans la table **`ATEXTRA`** (champs de type `AXX`, `AX1`, `AX2`, `AX3`).

Lorsqu'un utilisateur sélectionne une langue temporaire (via `SPEALH.src` qui met à jour `adxlang` et `GLANGUE`), les colonnes standards de type `AXX` dans `GESALH` peuvent rester figées dans la langue de session initiale. Pour forcer la traduction **ligne par ligne** au moment de l'exécution, deux méthodes sont possibles :

1. **Méthode 1 (Sans code 4GL supplémentaire) :** Remplacer les colonnes concernées dans `GESALH` par des **champs calculés** appelant la fonction standard `func AFNC.TEXTRALAN(GLANGUE, ...)`.
2. **Méthode 2 (Automatique en 4GL dans `ZSUBALH9.src`) :** Intercepter les résultats après chargement (`$AP_EXEREQ`) et remplacer dynamiquement le contenu des colonnes de type `AXX` sur l'écran `[M:LST]`.

---

## 2. Structure de la table `ATEXTRA`

Pour traduire un champ donné, il faut identifier les **4 clés** qui indexent son enregistrement dans `ATEXTRA` :

| Colonne `ATEXTRA` | Rôle | Exemple 1 : Pays | Exemple 2 : Table diverse (Famille stat.) | Exemple 3 : Désignation article |
| :--- | :--- | :--- | :--- | :--- |
| **`CODFIC`** | Code de la table source | `"TABCOUNTRY"` | `"ATABDIV"` | `"ITMMASTER"` |
| **`ZONE`** | Nom du champ traduisible | `"CRYDES"` | `"TEXTE"` | `"ITMDES1"` |
| **`IDENT1`** | 1ère partie de la clé | Code pays (ex. `[F:SOH]CRY`) | N° de table diverse (ex. `"20"`) | Code article (ex. `[F:SOQ]ITMREF`) |
| **`IDENT2`** | 2ème partie de la clé (si clé composée) | `""` (vide) | Code valeur (ex. `[F:ITM]TSICOD(0)`) | `""` (vide) |
| **`LANGUE`** | Code langue cible | `GLANGUE` (ex. `"GER"`) | `GLANGUE` (ex. `"GER"`) | `GLANGUE` (ex. `"GER"`) |

> **Astuce pour trouver les clés exactes :** Ouvrez **Paramétrage > Traductions > Textes à traduire (`GESATD`)** ou consultez la table `ATEXTRA` en maintenance (`GESAFI`) en filtrant sur `CODFIC` pour voir comment `IDENT1` et `IDENT2` sont alimentés.

---

## 3. Méthode 1 : Formules calculées dans `GESALH` (Recommandée)

Dans **`GESALH`**, onglet **Champs**, sur chaque ligne correspondant à une colonne texte à traduire :
1. Laissez les colonnes **Table** et **Champ** vides.
2. Renseignez le **Type de donnée** à **`A`** (Alphanumérique) et la **Longueur** souhaitée (ex. `40` ou `60`).
3. Saisissez la formule dans la colonne **Formule** (`CLC`).

### Catalogue des formules courantes (Ventes / Articles / Tiers)

* **Nom du pays (`TABCOUNTRY`) :**
  ```4gl
  func AFNC.TEXTRALAN(GLANGUE, "TABCOUNTRY", "CRYDES", [F:SOH]CRY, "")
  ```
* **Table diverse (`ATABDIV` — ex. Table `20` Famille statistique article 1) :**
  ```4gl
  func AFNC.TEXTRALAN(GLANGUE, "ATABDIV", "TEXTE", "20", [F:ITM]TSICOD(0))
  ```
* **Désignation article 1 (`ITMMASTER`) :**
  ```4gl
  func AFNC.TEXTRALAN(GLANGUE, "ITMMASTER", "ITMDES1", [F:SOQ]ITMREF, "")
  ```
* **Désignation article 1 avec valeur par défaut si non traduit en `ATEXTRA` :**
  ```4gl
  string$(func AFNC.TEXTRALAN(GLANGUE,"ITMMASTER","ITMDES1",[F:SOQ]ITMREF,"")="", [F:ITM]ITMDES1) + func AFNC.TEXTRALAN(GLANGUE,"ITMMASTER","ITMDES1",[F:SOQ]ITMREF,"")
  ```
* **Condition de paiement (`TABPAYTERM`) :**
  ```4gl
  func AFNC.TEXTRALAN(GLANGUE, "TABPAYTERM", "PTEINT", [F:SOH]PTE, "")
  ```
* **Mode de livraison (`TABMODELIV`) :**
  ```4gl
  func AFNC.TEXTRALAN(GLANGUE, "TABMODELIV", "MDLINT", [F:SOH]MDL, "")
  ```

4. Cliquez sur **Enregistrer** puis **Valider** la requête dans `GESALH`.

---

## 4. Méthode 2 : Traduction automatique en 4GL (`ZSUBALH9.src`)

Si vous ne souhaitez pas modifier les champs dans `GESALH` et que vos colonnes sont déjà des champs standards de type **`AXX`** (ex. `[F:TCY]CRYDES`, `[F:ATZ]TEXTE`), vous pouvez parcourir les lignes affichées dans `$AP_EXEREQ` de **`ZSUBALH9.src`** et remplacer le texte de chaque cellule.

### Étapes de mise en œuvre dans `ZSUBALH9.src`
1. Dans `$AP_EXEREQ`, vérifiez si la requête est traduisible et si `GLANGUE <> GSAV_LANG` :
   ```4gl
   If func SPEALH.YEST_TRADUISIBLE(LISTE) = 1 & dim(GSAV_LANG) > 0 & GLANGUE <> GSAV_LANG
       Gosub MAJ_CONTENU_ATEXTRA
   Endif
   ```
2. Dans `$MAJ_CONTENU_ATEXTRA` :
   * Lisez les colonnes de la requête (`For [ALD]ALD1 Where COD = LISTE & STREND <> 3`).
   * Vérifiez le type de donnée du champ dans `ATABZON` (`[AVWF]CODTYP`).
   * Si le type est **`AXX`**, **`AX1`**, **`AX2`** ou **`AX3`**, la colonne `[M:LST]Cx(WLIG)` est de type chaîne de caractères (`Char`) et peut être directement écrasée ligne par ligne (`For WLIG = 0 To [M:LST]NBLIG - 1`) via `func AFNC.TEXTRALAN(...)`, suivi d'un `Affzo [M:LST]1-99`.

---

## 5. Résumé comparatif des deux méthodes

| Critère | Méthode 1 : Formules dans `GESALH` | Méthode 2 : Script 4GL (`ZSUBALH9`) |
| :--- | :--- | :--- |
| **Maintenance** | Paramétrage fonctionnel dans `GESALH` | Développement 4GL (`ZSUBALH9.src`) |
| **Performance** | Évalué directement lors de la lecture SQL | Boucle supplémentaire après chargement |
| **Export CSV / Excel** | Natif (les valeurs envoyées sont déjà traduites) | Nécessite un `Affzo` avant export |
| **Clés composées (`ATABDIV`)** | Très simple (`"20"`, `[F:ITM]TSICOD(0)`) | Nécessite de reconstituer les clés dynamiquement |
