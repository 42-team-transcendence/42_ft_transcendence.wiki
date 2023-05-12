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


## Paquets a installer

```
Je n'arrive pas a init un projet nestjs sur les machines de l'ecole, any issue ?
`npm i -g @nestjs/cli`


Tu peux l' installer en dev dependency (`npm i --save-dev xxx`), ensuite tu peux l'appeler de la sorte : `npx nest xxx`

tu peux pas faire le -g (global) sur les dump de lecole car tu n'as pas les droits necessaires, mais rien ne tempecher dinstaller des modules localement dans un dossier
```