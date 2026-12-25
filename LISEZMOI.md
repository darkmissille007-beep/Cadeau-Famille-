# Mise en ligne sur Netlify

Ce dossier est un site complet : la page (`public/`) et un petit serveur (`netlify/functions/api.mjs`) qui garde les données dans Netlify Blobs. Aucun compte claude.ai n'est nécessaire.

Le glisser-déposer « Netlify Drop » ne suffit pas : il ne publie pas le serveur. Utilisez l'une de ces deux méthodes.

## Méthode 1 : depuis l'ordinateur (Node.js installé)
1. Ouvrez un terminal dans ce dossier.
2. `npm install`
3. `npx netlify-cli login` (ouvre le navigateur pour vous connecter à Netlify)
4. `npx netlify-cli deploy --prod` puis choisissez « Create & configure a new project ».

## Méthode 2 : via GitHub
1. Mettez ce dossier dans un dépôt GitHub.
2. Sur Netlify : Add new project → Import an existing project → choisissez le dépôt.
3. Laissez les réglages proposés (ils sont lus dans `netlify.toml`) et déployez.

## Premier lancement
- Ouvrez l'adresse du site juste après la mise en ligne : l'écran « Première configuration » affiche déjà toute la famille (Paul, Laurence, Vincent, Jade, Ethen, Zoé, Chiara) avec un code proposé pour chacun.
- Gardez les codes proposés ou tapez les vôtres. Un code laissé vide pourra être donné plus tard. La première ligne (Paul) est l'organisateur, et son code est obligatoire.
- Cliquez sur « Créer les accès », puis transmettez à chacun son code en privé.
- Chacun entre ensuite avec son prénom et son code, et peut le changer dans « Mon code ».
- Changer le code de quelqu'un : dans « Gérer la famille », l'organisateur clique sur « Changer le code » (ou « Donner un code »), tape le code voulu ou garde celui proposé, puis « Enregistrer ». L'ancien code ne marche plus et la personne est déconnectée de ses appareils.
- Les codes sont uniquement des chiffres (4 à 12) : sur téléphone, le pavé numérique s'ouvre directement.
- Après 5 codes faux, le prénom est bloqué 10 minutes.

## Noël et anniversaires
- En haut de la page, le bouton « Noël / Anniversaires » change le décor (sapin, rouge et or, ou violet, corail et confettis). Il passe tout seul sur Noël en novembre et décembre ; le choix de chacun est retenu sur son appareil.
- Chaque idée peut être marquée « Noël », « Anniversaire » ou « Les deux », et la liste se filtre par occasion.
- « Anniversaires » (en haut, une fois connecté) : chacun indique son jour et son mois de naissance ; l'organisateur peut le faire pour tout le monde. Le bandeau affiche alors le compte à rebours jusqu'à Noël et jusqu'au prochain anniversaire.
- Les anniversaires de la famille sont déjà enregistrés (Paul 22 septembre, Laurence 29 août, Vincent 18 mars, Jade 21 janvier, Ethen 1er novembre, Zoé 28 octobre, Chiara 24 mai), y compris sur un site déjà configuré. Chacun peut corriger ou effacer sa date dans « Anniversaires ».
- Les dates d'anniversaire ne sont visibles qu'une fois connecté.

## Fête des mères et fête des pères
- Le bouton en haut propose aussi « Fête des mères » (framboise, sauge, fleurs) et « Fête des pères » (bleu marine, moutarde, étoiles), avec « Bonne fête, maman » / « Bonne fête, papa ».
- Les dates sont calculées toutes seules chaque année (règles françaises) : fête des mères le dernier dimanche de mai, ou le premier dimanche de juin quand il tombe à la Pentecôte ; fête des pères le troisième dimanche de juin.
- Le décor passe tout seul sur la fête des mères 3 semaines avant, puis sur la fête des pères jusqu'au jour J. Un thème choisi à la main est retenu 3 semaines.
- Seuls les parents sont concernés : Laurence (fête des mères) et Vincent (fête des pères). On ne peut ajouter une idée « Fête des mères » que pour Laurence, et « Fête des pères » que pour Vincent ; en choisissant le thème, la page ouvre directement sa liste.
- L'organisateur peut changer ce réglage dans « Gérer la famille » (menu « Maman / Papa / Pas de fête » sur chaque ligne).

## Suggestions anonymes
- Chacun remplit uniquement sa propre liste. On ne peut plus ajouter d'idée dans la liste de quelqu'un d'autre.
- Sur la liste d'une autre personne, « Suggérer une idée » lui envoie une suggestion anonyme : elle la voit sans savoir de qui elle vient, puis choisit « Ajouter à ma liste » ou « Non merci ».
- Une suggestion acceptée rejoint sa liste comme une idée normale : tout le monde peut alors l'offrir avec « Je l'offre ».
- Une suggestion acceptée est verrouillée : la personne ne peut plus l'effacer, seul l'organisateur (Paul) le peut. Un encadré « Bon à savoir » le rappelle avant d'accepter.
- L'auteur voit ses suggestions en attente et peut les retirer. Personne d'autre ne sait qui a suggéré quoi.
- Les idées ajoutées pour les autres avant ce changement sont conservées telles quelles (toujours cachées à la personne concernée, avec leurs réservations).

## Pas de doublon
- Une même idée ne peut pas apparaître deux fois pour une personne : ni deux fois dans sa liste, ni dans sa liste et dans ses suggestions, ni suggérée deux fois.
- La comparaison ignore les majuscules, les accents, la ponctuation et le pluriel : « Lego Ninjago », « LÉGOS ninjago ! » et « lego ninjago » sont la même idée.
- Si quelqu'un ajoute lui-même une idée qu'on lui avait suggérée, la suggestion disparaît d'elle-même.
- Pour ne pas gâcher de surprise, une idée cachée ajoutée par la famille (avant les suggestions anonymes) n'est jamais signalée comme doublon à la personne concernée.

## Modifier une idée
- « Modifier » sur une idée permet de changer son titre, son lien, son prix, sa précision et son occasion, tant que personne n'a décidé de l'offrir.
- Dès que quelqu'un clique « Je l'offre », l'idée est figée : celui qui l'offre achète bien ce qu'il a vu. Si la réservation est annulée, l'idée redevient modifiable.
- Seule la personne qui a ajouté l'idée (ou l'organisateur) peut la modifier.
- Pour une suggestion acceptée, le titre ne change pas (elle ne peut pas être effacée, donc pas remplacée non plus) ; le lien, le prix, la précision et l'occasion restent modifiables.
- Pour garder la surprise, la personne concernée ne voit pas pourquoi une de ses idées est figée : elle reçoit un message neutre.

## Cadeaux reçus (l'appli sert d'une année à l'autre)
- Sur sa liste, chacun coche « Je l'ai reçu » et indique qui le lui a offert (ou « Je ne sais pas » : c'est alors la personne qui l'avait réservé, s'il y en a une).
- Celui qui offre peut aussi cocher « C'est offert » sur l'idée qu'il avait réservée. L'organisateur peut cocher pour n'importe qui (« Marquer reçu »).
- Un cadeau coché quitte la liste d'envies et rejoint « Mes cadeaux reçus », classé par année, avec la date et qui l'a offert. La surprise étant passée, la personne voit alors qui le lui a offert.
- En cas d'erreur, « Décocher » le remet dans la liste (la personne qui l'a reçu, celle qui l'a offert, ou l'organisateur).
- Un cadeau reçu ne bloque pas les doublons : on peut redemander la même chose l'année suivante.

## Cadeaux pour un couple
- Dans « Gérer la famille », l'organisateur indique qui vit en couple (« En couple avec… »). Le lien vaut dans les deux sens.
- En ajoutant une envie, une personne en couple choisit « Pour moi » ou « Pour nous deux ». Pour une suggestion anonyme, on choisit « Pour le couple ».
- Un cadeau pour le couple apparaît dans les deux listes, avec l'étiquette « Pour Laurence et Vincent » ; il ne s'offre qu'une fois, et aucun des deux ne voit qui l'a réservé.
- Les deux peuvent le cocher « reçu », et une suggestion pour le couple arrive chez les deux (le premier qui accepte ou refuse décide).
- Pas de cadeau pour le couple pour la fête des mères ou des pères.
