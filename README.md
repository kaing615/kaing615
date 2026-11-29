<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/banner-still.webp">
  <img src="./assets/banner.webp" width="100%" alt="Kai Nguyen's portfolio banner with a layered glass and titanium illustration">
</picture>

# Tam Nguyen Dinh (Kai Nguyen)

**Software Engineer Intern · Backend, Cloud & Automation**

I'm Kai, a software engineering intern based in Vietnam and a student at the University of Information Technology, VNU-HCM. My focus is on backend systems and the engineering around them, from designing an API and its data model to testing, deploying, and monitoring the service.

[Email](mailto:kainguyen615@gmail.com) · [LinkedIn](https://linkedin.com/in/tamnguyendinh615) · [Résumé](https://drive.google.com/file/d/17Cj2dKm41jipFlTdzOVABLKp6asRCjgx/view?usp=sharing)

[Projects](#selected-projects) · [Engineering approach](#engineering-approach) · [Toolkit](#technical-toolkit) · [Collaboration](#learning-and-collaboration)

## Selected projects

### MentorMe · Mentorship and scheduling platform

MentorMe lets people find mentors, book sessions across time zones, and exchange real-time messages. I led the team and contributed to the Express backend and delivery workflows.

- **Architecture** — A modular monolith keeps the domain logic in one API codebase. Two stateless API instances run behind Nginx, with Redis for shared state where needed and RabbitMQ for background work.
- **Data consistency** — Booking and payment flows use guarded state transitions and idempotency. A transactional outbox records events alongside changes to application state.
- **Release workflow** — GitHub Actions builds images tagged with the commit SHA. The deployment workflow checks readiness, runs smoke tests, and can restore the previous image if a check fails.
- **Verification** — The application and release automation have been verified locally. The repository documents the checks for validating a release on external infrastructure.

[Repository](https://github.com/kaing615/MentorMe) · [System design](https://github.com/kaing615/MentorMe/blob/main/docs/system-design/README.md) · [Verification evidence](https://github.com/kaing615/MentorMe/blob/main/docs/system-design/portfolio-evidence.md)

### AI Microservices on AWS EKS · Cloud and GitOps

A DevOps portfolio project that documents how to package and deliver an AI inference application on Kubernetes.

- **Service boundaries** — A Node.js API gateway routes traffic to authentication, prediction, and FastAPI inference services. Docker Compose provides a local development setup.
- **Infrastructure** — Terraform defines the AWS infrastructure, including the EKS cluster and its networking. Helm values configure workloads for each environment.
- **GitOps delivery** — GitHub Actions builds and scans images for ECR. The release updates the image reference in Helm values so Argo CD can reconcile the desired state with EKS.
- **Operations** — Prometheus and Grafana cover metrics, while Loki and Fluent Bit collect and aggregate logs.

[Repository](https://github.com/kaing615/AI-microservices-EKS-platform) · [GitOps workflow](https://github.com/kaing615/AI-microservices-EKS-platform#gitops-cicd-flow)

### UAV Link Quality and Routing · University research

A university research project I worked on with a teammate. We studied whether graph neural network predictions of wireless link quality could inform route selection in simulated UAV networks.

- **Simulation and training** — The pipeline turns ns-3 network snapshots into graph datasets for PyTorch Geometric models and baseline comparisons.
- **Evaluation** — The project measures link prediction and routing separately. It compares model performance on held-out simulation runs and uses routing replay to evaluate how predictions affect route selection.
- **Reproducibility** — DVC tracks the datasets and defines the pipeline from generation and validation through training and evaluation.

[Repository](https://github.com/kaing615/UAV-link-quality-routing-support) · [Experiment quick start](https://github.com/kaing615/UAV-link-quality-routing-support/blob/main/docs/quick_start.md)

## Engineering approach

**Make responsibilities explicit.** I start with the API contract, the data model, and the rules that must hold when requests are retried or arrive concurrently. I keep business rules close to the relevant module so they can be tested and changed with confidence.

**Make releases repeatable.** I use versioned configuration, automated checks, and images linked to a commit. In MentorMe, the release workflow checks readiness before routing traffic, runs smoke tests after the switch, and restores the previous image if verification fails.

```mermaid
flowchart LR
    A["Build and test"] --> B["Publish image"]
    B --> C["Deploy and check readiness"]
    C --> D["Run smoke tests"]
    D -->|Pass| E["Keep release"]
    D -->|Fail| F["Restore previous image"]
```

**Make failures diagnosable.** I use health endpoints, structured logs, request IDs, and metrics to understand what happened across a request. I document deployment and recovery procedures so the rest of the team can follow them.

## Technical toolkit

| Area | Tools and practices |
| --- | --- |
| Backend engineering | Node.js, TypeScript, Express, REST, OpenAPI, Socket.IO |
| Databases and messaging | PostgreSQL, MySQL, MongoDB, Redis, RabbitMQ |
| Containers and infrastructure | Docker, Docker Compose, Kubernetes, Helm, AWS, Terraform |
| CI/CD and GitOps | GitHub Actions, Jenkins, Argo CD, Git, image registries |
| Observability and testing | Prometheus, Grafana, structured logs, k6, integration and smoke tests |
| Automation and research | Linux, Bash, Python, FastAPI, PyTorch Geometric, DVC |

## Learning and collaboration

I'm deepening my work on TypeScript service design, especially API boundaries, background jobs, and data consistency. On the platform side, I'm practicing Kubernetes deployment, GitOps, and the observability needed to verify a rollout and diagnose a regression.

I'm open to backend and platform engineering projects, internship opportunities, and technical collaboration. [Email](mailto:kainguyen615@gmail.com) · [LinkedIn](https://linkedin.com/in/tamnguyendinh615) · [All repositories](https://github.com/kaing615?tab=repositories)

<details>
  <summary>Personal profiles</summary>

  [Facebook](https://facebook.com/dtam215) · [Instagram](https://instagram.com/dtam_.21)

</details>
