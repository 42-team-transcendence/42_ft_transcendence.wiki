## Subject requirements
- Any password stored in your database must be hashed : Please make sure you use a strong password hashing algorithm
- Your website must be protected against SQL injections

## Prisma
### prisma CLI and commands
A chaque fois qu on modifie le schema prisma, il faut 
- Faire une migration pour rendre effective la modif dans notre BDD : `npx prisma migrate dev`
- Régénérer prisma client (la librairie prisma qu'on utilise dans notre code dans nest) pour qu'on puisse faire les requêtes en javascript à notre BDD : `npx prisma generate`


### migration fails
quand on a un problème de migration incompatible avec nos données déjà en DB, et qu'on est en phase de dev
- A la racine lancer le container dev-db : `docker compose up dev-db`
- `npx prisma migrate reset` : reset les données de notre DB avant de recréer les migrations

### Apprendre Prisma
- guides et tutos faciles pour modifier le schema prisma et faire les migrations : https://playground.prisma.io/guides
- guides et tutos pour utiliser prisma client et faire des requêtes dans le code côté server : https://playground.prisma.io/examples/reading/find/find-all?host=playground.prisma.io&path=examples

### Update only some fields of a model
- https://stackoverflow.com/questions/69526209/prisma-how-can-i-update-only-some-of-the-models-fields-in-update
- https://www.prisma.io/docs/concepts/components/prisma-client/null-and-undefined?query=undefined&page=1

## Visualisation de la DB
- pour visualiser notre schema de DB, copier le prisma.schema ici : https://prisma-erd.simonknott.de/

## Relations entre tables (models dans prisma)
- Il existe 3 types de relations : https://www.prisma.io/docs/concepts/components/prisma-schema/relations
- comprendre les relations "many to many" et comment les mettre en place : https://www.youtube.com/watch?v=1eUn6lsZ7c4
- tutoriels Prisma : https://playground.prisma.io/guides/relations_many-to-many-explicit?step=0

## Prisma Client (requêtes à la DB)
- tip : pour requêter plusieurs tables d'un coup : https://www.prisma.io/docs/concepts/components/prisma-client/relation-queries#nested-writes

## Modéliser des tables pour un jeu en 1 vs 1
- https://stackoverflow.com/questions/73406248/relation-two-to-many-with-prisma
- https://stackoverflow.com/questions/17355846/database-schema-for-two-player-games

## exclude data from DB queries (such as password)
- https://stackoverflow.com/questions/68140035/exclude-users-password-from-query-with-prisma-2
- https://www.prisma.io/docs/concepts/components/prisma-client/excluding-fields

Actually, I think the most efficient way to do it (especially in case you are using this as an API response) is to use [class-transformer](https://github.com/typestack/class-transformer). With it, you can create a DTO class for the user, that doesn't expose, for example, the password field. Then, use the plainToClass function to convert the user entity (that comes from Prisma and includes the password) to the user DTO class (that doesn't include the user's password). That's how you get rid of the password.
- https://stackoverflow.com/questions/50360101/how-to-exclude-entity-field-from-returned-by-controller-json-nestjs-typeorm
- https://docs.nestjs.com/techniques/serialization#exclude-properties