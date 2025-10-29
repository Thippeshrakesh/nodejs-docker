# Node.js Docker Sample Application

## 🧩 Description
This is a simple Node.js HTTP server that runs inside a Docker container.

## 🐳 Steps to Build and Run

### 1. Build Docker Image
```bash
docker build -t nodejs-docker-sample .
```

### 2. Run Container
```bash
docker run -d -p 3000:3000 nodejs-docker-sample
```

### 3. Access App
Open your browser and go to:
```
http://localhost:3000
```

### Output
```
Hello, Dockerized Node.js Application!
```
