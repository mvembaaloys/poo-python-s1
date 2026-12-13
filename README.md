#POO python - Séance 1 

**Duplication**
- Pour ajouter `ram_go` aux ordinateurs, il faut modifier `creer_equipement`, `afficher_equipement` et les appels dans `main()`.
- Les conditions du type « si c'est un ordinateur » doivent être recopiées dans chaque fonction concernée.

**Absence de contrôle**
- L'état `"xyz"` est accepté sans erreur et `compter_par_etat` le compte comme un état normal.
- La faute de frappe `equipement["etta"]` crée une nouvelle clé sans erreur : l'état réel ne change pas et l'information est perdue.
- Le doublon `"E01"` n'est pas détecté : `chercher_equipement` renvoie toujours le premier, le second est inaccessible.

**Données et fonctions séparées**
- Le dictionnaire et les fonctions qui le manipulent ne sont pas liés : rien n'empêche d'appeler une fonction avec un dictionnaire mal formé.
- Une imprimante peut recevoir une `ram_go` ignorée en silence, et un ordinateur peut être créé sans RAM.