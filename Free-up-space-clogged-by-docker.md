For me, the best option was to delete the overlay2 docker folder and to completely refresh docker to a clean state. It clears up more than 3GB in my case.

Important note: it will stop and remove your instances, so you need to rebuild them.

In order to do that, first stop the docker engine

```
sudo systemctl stop docker
sudo systemctl stop docker.socket
```

Prune and then delete the entire docker directory (not just the overlay2 folder):

```
docker system prune
sudo rm -rf /var/lib/docker
```

Restart docker:
```
sudo systemctl start docker
```
The engine will restart without any images, containers, volumes, user created networks, or swarm state.

Additionaly you can remove snap with:

```
sudo apt autoremove --purge snapd
```