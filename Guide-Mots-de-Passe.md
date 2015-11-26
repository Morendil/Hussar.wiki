# Le Guide DINSIC (brouillon non officiel)
## ...pour que les usagers ne détestent plus les mots de passe

Le principal objectif est de concourir *véritablement* aux objectifs de sécurité, tout en favorisant le plus possible une "expérience utilisateur" plaisante et aidante.

Ces "best practices" sont illustrées par du code fourni en exemple sur le dépôt Github de la DINSIC, couvrant le client et le serveur; sur le modèle de ce qui a été fait pour le RGAA et en s'inspirant par exemple de https://www.npmjs.com/package/react-ux-password-field

Un label de confiance DINSIC pourrait également être un bon moyen d'encourager la diffusion de ces pratiques.

### Quelles sont les menaces?
- décodage des mots de passe après vol d'une base de données
 - attaques "force brute"
 - attaques par dictionnaire (mots de passe courants, mots du lexique)
 - l'important est la complexité (entropie) du mot de passe
- réutilisation systématique du même mot de passe par peur de l'oubli
 - nivellement par le bas de la sécurité des mots de passe réutilisés

### Les bases
- IMPERATIF: le stockage crypté (hachage) des mots de passe
- la qualité des fonctions de hachage
- le choix de mots de passes "forts"
- l'utilisation de gestionnaires de mots de passe

### Le choix du mot de passe

- autoriser tous les types de caractères
 - NE PAS restreindre à des sous-ensembles
 - NE PAS imposer des caractères spécifiques (spéciaux, chiffres)
- autoriser des mots de passe de longueur arbitraire
- savoir "escaper" les mots de passe pour contrer l'injection SQL

### L'ergonomie du champ de choix du mot de passe

- préciser les règles à proximité du champ de choix
- donner une indication visuelle de la "force" du mot de passe
- EVITER la double saisie du mot de passe
 - celle-ci n'est pas forcément efficace contre les erreurs de saisie
- AUTORISER le démarquage temporaire du champ de mot de passe

### L'ergonomie du champ de saisie du mot de passe

- encourager l'utilisation de gestionnaires de mot de passe
 - NE PAS désactiver la fonction "coller"
 - NE PAS créer des claviers virtuels
 - NE PAS créer des mécanismes non-standard tels que double mot de passe
- décourager les attaques en ligne: avec une temporisation
 - NE PAS bloquer l'utilisateur après 3 (ou 5) tentatives
 - NE PAS distinguer "mauvais mot de passe" et "utilisateur inconnu"

### La réinitialisation du mot de passe

- elle ne doit pas divulguer l'existence ou non d'un compte
- envoyer un lien de connexion automatique qui expire rapidement
- NE PAS contraindre l'utilisateur à passer par la fonction "choix du mot de passe"
- NE PAS invalider le mot de passe précédent
- NE PAS générer un nouveau mot de passe

### L'expiration du mot de passe

- un mot de passe fort et bien protégé n'a pas de "date d'expiration"
- NE PAS forcer les utilisateurs à changer de mot de passe régulièrement

### Utiliser un second facteur

- le second facteur renforce l'identification, pas l'authentification
- NE PAS l'exiger systématiquement mais seulement pour les fonctions sensibles

Liens pertinents
- https://www.owasp.org/index.php/Password_Storage_Cheat_Sheet
- https://blogs.dropbox.com/tech/2012/04/zxcvbn-realistic-password-strength-estimation/
- http://echesters.co.uk/ux-security-passwords
- https://shkspr.mobi/blog/2014/04/how-not-to-do-a-password-field/
- https://www.npmjs.com/package/react-ux-password-field
- http://www.troyhunt.com/2014/05/the-cobra-effect-that-is-disabling.html
- http://www.troyhunt.com/2011/03/3-reasons-youre-forced-into-creating.html
- http://www.troyhunt.com/2012/06/our-password-hashing-has-no-clothes.html
- http://www.troyhunt.com/2012/05/everything-you-ever-wanted-to-know.html
- http://plaintextoffenders.com/
