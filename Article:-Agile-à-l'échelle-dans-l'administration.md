# La démarche Agile peut-elle passer à l'échelle?

Le mouvement Agile est né, rappelons-le, il y a maintenant plus de quinze ans, même en s'en tenant au jalon un rien arbitraire de la réunion qui consacra le terme et vit naître le fameux Manifeste Agile (Snowbird, USA, février 2001).

Presque instantanément, la question fut soulevée, qui reste lancinante aujourd'hui: est-ce que ce truc _scale_, comme disent les anglo-saxons? En bon français, est-ce que la démarche peut être appliquée à une plus grande échelle qu'une petite équipe de cinq à dix personnes, dans une même pièce, en contact direct avec un chef de produit ("Product Owner") capable d'agir en représentant des utilisateurs?

Voici plus de quinze ans qu'il faut expliquer que la question est mal posée, en vertu de ce que la démarche Agile consiste *précisément* à réunir une petite équipe autour d'un responsable produit motivé. Elle est un antidote à une logique pathologique: celle qui consiste à penser que "si c'est plus gros, c'est forcément mieux".

## Bigger is NOT better

Cette pathologie se révèle, dans l'administration en particulier, par divers symptômes. L'un d'entre eux est le "syndrome de la lettre au Père Noël": souvent, lorsqu'un projet démarre, on part du principe qu'il faudra, pour le réaliser, une procédure un peu longue et fastidieuse. Se lancer dans un développement, c'est avaler un cocktail délétère composé d'un tiers de code des marchés publics, d'un tiers de délais endogènes lié à la bureaucratisation galopante, et d'un tiers de défiance envers les informaticiens.

"Quitte à avaler cette potion amère", se dit-on, "autant demander un maximum de fonctionnalités, comme ça une fois que ce sera développé, on ne s'embêtera plus". Et voilà comment on se retrouve à gérer ces gros navires dont l'administration a le secret, qui souvent finissent à la dérive à l'instar d'un Costa Concordia ou d'un Modern Express.

Cette dépendance aux "grands projets" engendre une sorte de syndrome de Stockholm, cette aberration de l'esprit humain révélée à l'occasion de prises d'otages et qui fait que lorsque nous sommes trop longtemps prisonniers de nos bourreaux, nous finissons par nous prendre d'une inexplicable affection pour eux, et prendre leur défense face à ceux qui viennent nous en délivrer.

## Si la montagne ne vient pas à toi...

"Mon projet", vous dites-vous peut-être après ces lignes, "est différent: il y existe vraiment un enjeu d'échelle." Relisez quand même ce qui précède: vous vous apprêtez à mettre en jeu quelques millions de l'argent du contribuable, vous astreindre à la prudence n'est pas un luxe mais une obligation.

Puisque vous êtes toujours là, admettons que votre projet soit au petit nombre de ceux qui sont promis, grâce aux possibilités du numérique et de l'Internet, à une courbe de croissance exponentielle de l'usage et de la valeur fournie aux usagers, à l'instar d'un Twitter ou d'un Facebook.

Voici donc quelques conseils pour déployer l'approche Agile en grand:
* démarrer quand même par un "petit" projet
* opter pour une croissance organique
* outillez-vous pour le passage à l'échelle

## Commencer à petite échelle

Même si vous visez, en rythme de croisière, une force de frappe de plusieurs dizaines de développeurs, ce qui vous entraînera nécessairement vers des dispositifs de type "Scrum de Scrums", commencez par déployer une seule équipe Agile, en lui fixant comme objectif de mettre en production une première version de votre produit, entre les mains de vrais utilisateurs, dans un délai de trois à six mois.

Si cette équipe "d'éclaireurs" échoue, c'est sans nul doute que le besoin des usagers était mal compris, et le gros des troupes n'aurait pas connu plus de succès: vous aurez donc gagné un temps considérable, et réalisé une économie en proportion.

A contrario, si cette première étape rencontre un franc succès auprès de son public cible, vous disposerez alors de tous les éléments factuels vous permettant d'évaluer la pertinence de l'architecture: quelles sont les fonctionnalités plébiscitées des utilisateurs et celles qu'ils boudent; quels sont les goulots d'étranglement techniques révélés par le comportement des utilisateurs en situation réelle; quels sont les usages imprévus que vous pouvez avec profit transformer en usages officiels, etc.

## Croissance par bouturage

Au sein d'une petite équipe, la montée en puissance d'une application qui rencontre son public est un facteur de motivation, mais également de prise de responsabilités - et de spécialisation.

Ainsi, un ingénieur qui a plus particulièrement fait son affaire de l'élaboration d'une expérience utilisateur particulièrement convaincante peut devenir le fer de lance d'une équipe dédiée à créer de nouvelles applications "front end", tandis qu'un autre qui s'est illustré dans la création d'API simples et efficaces d'utilisation pourra se voir confier une équipe consacrée à ce domaine.

Ne cherchez pas à imposer en amont des interfaces d'échanges entre les équipes: en conformité avec les principes d'auto-organisation, laissez ceux qui réalisent le produit décider du moment et de la manière de franchir le pas et de créer de nouvelles équipes Agiles autour de la première.

## S'outiller pour ne pas stagner

Votre produit ou service ayant connu une croissance continue, à partir de débuts modestes, vous n'aurez pas connu les affres des déploiements "big bang" qui signent souvent l'arrêt de mort, ou à tout le moins freinent durablement, nombre des grands projets de l'administration.

Votre croissance ne sera pas linéaire, mais consistera à franchir successivement des ordres de grandeur: une fois relevé le défi de satisfaire UN utilisateur, vous viserez la dizaine, puis le millier, etc. Chacun de ces paliers d'échelle implique des attitudes très différentes quant à l'outillage.

Dans la phase de démarrage, on se concentrera sur le service rendu à l'utilisateur individuel: on pourra "enrôler" chaque utilisateur par mail, lui prodiguer des conseils personnalisés, s'appuyer sur la lecture des logs de l'application pour la mise au point de problèmes techniques. Les disciplines techniques privilégiées par l'équipe de développement seront le test unitaire et le refactoring pour garantir la stabilité et la souplesse d'évolution du code.

L'étape suivante consistera à fluidifier ce parcours en s'appuyant sur les premiers retours des usagers: l'utilisateur devra pouvoir s'inscrire et faire ses premiers pas dans l'application en s'appuyant sur une aide en ligne, une FAQ ou une documentation utilisateur. Les tests fonctionnels prendront une importance croissante, pour éviter qu'une évolution concernant une catégorie d'utilisateurs introduise une régression pour une autre catégorie.

Lorsqu'un projet atteint "l'échelle Internet", ces techniques Agiles, devenues une seconde nature, devront céder le pas à une approche de type "Devops": on doit être en mesure de faire face à des pics de fréquentation en ajustant un paramètre "nombre de serveurs" dans une seule ligne du code source. Il n'est plus question d'examiner des logs applicatifs ligne à ligne, le simple volume des transactions oblige à les centraliser et à en faire un traitement statistique. Un "bug" ne consiste plus en un dysfonctionnement localisé mais en une augmentation inexpliquée du temps de réponse de l'application de quelques pourcent...

Les meilleurs produits et services numériques ne montent pas "à l'échelle" en devenant plus procéduriers, en élevant le niveau de contrôle. Au contraire, ils favorisent le "lâcher prise" tout en élevant leur excellence technique.

## A vaincre sans péril...

On me dit souvent: "Oh, mais c'est facile de réussir un projet quand on a cinq personnes dans la même pièce et un bon chef de produit. Essaie donc de faire pareil avec une équipe de cinquante développeurs, on en reparlera."

Je veux bien souscrire, en partie, à la première phrase: c'est _plus_ facile, certes. C'est précisément pour cela qu'on le recommande. A bien observer de nombreuses équipes de développement, cependant, je note que même ces "petits" projets exigent beaucoup d'effort et de dévouement: aller à la rencontre de ses utilisateurs, remettre sans cesse en question les hypothèses initiales sur ce qui fera un produit satisfaisant, élaborer des protocoles de tests usagers pour les confronter à la réalité du terrain: rien de tout cela n'est vraiment "facile".

Cette attitude de mépris pour le "petit" projet me semble relever de la grande noblesse, façon cour d'Espagne: "à vaincre sans péril, on triomphe sans gloire". Lorsqu'il s'agit d'utiliser les deniers publics, la gloire ne doit pas être un objectif; chacun devrait pouvoir se contenter de satisfaire modestement les besoins des usagers.

Si c'est là votre ambition, alors oui: venez me parler de votre "gros" projet.