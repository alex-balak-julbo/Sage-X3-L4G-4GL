# Sage X3 — Traduction dynamique des requêtes (`GESALH` / `ALISTE`)

* **Auteur :** BKV
* **Date :** 16/12/26
* **Requête initiale concernée :** `YRAL` (*Reste à livrer*)
* **Objets / Traitements :** `SPEALH.src` (Action `ALISTE`), `ZSUBALH9.src`, `GESALH` (`ALISTEH` / `ALISTED` / `ATEXTRA`)

---

## 1. Objectif fonctionnel

Permettre à un utilisateur exécutant une requête dans **Sage X3 (`GESALH`)** de choisir dynamiquement la langue d'affichage et d'export (ex. `GER`, `ENG`, `FRA`) **sans modifier la langue globale de sa session utilisateur (`GLANGUE`)** ni redémarrer l'interface Syracuse, puis restaurer automatiquement sa langue d'origine à la fermeture de la consultation.

---

## 2. Architecture technique mise en place

### A. Pourquoi deux points d'accroche sont nécessaires ?
1. **Avant l'ouverture de l'écran de consultation (`SPEALH.src` sur Action `ALISTE` -> `INIT`) :**
   * L'objet `ALH` et la fenêtre `OALH` étant des éléments système *Supervisor*, l'accroche spécifique s'effectue sur l'action **`ALISTE`** (qui déclenche le traitement spécifique **`SPEALH`**).
   * La langue est demandée **une seule fois** (contrôlée par la variable globale `GSAV_LANG`) via `Call SAICAR(..., "LAN", ...)` **avant** la construction de la fenêtre `ALISTE`, ce qui permet de traduire immédiatement le titre de la requête (`ALISTEH`) et d'initialiser le contexte moteur (`adxlang` et `GLANGUE`).
   * À la fermeture complète de la requête (`ACTION = "FIN"` dans `SPEALH`), `adxlang` et `GLANGUE` sont restaurés à leur valeur initiale (`GSAV_LANG`).
2. **Avant l'exécution et l'affichage de la grille (`ZSUBALH9.src` -> `AV_EXEREQ`) :**
   * Met à jour dynamiquement les en-têtes des colonnes `C1` à `C99` sur l'écran `[M:LST]` avec `Chgtzn` en lisant les traductions enregistrées dans **`ATEXTRA`** (`ALISTED` / `INTITLIG`).
   * *Note importante :* L'action `FIN` a été retirée de `ZSUBALH9.src` afin d'éviter que la fermeture de la fenêtre de critères (`WNYRAL`) ne réinitialise prématurément la langue avant l'exécution de la requête.

---

## 3. Code des traitements 4GL

### 3.1 `SPEALH.src` (Spécifique Action `ALISTE`)

```4gl
######################################################
## PROGRAMME SPEALH : SPECIFIQUE ACTION ALISTE
## 16/12/26 - BKV - CHOIX DE LA LANGUE POUR REQUETES TRADUISIBLES
######################################################

$ACTION
Case ACTION
    When "INIT" : Gosub INIT_LANG
    When "FIN"  : Gosub RESTORE_LANG
Endcase
Return

$INIT_LANG
# BKV : Verification si la requete lancee est traduisible (depuis GESALH ou via parametre action)
Local Char WCOD(20)
If dim([M:ALH0]COD) > 0 : WCOD = [M:ALH0]COD : Endif
If WCOD = "" & dim(PARAM) > 0 : WCOD = PARAM(1) : Endif

If func SPEALH.YEST_TRADUISIBLE(WCOD) = 1
    If dim(GSAV_LANG) <= 0
        Global Char GSAV_LANG(GLONLAN)
    Endif

    # BKV : N ouvre la fenetre de choix qu une seule fois (si GSAV_LANG est encore vide)
    If GSAV_LANG = ""
        GSAV_LANG = GLANGUE

        Local Char YLANG(GLONLAN)
        Local Integer OK
        YLANG = GLANGUE
        OK = 0

        # BKV : Ouverture de la fenetre de selection de langue
        Call SAICAR(YLANG, "Choix de la langue", "Langue d edition", "LAN", 0, GLONLAN, "", OK) From GESECRAN

        # BKV : Bascule de la langue moteur (adxlang) et applicative (GLANGUE)
        If OK = 2 & YLANG <> ""
            YLANG = toupper(YLANG)
            adxlang = YLANG
            GLANGUE = YLANG
        Endif
    Endif
Endif
Return

$RESTORE_LANG
# BKV : Restauration de la langue d origine de l utilisateur a la fermeture de la requete
If dim(GSAV_LANG) > 0 & GSAV_LANG <> ""
    adxlang = GSAV_LANG
    GLANGUE = GSAV_LANG
    GSAV_LANG = ""
Endif
Return

# BKV : Fonction centralisee listant les requetes avec choix de langue (en fin de traitement)
Funprog YEST_TRADUISIBLE(WCOD)
Value Char WCOD
If find(WCOD, "YRAL")
    End 1
Endif
End 0
```

### 3.2 `ZSUBALH9.src` (Mise à jour des en-têtes `C1`..`C99` et compteur d'utilisation)

```4gl
######################################################
## PROGRAMME ZSUBALH9 : UTILISATION DES REQUETES ET CR
## 01/02/22 - JLE - COMPTEUR D UTILISATION DES REQUETES
## 16/12/26 - BKV - ENTETES MULTILANGUES POUR REQUETES PARAMETREES
######################################################

$ACTION
Case ACTION
    When "AV_EXEREQ" : Gosub AV_EXEREQ
    When "AP_EXEREQ" : Gosub AP_EXEREQ
Endcase
Return

$AV_EXEREQ
# BKV : Traduction des en-tetes de colonnes depuis ATEXTRA dans la langue choisie
If func SPEALH.YEST_TRADUISIBLE(LISTE) = 1
    Gosub MAJ_ENTETES
Endif
Return

$MAJ_ENTETES
# BKV : Parcours dynamique de toutes les colonnes (C1 a C99) de la requete active (LISTE)
If clalev([F:ALD]) = 0 : Local File ALISTED [ALD] : Endif
Local Char WTITRE(80)
Local Integer WCOL

WCOL = 0
For [ALD]ALD1 Where COD = LISTE & STREND <> 3
    WCOL += 1
    WTITRE = func AFNC.TEXTRALAN(GLANGUE, "ALISTED", "INTITLIG", LISTE, num$([F:ALD]LIG))
    If WTITRE <> ""
        Case WCOL
            When 1  : Chgtzn [M:LST]C1  With WTITRE
            When 2  : Chgtzn [M:LST]C2  With WTITRE
            When 3  : Chgtzn [M:LST]C3  With WTITRE
            When 4  : Chgtzn [M:LST]C4  With WTITRE
            When 5  : Chgtzn [M:LST]C5  With WTITRE
            When 6  : Chgtzn [M:LST]C6  With WTITRE
            When 7  : Chgtzn [M:LST]C7  With WTITRE
            When 8  : Chgtzn [M:LST]C8  With WTITRE
            When 9  : Chgtzn [M:LST]C9  With WTITRE
            When 10 : Chgtzn [M:LST]C10 With WTITRE
            When 11 : Chgtzn [M:LST]C11 With WTITRE
            When 12 : Chgtzn [M:LST]C12 With WTITRE
            When 13 : Chgtzn [M:LST]C13 With WTITRE
            When 14 : Chgtzn [M:LST]C14 With WTITRE
            When 15 : Chgtzn [M:LST]C15 With WTITRE
            When 16 : Chgtzn [M:LST]C16 With WTITRE
            When 17 : Chgtzn [M:LST]C17 With WTITRE
            When 18 : Chgtzn [M:LST]C18 With WTITRE
            When 19 : Chgtzn [M:LST]C19 With WTITRE
            When 20 : Chgtzn [M:LST]C20 With WTITRE
            When 21 : Chgtzn [M:LST]C21 With WTITRE
            When 22 : Chgtzn [M:LST]C22 With WTITRE
            When 23 : Chgtzn [M:LST]C23 With WTITRE
            When 24 : Chgtzn [M:LST]C24 With WTITRE
            When 25 : Chgtzn [M:LST]C25 With WTITRE
            When 26 : Chgtzn [M:LST]C26 With WTITRE
            When 27 : Chgtzn [M:LST]C27 With WTITRE
            When 28 : Chgtzn [M:LST]C28 With WTITRE
            When 29 : Chgtzn [M:LST]C29 With WTITRE
            When 30 : Chgtzn [M:LST]C30 With WTITRE
            When 31 : Chgtzn [M:LST]C31 With WTITRE
            When 32 : Chgtzn [M:LST]C32 With WTITRE
            When 33 : Chgtzn [M:LST]C33 With WTITRE
            When 34 : Chgtzn [M:LST]C34 With WTITRE
            When 35 : Chgtzn [M:LST]C35 With WTITRE
            When 36 : Chgtzn [M:LST]C36 With WTITRE
            When 37 : Chgtzn [M:LST]C37 With WTITRE
            When 38 : Chgtzn [M:LST]C38 With WTITRE
            When 39 : Chgtzn [M:LST]C39 With WTITRE
            When 40 : Chgtzn [M:LST]C40 With WTITRE
            When 41 : Chgtzn [M:LST]C41 With WTITRE
            When 42 : Chgtzn [M:LST]C42 With WTITRE
            When 43 : Chgtzn [M:LST]C43 With WTITRE
            When 44 : Chgtzn [M:LST]C44 With WTITRE
            When 45 : Chgtzn [M:LST]C45 With WTITRE
            When 46 : Chgtzn [M:LST]C46 With WTITRE
            When 47 : Chgtzn [M:LST]C47 With WTITRE
            When 48 : Chgtzn [M:LST]C48 With WTITRE
            When 49 : Chgtzn [M:LST]C49 With WTITRE
            When 50 : Chgtzn [M:LST]C50 With WTITRE
            When 51 : Chgtzn [M:LST]C51 With WTITRE
            When 52 : Chgtzn [M:LST]C52 With WTITRE
            When 53 : Chgtzn [M:LST]C53 With WTITRE
            When 54 : Chgtzn [M:LST]C54 With WTITRE
            When 55 : Chgtzn [M:LST]C55 With WTITRE
            When 56 : Chgtzn [M:LST]C56 With WTITRE
            When 57 : Chgtzn [M:LST]C57 With WTITRE
            When 58 : Chgtzn [M:LST]C58 With WTITRE
            When 59 : Chgtzn [M:LST]C59 With WTITRE
            When 60 : Chgtzn [M:LST]C60 With WTITRE
            When 61 : Chgtzn [M:LST]C61 With WTITRE
            When 62 : Chgtzn [M:LST]C62 With WTITRE
            When 63 : Chgtzn [M:LST]C63 With WTITRE
            When 64 : Chgtzn [M:LST]C64 With WTITRE
            When 65 : Chgtzn [M:LST]C65 With WTITRE
            When 66 : Chgtzn [M:LST]C66 With WTITRE
            When 67 : Chgtzn [M:LST]C67 With WTITRE
            When 68 : Chgtzn [M:LST]C68 With WTITRE
            When 69 : Chgtzn [M:LST]C69 With WTITRE
            When 70 : Chgtzn [M:LST]C70 With WTITRE
            When 71 : Chgtzn [M:LST]C71 With WTITRE
            When 72 : Chgtzn [M:LST]C72 With WTITRE
            When 73 : Chgtzn [M:LST]C73 With WTITRE
            When 74 : Chgtzn [M:LST]C74 With WTITRE
            When 75 : Chgtzn [M:LST]C75 With WTITRE
            When 76 : Chgtzn [M:LST]C76 With WTITRE
            When 77 : Chgtzn [M:LST]C77 With WTITRE
            When 78 : Chgtzn [M:LST]C78 With WTITRE
            When 79 : Chgtzn [M:LST]C79 With WTITRE
            When 80 : Chgtzn [M:LST]C80 With WTITRE
            When 81 : Chgtzn [M:LST]C81 With WTITRE
            When 82 : Chgtzn [M:LST]C82 With WTITRE
            When 83 : Chgtzn [M:LST]C83 With WTITRE
            When 84 : Chgtzn [M:LST]C84 With WTITRE
            When 85 : Chgtzn [M:LST]C85 With WTITRE
            When 86 : Chgtzn [M:LST]C86 With WTITRE
            When 87 : Chgtzn [M:LST]C87 With WTITRE
            When 88 : Chgtzn [M:LST]C88 With WTITRE
            When 89 : Chgtzn [M:LST]C89 With WTITRE
            When 90 : Chgtzn [M:LST]C90 With WTITRE
            When 91 : Chgtzn [M:LST]C91 With WTITRE
            When 92 : Chgtzn [M:LST]C92 With WTITRE
            When 93 : Chgtzn [M:LST]C93 With WTITRE
            When 94 : Chgtzn [M:LST]C94 With WTITRE
            When 95 : Chgtzn [M:LST]C95 With WTITRE
            When 96 : Chgtzn [M:LST]C96 With WTITRE
            When 97 : Chgtzn [M:LST]C97 With WTITRE
            When 98 : Chgtzn [M:LST]C98 With WTITRE
            When 99 : Chgtzn [M:LST]C99 With WTITRE
        Endcase
    Endif
Next
Return

$AP_EXEREQ
# JLE : Compteur d utilisation des requetes
If func AFNC.ACTIV("YUTIL") > 0 and GHISTO = 0
    Local Integer Y_OUVYUQ
    Y_OUVYUQ = 0
    If clalev([YUQ]) = 0 : Local File YUTILREQ [YUQ] : Y_OUVYUQ = 1 : Endif
    Trbegin [YUQ]
    Read [YUQ]YUQ0 = LISTE
    If fstat <> 0
        [F:YUQ]COD = LISTE
        [F:YUQ]YDATDER = date$
        [F:YUQ]YUTIDER = GUSER
        [F:YUQ]YDATPRE = date$
        [F:YUQ]YUTIPRE = GUSER
        [F:YUQ]YNBUTIL = 1
        Write [YUQ]
        If fstat <> 0
            Rollback
        Else
            Commit
        Endif
    Else
        [F:YUQ]YDATDER = date$
        [F:YUQ]YUTIDER = GUSER
        [F:YUQ]YNBUTIL += 1
        Rewrite [YUQ]
        If fstat <> 0
            Rollback
        Else
            Commit
        Endif
    Endif

    If Y_OUVYUQ = 1 : Close File [YUQ] : Endif
Endif
Return
```

---

## 4. Traduction du contenu des lignes (Données) dans `GESALH`

Dans le client web **Syracuse**, les menus locaux (`APLSTD`) sont mis en cache côté navigateur lors de la connexion de l'utilisateur (ex. `Non` / `OK` en français) et les champs liés peuvent nécessiter une évaluation serveur explicite. Pour garantir que le **contenu des cellules** et les **exports CSV** soient traduits :

1. **Colonnes de type Menu Local (`M`) :**
   * Remplacer le champ standard dans l'onglet **Champs** de `GESALH` par un **champ calculé** de type `A` (Alphanumérique) utilisant `mess()` :
     * *Exemple Commande bloquée (Menu 1) :* `mess([F:SOH]HLDSTA, 1, 1)`
     * *Exemple État crédit (Menu 280) :* `mess([F:SOH]CDTSTA, 280, 1)`
2. **Colonnes de type Texte traduisible (`ATEXTRA` / `AXX`) :**
   * Utiliser la fonction `AFNC.TEXTRALAN` dans un champ calculé de type `A` pour forcer la lecture dans `ATEXTRA` avec la variable `GLANGUE` active :
     * *Exemple Pays (`TABCOUNTRY`) :* `func AFNC.TEXTRALAN(GLANGUE, "TABCOUNTRY", "CRYDES", [F:SOH]CRY, "")`
     * *Exemple Table diverse (`ATABDIV`, ex. table 20) :* `func AFNC.TEXTRALAN(GLANGUE, "ATABDIV", "TEXTE", "20", [F:ITM]TSICOD(0))`
     * *Exemple Désignation article (`ITMMASTER`) :* `func AFNC.TEXTRALAN(GLANGUE, "ITMMASTER", "ITMDES1", [F:SOQ]ITMREF, "")`
3. **Validation :** Enregistrer et cliquer sur **Valider** dans `GESALH` après toute modification de formule.

---

## 5. Ajouter de nouvelles requêtes traduisibles

1. **Paramétrer les traductions :** Renseigner les traductions du titre (`ALISTEH`) et des colonnes (`ALISTED`) dans **`ATEXTRA`** (via `GESALH` ou `GESATD`).
2. **Déclarer le code requête :** Ajouter le code de la requête dans la fonction `YEST_TRADUISIBLE` à la fin de **`SPEALH.src`** :
   ```4gl
   If find(WCOD, "YRAL", "NOUVELLE_REQ")
       End 1
   Endif
   ```
3. **Compiler :** Recompiler `SPEALH.src` (et `ZSUBALH9.src` uniquement si modifié).
4. **Encodage des fichiers `.src` :** Toujours enregistrer les fichiers sources en **UTF-8 sans BOM** (ou ANSI) pour éviter l'erreur de compilation `st:1 Synt_err:1 Caractère illégal`.
