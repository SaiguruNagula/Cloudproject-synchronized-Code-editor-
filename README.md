# Collaborative Code Editor (Docker + AWS)

This project is a real-time collaborative code editor built with:
- **Frontend:** React + Vite + Monaco Editor + Tailwind CSS
- **Backend:** Node.js + Express + Socket.IO + Yjs collaboration
- **Deployment:** Docker containerized app, ready for cloud deployment

## Project Structure

- `Backend/`
  - `server.js` — Express server with Socket.IO and Yjs backend
  - `package.json` — backend dependencies and scripts
- `Frontend/`
  - React application using Monaco editor for collaborative editing
  - `package.json` — frontend dependencies and scripts
- `dockerfile` — multi-stage Docker build for frontend and backend

## What this app does

When deployed, users can open the editor in a browser and collaborate in real time using Yjs over Socket.IO. The backend serves the built frontend from `Backend/public` and also handles the live synchronization.

## Local setup

### Prerequisites

- Node.js installed
- Git installed
- Docker Desktop installed and running

### Run frontend and backend separately

1. Open terminal and run backend:
   ```powershell
   cd C:\Users\hp\OneDrive\Desktop\ComeBackCC\docker-aws\Backend
   npm install
   npm run dev
   ```
2. Open another terminal and run frontend:
   ```powershell
   cd C:\Users\hp\OneDrive\Desktop\ComeBackCC\docker-aws\Frontend
   npm install
   npm run dev
   ```
3. Open `http://localhost:5173` in your browser.

> Note: If you use this method, the frontend will connect to your backend with WebSocket support only if the backend is also available and the frontend is configured to use the same host.

### Run with Docker locally

1. Build the Docker image:
   ```powershell
   cd C:\Users\hp\OneDrive\Desktop\ComeBackCC\docker-aws
   docker build -t collaborative-editor:latest .
   ```
2. Start the container:
   ```powershell
   docker run -p 8000:3000 collaborative-editor:latest
   ```
3. Open `http://localhost:8000`

### If Docker fails

If you see an error like:
```
failed to connect to the docker API ... The system cannot find the file specified.
```
Then Docker Desktop is not running. Start Docker Desktop and wait until it reports "Docker is running" before using `docker run` again.

If you see a port bind error:
```
bind: Only one usage of each socket address ...
```
Use a different host port or stop the process using port `3000`:
```powershell
docker run -p 8000:3000 collaborative-editor:latest
```

## AWS deployment (Free Tier friendly)

### Option 1: Use AWS EC2 (recommended for free tier)

This is the easiest cloud deployment if you cannot or do not want to use ECR.

#### 1. Create an EC2 instance

- Open AWS Console
- Go to **EC2** → **Instances** → **Launch instances**
- Choose **Ubuntu Server 22.04 LTS** or similar
- Choose **t2.micro** (free tier eligible)
- Configure security group:
  - Allow **HTTP** (port 80) or custom port **3000**
  - Allow **SSH** (port 22)
- Launch and download the PEM key file

#### 2. Connect to EC2

From PowerShell:
```powershell
ssh -i C:\path\to\your-key.pem ubuntu@<your-ec2-public-ip>
```

#### 3. Install Docker on EC2

```bash
sudo apt update
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
```

#### 4. Copy the project or build on server

Option A: copy your code to EC2 and build there
```bash
sudo apt install -y git
git clone https://github.com/<your-username>/<your-repo>.git
cd docker-aws
docker build -t collaborative-editor:latest .
```

Option B: build locally, save image, copy it, and load it on EC2
```powershell
docker save -o collaborative-editor.tar collaborative-editor:latest
scp -i C:\path\to\your-key.pem collaborative-editor.tar ubuntu@<your-ec2-ip>:/home/ubuntu/
```
Then on EC2:
```bash
docker load -i collaborative-editor.tar
```

#### 5. Run the container on EC2

```bash
docker run -d -p 3000:3000 collaborative-editor:latest
```

#### 6. Open your app in browser

Visit:
```
http://<your-ec2-public-ip>:3000
```

### Option 2: Use AWS ECR + ECS

If you decide to use AWS managed container services, you can push the Docker image to ECR and deploy it with ECS. However, for a free-tier project, EC2 is usually easier.

## AWS credentials setup

If you need AWS CLI credentials, run:
```powershell
aws configure
```
Then enter:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (for example `us-east-1`)
- Default output format: `json`

## Important notes

- The backend server serves only built frontend files from `Backend/public`.
- If you run the backend directly without the built frontend, visiting the root may show `Cannot GET /`.
- The Dockerfile already builds the frontend and copies the static `dist` files into `Backend/public`.

## What to include when posting to GitHub

- `README.md` with project description and deployment steps
- `dockerfile` for container build
- `Backend/` and `Frontend/` folders
- Optionally add a screenshot or demo link in the README

## Summary

Use this repository for:
- local development with `npm run dev`
- Docker testing with `docker build` + `docker run`
- cloud deployment on AWS EC2 for your free-tier project

If you want, I can also add a `README.md` at the root to this repo and update the frontend `README.md` to point here.
