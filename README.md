### Youssef Zakaria

DevSecOps engineer in Cairo. I take an application, containerize it, deploy it, and then keep it running: Docker and Compose, Kubernetes, Terraform on AWS, PostgreSQL, Bash and Python.

Computer science graduate (2025), finishing NTI's 290-hour DevSecOps track in January 2027. Looking for a junior DevOps or platform role.

---

**What I have actually run**

- **A live Odoo 19 ERP on a hardened VPS** (freelance): Docker Compose, PostgreSQL behind a least-privilege role, backups on systemd timers, five-minute health checks with alerting, and Traefik as the only public entry point with HTTPS. Client work, no public repo.
- **A Traefik microservices platform on Kubernetes**: PostgreSQL and Redis on StatefulSets with a PVC per pod, horizontal pod autoscaling, and a daily `pg_dump` CronJob writing to a PersistentVolume.
- **Three-tier applications containerized end to end**: multi-stage builds, non-root containers, databases off the host network, startup gated on `pg_isready` instead of a retry loop.

**Selected work**

| Repository | What is in it |
|---|---|
| [microshop](https://github.com/youssefzekaa22/microshop) | Five Node services and a gateway on Kubernetes: JWT and rate limiting at the edge, an order saga that compensates when the write fails, idempotency keys, Redis Streams for domain events, HPAs from 2 to 6 pods, secrets injected from Vault, packaged as a Helm chart |
| [Traefik-Microservices-app](https://github.com/youssefzekaa22/Traefik-Microservices-app) | Three Flask services and an Nginx frontend behind Traefik, moved from Compose to Kubernetes: StatefulSets with a PVC each, HPAs from 2 to 10 pods, nightly `pg_dump` CronJob |
| [Job-Application-Tracker](https://github.com/youssefzekaa22/Job-Application-Tracker) | Flask and PostgreSQL app in Compose: multi-stage build, non-root user, health-check-gated startup, data in a named volume |
| [DevOps-guide](https://github.com/youssefzekaa22/DevOps-guide) | Zeeka Academy: 79 chapters of Arabic Linux, Git, networking and Kubernetes courses, self-hosted with Docker and deployed to Kubernetes through Deployment, Service and Ingress |
| [recipe--app](https://github.com/youssefzekaa22/recipe--app) | React, Node and PostgreSQL stack containerized from scratch: Vite build to nginx, Prisma, layer caching, and the failures that taught me each of those |
| [Toolkit_Bash-Data-Processing](https://github.com/youssefzekaa22/Toolkit_Bash-Data-Processing) | Bash toolkit for text and CSV work: strict mode, reusable functions, timestamped logging, dependency checks, interactive CLI |
| [Backup_script_project](https://github.com/youssefzekaa22/Backup_script_project) | Unattended Linux backup: timestamped archives, retention cleanup, log rotation, email alert on failure, run from cron |

**Tools I work with**

- **Containers and orchestration:** Docker, Docker Compose, Kubernetes, Helm, Traefik
- **Cloud and infrastructure:** AWS, Terraform, Linux, Nginx
- **Delivery and security:** Jenkins, ArgoCD, Git, GitHub, Snyk, OWASP ZAP
- **Data and scripting:** PostgreSQL, Redis, Bash, Python

**Elsewhere**

[Portfolio](https://youssefzekaa22.github.io/my-portfolio/) · [LinkedIn](https://www.linkedin.com/in/youssef-zakaria-8a8252276)
