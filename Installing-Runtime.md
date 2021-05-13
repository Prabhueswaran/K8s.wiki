# `Installing Runtime`

To run containers in Pods, Kubernetes uses a container runtime.

| Runtime | Path to Unix domain socket |
|---------|----------------------------|
| Docker  | /var/run/dockershim.sock   |

## `Install Docker on Ubuntu 20.04`

To install docker on ubuntu run the below two commands 

> `curl -fsSL https://get.docker.com -o get-docker.sh`
>
> `sh get-docker.sh`

Verify the Docker version

> `docker -v`