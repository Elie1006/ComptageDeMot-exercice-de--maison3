Ce projet est un programme Java simple qui permet de lire un fichier texte et de compter
le nombre de mots qu'il contient.
La classe Contact représente un contact avec un nom et un numéro de téléphone. 
La classe CompteurMots contient la logique principale du programme.
Elle utilise un Scanner pour lire le fichier texte ligne par ligne.
Chaque ligne est ensuite découpée en mots grâce à la méthode split(" "), qui sépare les mots en utilisant l'espace comme délimiteur. 
Les mots vides sont ignorés grâce à la méthode trim().isEmpty().
La méthode compterMots retourne le nombre total de mots trouvés dans le fichier. Si le fichier n'existe pas, elle retourne -1 et affiche un message d'erreur. Enfin, la méthode main appelle compterMots et affiche le résultat final à l'écran.
