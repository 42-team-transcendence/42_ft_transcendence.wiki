### Subject requirements
- Everything has to be launch by a single call to: `docker-compose up --build`
- When your computers in clusters run under Linux, you will use
Docker in rootless mode for security reasons. This comes with 2
sideways: 1) your Docker runtime files must be located in /goinfre
or /sgoinfre. 2) you can’t use so called “bind-mount volumes”
between the host and the container if non-root UIDs are used in the
container. Depending on the project, your situation and the context,
several fallbacks exist: Docker in a VM, rebuild you container after
your changes, craft your own docker image with root as unique UID.

## demarrer l'archi du projet

### vu sur discord
L'idéal est de créer et lancer un conteneur docker basé sur une image nodejs et d'y installer Nest, et de lier le dossier source du projet créer par NestJS à un dossier de ta machine hôte via un bind-mount


Même si cette infrastructure docker est amenée à changer au fur et à mesure de vos besoin, mais cela permet de commencer à développer sur un environnement plus proche des conditions d'évaluation que d'installer le tout sur une machine physique.

L'arborescence et la conf du projet inception peut être réutilisé pour donner quelque chose de ce genre

```
transcendance/
         ├── docker-compose.yml
         │
         ├── Frontend/
         │        ├── Dockerfile
         |        └── src/
         │
         ├── Backend/
         │        ├── Dockerfile
         │        └── src/
         │
         └── Proxy/
                ├── Dockerfile
                └── conf
```

## Paquets a installer
- Lancer le container docker avec la BDD via docker compose
- .env
### liste des dependances
- Nodejs
- Nestjs
- Prisma & prisma client : ORM pour BDD
- argon2 (hash pwds)
- class-validator, class-transformer : validation des donnees

- Logiciels necessaires : Insomnia/Postman, Docker




```
Je n'arrive pas a init un projet nestjs sur les machines de l'ecole, any issue ?
`npm i -g @nestjs/cli`


Tu peux l' installer en dev dependency (`npm i --save-dev xxx`), ensuite tu peux l'appeler de la sorte : `npx nest xxx`

tu peux pas faire le -g (global) sur les dump de lecole car tu n'as pas les droits necessaires, mais rien ne tempecher dinstaller des modules localement dans un dossier

https://stackoverflow.com/questions/57266622/unable-to-create-a-new-project-with-the-nest-cli
npm i --save-dev @nestjs/cli
npx @nestjs/cli new project-test
```