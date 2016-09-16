Welcome to the debian-web wiki!

To run a Docker swarm service after setting up a Docker swarm (on a number of Raspberry pi 3's or PCs):
    docker service create --name webswarm -p 80:80 jglee1/debian-web

In the above command line run, jglee1/debian-web is a Docker repository based on the Dockerfile in this git repository.

To check the status of the Docker swarm service:
    docker service ls
Or
    docker service ps webswarm

To stop (remove) the Docker swarm service:
    docker service rm webswarm

