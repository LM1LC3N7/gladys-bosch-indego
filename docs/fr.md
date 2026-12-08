# Bosch Indego

Connecteur non officiel, sans lien avec Bosch.

Cette intégration lit vos tondeuses robots **Bosch Indego** par le cloud
Bosch, avec le compte Bosch SingleKey ID de l'application Bosch Indego, et
permet à Gladys de les faire tondre, de les mettre en pause et de les
renvoyer à leur station.

> **Jamais testée sur un vrai compte ni une vraie tondeuse pour l'instant.**
> Elle suit ce que font l'intégration Home Assistant (sander1988/Indego) et
> sa bibliothèque (sander1988/pyIndego), et n'a été testée que sur des
> réponses d'exemple. Si quelque chose semble faux, ouvrez un ticket avec
> les logs de l'intégration.

## Ce que vous obtenez

Un appareil par tondeuse du compte :

| Fonction                    | Ce qu'elle montre                                                                               |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| État                        | En marche, en pause, retour à la station, en charge, à la station, erreur, arrêtée              |
| Tondre / pause              | Choix : _Tondre_ lance la tonte (réglage ci-dessous), _Pause_ arrête la tondeuse là où elle est |
| Retour à la station         | Bouton : renvoie la tondeuse à sa station                                                       |
| Batterie                    | Niveau en %                                                                                     |
| Activité                    | L'état détaillé, en texte (« Tonte, relocalisation », « Bloquée sur la pelouse »...)            |
| Code d'état                 | Le code d'état brut de Bosch (pour les scènes et le dépannage)                                  |
| Progression de la tonte (%) | La part de la pelouse tondue pendant la tonte en cours                                          |
| Prochaine tonte             | La prochaine tonte prévue par SmartMowing, à l'heure du jardin, ou « Aucune prévue »            |
| Alertes non lues            | Nombre d'alertes non lues du cloud Bosch pour cette tondeuse                                    |
| Dernière alerte             | Titre et message de l'alerte la plus récente                                                    |
| En ligne                    | 0 quand le cloud signale la tondeuse hors ligne                                                 |

Un déclencheur de scène, **Alerte Indego**, se déclenche une fois pour chaque
nouvelle alerte non lue (bloquée, soulevée, rappel de lame...), avec la
tondeuse, le code d'erreur, le titre, le message et le niveau en variables.
Les alertes déjà présentes au démarrage de l'intégration ne le déclenchent
jamais.

## Se connecter

Bosch SingleKey ID ne renvoie la connexion qu'à l'application Bosch Indego
(une adresse qui commence par `com.bosch.indegoconnect://`), qu'aucun
navigateur ne sait ouvrir. L'intégration se connecte donc en deux temps,
sans extension de navigateur.

Bosch n'a pas d'API publique : l'intégration se connecte comme l'application
Indego, avec l'identité de connexion de l'application, comme pyIndego et
l'intégration Home Assistant. Bosch peut la bloquer à tout moment.

Faites-le sur un ordinateur (Chrome, Edge, Firefox ; Safari avec son menu
Développement activé n'est pas encore vérifié) :

1. Dans l'onglet **Configuration**, cliquez sur **Connecter** à côté de
   « Compte Bosch SingleKey ID » : Gladys ouvre la page de connexion Bosch
   **dans un nouvel onglet**. (L'action **Démarrer la connexion** en bas
   affiche le même genre d'adresse en texte, à ouvrir vous-même.)
2. **Dans ce nouvel onglet, avant de saisir votre e-mail**, ouvrez les
   outils de développement : **F12** (**Cmd+Option+I** sur Mac), onglet
   **Console**, et cochez **Conserver le journal** (**Preserve log** : la
   roue de la console sous Chrome et Edge ; sous Firefox l'option s'appelle
   **Persist Logs**), pour que la ligne survive à la fin de la connexion.
3. Connectez-vous avec votre Bosch SingleKey ID (l'e-mail et le mot de passe
   de l'application Indego). À la fin, la page s'arrête et la console affiche
   une ligne comme :
   `Failed to launch 'com.bosch.indegoconnect://login?state=…&code=…' because the scheme does not have a registered handler.`
   Sous Chrome et Edge, c'est la ligne que montre la console. La console
   raccourcit les adresses longues : faites un **clic droit sur l'adresse**
   et choisissez **Copy link address** (Copier l'adresse du lien). Un texte
   qui contient « … » est tronqué et refusé.
   Sous Firefox (pas encore vérifié avec une vraie connexion), la console
   peut ne rien afficher : ouvrez plutôt l'onglet **Réseau** (cochez
   **Preserve log** sous Chrome et Edge, **Persist Logs** sous Firefox,
   avant de vous connecter), cliquez sur la dernière requête nommée
   `authresp` (une redirection) et copiez la valeur de son en-tête de
   réponse **Location** : c'est la même adresse.
4. Collez cette adresse dans l'action **Terminer la connexion**, puis
   cliquez dessus, **dans les 15 minutes** (le code expire vite et ne sert
   qu'une fois).

L'action répond aussitôt « Connecté. Les tondeuses sont en cours de
lecture » ; l'état de la connexion suit, et les tondeuses apparaissent dans
l'onglet **Découverte** d'ici une minute : ajoutez-les.

### Ce qui est gardé, et où

L'intégration ne voit jamais votre mot de passe : c'est la page de Bosch qui
le reçoit. Après la connexion, Gladys garde un **jeton de renouvellement**
(et le jeton d'accès, de courte durée) dans sa base de données, **en clair**
comme toute valeur de configuration d'une intégration (et donc dans ses
sauvegardes) : il n'est jamais réaffiché dans l'interface et n'est envoyé
qu'à Bosch. Toute personne qui peut lire la base de Gladys ou une sauvegarde
peut s'en servir pour accéder à votre compte Indego : protégez-les en
conséquence. Pour le révoquer, changez le mot de passe de votre Bosch
SingleKey ID ou fermez la session depuis votre compte Bosch.

Le jeton est renouvelé tout seul, 5 minutes avant son expiration. Si Bosch
refuse le renouvellement (mot de passe changé, session révoquée, inutilisée
trop longtemps), l'intégration cesse d'appeler Bosch et l'état de la
connexion vous demande de vous reconnecter : reprenez à l'étape 1.

La durée d'une session dépend de Bosch (Azure AD B2C, non documentée pour
Indego). Avec les réglages B2C habituels, le jeton de renouvellement se
prolonge tant qu'il sert, jusqu'à environ **90 jours** : attendez-vous à
devoir vous reconnecter vers cette échéance.

## Réglages

- **Intervalle de relecture pendant la tonte** (5 min par défaut, de 2 à 60) : à quel rythme l'état et la progression de la tonte sont relus quand
  la tondeuse est hors de sa station (et tout le temps quand l'état en direct
  est coupé).
- **État en direct (longue interrogation)** (activé par défaut) : le cloud
  Bosch garde une requête par tondeuse et répond dès que l'état change, ou au
  bout de 4 minutes environ. Coupez-le si votre réseau interrompt les
  requêtes longues : l'état est alors relu à l'intervalle ci-dessus.
- **Autoriser le démarrage de la tonte** (désactivé par défaut) : tant qu'il
  est décoché, _Tondre_ n'envoie rien et dit pourquoi. Cochez-le pour que
  Gladys (tableau de bord, scènes) puisse démarrer une tondeuse. _Pause_ et
  _Retour à la station_ n'en dépendent jamais : ils partent même quand l'état
  ne peut pas être lu, derrière une autre commande, une fois pendant une pause
  « trop de requêtes », et après le renouvellement d'une session expirée.
- **Langue** des noms des fonctions (fixés à l'ajout de la tondeuse) et des
  textes (activité, prochaine tonte, dernière alerte).

## Usage du cloud Bosch

Le cloud Bosch ne documente aucune limite. L'intégration reste en dessous de
ce que fait l'intégration Home Assistant :

- la longue interrogation : une requête en attente par tondeuse, jamais deux
  en moins de 30 secondes ;
- l'état toutes les 5 minutes (réglage) quand la tondeuse est sortie, pour la
  progression ;
- la batterie toutes les 10 minutes quand la tondeuse est sortie ou en
  charge, toutes les 6 heures sinon ;
- alertes et prochaine tonte toutes les 10 minutes ; la liste des tondeuses
  toutes les 12 heures et à chaque recherche dans Découverte ;
- autour d'une commande : l'état relu juste avant, puis 10 s et 45 s après.

En cas d'erreur, elle attend 30 s, 1, 2, 5, 10 puis 15 minutes entre les
essais. Un HTTP 429 (trop de requêtes) met en pause **tous** les appels,
_Tondre_ compris, le temps que Bosch demande (de 1 minute à 6 heures ;
5 minutes s'il ne le précise pas). Une pause ou un retour à la station fait
quand même un essai.

## Commandes

Le choix **Tondre / pause** et le bouton **Retour à la station** envoient
les commandes `mow`, `pause` et `returnToDock` du cloud Bosch. Pour chaque
commande, l'intégration :

- n'exécute qu'une commande à la fois par tondeuse ;
- relit l'état de la tondeuse juste avant quand elle le peut.

**Tondre** (un démarrage) n'est PAS envoyé, et Gladys dit pourquoi, quand :

- « Autoriser le démarrage de la tonte » est décoché (vérifié à l'arrivée et
  juste avant l'envoi) ;
- une pause ou un retour à la station est arrivé après lui (il est annulé) ;
- l'état ne peut pas être lu, ou la tondeuse est hors ligne ou pas encore
  dans la liste ;
- une pause 429 est en cours, ou la session Bosch a expiré ;
- le cloud est trop lent pour répondre en 3,5 secondes (Gladys abandonne au
  bout de 5 secondes) : rien n'a été envoyé ; réessayez.

**Pause** et **Retour à la station** ne sont refusés que si l'intégration
n'est pas connectée, si Bosch a refusé la session (reconnectez-vous), si la
session ne peut pas être renouvelée, ou si la lecture de l'état répond que
la session est refusée. Sinon ils partent : après une commande en cours,
sans l'état quand il ne peut pas être lu ou que le temps manque, vers une
tondeuse hors ligne ou pas encore dans la liste, une fois pendant une pause
429, après le renouvellement d'une session expirée (s'il est long, Gladys
dit que la commande part juste après), deux fois si le réseau échoue, et
de nouveau après un démarrage dont la requête était encore en cours, pour
que l'arrêt soit la dernière requête traitée par Bosch. Par ailleurs, elle :

- envoie toujours un arrêt (pause, retour à la station), même quand le cloud
  montre déjà la tondeuse arrêtée : son état peut être en retard. Seul un
  démarrage alors que la tondeuse tond déjà est écarté, et jamais dans les
  90 secondes qui suivent une autre commande que la tondeuse n'a pas encore
  visiblement suivie ;
- une fois envoyée, ne coupe jamais la requête : si Bosch ne répond pas à
  temps, Gladys affiche « commande envoyée, sans confirmation dans les
  temps » ;
- relit l'état 10 et 45 secondes après.

## Actions de l'écran de configuration

- **Démarrer la connexion** : affiche une adresse de connexion (voir plus
  haut).
- **Terminer la connexion** : reçoit l'adresse collée.
- **Tester Indego** : lit les tondeuses du compte et affiche l'état et la
  batterie de chacune.

## Dépannage

- _« Cette adresse ne correspond à aucune connexion démarrée dans les 15
  dernières minutes »_ : cliquez à nouveau sur **Démarrer la connexion** (ou
  Connecter) et utilisez la nouvelle adresse ; chaque adresse ne sert qu'une
  fois.
- _« Bosch a refusé la connexion (invalid_grant …) »_ : le code a expiré ou a
  déjà servi : recommencez.
- _« Cette adresse a été tronquée par la console »_ : copiez-la par un clic
  droit, **Copier l'adresse du lien**, ou depuis l'onglet Réseau (voir
  l'étape 3).
- _« Bosch est injoignable »_ : recollez la même adresse dans les minutes
  qui suivent.
- _« La passerelle du cloud Indego refuse les appels »_ (HTTP 403) : la
  passerelle Azure devant l'API bloque certaines requêtes ; l'intégration
  réessaie toute seule.
- Les logs ne contiennent jamais de jeton, de code ni de mot de passe.

## Crédits

L'API, la connexion, les codes d'état et l'échelle de batterie viennent de
[sander1988/pyIndego](https://github.com/sander1988/pyIndego) (MIT) et de
[sander1988/Indego](https://github.com/sander1988/Indego) (Apache-2.0),
l'intégration Home Assistant. Voir `THIRD_PARTY_NOTICES.md`.

Bosch et son logo sont des marques de Robert Bosch GmbH. Cette intégration est non officielle, sans lien avec Robert Bosch GmbH ni approuvée par Robert Bosch GmbH.
