# Rapport de synthèse — vérification et livrables INF563

**Projet :** BendSkin Go  
**Date :** 12 décembre 2026  
**Périmètre :** travaux réalisés sur le kit du groupe 2, complétés par les lots 4 et 5 demandés.

## Résumé exécutif

La campagne a complété les tests et livrables autorisés : tests unitaires/API et sécurité, scénario E2E, fuzzing, modèle TLA+, documentation et pipeline CI. Le lot 4 porte sur les réponses de l'API, l'intégration MongoDB et les contrats. Le lot 5 couvre distance, prix, unités, délais et concurrence des paiements.

Les consignes de préservation ont été respectées : **aucun fichier sous `src/`, aucun document de référence et aucun fichier de `tests/helpers/` n'a été modifié.** Les anomalies déjà présentes sont isolées sous le préfixe `ANO-`.

## Travaux effectués aujourd'hui

### Tests et qualité

- Ajout de tests unitaires sur le temps local de Douala, le choix du chauffeur le plus proche et les validations d'entrées.
- Retrait d'un test de statistiques admin qui comparait une valeur à elle-même et ne pouvait pas révéler le défaut annoncé.
- Marquage `ANO-` des tests qui reproduisent des défauts déjà constatés dans la version fournie.
- Ajout de tests de fuzzing sur les entrées trop longues et de scénarios de confidentialité des journaux.
- Ajout d'un scénario navigateur qui vérifie qu'un commentaire contenant du HTML reste du texte inerte.
- Ajout des scripts k6 pour les statistiques admin, la charge d'endurance et le préchargement de 10 000 courses de démonstration.

### Vérification formelle et documentation

- Modèle TLA+ du cycle de vie d'une course et de son paiement, configuration TLC et sortie de vérification.
- Plan/conception de tests, matrice de traçabilité, rapports d'anomalies, analyse sécurité et confidentialité, journal IA, rapport de performance et analyse des mutants Stryker.
- Configuration ESLint pour analyser les tests de sécurité.

### Pipeline CI

Le workflow ajoute les suites de couverture, sécurité et contrat, Stryker avec seuil bloquant à 80 %, build, navigateur Playwright, intégration MongoDB et analyses Semgrep, npm audit et Trivy. Les anomalies attendues ont un job distinct dont l'échec est toléré afin de les rendre visibles sans confondre leur résultat avec les contrôles bloquants.

## Lot 4 — API, MongoDB et contrats

**Objectif :** vérifier que les routes API répondent correctement, que les parcours fonctionnent avec MongoDB et que les échanges respectent le contrat prévu.

| Axe | Travail / preuve | État constaté |
|---|---|---|
| Réponses API | Suites API existantes, assertions sur statuts, autorisations et données; anomalies observées consignées | Tests présents; 41 échecs connus dans la suite globale sont étiquetés `ANO-` |
| Contrats | Configuration et commande dédiées `test:contrat`; job CI pour les tests Pact/contrat | 2/2 réussis localement |
| MongoDB | Service MongoDB 7, serveur démarré avec URI dédiée et suite d'intégration | 13/13 étapes réussies contre MongoDB 7 |
| E2E API/navigateur | Parcours Playwright, y compris affichage inerte d'un commentaire HTML | 6/6 réussis contre le serveur local connecté à MongoDB |

La couverture locale filtrée a passé 338 tests (47 cas filtrés) : 96,2 % des lignes et 90,94 % des branches au total; domaine 98,95 % lignes / 96,22 % branches; services 94,14 % lignes / 87,16 % branches. Cette mesure ne constitue pas une preuve de l'intégration MongoDB.

## Lot 5 — calculs, unités et paiements

**Objectif :** vérifier les calculs de distance et de prix, les unités utilisées et la cohérence du paiement en présence de lenteur, d'échec ou de requêtes simultanées.

| Sujet | Vérifications ajoutées ou présentes | Résultat / anomalie suivie |
|---|---|---|
| Distance | Propriétés géométriques, cas déterministes, distances et sélection du chauffeur le plus proche | `ANO-GEO-REFLEXIVITE` : certains points identiques produisent une distance non nulle |
| Prix et unités | Cas de tarifs, distance, attente et frontières; assertion exacte du message hors zone | `ANO-TAR-04` : attente tarifée de façon incorrecte; `ANO-H5` : tarif de nuit incorrect |
| Temps local | Tests de conversion et de frontières horaires pour Douala | `ANO-H5` reste associé à un écart de tarif lié à l'heure |
| Paiement lent | Cas de délai passerelle et invariants du modèle TLA+ | `ANO-PAI-DELAI` : succès rapporté malgré le délai au lieu du résultat attendu |
| Paiement simultané | Test de demandes concurrentes et invariant « pas de double débit » dans TLA+ | `ANO-PAI-DOUBLE` : deux succès rapportés dans le scénario défectueux |
| Paiement en échec | Traçabilité vers les scénarios de refus, état et écritures comptables | Couvert par les tests/API et le modèle; revoir toute anomalie lors de la campagne CI |

TLC a terminé sans erreur sur le modèle fini : 71 états générés, 42 distincts, profondeur 9. Propriétés vérifiées : pas de double débit, une course annulée ne démarre jamais, paiement terminé. Cela vérifie le modèle et ses hypothèses, pas l'implémentation réelle ni la persistance MongoDB.

## Résultats de vérification

| Vérification | Résultat |
|---|---|
| Suite complète locale | 385 tests : 344 réussis et 41 échecs connus marqués `ANO-` |
| Couverture filtrée | 338 réussis, 47 filtrés; 96,2 % lignes; 90,94 % branches |
| Stryker | 92,61 %; 336 tués, 40 expirés, 23 survivants, 7 sans couverture; seuil 80 % atteint |
| Playwright E2E | 6/6 réussis contre MongoDB |
| Typecheck / build | Réussis; le build affiche un avertissement relatif à ESLint 6.4 ancien |
| Tests fonctionnels sécurité | 6 réussis; 2 cas `ANO-` ignorés par le filtre |
| ESLint + typescript-eslint | Réussi sur `tests/securite/` |
| TLC | Réussi; détails dans le tableau ci-dessus |
| npm audit | Échec : 15 avis (4 critiques, 1 élevée, 10 modérées) dans les dépendances verrouillées |

## Points restant à mesurer ou confirmer

- Archiver les résultats d'intégration MongoDB (13/13) et de contrats Pact (2/2).
- Revoir les 23 survivants Stryker, 40 expirés et 7 mutants sans couverture.
- Lancer k6 : estimation, statistiques avec 10 000 courses et endurance de 30 minutes; joindre p95, taux d'erreur et série mémoire. L'image k6 n'a pas été récupérée du registre Docker dans cette campagne.
- Produire un profil CPU représentatif.
- Archiver et trier les résultats Semgrep et Trivy; exécuter ZAP sur un environnement de test isolé. Le téléchargement Semgrep est resté bloqué; installer Trivy/ZAP nécessite des privilèges système absents de cette session.
- Traiter les dépendances vulnérables après arbitrage, puis relancer l'audit.

## Fichiers de référence dans le dépôt

- Plan et résultats : `docs/rapport-final.md`, `docs/plan-et-conception.md`, `docs/plan-test.txt`.
- Exigences et cas associés : `docs/matrice-tracabilite.md`.
- Défauts reproductibles : `docs/rapports-anomalies.md`.
- Stryker : `docs/mutation-survivants.md`.
- Sécurité/confidentialité : `docs/securite-et-conformite.md`.
- Performance : `docs/performance-et-resultats.md`.
- Modèle formel : `formel/CoursePaiement.tla`, `formel/CoursePaiement.cfg`, `formel/resultat-tlc.txt`.

---

**Conclusion :** les livrables de test, de modélisation, de documentation et de CI sont en place. Les lots 4 et 5 ont été exercés sur MongoDB et Pact, et le seuil Stryker est atteint. La clôture complète dépend encore des mesures de performance, des scans SAST/DAST manquants, de la revue des mutants et du traitement des vulnérabilités npm.
