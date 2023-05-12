## Sujet
- The user must login using the OAuth system of 42 intranet.
- The user should be able to choose a unique name that will be displayed on the website.
- The user should be able to upload an avatar. If the user doesn’t upload an avatar, a default one must be set.
- The user should be able to enable two-factor authentication. For instance, Google Authenticator or sending a text message to their phone.
- The user should be able to add other users as friends and see their current status (online, offline, in a game, and so forth).
- Stats (such as: wins and losses, ladder level, achievements, and so forth) have to be displayed on the user profile.
- Each user should have a Match History including 1v1 games, ladder, and anything else useful. Anyone who is logged in should be able to consult it.

## Authentication
### 42 auth
Docu
- https://api.intra.42.fr/apidoc
`Je pense que c est la doc qui est pas a jour, perso je fais tous mes call sur le /v2 et ca marche`
- comment revoquer l'autorisation de l'api 42 (https://api.intra.42.fr/oauth/authorize) ? tu peut le revoke depuis l'intra ou tu recup la clé API

### OAuth 2.0
- https://www.passportjs.org/packages/passport-oauth2/