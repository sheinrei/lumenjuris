

# Préparation pour la mise à jour du monitoring V2

## Feature que je dois avoir

1. Graphique sur le nombre de nouveau utilisateurs par semaines.
2. Graphique sur le nombre d'utilisateur qui se sont connecté cette semaine.
3. Tracking des coùts llm.
31.  LLM usage et Feature, j'ai un fichier json où chaque Feature qui utilisent un llm track le nombre de token + itération et
en fait une moyenne pour connaitre le coùt de chaque fonctionalités.
32. Avec ce même fichier avoir les calcules de combien nous coùterai chaque subscription où tout les crédits seraient utilisés pour
obtenir une moyenne des marges obtenable, prévoir de consulter utilisation 100%/90/80 etc... Voir faire un calculateur en plus.
4. Tracking des personnes qui ont cliqué sur stripe et qui ont un stripe customerID?
5. Revoir un peu la vue d'ensemble, pas encore d'idée mais là ce n'est pas vraiment ouf.
6. Temps moyen passé sur l'app, ajouter temps moyen sur l'ensemble des users (hors admin) et une vue individuelle
7. Activité, revoir le nom de toutes les activités qui sont trackées pour être plus explicite.
8. Meta data des users avec ce que l'on a get dans le onboardig, avoir un affichage large pour voir tout les users.
9. Corélations entre la profession des utilisateurs et les fonctionalités qu'ils utilisent.
10. Revoir le loggers pour réduire les bruits et track les erreurs réelles et en plus de ça lecture des loggers de sécurité (comme celui du python)


## Feedback de ce qui existe déjà

1. Vue d'ensemble:
Un peu trop minimaliste il faudrai avoir une synthèse plus globale avec juste quelques chiffres indicatifs pertinants

2. LLM usage:
Rien à dire dans l'ensemble c'est clean

3. Feedback:
Il faudrai probablement le remanier surtout pour accueillir les prochaines feature de contact où les messages arriveront içi
-> Peut-être le renomer en "Boite aux lettres" ?

4. Utilisateurs:
Dans l'ensemble c'estg pas mal, il faudrai peut-être juste rajouté un truc comme dernière connexion ou une visu dans le genre?

5. Revenus:
Il faudri peut-être épuré un peu toutes ces KPI qui ne servent pas, le jour où on aura vraiment du trafic sur les revenus on aura sûrement le recul pour savoir comment on veut voir la chose.

6. Activité:
Comme annoncé dans les tâches à faire, il faudrai surtout renommé le nom des tracking pour y voir plus clair.

7. Actualité juridique:
Obsolèthe, on va déplacer dans les archives je pense, c'était pour la veille juridique mais c'est en standby pour le moment.

8. Fiscalité:
Parfait rien à changer.

9. Logger:
Il y a trop de bruit useless, mais cela se joue dans se que l'on log dans les fichiers à travailler directement dans les backend,
ce n'est pas un taff UI du monitoring mais cela ne sera quand même à faire.
-> Ajouter le sécurité.json du python pour track si il y a eu des tentatives d'attaques.
-> Etendre le logger de sécurité au backnode et au proxy. 

10. Message Banner:
Il faudrai créé des preset de message pour envoyer directement, première image en tête c'est:
- Services IA indispo. 
- Maintenant avec une date 
De plus il faudrai avoir la possibilité de modifier un message plutôt que devoir le supprimer. 
Et même de façon général ne pas pouvoir le supprimer car cela nous permet de garder un historique donc seulement la possibilité de PUT