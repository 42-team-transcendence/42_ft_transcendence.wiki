## Subject requirements
- Any password stored in your database must be hashed : Please make sure you use a strong password hashing algorithm
- Your website must be protected against SQL injections

## Prisma
### prisma CLI and commands
- A chaque fois qu on modifie le schema prisma, il faut faire une migration pour rendre effective la modif dans notre BDD

`npx prisma migrate dev`