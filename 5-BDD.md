## Subject requirements
- Any password stored in your database must be hashed : Please make sure you use a strong password hashing algorithm
- Your website must be protected against SQL injections

## Prisma
### prisma CLI and commands
- A chaque fois qu on modifie le schema prisma, il faut faire une migration pour rendre effective la modif dans notre BDD

`npx prisma migrate dev`

## Relations entre tables (models dans prisma)
- Il existe 3 types de relations : https://www.prisma.io/docs/concepts/components/prisma-schema/relations
- comprendre les relations "many to many" et comment les mettre en place : https://www.youtube.com/watch?v=1eUn6lsZ7c4
- tutoriels Prisma : https://playground.prisma.io/guides/relations_many-to-many-explicit?step=0

## Modéliser des tables pour un jeu en 1 vs 1
- https://stackoverflow.com/questions/17355846/database-schema-for-two-player-games
