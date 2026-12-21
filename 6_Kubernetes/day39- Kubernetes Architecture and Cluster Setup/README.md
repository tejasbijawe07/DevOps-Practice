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


### 1. Why was Kubernetes created?
- Docker makes it easy to build, package and run applications inside containers. However, when applications grow and hundreds of containers need to run across multiple servers, managing them manually becomes difficult.
- Consider an e-commerce application running 100 containers across 10 servers.
  - What happens if a container crashes?
  - What happens if an entire server goes down?
  - How do we distribute traffic across multiple containers?
  - How do we scale containers when traffic increases?
  - How do we deploy a new application version without downtime?
- Kubernetes was created to solve these container management challenges through container orchestration.
- It automates the deployment, scaling, networking and management of containerized applications.

                           Docker Single host example
      ┌─────────────┐           ┌─────────────┐           ┌─────────────┐        
      │ Container 1 │           │ Container 2 │           │ Container 3 │    
      └─────────────┘           └─────────────┘           └─────────────┘
                                   Server 1


                            Kubernetes Control Plane
                                      |
                                      |
      ┌─────────────┐           ┌─────────────┐           ┌─────────────┐        
      │ Node 1      │           │ Node 2      │           │ Node 3      │    
      |  |C| |C|    |           |  |C|  |C|   |           |  |C|   |C|  |
      └─────────────┘           └─────────────┘           └─────────────┘
      C = Container running inside a Kubernetes pod.
	


| **Feature**                      | **Docker**                                              | **Kubernetes**                                                 |
| -------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------- |
| **Container creation**                 | Yes                                                    | Uses container runtimes                                                    |
| **Multi-server management**            | Not natively	                                               | Automated                                    |
| **Scaling**  | Manual                                                              | Manual or automatic                                                              |
| **Self-healing**                 | Basic restart policies                                              | Automatic workload recovery                           |
| **Load balancing** | Requires additional setup                                           | 	Built-in service mechanisms |
| **Rolling update**                     | Requires additional tooling  | 	Supported                           |

---

### When you investigate a pod in CrashLoopBackOff, analyse container logs, monitor deployments or check pod health in OpenShift, you are working with a platform built on Kubernetes.

### What is Kubernetes and why do we need it?
- Kubernetes is an open-source container orchestration platform originally developed by Google and inspired by its internal cluster management system, Borg.
- It automates the deployment, scaling and management of containerized applications across multiple servers. It provides features such as self-healing, load balancing, service discovery, automated scheduling and rolling updates, helping organizations run applications reliably at scale.
- Docker helps us build and run containers. Kubernetes helps us orchestrate and manage containerized workloads at scale.

---
