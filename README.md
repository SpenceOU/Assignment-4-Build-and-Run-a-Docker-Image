# Assignment #4: Application Containerization

This is a simple Node.js web application designed for learning Docker containerization concepts.

## Application Overview

This application is a basic Express.js web server that:
- Serves a static HTML page at the root (`/`)
- Provides an API status endpoint at `/api/status`
- Includes a health check endpoint at `/health`
- Runs on port 3000 by default (configurable via PORT environment variable)

## What's Included

- **app.js**: Main application server file
- **package.json**: Node.js dependencies and project configuration
- **public/index.html**: Static HTML page that confirms successful containerization
- **public/style.css**: Styling for the web page

## Running Without Docker (for reference only)

If you wanted to run this application directly (not required for assignment):
```bash
npm install
npm start
```

## Your Docker Assignment

**DO NOT MODIFY THE APPLICATION CODE**

Your task is to containerize this existing application using Docker. You need to:

1. Create a `Dockerfile` that properly containerizes this Node.js application
2. Build a Docker image from your Dockerfile
3. Run a container from your image
4. Verify the application works by accessing it in your browser

## Starting the Application

- To build the docker image run the command:

```bash
docker build -t docker-assignment:1.0 .
```

- To run your docker container in port 3000 run the command:

```bash
docker run -d -p 3000:3000 --name docker-assignment-container docker-assignment:1.0
```

- To check that the container is running and view its logs:

```bash
docker ps
docker logs docker-assignment-container
```

- To stop and remove the container:

```bash
docker stop docker-assignment-container
docker rm docker-assignment-container
```

## Reflection Question
**Answer the following question in the space below**: How does containerization with Docker differ from using virtual machines, and why might a development team choose Docker containers over VMs for deploying applications like the one you just containerized?

A virtual machine runs a complete guest operating system on top of a hypervisor, so every VM carries its own kernel and takes gigabytes of disk and memory and often minutes to boot. A Docker container packages only the application and its dependencies (here Node.js, Express, and my app files) and shares the host machine's kernel, so the image is far smaller and the container starts in seconds.

A development team would choose Docker for an application like this one because the image runs the same way on a laptop, in testing, and in production, which removes "it works on my machine" problems. The Dockerfile records the exact environment as code, containers are light enough to run many on one server, and they start fast enough to suit scaling and CI/CD pipelines. VMs still make sense when a workload needs a different operating system or stronger isolation, but for a small web service like this one, containers are faster and cheaper to run and deploy.

## Application Requirements for Docker

Your Dockerfile should ensure:
- The application has Node.js runtime available
- All application files are copied into the container
- Dependencies are installed (`npm install`)
- Port 3000 is exposed
- The application starts with `npm start`
- The container can be accessed from your host machine

## Verification

When your Docker container is running correctly:
- Navigate to `http://localhost:3000` (or whatever port you mapped)
- You should see a success page confirming containerization worked
- The `/api/status` endpoint should return JSON status information

## Screenshots

![Root page](screenshots/root-page.png)
![API status endpoint](screenshots/api-status.png)
![Health check](screenshots/health.png)
![Container running (docker ps)](screenshots/docker-ps.png)

## Troubleshooting Tips

- Make sure your port mapping is correct in the `docker run` command
- Check that all files are copied into the container
- Verify Node.js dependencies are installed in the container
- Use `docker logs <container-name>` to see application output

## File Structure Expected
```
docker-assignment/
├── Dockerfile          # You create this
├── app.js              # Provided
├── package.json        # Provided
├── public/             # Provided
│   ├── index.html      # Provided
│   └── style.css       # Provided
└── README.md           # This file
```

Good luck with your Docker containerization!