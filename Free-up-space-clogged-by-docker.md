
prune to remove un used container, cached objects, image and volumes

docker system prune

remove all the file under the docker
sudo rm -rf /var/lib/docker

restart the docker engine

sudo systemctl start docker

additionally removed the snaps
sudo apt autoremove --purge snapd