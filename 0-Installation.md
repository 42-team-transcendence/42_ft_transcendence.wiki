### Pour Nestjs
En suivant le tuto https://www.youtube.com/watch?v=GHTA143_b-s
- Aller dans le sgoinfre
- installer Nodejs
- pour installer Nest et lancer un projet Nest
https://stackoverflow.com/questions/57266622/unable-to-create-a-new-project-with-the-nest-cli
```
npm i --save-dev @nestjs/cli
npx @nestjs/cli new project-test
```
- verifier que les node_modules sont au bon endroit dans l'arborescence
- on arrive pas a utiliser yarn du coup on utilise npm a la place
- pour les scripts et toutes les commandes CLI utilisant `nest`, remplacer par `npx @nestjs/cli`
- Si on a une erreur du type `@nestjs/common module not found`, reinstaller le module avec la commande `npm install @nestjs/common`

### Prisma
Pour installer Prisma ```npx install prisma``` puis ```npx install @prisma/client```, pour finir ```npx prisma init```