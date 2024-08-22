Flowcase can run on Windows and Linux with Docker.

> [!WARNING]
Flowcase is still in beta and updating may break the database. You may want to specify the version, e.g. ```flowcaseweb/flowcase:0.2.0```.

1. Pull the Docker image:

```shell
docker pull flowcaseweb/flowcase:latest
```

2. Create a Docker network:

```shell
docker network create flowcase_default_network
```

3. Create a folder to store Flowcase's database and images:

```shell
mkdir /path/to/your/data/
```

4. Run the container:

```shell
docker run -it --network flowcase_default_network -p 8080:80 -v /var/run/docker.sock:/var/run/docker.sock -v /path/to/your/data/:/flowcase/data flowcaseweb/flowcase:latest
```

> [!NOTE]
> It is recommended to run the container without the detached flag (`-d`) as the default user's password will be printed in the terminal.