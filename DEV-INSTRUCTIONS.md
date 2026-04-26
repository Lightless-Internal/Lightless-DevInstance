---
include_toc: true
gitea: none
---
# General info
- You have your own instance of the lightless server in your home directory.
- There is a shared instance in the /docker directory, which will be used for testing with our users.
- For your own testing, please use your personal instance.
- Work on your project in the LightlessServer directory, which will be used for compilation.
- If you need to reset the database or delete the mod storage, message me. (Celine)

## Repo clones
### Lightless Server recursively
```bash
(cd ~ && git clone https://git.lightless-sync.org/Lightless-Sync/LightlessServer.git && cd LightlessServer && git submodule update --init --recursive)
```
### Lightless Beta deployment
```bash
(cd ~ && git clone https://git.lightless-sync.org/Lightless/Lightless-DevInstance.git)
```

## Universal deployment commands that work from everywhere
### Build & Deploy your personal instance
Includes pulling the newest version of the deployment config.
```bash
(cd ~/Lightless-DevInstance && git pull && docker compose --env-file ~/.lightless-env up -d --force-recreate)
```

### Build & Deploy the shared instance with code from YOUR home directory
Make sure the API submodule is the right version beforehand.
Includes cloning the newest version of the deployment config.
```bash
(cd /docker && sudo rm -rf Lightless-DevSharedInstance && git clone https://git.lightless-sync.org/Lightless/Lightless-DevSharedInstance.git && cd Lightless-DevSharedInstance && sudo rm -rf /docker/LightlessServer && sudo cp -r ~/LightlessServer /docker/LightlessServer && docker compose --env-file /docker/.lightless-env up -d --force-recreate)
```

## Other stuff
### Viewing the logs
[Grafana Dashboard](https://grafana.lightless-sync.org/d/9b7b5b00-8146-441d-9cfa-0cc43b46a272/logs-beta)

### Going into a container
```bash
docker exec -it <container-name> sh
```
Container names can be listed using `docker container ls` .

### Going into the database
When inside the postgres container of your instance
```bash
psql -U lightless
```

### Using your instance in game
The service URI of your instance is: `wss://<your-name>-beta.lightless-sync.org`

The service URI of the shared instance is: `wss://beta.lightless-sync.org`

### Your lightless web portal
`https://web-<your name>-beta.lightless-sync.org`