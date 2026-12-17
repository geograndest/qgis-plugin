# qgis-plugin (DataGrandEst)

Plugin pour QGIS 3 et 4 fournissant un accès simple aux flux géographiques WMS, WMTS et WFS de DataGrandEst et d'autres ressources géographiques utiles en région Grand Est.

Code source du projet : <https://github.com/geograndest/qgis-plugin>

Ce projet est un fork (projet dérivé) du plugin de Géo2France et d'Indigéo :

* <https://github.com/geo2france/idg-qgis-plugin>
* <https://gitlab.in2p3.fr/letg/indigeo-for-qgis/>

## Compatibilité

| Version plugin | QGIS | Environnement |
|---|---|---|
| 3.1 | QGIS 3.34 → QGIS 4.x | Qt5 (QGIS 3) et Qt6 (QGIS 4) |

La version 3.1 assure la compatibilité avec QGIS 4, qui utilise PyQt6/Qt6 : les API obsolètes de Qt5 ont été remplacées (énumérations pleinement qualifiées, `QAction` importé depuis `QtGui`, `exec()`, contexte de transformation CRS explicite), via les shims `qgis.PyQt` qui garantissent le fonctionnement sur les deux générations de QGIS.

## Installation

### Depuis le dépôt officiel des extensions QGIS

*Extensions → Gérer et installer les extensions → Toutes → rechercher « DataGrandEst »*

### Depuis un fichier ZIP (installation manuelle / beta-test)

1. Fermer QGIS.
2. *Extensions → Gérer et installer les extensions → À partir d'un ZIP* → sélectionner `datagrandest_v3.1.zip` → confirmer « Oui » à l'avertissement d'installation.
3. Redémarrer complètement QGIS.
4. Vérifier dans le gestionnaire d'extensions que la version installée est bien **3.1**.

> **Attention** : si une ancienne version avait été installée manuellement (copie de dossier), un résidu peut subsister dans le profil QGIS. Supprimer le cas échéant le dossier `datagrandest` présent dans
> `%APPDATA%\QGIS\QGIS3\profiles\<nom-du-profil>\python\plugins\` avant l'installation.

## Utilisation

Affichage des ressources mises à disposition des utilisateurs via l'extension :

* Dans le menu de QGIS : *Extensions → DataGrandEst → Afficher le panneau latéral*

Un nouveau panneau latéral apparaît alors. Il contient une vue arborescente des ressources utiles de DataGrandEst (recherche par texte, filtre « couches visibles sur la carte »).

Pour ajouter une couche WMS/WMTS ou une classe d'entités WFS sur la carte courante de QGIS, vous pouvez utiliser l'une des opérations suivantes :

* double-clic sur le nœud en question ;
* clic droit sur le nœud en question et menu contextuel « Ajouter à la carte » ;
* glisser-déposer du nœud sur la carte de QGIS.

## Fichier de configuration de l'arbre des ressources

L'arbre des ressources affiché dans le panneau est défini par un fichier JSON
(`config/config.json`) **téléchargé et remplacé à chaque lancement de QGIS** depuis :

`https://www.datagrandest.fr/tools/plugin-qgis-datagrandest/config.json`

Ce mécanisme permet à l'administrateur de faire évoluer le catalogue de ressources
sans réinstaller le plugin. En cas d'indisponibilité du serveur au démarrage, la
dernière copie locale valide est conservée (écriture atomique : le fichier local
n'est remplacé que si le téléchargement et la validation JSON aboutissent).

Les réglages (URL du fichier, téléchargement au démarrage, masquage des ressources
en cours d'intégration et des groupes vides) sont accessibles via
*Extensions → DataGrandEst → Paramétrer le plugin…*

## Historique des versions

### 3.1 (novembre 2026)

* **Correction de l'affichage des couches WFS** : l'URI transmise au fournisseur WFS de QGIS est désormais construite avec `QgsDataSourceUri` (`url=…&typename=…&version=…&srsname=…`), format attendu par QGIS. L'ancienne construction manuelle (`?SERVICE=WFS&REQUEST=GetFeature&…`) empêchait l'affichage des couches WFS.
* **Installation fiabilisée (Linux et autres systèmes)** : les imports internes absolus (`datagrandest.*`) ont été convertis en imports relatifs. Le plugin se charge désormais quel que soit le nom du dossier d'installation ; auparavant, une archive dont le dossier racine ne s'appelait pas `datagrandest` provoquait `ModuleNotFoundError: No module named 'datagrandest'`.
* **Archive d'installation conforme à la norme ZIP** : dossier racine unique `datagrandest`, séparateurs `/` (compatibles Linux/macOS).

### 3.0 (octobre 2026) — compatibilité QGIS 4

* **Compatibilité QGIS 4 / Qt6 / PyQt6** : migration complète des API Qt5 obsolètes, plugin utilisable sous QGIS 3 et 4.
* **Robustesse du téléchargement de la configuration** : écriture atomique (fichier temporaire + remplacement), encodage UTF-8 explicite — la copie locale n'est plus détruite si le serveur est injoignable.
* **Correction du filtre de recherche** : identifiant unique généré pour chaque nœud de l'arbre (les états de filtrage ne sont plus partagés) et réinitialisation des états lors du rechargement de l'arbre.
* **Correction du filtre « couches visibles sur la carte »** : prise en compte de l'ordre GeoJSON des emprises `[minx, miny, maxx, maxy]`.
* **Correction de la recherche de type « dossier: »** (un seul caractère de suppression au lieu de deux).
* **Cycle de vie du plugin** : le panneau latéral est désormais retiré à la désactivation/désinstallation (`unload`) ; son nom d'objet permet la mémorisation de la position entre les sessions.
* Divers : API CRS non dépréciée, nettoyages mineurs.

### Versions antérieures

Versions 2.x : voir l'historique des commits du dépôt.

## Auteurs

Auteurs :

* Benjamin Chartier (Région Picardie, Région Hauts-de-France, Neogeo Technologies puis en tant qu'indépendant)
* Julie Pierson (UMR LETG)

Source d'inspiration :

* Nicolas Damiens (Picardie Nature)

Autres remerciements :

* Auteurs des icônes de QGIS, reprises dans l'arbre des ressources
* Pour le fichier plugin/geo2france/images/Icon_Simple_Warn.png cf.
  <https://commons.wikimedia.org/wiki/File:Icon_Simple_Warn.png>

## Licence

Licence : [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause.html#licenseText)

cf. fichier LICENSE

cf. <https://choosealicense.com/licenses/bsd-3-clause/>
