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


Feature	Docker alone	Kubernetes
Container creation	Yes	Uses container runtimes
Multi-server management	Not natively	Automated
Scaling	Manual	Manual or automatic
Self-healing	Basic restart policies	Automatic workload recovery
Load balancing	Requires additional setup	Built-in service mechanisms
Rolling updates	Requires additional tooling	Supported
Container scheduling	Manual host selection	Automated
