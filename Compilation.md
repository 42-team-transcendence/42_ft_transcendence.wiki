Pour compiler le projet:

`npx @nestjs/cli start --watch`
pour installer des dependances manquantes, exemple avec argon2 : `npm install argon2` 
pour 

Si besoin de `npx prisma migrate dev`, ne pas oublier de lancer le docker avant `docker compose up dev-db -d` 