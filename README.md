# Installation domotique KNX d'une maison (ETS6, ABB)

Mini-projet KNX : maison de cinq pièces (Cuisine, Toilettes, Séjour, Chambre, Véranda), réalisée sous ETS6 Demo avec la marque ABB, en 6 sous-projets de 5 appareils au plus, reliés par un plan d'adresses de groupe commun.

## Contenu

| Dossier | Contenu |
| --- | --- |
| `ets/` | Les 6 projets ETS (.knxproj) : éclairage, automatisation, volets, chauffage, supervision, confort et énergie |
| `simulateur/` | `Simulateur_KNX_Maison.html` : page web autonome qui lit les fichiers .knxproj et simule la maison (s'ouvre par double-clic) |
| `rapport/` | Rapport du projet (PDF et Word) |

## Sous-projets

1. Éclairage : commande, variation, scènes
2. Automatisation : éclairage par présence et luminosité
3. Volets roulants et protection météo
4. Chauffage pièce par pièce
5. Supervision et scénarios (fichier protégé par mot de passe, communiqué sur demande)
6. Confort (fenêtres, CO2) et énergie
