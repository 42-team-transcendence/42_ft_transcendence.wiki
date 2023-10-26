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

## dockerignore
- Comment fonctionne dockerignore: https://codefresh.io/blog/not-ignore-dockerignore-2/
- https://github.com/kelektiv/node.bcrypt.js/issues/578
- exemple de problème de compatibilité des node_modules : https://medium.com/@devontem/solved-invalid-elf-header-with-docker-and-bcrypt-444426d63605
- https://medium.com/@LihauTan/took-me-hours-to-realise-why-docker-build-ignores-my-dockerignore-and-this-is-what-ive-learned-2f87c770ea9c

## Erreurs avec Docker / Macs
I had the same issue on my Mac. It was working well, suddenly, one day it stops working. After searching a lot, I was able to run it again by the following method:

Go to finder and open ``Applications > Utilities > Activity Monitor.app``

Find Docker or Docker Desktop (it was in Not responding mode in my case) and Force Kill the app.

Run the following command in Terminal:

`sudo rm -rf ~/Library/Containers/com.docker.*`

Open the setting file in the terminal:
`sudo nano ~/Library/Group\ Containers/group.com.docker/settings.json`

then find "filesharingDirectories":

Remove all entries inside this key and leave it as "filesharingDirectories": [], save and close the file. Finally go to the Application folder, find Docker and run it (wait sometime, it takes a minute or so to run) It will run and work like a charm!