# TP09 - Bilan

## Mesures (etapes 6 et 7)
| Mesure                          | req/s | mediane | p95 |
|---------------------------------|-------|---------|-----|
| Modele charge une seule fois    |       |         |     |
| Modele recharge a chaque appel  |       |         |     |
| 1 processus, 20 clients         |       |         |     |
| 2 processus, 20 clients         |       |         |     |

## Securite (etapes 9 a 16)
| Pratique             | Attaque            | Brouillon | Version securisee |
|----------------------|--------------------|-----------|-------------------|
| 1 HTTPS              | espion             | HTTP lisible | TLS chiffre |
| 2 Cle d'API          | dictionnaire       | admin trouvee | aucune cle du dictionnaire |
| 3 Secrets            | docker history     | cle dans l'image | aucune cle dans l'image |
| 4 Validation         | entrees piegees    | 200/500 | 422 |
| 5 Limite de debit    | 100 requetes       | 100 x 200 | 60 x 200 / 40 x 429 |
| 6 Erreurs discretes | montant = abc      | trace detaillee | 422 ou 500 discret |
| 7 Sans privileges    | touch dans models/ | root / autorise | app / Permission denied |
| 8 Journal            | lecture des logs   | cle + donnees | id, version, proba, duree |
