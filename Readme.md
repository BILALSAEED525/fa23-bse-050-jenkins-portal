# Assignment Submission Portal: Jenkins CI (FA23-BSE-050)

A web portal where students submit their name, registration number, assignment title and submission URL. Every push to GitHub is tested automatically by a Jenkins pipeline that runs on a separate Jenkins agent. The test report is archived in Jenkins and sent to a local report receiver.

## Project structure

```
.
├── Jenkinsfile                # Jenkins pipeline (7 stages)
├── agent/Dockerfile           # Jenkins agent image with Node.js 22
├── public/                    # Frontend (HTML, CSS, JS)
├── tests/portal.test.js       # Automated tests (Jest + Supertest)
├── app.js, server.js          # Express API; portal on port 3000
├── validate.js, storage.js    # Validation rules; saves data/submissions.json
├── make-report.js             # Builds test-report.json from the test results
└── receiver.js                # Local report receiver on port 5001
```

## Requirements

- Docker Desktop (Windows 11, WSL 2 backend)
- Node.js 22 and Git

## Run the application

```bash
npm install
npm start          # http://localhost:3000
npm test           # runs the 3 test cases
```

## Start the report receiver

Run it on your own computer, outside Docker, before any build:

```bash
node receiver.js   # listens on 0.0.0.0:5001, saves test-report.json
```

The agent sends reports to `http://host.docker.internal:5001/report`.

## Jenkins setup (Docker)

### 1. Network, volumes and controller

```bash
docker network create fa23-bse-050-jenkins-network
docker volume create fa23-bse-050-jenkins-home
docker volume create fa23-bse-050-agent-workspace
docker run -d --name fa23-bse-050-jenkins-controller --network fa23-bse-050-jenkins-network -p 8081:8080 --cpus=1.5 --memory=2g -v fa23-bse-050-jenkins-home:/var/jenkins_home --restart unless-stopped jenkins/jenkins:lts-jdk21
```

Open `http://localhost:8081`, unlock Jenkins with the password from
`docker exec fa23-bse-050-jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword`,
install the suggested plugins and create an admin user.

Then set **Manage Jenkins → Nodes → Built-In Node → Configure → Number of executors** to `0`.

### 2. Agent

Build the agent image:

```bash
docker build -t fa23-bse-050-agent-image ./agent
```

Create the node: **Manage Jenkins → Nodes → New Node**, name `fa23-bse-050-linux`, Permanent Agent, 1 executor, remote root `/home/jenkins/agent`, label `fa23-bse-050-linux`, launch method *Launch agent by connecting it to the controller*. Copy the secret from the node page and start the agent:

```bash
docker run -d --name fa23-bse-050-jenkins-agent --network fa23-bse-050-jenkins-network --cpus=1 --memory=1g -v fa23-bse-050-agent-workspace:/home/jenkins/agent -e JENKINS_URL=http://fa23-bse-050-jenkins-controller:8080 -e JENKINS_SECRET=<AGENT_SECRET> -e JENKINS_AGENT_NAME=fa23-bse-050-linux -e JENKINS_AGENT_WORKDIR=/home/jenkins/agent fa23-bse-050-agent-image
```

### 3. Pipeline job

**New Item** → `fa23-bse-050-assignment-pipeline` → Pipeline. Definition: *Pipeline script from SCM*, Git, this repository's URL, branch `*/main`, script path `Jenkinsfile`. Run **Build Now** once; after that, SCM polling (every 2 minutes) starts a build after each push.

## Pipeline stages

| Stage | What it does |
|---|---|
| Checkout | Checks out the pushed revision from GitHub |
| Environment Check | Prints the job name, build number and agent name |
| Install Dependencies | `npm ci` |
| Test | Runs the tests; a failed test marks the build FAILED |
| Generate Report | Builds `test-report.json` with the real test results |
| Archive Artifacts | Archives `test-report.json` and `jest-results.json` in Jenkins |
| Send Report | Posts the report to the local receiver, also after failed builds |

## Useful commands

```bash
docker ps                                   # both containers
docker stats                                # CPU and memory use
docker stop fa23-bse-050-jenkins-agent      # take the agent offline
docker start fa23-bse-050-jenkins-agent     # bring it back
docker exec fa23-bse-050-jenkins-agent ls /home/jenkins/agent/workspace/fa23-bse-050-assignment-pipeline
```

## Author

M. Bilal Saeed (FA23-BSE-050), CSC418 DevOps for Cloud Computing, COMSATS University Islamabad, Attock Campus
