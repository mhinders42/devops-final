# DevOps Final Exam: Application Deployment

## Overview

For your final exam, you will deploy a provided Node.js URL shortener application to a Google Cloud virtual machine using Docker and Ansible.

The application has already been developed for you. Your responsibility is to take an existing application and create a repeatable, automated deployment process. You are not expected to rewrite the application.

By the end of this exam, you should be able to deploy the application to a fresh virtual machine without manually installing Docker, cloning the application onto the server, or starting the container.


## Part 1: Git Repository

You will need to fork the given repository to your own account, and make changes to it. 

[F26 Final Repo](https://github.com/vanderbran/F26-devops-final)

Navigate into the cloned repository and familiarize yourself with the application. In particular, identify its dependencies, startup command, and listening port.

Your deployment files must be committed and pushed to a GitHub repository that you have permission to modify. If you do not have write access to the provided repository, fork it and clone your fork instead.

## Part 2: Dockerfile

Create a file named `Dockerfile` in the root of your application repository.

Your Dockerfile must:

- Use an appropriate Node.js base image.
- Establish a working directory inside the container.
- Copy the necessary application files into the image.
- Install the application's dependencies.
- Document the port used by the application.
- Define the command necessary to start the application.

You should also create a `.dockerignore` file to prevent unnecessary files, such as `node_modules` and `.git`, from being copied into the image.

Before proceeding to Ansible, verify that your Dockerfile works on a machine with Docker installed.

Example build command:

```bash
docker build -t url-shortener .
```

Example run command:

```bash
docker run -d --name url-shortener -p SOMEPORT:SOMEPORT url-shortener
```

The application should be accessible on port `3000`. Stop and remove this manually created test container before using Ansible if you are testing on the same machine.

Once it is running, you should be able to navigate to `localhost:3000` in your browser and test the application.

## Part 3: Ansible Deployment

Create an Ansible playbook named `deploy.yml` and an inventory file named `inventory.ini`.

Using the Ansible boxes we created in class, your playbook should automatically perform these tasks:

### Task 1: Install Docker

- Install Docker and any dependencies necessary for deployment, including Git if it is not already installed.
- Ensure that the Docker service is running and enabled to start at boot.

### Task 2: Clone the Git Repository

- Clone your application repository onto the virtual machine.
- Ensure the repository includes your completed Dockerfile.
- Your playbook should be able to retrieve updated application code when executed again.

### Task 3: Build and Run the Application

- Build a Docker image using the Dockerfile from the cloned repository.
- Create and start a container using that image.
- Configure the appropriate port mapping so the application is accessible on port `3000` of the virtual machine.
- Configure any environment variables required by the application. For example, if shortened links need to be accessed externally, configure `BASE_URL` to match the address clients will use.
- Ensure that rerunning the playbook does not create duplicate containers or fail because a container already exists.
- Ensure updated application images can be deployed when the playbook is rerun.

You may use Ansible modules, including modules from the `community.docker` collection. Document any additional collections required to execute your playbook.

One such link discussed in class was: [GeerlingGuy Docker Ansible Galaxy](https://galaxy.ansible.com/ui/standalone/roles/geerlingguy/docker/documentation/).

### Running Your Playbook

From your Ansible control machine, execute:

```bash
ansible-playbook -i inventory.ini deploy.yml
```

Once the playbook has completed successfully, your application should be running on your Google Cloud virtual machine.

You should not need to SSH into the virtual machine to manually install Docker, clone the repository, build the image, or start the container. Those steps are the responsibility of Ansible.

## Part 4: Testing Your Deployment

You will verify your deployment from **inside your Google Cloud virtual machine** using `curl`. 

Connect to your virtual machine using SSH. You may use the SSH button in the Google Cloud console or your existing SSH configuration.

The following examples assume the application is published on port `3000` of the virtual machine. These requests use `localhost` because they are executed inside the VM, not on your personal computer or inside the Docker container.

**If you are curling localhost, MAKE SURE YOU ARE ACTUALLY ON THE MACHINE YOU DEPLOYED TO.**

### Test 1: Verify the Application Is Running

```bash
curl -i http://localhost:3000/
```

Expected result:

- An HTTP `200 OK` response.
- HTML containing the application's frontend.

### Test 2: Create a Shortened URL

```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

Example response body:

```json
{
  "originalUrl": "https://example.com/",
  "shortUrl": "http://localhost:3000/a3f291",
  "existing": false
}
```

Expected result: HTTP `201 Created` when submitting a URL that has not been shortened previously. Your generated identifier and base URL may differ from the example.

### Test 3: Verify Duplicate Prevention

Execute the same request again:

```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

Expected result:

- HTTP `200 OK`.
- The same shortened URL returned by the previous request.
- The `existing` property is `true`.

### Test 4: Verify Redirection

Using the identifier generated in Test 2, execute the following command. Replace `a3f291` with your actual identifier.

```bash
curl -i http://localhost:3000/a3f291
```

Expected response headers:

```http
HTTP/1.1 302 Found
Location: https://example.com/
```

The `Location` header identifies the website to which the application redirects users. You do not need to follow the redirect to verify it.

### Test 5: Verify Invalid Input Handling

```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"not-a-url"}'
```

Expected result: HTTP `400 Bad Request` and a JSON error message.

## Part 5: Documentation and Submission

Your repository must include the following files at a minimum:

```text
url-shortener/
├── public/
│   └── index.html
├── .dockerignore
├── .gitignore
├── Dockerfile
├── deploy.yml
├── inventory.ini
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

Your `README.md` must explain:

- How to build and run the Docker container.
- How to configure the Ansible inventory and any required collections.
- How to execute the Ansible playbook.
- How to verify the deployed application using `curl`.

**If you used a large language model (LLM), such as ChatGPT, Claude, or Gemini, explain how it was used, what assistance it provided, and how you verified the accuracy and functionality of its output. You are responsible for understanding and explaining all submitted code and configurations, regardless of how they were produced. I will take points off if you do not.**

Submit a link to your GitHub repository and evidence of a successful Ansible deployment and all five `curl` tests. Evidence may be terminal output or readable screenshots. Remove any sensitive information from submitted evidence.

## Final Exam Checklist

- [ ] The provided application has been cloned into a repository I can modify.
- [ ] My Dockerfile successfully builds an image.
- [ ] My Ansible playbook installs Docker automatically.
- [ ] My Ansible playbook clones or updates the application repository.
- [ ] My Ansible playbook builds the image and starts the container.
- [ ] I can execute my playbook again without creating duplicate containers or encountering container-name conflicts.
- [ ] All five `curl` tests have been successfully completed inside my Google Cloud VM.
- [ ] My README documents the deployment process.
- [ ] All required files have been committed and pushed to GitHub.
- [ ] No passwords, private keys, or tokens are included in my repository.

## Important Notes

A working application alone is not sufficient to complete this exam. The purpose of the exam is to demonstrate that you can automate the deployment of an existing application.

Your deployment should be reproducible. A fresh, compatible Linux virtual machine with working SSH access and appropriate privileges should be sufficient to execute your playbook.

The provided application stores shortened URLs in memory. Restarting or recreating the container may erase previously generated links. Persistent storage is not required for this exam.
