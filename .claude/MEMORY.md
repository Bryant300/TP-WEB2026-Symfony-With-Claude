# Mémoire du projet

Mémoire partagée et versionnée : décisions, préférences, points ouverts. À mettre à jour à la fin de chaque tâche significative.

## Point de reprise

- **2026-12-18** — Branche `feature/00-concept-tambo`. Étape 0 de `PLAN.md` terminée : concept **TAMBO** (percussions du monde) validé et reporté dans `README.md`, `PLAN.md` et la section « Décisions » ci-dessous. Dépôt toujours en pré-installation (documentation et configuration uniquement) : aucun squelette Symfony, aucun `compose.yaml`, aucun test. Prochaine étape : étape 1 (stack Docker de dev, agent `devops`) de `PLAN.md`.

## À faire

- [ ] Créer la stack Docker de dev (`compose.yaml` : `nginx`, `php` 8.5-fpm, `database` MariaDB 11.4, `phpmyadmin`, `mailer` Mailpit) — agent `devops`
- [ ] Générer le squelette Symfony 7.4 LTS `--webapp` — agent `dev-symfony`
- [ ] Installer les bundles de la stack (Vich, Liip, EasyAdmin 5, Symfony UX, fixtures + Foundry)
- [ ] Rédiger `docs/devops/docker-setup.md` et `docs/architecture/overview.md` — agent `redacteur-docs`
- [ ] Mettre en place la CI GitHub Actions (préproduction)

## Décisions

- Fixtures de démo : `doctrine/doctrine-fixtures-bundle` + `zenstruck/foundry` (2026-11-26).
- Poste de dev : PHP 8.4 minimum, Composer et Symfony CLI aussi installés dans WSL pour l'outillage local ; le projet s'exécute toujours dans Docker (commandes via `docker compose exec php`, pas de `symfony serve`) (2026-11-27).
- Traçabilité : la session principale (jamais un sous-agent) rédige une fiche `documentation-dev/` par action ou enchaînement, selon `_modele.md`, à partir des comptes rendus « Fin de mission » normalisés des agents ; `redacteur-docs` se limite à `docs/` et `README.md` (2026-11-30).
- Concept de la boutique (2026-12-18) :
  - Nom : **TAMBO** — slogan : « Le rythme entre vos mains. »
  - Activité : boutique e-commerce fictive spécialisée dans les **percussions du monde**.
  - Instruments : djembés, darboukas, cajóns, bongos, congas, tambourins, bendirs, handpans.
  - Public cible : musiciens débutants et confirmés.
  - Langue principale : français ; traductions futures : anglais et espagnol d'Amérique latine.
  - Identité graphique : noir charbon `#171717`, blanc cassé `#F7F5F0`, terracotta `#C65D36`, sable `#D8C3A5`, brun foncé `#49352A` ; direction artistique moderne, chaleureuse, premium, minimaliste et responsive.

## Points ouverts

- Catégorie / type d'instrument (entité dédiée ou non, rattachement des 8 instruments) : **à décider à l'étape 4** avec `architecte` — ne pas inventer.
