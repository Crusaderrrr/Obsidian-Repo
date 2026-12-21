It is a template to the final app/OS that will be ran in the container.

It consists of 2 things:
1. **Files**: everything the container will see as its `/` folder, such as` /bin/sh`, `/usr/local/bin/node` and your code.
2. **A small JSON config**: which command to start, the environment variables, the working directory and so on.

The files (`.tar`) form a stack of layers, starting from the root one, in the manifest file:\
```txt
manifest
 ├─ config.json   → Cmd: npm start, WorkingDir: /usr/src/app
 ├─ layer 1.tar   → Debian files
 ├─ layer 2.tar   → Node + npm
 └─ layer 3.tar   → your code
```

`docker build` runs it from top to bottom (1 -> 2 -> 3)

So, if we have this line in our **Dockerfile**:
`FROM node:24.23.0-slim`
this means that this node should be started before our own code is started with the specified command. **The Node image** was built the same way, with its own `FROM debian`. Debian's starts from `FROM scratch`, meaning empty, plus an archive of Debian's files.