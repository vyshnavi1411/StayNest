# StayNest — Accommodation Discovery & Cloud Deployment

![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Amazon%20EKS-FF9900)

## Overview

StayNest is an Airbnb-inspired, server-rendered accommodation discovery platform where users can explore rental properties, publish listings, manage their own properties and interact through reviews. It combines a Node.js web application with a containerized AWS deployment workflow, demonstrating application development, infrastructure as code and automated delivery.

## Features

- Account registration, login and logout using Passport.js.
- Persistent user sessions backed by MongoDB.
- Property browsing and destination-based search.
- Listing creation, editing and deletion with ownership checks.
- Property image uploads and management using Cloudinary.
- Location geocoding and map visualization using Mapbox.
- Listing reviews and review deletion with author checks.
- Server-rendered EJS pages and flash notifications.
- Docker image packaging, Jenkins automation and Kubernetes deployment on Amazon EKS.

Date and guest inputs are present in the listing search route, but availability filtering is not implemented there. A complete reservation and payment workflow is not documented as an implemented feature.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Presentation | EJS, EJS Mate, HTML, CSS, JavaScript, Bootstrap |
| Application | Node.js, Express.js 5 |
| Data access | Mongoose |
| Database | MongoDB / MongoDB Atlas |
| Authentication | Passport.js, Passport Local, Passport Local Mongoose |
| Session management | Express Session, Connect Mongo |
| Image management | Multer, Cloudinary |
| Geolocation | Mapbox SDK |
| Source control | Git, GitHub |
| Containerization | Docker, Docker Buildx |
| Container registry | Docker Hub |
| CI/CD | Jenkins |
| Infrastructure as code | Terraform |
| Cloud orchestration | Amazon EKS, Kubernetes |
| Traffic routing | NGINX Ingress Controller |

## System Architecture

### Application architecture

StayNest uses a modular MVC-style monolith. Models represent persistent data, EJS templates render the user interface, and Express route modules contain request handling and business logic. There is no separate controllers directory in the repository root.

```mermaid
flowchart LR
    U[User browser] <-->|HTTP / HTML| A[Node.js / Express]
    A --> R[Express routes and middleware]
    R --> V[EJS templates]
    V --> A
    R --> M[Mongoose models]
    M <--> DB[(MongoDB Atlas)]
    A --> S[Passport and session management]
    S <--> DB
    R <-->|Image operations| C[Cloudinary]
    R <-->|Geocoding| G[Mapbox]
    U <-->|Map visualization| G
```

The browser sends requests to Express. Route modules process input, invoke authentication or ownership middleware where configured, access MongoDB through Mongoose and interact with external services as needed. Express renders EJS views or redirects the browser.

### Cloud deployment architecture

```mermaid
flowchart TD
    GH[GitHub repository] --> J[Jenkins pipeline]
    J --> B[Docker Buildx]
    B --> DH[Docker Hub]
    J --> T[Terraform]
    T --> E
    J -->|kubectl / deployment update| E
    J -->|Credentials| K[Kubernetes Secret]
    subgraph AWS[AWS cloud]
      subgraph E[Amazon EKS cluster]
        I[NGINX Ingress Controller] --> SV[Kubernetes Service]
        SV --> P[StayNest application pods]
        K --> P
      end
    end
    DH -->|Container image| P
    U[User browser] --> I
    P <--> DB[(MongoDB Atlas)]
    P <--> C[Cloudinary]
    P <--> M[Mapbox]
```

The diagram represents the deployment design, not a claim that an EKS cluster is currently running. Terraform provisions infrastructure; Jenkins configures access to EKS and applies the Kubernetes manifests. The ingress and service represent the intended application traffic path; exact manifest settings should be checked in the `kubernetes/` directory.

## Project Structure

```text
StayNest/
├── init/                   # Initialization resources
├── kubernetes/             # Kubernetes deployment configuration
├── models/
│   ├── listing.js          # Property model
│   ├── review.js           # Review model
│   └── user.js             # User model
├── public/                 # Static frontend assets
├── routes/
│   ├── listings.js         # Property operations and search
│   ├── review.js           # Review operations
│   ├── user.js             # Registration routes
│   └── login_route.js      # Login routes
├── terraform/              # AWS infrastructure configuration
├── views/                  # EJS templates
├── .dockerignore
├── .gitignore
├── Dockerfile
├── app.js                  # Express application entry point
├── cloudconfig.js          # Cloudinary storage configuration
├── jenkinsfile             # Declarative CI/CD pipeline
├── middleware.js           # Authentication and authorization helpers
├── package.json
├── package-lock.json
└── README.md
```

## Application Routes

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/` | Redirect to property listings |
| GET | `/listings` | Browse or filter properties by destination |
| GET | `/listings/new` | Display new listing form |
| POST | `/listings` | Create a listing |
| GET | `/listings/:id` | Display property details |
| GET | `/listings/:id/edit` | Display edit form |
| PUT | `/listings/:id` | Update an owned listing |
| DELETE | `/listings/:id` | Delete an owned listing |
| POST | `/listings/:id/reviews` | Create a review |
| DELETE | `/listings/:id/reviews/:reviewId` | Delete an authored review |
| — | `/signup` | Registration router |
| — | `/login` | Authentication router |
| GET | `/logout` | End the user session |

These are server-rendered web routes rather than a standalone JSON API. HTML forms can use `_method` to submit PUT and DELETE operations.

## Local Installation

### Prerequisites

- Node.js 22.14.0 (declared in `package.json`) and npm
- Git
- MongoDB connection string
- Cloudinary account and API credentials
- Mapbox access token

### 1. Clone the repository

```bash
git clone https://github.com/vyshnavi1411/StayNest.git
cd StayNest
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Configure environment variables

Create `.env` in the project root:

```dotenv
PORT=3000
MONGO_URL=your_mongodb_connection_string
SECRET=replace_with_a_long_random_session_secret
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
MAPBOX_TOKEN=your_mapbox_access_token
```

Use actual values locally. Never commit this file or publish secrets. Ensure MongoDB network access permits your application to connect.

### 4. Start the application

```bash
npm start
```

Open <http://localhost:3000> or <http://localhost:3000/listings>.

## Docker Deployment

Build and run the container:

```bash
docker build -t staynest:local .
docker run --rm --name staynest -p 3000:3000 --env-file .env staynest:local
```

The existing Dockerfile uses Node.js 20 Alpine, installs production dependencies with `npm ci`, exposes port 3000 and launches `app.js`. This differs from the Node.js 22.14.0 requirement declared in `package.json`; align the versions before production use. Verify `.dockerignore` excludes `.env` and other sensitive files before building.

## Jenkins CI/CD Pipeline

```mermaid
flowchart TD
    A[Source checkout] --> B[Set build-specific image tag]
    B --> C[Build and push linux/amd64 image to Docker Hub]
    C --> D[Terraform init]
    D --> E[Terraform validate]
    E --> F[Terraform plan]
    F --> G[Terraform apply]
    G --> H[Configure EKS kubeconfig]
    H --> I[Install NGINX Ingress Controller]
    I --> J[Create Kubernetes Secret]
    J --> K[Apply manifests and update image]
    K --> L[Wait for rollout and verify resources]
    L --> M{Manual destroy approval}
    M -->|Approved| N[Delete resources and destroy infrastructure]
```

Configure a Jenkins Pipeline job using the repository and script path `jenkinsfile` (lowercase). The agent needs Docker with Buildx, Terraform, AWS CLI, kubectl and AWS permissions for provisioning and deployment.

Current pipeline configuration:

| Setting | Value |
| --- | --- |
| AWS region | `us-east-1` |
| EKS cluster | `staynest-cluster-02` |
| Image repository | `vyshnavi1411/staynest` |
| Image tag | `build-${BUILD_NUMBER}` |
| Image platform | `linux/amd64` |
| Kubernetes deployment | `staynest` |
| Kubernetes secret | `staynest-secret` |

### Jenkins credentials

| Credential ID | Type | Purpose |
| --- | --- | --- |
| `dockerhub-creds` | Username/password | Registry login |
| `mongo-url` | Secret text | MongoDB connection |
| `mapbox-token` | Secret text | Mapbox access |
| `cloudinary-name` | Secret text | Cloudinary account |
| `cloudinary-key` | Secret text | Cloudinary API key |
| `cloudinary-secret` | Secret text | Cloudinary API secret |
| `session-secret` | Secret text | Session signing secret |

AWS credentials must also be available to the agent through an appropriate AWS identity or credential configuration.

The final pipeline stage prompts for approval before deleting Kubernetes resources and destroying Terraform-managed infrastructure. Do not approve it if you intend to keep the deployment running. Infrastructure provisioning and destruction can incur charges or interrupt service.

## Infrastructure as Code

Terraform configuration is maintained in `terraform/`. To inspect the infrastructure manually:

```bash
cd terraform
terraform init
terraform validate
terraform plan
```

After reviewing the plan and configuring AWS access, use `terraform apply` to provision resources. The Jenkins pipeline performs this automatically with auto-approval; a production workflow should require explicit review of infrastructure changes.

## Kubernetes Operations

Configure cluster access and inspect resources:

```bash
aws eks update-kubeconfig --region us-east-1 --name staynest-cluster-02
kubectl get nodes
kubectl get pods
kubectl get services
kubectl get ingress
kubectl rollout status deployment/staynest
kubectl logs deployment/staynest
```

The pipeline installs the ingress controller, creates the application secret, applies the manifests, updates the container image and verifies rollout status. Inspect the ingress address to determine the deployed endpoint.

## Security and Production Considerations

- Set a strong `SECRET` rather than relying on the application's fallback value.
- Use HTTPS and secure cookie settings in production.
- Enforce login middleware on review creation; the inspected route currently accesses the user without an explicit login guard.
- Validate listing and review input on the server.
- Restrict AWS permissions and external service credentials.
- Protect Terraform state and avoid storing secrets in Git or container images.
- Review the ingress controller lifecycle and use a maintained ingress or Gateway implementation for new deployments.
- Align the Node.js runtime versions and add automated tests and container scanning.

## Testing and Future Enhancements

The current `npm test` script is a placeholder, and the pipeline does not contain an automated test stage. Recommended next steps include:

- Unit, integration and end-to-end tests.
- Booking and availability management with date and guest filtering.
- Payment processing and reservation history.
- Improved search, filtering and administrative features.
- Health checks, application metrics, centralized logging and alerting.
- Reviewed infrastructure changes and a separate manual teardown workflow.

## Author

**Vaishnavi (Vyshnavi Kusukuntla)** — [GitHub profile](https://github.com/vyshnavi1411)

## Repository References

- [Application entry point](app.js)
- [Dependencies](package.json)
- [Listing routes](routes/listings.js)
- [Review routes](routes/review.js)
- [Cloudinary configuration](cloudconfig.js)
- [Dockerfile](Dockerfile)
- [Jenkins pipeline](jenkinsfile)
- [Terraform configuration](terraform/)
- [Kubernetes configuration](kubernetes/)

The architecture is documented from the repository's accessible source files. Nested Terraform and Kubernetes manifest contents and live deployment status have not been independently verified. Local builds and cloud deployment have not been executed as part of this documentation review.
