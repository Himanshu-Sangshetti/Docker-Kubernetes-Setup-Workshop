# 🐳 Containerize an Application

For the rest of this guide, you'll be working with a simple todo list manager that runs on Node.js. If you're not familiar with Node.js, don't worry. This guide doesn't require any prior experience with JavaScript.

## 📋 Prerequisites

- You have installed the latest version of Docker Desktop
- You have installed a Git client
- You have an IDE or a text editor to edit files. Docker recommends using Visual Studio Code

### Verify Installation
```bash
docker --version
git --version
```

## 📂 Get the App

Before you can run the application, you need to get the application source code onto your machine.

**Note**: The app source code is already included in this workshop folder. You should see the following files and sub-directories:

```
docker/
├── .dockerignore
├── package.json
├── README.md
├── spec/
├── src/
└── yarn.lock
```


## 🐳 Build the App's Image

To build the image, you'll need to use a Dockerfile. A Dockerfile is simply a text-based file with no file extension that contains a script of instructions. Docker uses this script to build a container image.

In the docker directory, the same location as the `package.json` file, you'll find a file named `Dockerfile` with the following contents:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:lts-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

This Dockerfile starts off with a `node:lts-alpine` base image, a light-weight Linux image that comes with Node.js and the Yarn package manager pre-installed. It copies all of the source code into the image, installs the necessary dependencies, and starts the application.

### Build the Image

Build the image using the following commands:

In the terminal, make sure you're in the docker directory:

```bash
cd docker
```

Build the image:

```bash
docker build -t getting-started .
```

The `docker build` command uses the Dockerfile to build a new image. You might have noticed that Docker downloaded a lot of "layers". This is because you instructed the builder that you wanted to start from the `node:lts-alpine` image. But, since you didn't have that on your machine, Docker needed to download the image.

After Docker downloaded the image, the instructions from the Dockerfile copied in your application and used yarn to install your application's dependencies. The `CMD` directive specifies the default command to run when starting a container from this image.

Finally, the `-t` flag tags your image. Think of this as a human-readable name for the final image. Since you named the image `getting-started`, you can refer to that image when you run a container.

The `.` at the end of the `docker build` command tells Docker that it should look for the Dockerfile in the current directory.

## 🚀 Start an App Container

Now that you have an image, you can run the application in a container using the `docker run` command.

Run your container using the `docker run` command and specify the name of the image you just created:

```bash
docker run -d -p 127.0.0.1:3000:3000 getting-started
```

The `-d` flag (short for `--detach`) runs the container in the background. This means that Docker starts your container and returns you to the terminal prompt. Also, it does not display logs in the terminal.

The `-p` flag (short for `--publish`) creates a port mapping between the host and the container. The `-p` flag takes a string value in the format of `HOST:CONTAINER`, where `HOST` is the address on the host, and `CONTAINER` is the port on the container. The command publishes the container's port 3000 to `127.0.0.1:3000` (localhost:3000) on the host. Without the port mapping, you wouldn't be able to access the application from the host.

After a few seconds, open your web browser to **http://localhost:3000**. You should see your app.

Add an item or two and see that it works as you expect. You can mark items as complete and remove them. Your frontend is successfully storing items in the backend.

At this point, you have a running todo list manager with a few items.

## 🔍 View Your Containers

If you take a quick look at your containers, you should see at least one container running that's using the `getting-started` image and on port 3000. To see your containers, you can use the CLI or Docker Desktop's graphical interface.

### CLI Method

Run the `docker ps` command in a terminal to list your containers:

```bash
docker ps
```

Output similar to the following should appear:

```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                      NAMES
df784548666d        getting-started     "docker-entrypoint.s…"   2 minutes ago       Up 2 minutes        127.0.0.1:3000->3000/tcp   priceless_mcclintock
```

## 🔎 Useful Docker Commands

| Action | Command |
|--------|---------|
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| Container logs | `docker logs <container-name>` |
| Stop container | `docker stop <container-name>` |
| Remove container | `docker rm <container-name>` |
| Remove image | `docker rmi getting-started` |
| Show images | `docker images` |
| Exec into container | `docker exec -it <container-name> /bin/sh` |

## 🧹 Cleanup

When finished with the workshop:

```bash
# Stop the container (replace with your actual container name/ID)
docker stop <container-name>

# Remove the container
docker rm <container-name>

# Remove the image
docker rmi getting-started
```

## Troubleshooting

### Port Already in Use
```bash
# Use a different port
docker run -d -p 127.0.0.1:3001:3000 getting-started
```

### Docker Permission Issues (Linux)
```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Container Won't Start
```bash
# Check container logs
docker logs <container-name>

# Run container in foreground to see errors
docker run -p 127.0.0.1:3000:3000 getting-started
```

## 🎯 Summary

In this section, you learned the basics about creating a Dockerfile to build an image. Once you built an image, you started a container and saw the running app.

**Related information:**
- [Dockerfile reference](https://docs.docker.com/engine/reference/builder/)
- [docker CLI reference](https://docs.docker.com/engine/reference/commandline/cli/)

##  Next Steps
- Try editing the app and rebuilding to see how image layers cache
- Learn about sharing images with Docker Hub
- Explore multi-container applications with Docker Compose


