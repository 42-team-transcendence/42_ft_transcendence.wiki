## Pour compiler le projet:

`npx @nestjs/cli start --watch`
Si besoin, installer les dependances manquantes, exemple avec argon2 : `npm install argon2` 

Si besoin des changements ont lieux sur la page schema.prisma, ne pas oublier de `npx prisma migrate dev`. Important, le docker doit etre lancer pour que cela fontionne `docker compose up dev-db -d`. 
Ensuite check `npx prisma studio `, une page localhost:5555 doit s'ouvrir

## utiliser les scripts de `package.json`
- avec npm : To execute your Script, use the `npm run <NAME-OF-YOUR-SCRIPT>` command.
Exemple : `npm run start:dev`