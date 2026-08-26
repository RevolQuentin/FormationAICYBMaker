# Cyber Snake — Cyber Academy

Mini-jeu pédagogique de sensibilisation à la cybersécurité, construit sur le principe du célèbre **Snake**. Il propose une évaluation ludique autour de l’IAM, de la GRC, du SOC et de la sécurité de l’IA.

## Principe du jeu

1. Dirigez le serpent sur le plateau vers le bloc-question affiché.
2. Lorsqu’il atteint le bloc, le jeu se met en pause et une question à choix multiple s’affiche.
3. Une bonne réponse ajoute le numéro de la question à la queue du serpent et augmente votre score.
4. Une mauvaise réponse fait perdre le bloc, mais la session continue.
5. Après 10 questions, votre résultat final est affiché. Une collision avec la queue met fin à la partie.

Les bords du plateau sont traversables : le serpent réapparaît du côté opposé.

## Commandes

Utilisez les **flèches du clavier** ou les touches **Z Q S D** pour déplacer le serpent.

## Lancer le jeu

Le projet ne nécessite aucune installation ni dépendance. Ouvrez simplement [`index.html`](index.html) dans un navigateur web moderne.

Vous pouvez également démarrer un serveur local depuis la racine du projet :

```bash
python3 -m http.server 8000
```

Puis ouvrez [http://localhost:8000](http://localhost:8000) dans votre navigateur.

## Contenu de l’évaluation

Chaque session sélectionne aléatoirement 10 questions parmi une banque de questions portant sur :

- la gestion des identités et des accès (**IAM**) ;
- la gouvernance, les risques et la conformité (**GRC**) ;
- les opérations de sécurité (**SOC**) ;
- les risques et protections liés à l’**IA**.
