## Docker

Problem : Docker service failing

Error starting daemon: error initializing graphdriver: Unable to take ownership of thin-pool (centos-docker--pool) that already has used data blocks

Solution : Remove the logical volume and run docker-storage-setup

    service docker stop

    rm -rf /var/lib/docker

    lvremove /dev/centos/docker-pool

    service restart docker-storage-setup

    service docker start


Problem : Docker service failing

Thinpool not mentioned.

Solution: Make sure you have correct dm.thinpooldev value in /etc/sysconfig/docker-storage file. The value can be found in /dev/mapper/ directory (example : centos-docker--pool)

