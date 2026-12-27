# Parcours de l'investisseur au Maroc

Site qui réunit les anciens guides eRegulations de Rabat-Salé-Kénitra et de l'Oriental, complétés par les procédures des CRI, la création d'entreprise en ligne et un atelier de simplification.

Site : https://h-lab-ops.github.io/parcours-investisseur/

**Prototype non officiel.** Les tarifs, délais et adresses des archives sont anciens et n'ont pas été revérifiés.

## Installer le site

Copier le dossier sur un serveur web, puis ouvrir `index.html`. Il n'y a ni base de données, ni installation.

Pour l'essayer sur un ordinateur, avec Python :

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.

## Contenu

| Fichier ou dossier | Rôle |
|---|---|
| `index.html` | Page et styles |
| `app.js` | Fonctionnement du site et données des 15 parcours |
| `data.js` | Démarches reprises des deux sites eRegulations |
| `plus.js` | Coûts, durées, textes thématiques et annuaire complet |
| `cri.js` | 27 procédures des CRI et 26 aides |
| `de.js` | DirectEntreprise et bénéficiaires effectifs |
| `local.js` | Relie les documents au dossier `docs` et active les cartes Google |
| `docs/` | 123 documents des anciens sites |
| `ex/` | Spécimens de documents, données masquées |
| `img/` | Photos des lieux et des provinces |

## Ce qui demande un serveur

Ces fonctions s'affichent mais n'enregistrent rien de partagé dans cette version : signalements, scénarios d'équipe, mise à jour des fiches, assistant. Les cases cochées restent dans le navigateur de chacun.

## Moteurs de recherche

La page demande aux moteurs de ne pas la référencer. Quand le contenu sera validé, supprimer la ligne `robots` au début de `index.html`.

## Règles de contenu

- Ne pas publier les noms ni les portables des agents (loi n° 09-08).
- Avant d'ajouter un document rempli, vérifier qu'il ne laisse lire ni nom, ni adresse, ni numéro.
- Ne pas utiliser de logo officiel sans autorisation.
- Garder le bandeau « prototype non officiel » tant que le site n'est pas validé.

## Sources et licence

- Démarches, documents et photos : [eRegulations Rabat](https://rabat.eregulations.org/l-fr/) et [eRegulations Oriental](https://oriental.eregulations.org/), licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr). Toute reprise doit les créditer et garder la même licence.
- Procédures des CRI : [cri-invest.ma](https://www.cri-invest.ma/procedures).
- Aides : [CRI Casablanca-Settat, kit d'août 2026](https://casainvest.ma/sites/default/files/Kit_ccompagnement_Entreprise_aout_2026.pdf).
- Création en ligne : [directentreprise.ma](https://www.directentreprise.ma/) et [registre des bénéficiaires effectifs](https://rbe.directentreprise.ma/).

Sources consultées le 27 décembre 2026.
