# Sniffer Learning Academy React App

A responsive React landing page for Sniffer Learning Academy. It introduces the academy and displays its available live and recorded course options.

## Features

- Academy welcome header and introductory message
- Course overview section
- Course categories for AI Engineering, DevOps, Java Spring Boot, and Udemy recordings
- Direct link to the Sniffer IT Learning website
- Responsive styling for desktop and mobile screens
- Dockerized production build served by Nginx
- Kubernetes deployment and LoadBalancer service configuration

## Courses Displayed

- AI Engineering
- DevOps with AWS
- Java Spring Boot with AWS
- Udemy Recorded Courses

## Technologies

- React 19
- React DOM
- Create React App / `react-scripts`
- Testing Library and Jest
- Nginx
- Docker
- Kubernetes

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm

### Install Dependencies

```bash
npm install
```

### Start the Development Server

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in a browser.

### Run Tests

```bash
npm test
```

To run tests once in CI mode:

```bash
npm test -- --watchAll=false
```

### Create a Production Build

```bash
npm run build
```

The production files are generated in the `build` directory.

## Docker

Build the application image:

```bash
docker build -t sniffer-react-app .
```

Run the container:

```bash
docker run --rm -p 8080:80 sniffer-react-app
```

Open [http://localhost:8080](http://localhost:8080).

The Docker build uses a Node.js build stage and an Nginx runtime stage.

## Kubernetes

Deploy the application and expose it through a LoadBalancer service:

```bash
kubectl apply -f react-app.yaml
```

Check the deployment and service:

```bash
kubectl get deployments
kubectl get services
```

The Kubernetes configuration creates two application replicas on port 80.

## Project Structure

```text
public/          Static public assets
src/
  App.js         Main academy landing page
  App.css        Academy page styles
  App.test.js    React component test
  index.js       React application entry point
  index.css      Global styles
Dockerfile       Multi-stage Docker build
react-app.yaml   Kubernetes deployment and service
package.json     npm dependencies and scripts
```

## External Website

Visit [Sniffer IT Learning](https://snifferitlearning.com).
