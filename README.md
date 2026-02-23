Clone this repo into your home directory to deploy your personal beta instance.
Your home directory should look like this:
```
LightlessServer       ← The folder your develop in
Lightless-DevInstance ← This repository
Lightless-Env         ← NEVER DELETE THIS ⚠️
[...]
```
This is required so the builder and deployment can grab the right folder.

The config files for each container are in the `config` subdirectory if you want to add a new value.
The following values are set by the docker deployment process as envitonment variables inside the container and should not be part of the config JSON:

- InstanceName
-

You can clone, pull and delete the Server and DevInstance repos as many times as you like because they do not hold any personal configurations.
Never touch the Lightless-Env file unless I (Celine) specifically tell you to do so.