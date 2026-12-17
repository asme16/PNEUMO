# THE SUSPECT LIST — intégration des dossiers HCA / Dr Barr

Cette version ajoute 12 dossiers pédagogiques issus des 12 présentations cliniques du ZIP HCA :

1. Pneumoconiose / silicose
2. Pneumonie alvéolaire du lobe moyen droit
3. Abcès pulmonaire
4. Pneumonie à Legionella pneumophila
5. Tuberculose pulmonaire cavitaire
6. Exacerbation sévère d'asthme
7. Décompensation cardiorespiratoire de BPCO
8. Hémoptysie avec orientation tuberculeuse
9. Miliaire tuberculeuse hypoxémiante
10. Pleurésie tuberculeuse probable
11. Pleurésie purulente
12. Hémoptysie avec suspicion de cancer bronchique

## Fichiers modifiés
- `src/App.tsx` : nouveau header avec logo SVG poumons + mystère animé.
- `src/index.css` : animations de respiration, halo, flottement et respect de `prefers-reduced-motion`.
- `src/game/cases.ts` : enregistrement des nouveaux dossiers dans la liste du jeu.
- `src/game/types.ts` : ajout du champ facultatif `sourceDocument` pour tracer le PowerPoint d'origine.
- `src/game/hcaCases.ts` : banque des 12 dossiers HCA.

## Précautions sur les sources
Les éléments cliniques, valeurs biologiques et résultats d'examens sont repris des diapositives quand ils sont disponibles. Lorsqu'un résultat ou une description radiologique n'était pas récupérable dans le texte extrait, le dossier le signale explicitement au lieu de le compléter par une donnée inventée. Les schémas thérapeutiques des supports anciens doivent être confrontés aux recommandations et protocoles en vigueur avant utilisation clinique.
