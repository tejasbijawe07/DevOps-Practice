## Kubernetes Architecture and Cluster Setup

- We have been building and shipping containers with Docker.
- But what happens when we need to run hundreds of containers across multiple servers?
- We need an orchestrator. Kubernetes journey — understand the architecture, set up a local cluster, and run your first kubectl commands.

---

### Task 1: Recall the Kubernetes Story
Before touching a terminal, write down:
- Why was Kubernetes created? What problem does it solve that Docker alone cannot?
- Who created Kubernetes and what was it inspired by?
- What does the name "Kubernetes" mean?


1. Why was Kubernetes created?
Docker makes it easy to build, package and run applications inside containers. However, when applications grow and hundreds of containers need to run across multiple servers, managing them manually becomes difficult.
