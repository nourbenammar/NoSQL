# TP Bases de données NoSQL

Ce dépôt rassemble les travaux pratiques du cours **Bases de données NoSQL** (double diplôme Informatique, Université Sorbonne Paris Nord). Les trois TP font passer d'une base clé-valeur simple à un cluster MongoDB distribué : d'abord les deux grandes familles NoSQL (clé-valeur et documents), puis la réplication pour tolérer les pannes, et enfin le partitionnement pour monter en charge.

Chaque TP est rendu sous forme de rapport PDF : explications théoriques, schémas, captures d'écran des manipulations réalisées sur macOS, et réponses aux questions de l'énoncé.

**Auteur :** Nour Ben Ammar

---

## TP1 : Redis et MongoDB : clé-valeur et documents

**Objectif :** découvrir deux familles de bases NoSQL et savoir les situer parmi les quatre familles vues en cours (clé-valeur, documents, colonnes, graphes).

**Partie 1 — Redis.** Installation de Redis, puis manipulation de ses structures de données : paires clé-valeur, compteurs atomiques, expiration des clés (TTL), listes (pile et file), ensembles et opérations ensemblistes, ensembles ordonnés (classements), hash (objets), publication / abonnement entre deux clients, et bases multiples. Le rapport explique pourquoi Redis est une base clé-valeur en mémoire, rapide mais interrogeable uniquement par la clé.

**Partie 2 — MongoDB.** Requêtes sur le jeu de données `sample_mflix` (environ 21 000 films) : filtres et projections, requêtes sur des tableaux, agrégations (films par année, note moyenne par genre, meilleur film par décennie…), mises à jour, expressions régulières, et index, avec la comparaison des plans d'exécution avant et après leur création.

---

## TP2 : Réplication et tolérance aux pannes

**Objectif :** comprendre le principe de la réplication, son fonctionnement dans un système maître–esclave, et son application concrète dans MongoDB.

**Partie 1 — Manipulations.** Le rapport présente d'abord la théorie : rôle du maître et des esclaves, battements de cœur, élection à la majorité, risque de « split-brain » lors d'une partition réseau, et rôle de l'arbitre. Il décrit ensuite la mise en place d'un **Replica Set** de trois nœuds sur une seule machine : initialisation, ajout des membres, vérification de la copie des données, refus des écritures sur un Secondary, lecture de la configuration et de l'état du cluster, ajout d'un arbitre, et simulation de la panne du Primary.

**Partie 2 — Questions.** Réponses à 45 questions sur les Replica Sets : rôles des membres, cohérence forte et préférences de lecture, élections, nombre impair de nœuds, partitions réseau, membres cachés et retardés, writeConcern et readConcern, retard de réplication, gestion des conflits et rollback.

---

## TP3 : Partitionnement (sharding)

**Objectif :** mettre en œuvre un cluster MongoDB partitionné et étudier comment les données sont réparties et déplacées entre les serveurs.

**Manipulations.** Construction d'un cluster complet : un config server, un routeur mongos et deux shards. La collection `films` est partitionnée sur la clé `titre`, puis un programme Python y insère des films générés aléatoirement. Le rapport suit en temps réel la répartition des documents entre les shards et les migrations effectuées par le balancer, et compare une requête ciblée sur un seul shard avec une requête diffusée à tous les shards.

**Observations.** La collection démarre avec un seul chunk sur un seul shard. Le balancer déplace ensuite une partie des données vers le second shard, puis s'arrête dès que l'écart passe sous son seuil : l'équilibre obtenu est approximatif, pas un partage exact à 50 / 50.

**Questions.** Réponses à 25 questions : sharding et réplication, rôle de chaque composant, choix de la clé de sharding, chunks et balancer, hot shards, clés monotones, clés hachées ou par plages, zone sharding, requêtes multi-shards, panne d'un shard et outils de diagnostic.

---

## Environnement

macOS (Apple Silicon), Redis 8, MongoDB 9.0 et mongosh 2.14 installés avec Homebrew, MongoDB Atlas pour le jeu `sample_mflix`, Python 3.12 et pymongo pour le TP3.

Les clusters des TP2 et TP3 sont des installations de test, sur une seule machine : un seul config server, des shards d'un seul membre et aucun contrôle d'accès. En production, chaque composant serait un replica set de trois membres réparti sur plusieurs serveurs.
