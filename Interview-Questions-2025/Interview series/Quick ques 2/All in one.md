# Senior DevOps Production Troubleshooting – Interview Questions & Answers
## 4+ Years Experience | Linux | Docker | Kubernetes | AWS | Jenkins | Terraform

## Linux & Troubleshooting

### Q1. Your production server experiences high CPU utilization, but no single process shows excessive usage. How would you investigate?

If a production server experiences high CPU utilization but no single process shows excessive usage, I would investigate CPU utilization at the system level instead of focusing only on individual processes. First, I would use `top`, `htop`, `mpstat -P ALL 1`, and `vmstat 1` to understand CPU usage across all cores and distinguish between user CPU, system CPU, I/O wait, and idle time. I would check whether the workload is distributed across multiple processes or threads and investigate short-lived processes that may not appear consistently in `top`. I would use `pidstat -u 1` and `ps -eLf` to analyze per-process and per-thread CPU utilization. If system CPU is high, I would investigate kernel activity, excessive context switching, interrupts, or network packet processing using tools such as `sar`, `vmstat`, and `mpstat`. If I/O wait is high, I would check disk performance using `iostat -xz 1` and investigate storage bottlenecks. I would also review application logs, scheduled jobs, recent deployments, and system metrics. Once I identify the bottleneck, I would optimize the workload or address the infrastructure issue without unnecessarily restarting the production server.

### Q2. Your application is running, but users cannot access it. How would you troubleshoot without restarting the server?

If the application process is running but users cannot access it, I would troubleshoot the complete connectivity path without restarting the server. First, I would verify that the application is listening on the expected port using `ss -tulnp` and check whether it is bound to `127.0.0.1` or `0.0.0.0`. I would test the application locally using `curl -v http://localhost:<port>` and then test it using the server's private IP to isolate whether the issue is application-level or network-related. Next, I would check DNS resolution, firewall rules, security groups, NACLs, reverse proxy configuration, and load balancer health. I would inspect application logs, NGINX or Apache access and error logs, and system resource utilization using `top`, `free -m`, and `df -h`. I would also check whether connection limits, thread pools, or file descriptors are exhausted using `ulimit -n` and `lsof`. If the application is responding locally but not externally, I would focus on networking and routing rather than restarting the application. After fixing the root cause, I would validate the request flow from the client to the application.

## Docker & Kubernetes

### Q3. A Docker container is running, but the application is inaccessible externally. What would you check?

If a Docker container is running but the application is inaccessible externally, I would first verify the container status and application logs using `docker ps` and `docker logs <container-name>`. I would inspect whether the application is listening on the correct port inside the container using `docker exec -it <container-name> sh` and tools such as `ss -tulnp` or `curl`. I would check whether the application is bound to `127.0.0.1` instead of `0.0.0.0`, which can prevent access through Docker port forwarding. Next, I would verify port mapping using `docker port <container-name>` and confirm that the host port is mapped correctly to the container port. I would test connectivity from the Docker host using `curl` and inspect host firewall rules, EC2 security groups, and Docker bridge or custom network configuration. If the application is accessible locally but not externally, I would focus on host networking and security configuration. After resolving the issue, I would add container health checks and connectivity validation to the deployment process.

### Q4. Your Kubernetes pod is continuously restarting with CrashLoopBackOff. How would you find the root cause?

If a Kubernetes pod is continuously restarting with CrashLoopBackOff, I would first investigate the failure reason instead of immediately restarting or deleting the pod. I would use `kubectl get pods -n <namespace>` and `kubectl describe pod <pod-name> -n <namespace>` to inspect restart counts, events, exit codes, and probe failures. Then I would check the previous container logs using `kubectl logs <pod-name> -n <namespace> --previous` to identify application crashes or configuration errors. I would investigate common causes such as incorrect environment variables, missing ConfigMaps or Secrets, database connectivity issues, application exceptions, OOMKilled events, and failing liveness probes. I would also inspect CPU and memory limits, startup probe configuration, node resource pressure, and recent deployment changes. If the issue started after a new release, I would compare the new image and configuration with the previous stable version. Once I identify the root cause, I would correct the configuration or application issue and monitor the pod recovery. If necessary, I would perform a controlled rollback to restore service.

### Q5. Your application works in development but fails after deployment to Kubernetes. How would you troubleshoot?

If an application works in development but fails after deployment to Kubernetes, I would compare the development and Kubernetes environments to identify configuration or runtime differences. First, I would inspect pod status, events, and application logs using `kubectl describe pod` and `kubectl logs`. I would verify that the deployed image is the correct version and that the image architecture, runtime dependencies, and startup command are compatible with the Kubernetes environment. Next, I would check ConfigMaps, Secrets, environment variables, mounted volumes, service accounts, and resource requests and limits. I would investigate whether the application depends on localhost, hardcoded IP addresses, local filesystem paths, or environment-specific configuration that is not available inside the container. I would also check Kubernetes DNS, Service endpoints, NetworkPolicies, and connectivity to external dependencies such as RDS or Redis. For Java applications, I would inspect JVM memory settings and startup behavior under container resource limits. After identifying the difference, I would fix the deployment configuration, validate it in staging, and release it through a controlled rollout.

## AWS & Infrastructure

### Q6. Your EC2 instance suddenly becomes unreachable through SSH. How would you investigate?

If an EC2 instance suddenly becomes unreachable through SSH, I would first check the EC2 instance state and both system and instance status checks in the AWS console. I would verify that the instance still has the expected public or private IP address and that I am using the correct SSH username and private key. Next, I would inspect the security group to ensure that TCP port 22 is allowed from my authorized source IP and verify the subnet route table, Internet Gateway, NACLs, and any VPN or bastion connectivity. If the network configuration is correct, I would investigate operating system issues such as high CPU, memory exhaustion, disk full conditions, or a failed SSH daemon. I would use EC2 Serial Console, AWS Systems Manager Session Manager, or another approved recovery mechanism if normal SSH is unavailable. I would also check system logs and recent changes to identify the root cause. If the instance is suffering from infrastructure-level problems, I would follow a controlled AWS recovery procedure while considering instance-store data, attached volumes, and application availability. After recovery, I would validate SSH connectivity and improve monitoring or access configuration to prevent recurrence.

### Q7. Your application behind an AWS Load Balancer starts returning 502 errors. What would you check?

If an application behind an AWS Load Balancer starts returning HTTP 502 errors, I would first determine whether the error is generated by the load balancer or the backend application. For an ALB, I would inspect access logs and CloudWatch metrics such as `HTTPCode_ELB_5XX_Count`, `HTTPCode_Target_5XX_Count`, target response time, and target health. I would check whether the backend application is listening on the expected port and whether the ALB is forwarding traffic using the correct protocol and target group configuration. I would inspect security groups, health check settings, connection timeouts, and target registration. If the backend is running on EC2, I would check application logs, NGINX or Apache logs, resource utilization, and connection handling. If it is running on EKS, I would inspect pod readiness, Service endpoints, Ingress configuration, and ingress controller logs. I would also check whether the backend is closing connections unexpectedly or failing under load. After identifying the issue, I would restore healthy targets, correct the configuration, or roll back an unstable release and validate that the 502 error rate returns to normal.

## CI/CD & Terraform

### Q8. Your Jenkins pipeline was working yesterday, but today's deployment is failing. How would you debug it?

If my Jenkins pipeline was working yesterday but today's deployment is failing, I would first inspect the Jenkins console output and identify the exact stage where the failure occurred. I would compare the latest successful build with the failed build to identify changes in application code, dependencies, Jenkins plugins, agent configuration, environment variables, or infrastructure. I would verify Jenkins agent health, available disk space using `df -h`, memory utilization, Java and Maven versions, Git connectivity, and access to artifact repositories such as Artifactory or Docker Hub. If the pipeline fails during dependency resolution, I would investigate repository connectivity, dependency versions, and authentication. If it fails during Docker image building or deployment, I would check Docker daemon availability, image tags, registry credentials, Kubernetes access, and deployment logs. I would reproduce the failure in a controlled environment if necessary and fix the root cause rather than repeatedly rerunning the pipeline. After recovery, I would document the RCA and improve pipeline validation, dependency management, and monitoring.

### Q9. Two engineers execute Terraform apply simultaneously. What problems could occur, and how would you prevent them?

If two engineers execute Terraform apply simultaneously against the same infrastructure and state without proper locking, they may create conflicting resource changes, overwrite state updates, or leave Terraform state inconsistent with the actual AWS infrastructure. This can result in duplicate resources, unexpected modifications, failed deployments, or resource destruction during a later apply. To prevent this, I use a remote Terraform backend such as Amazon S3 with native state locking enabled through `use_lockfile = true`. This allows Terraform to acquire a lock before performing state-changing operations and prevents concurrent operations on the same state. I also enforce production deployments through CI/CD pipelines, use controlled IAM permissions, and establish a team workflow where infrastructure changes are reviewed and applied through approved pipelines. If state inconsistency occurs, I stop further Terraform operations, inspect the actual AWS resources and current state, and take a backup before attempting recovery. I verify whether any active lock or operation remains, then use controlled state recovery methods and run a fresh plan. I never force-unlock or manually modify state without understanding the impact because it can introduce additional infrastructure inconsistencies.

### Q10. A deployment succeeds, but the application becomes unhealthy in production. How would you implement rollback?

If a deployment succeeds but the application becomes unhealthy in production, I first confirm the impact using health checks, application logs, monitoring dashboards, latency, and error rates. I determine whether the issue is related to the new application version, configuration changes, infrastructure capacity, or a dependency. If the new release is responsible, I initiate a controlled rollback to the previous stable version. In Kubernetes, I can use `kubectl rollout undo deployment/<deployment-name> -n <namespace>` after verifying the previous ReplicaSet and image version. In Jenkins, I maintain versioned artifacts and container images so that the previous release can be redeployed reliably. If the application is behind an ALB, I may use blue-green deployment by shifting traffic back to the previous healthy target group or environment. Before rollback, I check database schema and data compatibility to ensure that the previous application version can safely operate with the current database. After rollback, I validate pod or instance health, target group status, application functionality, and error rates. Once the service is stable, I perform RCA and introduce stronger deployment validation, canary releases, automated health checks, and rollback triggers to prevent similar incidents.

---

## Production Troubleshooting Commands

| Technology | Commands |
|---|---|
| Linux CPU | `top`, `htop`, `mpstat -P ALL 1`, `pidstat -u 1` |
| Linux Memory | `free -m`, `vmstat 1`, `ps aux` |
| Linux Disk | `df -h`, `du -sh`, `iostat -xz 1` |
| Linux Network | `ss -tulnp`, `curl -v`, `nc -vz` |
| Docker | `docker ps`, `docker logs`, `docker exec`, `docker port` |
| Kubernetes | `kubectl get pods`, `kubectl describe pod`, `kubectl logs --previous` |
| Kubernetes Rollback | `kubectl rollout undo deployment/<name> -n <namespace>` |
| AWS Identity | `aws sts get-caller-identity` |
| EC2 Recovery | Status checks, SSM Session Manager, EC2 Serial Console |
| ALB Troubleshooting | Target Health, Access Logs, CloudWatch Metrics |
| Terraform | `terraform plan`, `terraform state list`, `terraform force-unlock` |
| Jenkins | Console Output, Build History, Agent Logs |

## Senior DevOps Production Troubleshooting Approach

In production, I follow a structured troubleshooting approach rather than restarting services immediately.

**Identify:** Understand the failure, affected users, and severity.

**Investigate:** Analyze logs, metrics, resource utilization, recent deployments, and configuration changes.

**Isolate:** Identify whether the issue is in the application, infrastructure, networking, security, or dependency layer.

**Recover:** Apply a controlled fix, rollback, or scaling strategy while minimizing downtime and protecting data.

**Validate:** Confirm service availability, health checks, latency, error rates, and end-to-end functionality.

**Prevent:** Document RCA, improve monitoring, automate checks, and implement preventive measures.

### Interview Closing Statement

"My approach to production troubleshooting is to identify the root cause before making changes. I focus on restoring service safely with minimal downtime, protecting production data, and validating the complete application flow after recovery. Once the incident is resolved, I document the RCA and implement preventive measures through automation, monitoring, and infrastructure improvements."



# Senior DevOps Engineer Interview Questions & Answers – Internal Working and Architecture

**Experience Level:** 4+ Years  
**Technologies:** AWS, Kubernetes, EKS, Docker, Terraform, Jenkins, GitHub Actions, Prometheus, Grafana, CI/CD, Linux

---

## 1. How does Kubernetes scheduler evaluate nodes before assigning a pod?

When a pod is created, the Kubernetes API Server stores its desired state in etcd, and the Scheduler identifies pods that do not have a node assigned. The Scheduler first performs filtering to identify nodes that satisfy the pod's requirements, such as available CPU and memory, node selectors, affinity and anti-affinity rules, taints and tolerations, topology constraints, and volume requirements. Nodes that do not satisfy these requirements are eliminated. The Scheduler then performs scoring on the remaining nodes using scheduling priorities and plugins to determine which node is the best fit. For example, it may consider resource balance, topology distribution, and affinity preferences. The Scheduler selects the highest-scoring node and communicates the binding through the API Server. The kubelet on the selected node then receives the pod assignment, pulls the required container images, and works with the container runtime to start the containers. If no node satisfies the scheduling requirements, the pod remains Pending, and I would troubleshoot it using `kubectl describe pod <pod-name> -n <namespace>` to check scheduling events and resource constraints.

## 2. What happens inside the Kubernetes API Server when you execute kubectl apply?

When I execute `kubectl apply -f deployment.yaml`, kubectl reads the manifest and sends an HTTP request to the Kubernetes API Server. The API Server authenticates the request, performs authorization using RBAC, and validates the submitted resource. The request then passes through admission control, where admission plugins or webhooks can validate or modify the object according to cluster policies. Kubernetes processes the desired configuration and compares it with the existing resource state. With server-side apply, field ownership is tracked through managed fields, allowing Kubernetes to identify which manager owns particular fields and detect conflicting changes. The API Server then persists the accepted object in etcd. Controllers continuously observe changes through the API Server and reconcile the actual state toward the desired state. For a Deployment, the Deployment Controller creates or updates a ReplicaSet, and the ReplicaSet Controller ensures the required number of pods exist. The Scheduler assigns nodes to unassigned pods, and kubelets on those nodes start the containers. Therefore, `kubectl apply` does not directly start containers; it submits the desired state, and Kubernetes controllers and node components work asynchronously to achieve it.

## 3. How does CoreDNS resolve service names inside a Kubernetes cluster?

CoreDNS provides DNS-based service discovery inside Kubernetes. When an application pod tries to access a service such as `user-service.default.svc.cluster.local`, the container's DNS configuration usually directs the query to the cluster DNS Service IP. The request reaches a CoreDNS pod, which uses its Kubernetes DNS plugin and watches service and endpoint information through the Kubernetes API. CoreDNS identifies the requested service name and returns the appropriate ClusterIP address for a normal ClusterIP Service. For a headless Service, DNS can return the IP addresses of individual endpoints instead. The application then connects to the resolved IP, and Kubernetes networking routes the traffic toward the destination pods. DNS results may be cached by CoreDNS, node-level DNS components, or the application itself, depending on configuration and TTLs. If service resolution fails, I would check the pod's DNS configuration, CoreDNS pod status and logs, the kube-dns Service and EndpointSlices, network policies, and DNS resolution from inside the affected pod. I would use `nslookup <service-name>.<namespace>.svc.cluster.local` or `dig` to isolate the issue.

## 4. How do readiness, liveness, and startup probes work internally?

Kubernetes probes are executed by the kubelet on the node where the pod is running. A readiness probe determines whether a container should receive normal Service traffic. If readiness fails, Kubernetes marks the pod as not Ready and removes it from the eligible Service endpoints, but it does not restart the container. A liveness probe determines whether the container is stuck or unhealthy enough to require a restart. If the liveness probe fails repeatedly beyond its configured failure threshold, the kubelet restarts the container according to its restart policy. A startup probe is useful for applications that take a long time to initialize because it gives the application a startup window before liveness and readiness checks are allowed to take effect. Once the startup probe succeeds, the other probes begin their normal evaluation. Probes can use HTTP requests, TCP connections, or exec commands. In production, I configure readiness to represent whether the application can safely handle traffic, liveness to detect unrecoverable conditions, and startup probes for slow initialization. I avoid using external dependencies in liveness checks because a temporary database outage could otherwise cause unnecessary application restarts.

## 5. How does HPA collect metrics and decide when to scale pods?

The Horizontal Pod Autoscaler periodically evaluates the metrics associated with a Kubernetes workload and compares the observed value with the configured target. For resource metrics such as CPU and memory, the Metrics Server provides data that HPA can use through the Kubernetes Metrics API. For custom or external metrics, the cluster may use adapters such as Prometheus Adapter to expose those metrics through the appropriate APIs. HPA calculates the desired replica count based on the relationship between the current metric and the target metric. For example, if average CPU utilization is significantly above the configured target, HPA increases the number of replicas, subject to its minimum and maximum replica limits. It then updates the target workload's scale subresource, and the Deployment or ReplicaSet Controller creates or removes pods to match the desired count. The Scheduler places new pods on suitable nodes, and kubelets start them. Scaling is not instantaneous because metrics collection, scheduling, image pulling, and application startup take time. I would configure appropriate resource requests, scaling behavior, stabilization windows, and minimum and maximum replicas. I would also monitor node capacity because HPA can create more pods than the cluster has resources to schedule, leaving some pods Pending until additional node capacity becomes available.

## 6. What happens behind the scenes when you execute docker run?

When I execute `docker run nginx`, the Docker CLI sends a request to the Docker Engine through its API. The Docker daemon checks whether the required image exists locally and pulls it from the registry if needed. It then creates a container from the image, prepares the writable container layer, configures networking, mounts volumes, and applies resource or security settings. The Docker Engine uses the container runtime stack, commonly involving containerd and an OCI runtime such as runc, to create and start the container process. The container receives isolated namespaces for resources such as processes and networking, along with cgroups for resource control. The image filesystem is assembled using layered storage, and the container's writable layer is added on top. If the command specifies port mapping, Docker configures the required network forwarding rules so traffic can reach the container. Finally, the configured process starts inside the container. A container is not a separate virtual machine with its own guest operating system kernel; it is an isolated process that shares the host kernel while using container isolation mechanisms. I would use `docker ps`, `docker inspect`, and `docker logs` to investigate its runtime configuration and behavior.

## 7. How does Docker build cache work, and what causes cache invalidation?

Docker build cache allows Docker to reuse the output of previous build steps when the current build inputs match the cached inputs. During a build, Docker evaluates each instruction and its relevant inputs, including the instruction itself, files copied into the build context, parent layers, and other instruction-specific dependencies. If a matching cached layer is available, Docker reuses it rather than executing the step again. Cache invalidation occurs when an instruction or relevant input changes. For example, modifying a source file copied by a `COPY` instruction can invalidate that instruction and subsequent dependent layers. Changing a base image, build argument, or command can also invalidate relevant cache entries. A common optimization is to copy dependency manifests first, install dependencies, and then copy application source code. This allows dependency installation to remain cached when only application source files change. I would also use `.dockerignore` to avoid sending unnecessary files into the build context, multi-stage builds to reduce final image size, and BuildKit caching where supported. These practices reduce build time, improve consistency, and avoid repeatedly downloading or compiling unchanged dependencies.

## 8. How does Terraform build and execute its dependency graph?

Terraform builds a dependency graph from the resources, data sources, modules, references, and explicit dependencies defined in the configuration. When one resource references an attribute of another resource, Terraform identifies that relationship and creates a dependency edge in the graph. For example, an EC2 instance referencing a subnet ID depends on the subnet being available before the instance can be created. Terraform also supports explicit dependencies through `depends_on` when an ordering requirement is not represented by an attribute reference. During planning, Terraform refreshes information about managed resources from the provider where applicable, compares configuration with state and observed infrastructure, and constructs a plan describing the required changes. During apply, Terraform traverses the dependency graph and executes operations whose dependencies are satisfied. Independent resources can be processed concurrently, subject to Terraform's parallelism setting and provider behavior. If a dependency fails, Terraform cannot safely continue operations that depend on it, though unrelated operations may already have completed. Terraform does not generally provide transactional rollback across cloud resources, so I review the plan carefully before applying it to production. I use `terraform graph` when I need to visualize dependencies and investigate unexpected ordering.

## 9. How does Terraform state locking prevent concurrent infrastructure changes?

Terraform state locking prevents multiple Terraform operations from modifying the same state simultaneously when the backend supports locking. In a team environment, I use a remote backend so that engineers and CI/CD pipelines work against shared state rather than independent local copies. When an operation such as apply begins, Terraform requests a lock from the backend. If another operation already holds the lock, the new operation waits or fails with a lock-related message instead of proceeding with conflicting state modifications. After the operation completes, Terraform releases the lock. With an S3 backend configured for native lock files, Terraform uses an S3 lock object to coordinate access to the state. For example, the backend can use `use_lockfile = true`, along with bucket configuration and state encryption. Locking is different from state versioning: locking prevents concurrent operations, while versioning helps recover previous state versions. If a lock remains after a crashed operation, I first verify that no active Terraform process is running and then use `terraform force-unlock <LOCK_ID>` only when I have confirmed that the lock is stale. I never force-unlock blindly because that can allow multiple operations to modify the same state.

## 10. What happens at each stage of a CI/CD pipeline, from source code commit to production deployment?

A CI/CD pipeline begins when a developer pushes code or opens a pull request, which triggers the configured webhook or polling mechanism. The pipeline checks out the source code and prepares the build environment. It then restores dependency caches, installs required packages, compiles the application, and runs automated tests. Static code analysis and security scans identify code quality issues, vulnerabilities, and policy violations. If the checks pass, the pipeline builds a versioned artifact or Docker image and publishes it to a repository such as Artifactory, Docker Hub, or Amazon ECR. The deployment stage then promotes that immutable artifact to the target environment, applies Kubernetes manifests or Helm charts, and updates the workload. Kubernetes performs the rollout by creating new pods and gradually replacing old ones according to the Deployment strategy. The pipeline waits for rollout status and can execute smoke tests or health checks before considering the release successful. For production, I would include approval gates, secrets management, artifact traceability, and rollback procedures. I would also monitor the application after deployment to verify that the new version is healthy from the user's perspective, rather than relying only on a successful pipeline status.

## 11. How do CI/CD tools manage parallel jobs, job dependencies, and execution order?

CI/CD tools represent pipeline execution as a collection of jobs or stages with dependency relationships. Jobs without dependencies can run in parallel when sufficient executor capacity is available, while jobs with dependencies wait until the required upstream jobs finish successfully. For example, unit tests, static analysis, and independent security checks may run simultaneously after source checkout. A Docker build may depend on successful compilation and testing, while deployment depends on the successful creation and publication of the artifact. Tools such as Jenkins use pipeline stages, parallel blocks, and agent allocation to control execution. GitHub Actions uses jobs, `needs`, matrix strategies, and runners to manage dependencies and parallel execution. A matrix strategy can execute the same job against multiple versions, regions, or configurations. The pipeline engine maintains job status, schedules eligible jobs, allocates runners or agents, and handles failures according to configured conditions. I would optimize pipelines by parallelizing independent tasks while preserving the required execution order for dependent tasks. I would also consider shared resource constraints, test environment contention, rate limits, and artifact dependencies because excessive parallelism can sometimes make a pipeline slower or less reliable.

## 12. How does an AWS Application Load Balancer distribute incoming requests?

An AWS Application Load Balancer operates at Layer 7 and distributes HTTP or HTTPS requests across registered targets such as EC2 instances, IP addresses, or containers. A client first resolves the ALB DNS name and establishes a connection to the load balancer. For HTTPS traffic, the ALB can terminate TLS using a configured certificate and then forward the request according to listener rules. The ALB evaluates rules such as host-based routing, path-based routing, HTTP headers, or query parameters and selects the appropriate target group. It then chooses a healthy registered target according to the load-balancing behavior and target group configuration. Health checks continuously evaluate whether targets are available to receive traffic, and unhealthy targets are removed from normal routing until they recover. The ALB can also support features such as redirects, fixed responses, weighted forwarding, and stickiness. In an AWS EKS environment, the AWS Load Balancer Controller can create and manage ALB resources from Kubernetes Ingress definitions. When troubleshooting, I would check listener rules, target group health, security groups, network connectivity, target response time, and application logs to determine whether failures originate at the load balancer or backend.

## 13. What happens behind the scenes when a user accesses a CloudFront distribution URL?

When a user accesses a CloudFront distribution URL, the browser first resolves the distribution's DNS name and connects to a CloudFront edge location, typically using HTTPS. CloudFront evaluates the request against the distribution configuration, including cache behavior, allowed methods, viewer protocol policy, and any associated functions or policies. It constructs a cache key based on configured elements such as the URL path, query strings, cookies, and headers. If a valid cached object exists at the edge, CloudFront returns it directly without contacting the origin. If the object is not cached or has expired, CloudFront forwards the request to the configured origin, such as an S3 bucket, ALB, or web server. The origin returns the response, and CloudFront may cache it according to cache policy and response headers before delivering it to the user. CloudFront can also use Origin Access Control to restrict access to private S3 content, and it integrates with AWS WAF for request filtering. If content changes but users still see the old version, I would check cache TTLs, cache key configuration, origin response headers, and whether a CloudFront invalidation or versioned asset URL is appropriate.

## 14. How does DNS resolution work from a browser request to the final IP address?

When a user enters a domain name into a browser, the browser first checks its own DNS cache and may also check operating-system caches. If the IP address is not cached, the operating system sends a query to its configured DNS resolver, usually through the local network or ISP. The recursive resolver checks its cache and, if necessary, performs DNS resolution by querying the root DNS servers, then the relevant top-level domain servers, and finally the authoritative DNS servers for the domain. The authoritative server returns the requested DNS record, such as an A record for IPv4 or an AAAA record for IPv6, or a CNAME pointing to another name that must be resolved. The recursive resolver returns the final answer to the client and caches it according to its TTL. The browser then uses the returned IP address to establish a TCP connection, or a QUIC connection for supported HTTP/3 traffic, and performs TLS negotiation for HTTPS before sending the HTTP request. In AWS, Route 53 can provide authoritative DNS and route users according to policies such as latency-based, weighted, failover, or geolocation routing. DNS troubleshooting includes checking record configuration, TTL, resolver caches, CNAME chains, and whether the resolved address points to the expected load balancer or endpoint.

## 15. What happens internally during Git merge, rebase, and conflict resolution?

Git merge combines the changes from two branches by identifying a common ancestor and performing a three-way merge between the ancestor, the current branch, and the incoming branch. If Git can combine the changes automatically, it creates a merge commit that records the combined history and the parent commits. Git rebase takes the commits from one branch and reapplies them on top of another base commit, creating new commit IDs because the commit history changes. Rebase produces a more linear history but should be used carefully on branches that other developers are already using. A conflict occurs when Git cannot automatically determine how to combine changes, such as when both branches modify overlapping lines or incompatible file structures. Git marks the conflicting sections in the working tree, and the developer must edit the file to choose or combine the intended changes. After resolving conflicts, I use `git add` to mark the files resolved and continue the merge or rebase. I then run tests and review the resulting diff before pushing. In a team environment, I prefer merging shared branches safely and rebasing personal feature branches when appropriate, while avoiding rewriting shared history without coordination.

## 16. How does Kubernetes detect node and pod failures and recover automatically?

Kubernetes uses several components and mechanisms to detect failures and recover workloads. The kubelet on each node monitors containers and reports node status and pod conditions to the API Server. The Node Controller observes node health and detects when a node stops reporting within configured time thresholds. If a node becomes unreachable, Kubernetes may mark it NotReady or Unknown and eventually initiate pod eviction or replacement behavior according to the applicable tolerations and timing settings. For container failures, the kubelet uses container restart policies and probe results to restart containers when required. If a pod managed by a Deployment or ReplicaSet is deleted or becomes unavailable, the workload controller observes that the actual number of healthy replicas is below the desired count and creates replacement pods. The Scheduler assigns replacement pods to suitable nodes, and kubelets start them. Services and EndpointSlices update to reflect eligible endpoints, so traffic is directed toward available pods. Kubernetes can also use node-level monitoring, PodDisruptionBudgets, and cluster autoscaling to improve resilience. However, Kubernetes cannot automatically repair every application failure, data corruption issue, or dependency outage. I would use monitoring, readiness checks, proper replica placement, resource requests, and recovery procedures to make the overall service resilient.

## 17. What happens internally during a Kubernetes rolling update and rollback?

During a rolling update, I update the image or another pod template field in a Kubernetes Deployment. The Deployment Controller detects that the desired pod template has changed and creates a new ReplicaSet for the new version. It then manages the rollout by increasing the new ReplicaSet's replicas and decreasing the old ReplicaSet's replicas according to settings such as `maxSurge` and `maxUnavailable`. New pods are scheduled onto nodes, containers start, and readiness probes determine whether they are eligible to receive traffic. Service endpoint updates gradually direct traffic toward healthy new pods while old pods are removed. If the new pods fail readiness or the rollout exceeds its progress deadline, the rollout may stall, and I investigate the events and logs. Kubernetes does not automatically roll back every failed deployment; a stalled rollout requires a decision and recovery action. If the previous ReplicaSet is still available and the change is compatible with application state, I can execute `kubectl rollout undo deployment/<deployment-name> -n <namespace>`. Kubernetes then restores the previous pod template and performs another rollout toward that version. I would verify application health and compatibility with database changes before rollback because reverting the container image alone may not reverse schema or data changes.

## 18. How do Prometheus, Grafana, and distributed tracing work together in observability?

Prometheus collects time-series metrics from monitored systems by scraping configured HTTP endpoints at regular intervals. These metrics can include request rate, error rate, response duration, CPU, memory, pod availability, and application-specific measurements. Prometheus stores the collected metrics and supports querying through PromQL, alert rules, and integrations with Alertmanager. Grafana connects to Prometheus and other data sources to visualize metrics, create dashboards, and display trends or alerts. Distributed tracing provides a different view by following an individual request as it travels through multiple services. A tracing system such as OpenTelemetry with Jaeger or Tempo can collect trace spans that show how much time each component spends processing a request. During a production issue, I might use Grafana to identify a rise in p95 latency, Prometheus to investigate service metrics, and distributed tracing to determine whether the delay comes from the API gateway, a backend microservice, a database query, or an external API. Logs provide additional context, especially when correlated with trace IDs. Metrics help identify when and where a problem is happening, logs explain events, and traces show the path and timing of an individual request. Together, they provide a stronger troubleshooting approach than relying on CPU and memory dashboards alone.

## 19. Your production application suddenly becomes unavailable. How would you troubleshoot it step by step?

I would first confirm the impact by checking application availability, error rates, and whether the issue affects all users or only a specific region, endpoint, or service. I would initiate the incident process and communicate the severity while investigating. Next, I would check the external entry point, such as Route 53 DNS, AWS ALB listener rules, target group health, and security groups, to verify that traffic is reaching the environment. In Kubernetes, I would check `kubectl get pods -n <namespace> -o wide`, `kubectl get svc,ingress -n <namespace>`, and `kubectl get events -n <namespace> --sort-by=.lastTimestamp` to identify pod failures, scheduling issues, endpoint problems, or recent configuration changes. I would inspect application and Ingress logs, recent deployments, configuration changes, resource usage, and dependency health. If the failure is related to a recent release, I would evaluate a rollback or traffic-routing mitigation. If it is infrastructure-related, I would check node health, network connectivity, DNS, storage, and AWS service status. My priority is to restore service safely using the fastest validated mitigation while collecting enough evidence to identify the root cause. Once service is restored, I would perform a root cause analysis, add missing monitoring or alerts, and improve deployment or recovery procedures to prevent recurrence.

## 20. What are the most common DevOps architecture and configuration mistakes that cause production failures?

Some common mistakes include deploying without proper readiness checks, using mutable image tags such as `latest`, configuring incorrect resource requests and limits, failing to plan capacity, and relying on a single replica or availability zone for critical workloads. Other major problems include misconfigured load balancer health checks, incorrect Ingress paths, DNS or network policy issues, overly aggressive liveness probes, and timeout settings that do not match application behavior. In CI/CD, building different artifacts for staging and production can introduce inconsistencies, while missing quality gates, security scans, or rollback validation can increase deployment risk. In Terraform, manual infrastructure changes, shared state without locking, incorrect dependency definitions, and destructive plans that are not reviewed can cause outages. Secrets committed to Git, excessive IAM permissions, unencrypted storage, and publicly exposed resources are common security mistakes. Observability gaps are another major problem because infrastructure can appear healthy while application latency or business transactions are failing. I would prevent these issues through infrastructure as code, immutable artifacts, automated testing, least-privilege IAM, multi-AZ design, resource planning, proper health checks, SLO-based monitoring, staged rollouts, peer-reviewed production changes, and tested rollback procedures. My approach is to design systems so that failures can be detected quickly, isolated safely, and recovered with minimal customer impact.

---

## Quick Interview Preparation Tip

When answering internal-working questions, explain the flow in this order:

**Request or trigger → Component processing → State or decision → Next component → Result → Troubleshooting approach**

This helps demonstrate both theoretical understanding and real-world operational experience.


# Senior DevOps Engineer – Real-Time Scenario-Based Interview Questions & Answers

**Experience:** 4+ Years  
**Focus:** AWS, Kubernetes, EKS, Terraform, CI/CD, Production Troubleshooting, SRE

---

## 1. A deployment succeeded, but traffic is still going to the old version. Explain exactly where you start debugging.

I would start by checking whether the new version was actually deployed and whether the Kubernetes Deployment is running the expected image. I would use `kubectl rollout status deployment/<deployment-name> -n <namespace>` and `kubectl describe deployment <deployment-name> -n <namespace>` to verify the rollout status, image version, replica count, and deployment events. Next, I would check the pods using `kubectl get pods -n <namespace> -o wide` and confirm that the new pods are running with the correct image using `kubectl describe pod <pod-name> -n <namespace>`. If the pods are updated but users still receive the old version, I would move to the Service and EndpointSlice level. I would verify whether the Service selector is matching the new pods and whether its endpoints contain the expected pod IPs using `kubectl get svc,endpoints,endpointslices -n <namespace>`. After that, I would check the Ingress or AWS ALB target groups to confirm that traffic is reaching the correct backend. I would also investigate whether an old ReplicaSet, weighted routing rule, CDN cache, or application-level cache is serving stale content. My approach is to trace the request from the load balancer to Ingress, Service, and finally the pod rather than assuming that a successful CI/CD pipeline means traffic has switched successfully.

## 2. A Kubernetes application is healthy according to kubectl get pods, but users report 504 errors. Walk me through your troubleshooting flow.

I would not assume that Running or Ready pods automatically mean the application is healthy from the user's perspective. A 504 generally indicates that a gateway or proxy did not receive a response from its upstream within the configured timeout. I would first check the load balancer and Ingress controller logs to identify where the timeout is happening. I would use `kubectl get ingress -n <namespace>`, `kubectl describe ingress <ingress-name> -n <namespace>`, and `kubectl logs -n <ingress-namespace> <ingress-controller-pod>` to inspect routing and upstream errors. Then I would verify the Service and its endpoints using `kubectl get svc,endpoints -n <namespace>` to make sure traffic is reaching the correct pods. I would test the application internally using `kubectl exec` or a temporary curl pod to bypass the external load balancer and identify whether the delay is inside the cluster or outside it. I would check application response time, thread pools, connection pools, database queries, Redis or Kafka dependencies, and network connectivity. I would also review CPU throttling, memory pressure, restarts, readiness probes, and resource limits because a pod can be Ready but still respond slowly. In AWS EKS, I would correlate ALB target response time, target health, and CloudWatch metrics with application logs and traces. Once I identify the bottleneck, I would fix the root cause, tune timeouts only if justified, and validate the response time from the user's perspective.

## 3. Your AWS bill spiked 3x overnight. No deployments happened. What’s your step-by-step response?

I would treat this as a cost incident and first identify which AWS service caused the increase rather than immediately changing infrastructure. I would open AWS Cost Explorer and compare the last 24 hours or the current billing period against the previous period, grouped by service, region, usage type, and linked account if applicable. I would check whether the increase is coming from EC2, EBS, NAT Gateway, data transfer, S3, CloudWatch, EKS, or another service. For example, if NAT Gateway costs increased, I would investigate traffic volume and cross-AZ data transfer. If EC2 costs increased, I would check for unexpected Auto Scaling activity, orphaned instances, or instances running in additional regions. If CloudWatch costs increased, I would inspect log ingestion, retention, and high-cardinality custom metrics. I would also check AWS CloudTrail and Auto Scaling activity history to identify unexpected resource creation or configuration changes, even if there was no application deployment. After identifying the source, I would determine whether it is legitimate production traffic, accidental resource creation, a scaling issue, or suspicious activity. I would take controlled action, such as stopping unnecessary non-production resources or correcting an abnormal scaling policy, without impacting critical workloads. Finally, I would configure AWS Budgets, Cost Anomaly Detection, and service-level alerts so that similar spikes are detected early.

## 4. CI/CD pipeline is taking 40+ minutes. Your CTO wants it under 10 without adding hardware. What will you optimize?

I would first break down the pipeline execution time stage by stage instead of optimizing everything blindly. I would identify how much time is spent in source checkout, dependency installation, compilation, unit testing, SonarQube analysis, Docker image building, vulnerability scanning, image pushing, and deployment. My first optimization would be to introduce dependency caching for Maven, npm, or other package managers so that dependencies are not downloaded on every build. I would also use Docker multi-stage builds and layer caching to avoid rebuilding unchanged layers. Independent activities such as unit tests, static code analysis, and security scanning can run in parallel where the quality gates allow it. I would avoid building the same Docker image multiple times for different environments; instead, I would build once, tag it with an immutable version, and promote the same artifact across environments. I would also review unnecessary checkout operations, oversized Docker contexts, redundant tests, and slow external repository connections. In Jenkins, I would use parallel stages and shared libraries to standardize the pipeline. In GitHub Actions, I would use caching and reusable workflows. My goal would be to remove repeated work, improve parallel execution, and reduce unnecessary network downloads without compromising security or testing quality. I would measure the pipeline after each change and compare the actual execution time against the original 40-minute baseline.

## 5. An SRE says infra is stable, dev team says the system is slow, and monitoring shows everything is GREEN. Who do you believe — and what do you check first?

I would not immediately believe one team over another because all three observations can be correct at the same time. Infrastructure metrics may be normal while the application is experiencing high latency due to inefficient queries, external dependencies, connection pool exhaustion, or slow application code. Similarly, monitoring can remain GREEN if the dashboards only track CPU, memory, and pod availability rather than user-facing performance. I would start by checking the actual user experience and service-level indicators, especially request latency, error rate, and traffic. I would compare p50, p95, and p99 response times against the service's SLO and look at distributed traces to identify which component is consuming the most time. I would correlate application logs, database query performance, connection pool utilization, thread pool saturation, and external API response times. In an EKS environment, I would also verify whether there is CPU throttling, network latency, DNS delay, or resource contention even when average CPU and memory appear normal. I would use Prometheus and Grafana for metrics, ELK for logs, and an APM or distributed tracing tool where available. My priority would be to identify the customer-facing bottleneck rather than relying only on infrastructure health indicators.

## 6. Terraform apply is failing due to drift, but the infra is currently live and critical. How do you fix it without causing downtime?

I would not run repeated `terraform apply` commands on critical production infrastructure because that could make the situation worse. First, I would preserve the current Terraform state and confirm that the remote backend and state locking are working correctly. I would run `terraform plan` to understand the exact drift and identify which resources have changed outside Terraform. I would compare the actual AWS configuration with the Terraform configuration and determine whether the change was intentional, accidental, or caused by an emergency manual modification. If the live configuration is correct and needs to be retained, I would update the Terraform code to match the actual infrastructure or use an import operation if a resource exists but is not tracked in the state. If the live infrastructure is incorrect, I would prepare a controlled change to restore the desired configuration. Before applying anything, I would review the plan carefully and check whether it proposes resource replacement or destructive actions. For critical resources, I would use lifecycle protections such as `prevent_destroy` where appropriate and apply changes in a controlled maintenance window if needed. I would also coordinate with the application and SRE teams, take appropriate backups, and validate the final plan with peer review. My objective is to reconcile Terraform state, code, and live infrastructure without replacing or modifying critical resources unexpectedly.

## 7. Your rollback script fails during a production outage. You have 5 minutes before SLA breach. Walk me through your decision.

My first priority would be restoring customer-facing service, not spending the entire five minutes debugging the rollback script. I would quickly identify the last known stable application version and check whether the current deployment is causing the outage. If the application is running on Kubernetes, I would check the rollout history using `kubectl rollout history deployment/<deployment-name> -n <namespace>` and, if the previous ReplicaSet is valid, execute `kubectl rollout undo deployment/<deployment-name> -n <namespace>`. I would then monitor the rollout using `kubectl rollout status` and verify pod readiness, Service endpoints, and application health. If the rollback is not suitable because the issue is related to database schema changes or incompatible configuration, I would avoid blindly reverting the application and instead use the safest available mitigation, such as disabling a problematic feature flag, reverting a configuration change, or routing traffic to a healthy version. I would communicate the incident status to the incident manager and relevant teams while the recovery is happening. Once service is restored, I would validate user-facing requests and monitor error rates. After the incident, I would investigate why the rollback script failed, test it in a staging environment, and introduce automated rollback validation and a documented manual recovery procedure.

## 8. A secret was accidentally committed to GitHub. It has already been cloned. What are your next exact steps?

I would treat the secret as compromised immediately because deleting the commit or making the repository private does not guarantee that the secret is no longer accessible. My first action would be to revoke or rotate the exposed credential at its source, such as AWS IAM, an API provider, or a database, and generate a new credential with the minimum required permissions. I would then update the application, CI/CD pipeline, and secret-management system with the new credential and verify that services are working correctly. If the exposed credential is an AWS access key, I would deactivate it, investigate its usage through CloudTrail, and check for suspicious activity or unauthorized resource creation. I would also review repository access, forks, pull requests, and audit logs to understand the possible exposure. After containment, I would remove the secret from the Git history using an approved history-rewriting tool if appropriate, coordinate with repository users to ensure they synchronize their clones, and understand that history rewriting does not replace credential rotation. I would scan the repository using tools such as Gitleaks or TruffleHog and enable GitHub secret scanning and push protection. Finally, I would move secrets into AWS Secrets Manager, HashiCorp Vault, or the CI/CD platform's secure credential store and enforce least-privilege access. The most important principle is to rotate first, investigate exposure, and then clean up Git history.

## 9. A Kubernetes cluster upgrade works in staging but corrupts CoreDNS in production. How do you approach patching and restoring service?

I would treat this as a critical cluster networking and DNS incident because CoreDNS is required for service discovery inside Kubernetes. First, I would check the CoreDNS deployment and pods using `kubectl get pods -n kube-system -l k8s-app=kube-dns` and inspect the logs using `kubectl logs -n kube-system deployment/coredns`. I would review the CoreDNS ConfigMap, deployment events, pod readiness, and recent cluster upgrade changes. I would also check whether the CoreDNS version is compatible with the Kubernetes version and whether any configuration or plugin changes were introduced during the upgrade. To understand the impact, I would run DNS resolution tests from a temporary pod using commands such as `nslookup kubernetes.default.svc.cluster.local` and `nslookup <service-name>.<namespace>.svc.cluster.local`. If CoreDNS pods are crashing or failing readiness, I would restore the last known good CoreDNS configuration or compatible deployment version using a controlled rollback, provided it is supported by the cluster version. I would also verify the kube-dns Service and its EndpointSlices to ensure that DNS requests can reach healthy CoreDNS pods. If necessary, I would scale CoreDNS replicas temporarily to handle load, but only after confirming the underlying issue. Once DNS resolution is restored, I would validate communication between services and monitor DNS latency and error rates. I would pause further production upgrades, compare staging and production configurations, and introduce a canary upgrade process with CoreDNS compatibility checks before future cluster upgrades.

## 10. Tell me a real scenario where YOU introduced a failure in infrastructure. What happened, what did you learn, and what changed after?

One situation I can discuss is from a production Kubernetes environment where I was troubleshooting an application configuration and routing issue. During the investigation, I focused on the API gateway configuration and initially assumed that the problem was related to the backend service. A configuration change affected the request routing path, and some API requests started failing even though the application pods were healthy. I quickly checked the Ingress, gateway logs, Service endpoints, and application responses to isolate the issue. Once I identified that the routing configuration was incorrect, I restored the previous working configuration and validated the affected API endpoints. I also communicated the impact and recovery status to the team. The main lesson I learned was that even a small configuration change can affect multiple microservices in a production environment. After that, I became more disciplined about reviewing configuration differences before applying them, validating changes in lower environments, taking backups of critical configuration, and keeping a clear rollback procedure ready. I also made sure that changes were monitored after deployment rather than considering a successful pipeline as proof that everything was working. That experience improved my approach to production changes, especially around change validation, impact analysis, and rollback readiness.

---


## 1. How do you design zero-downtime deployments for stateful applications on Kubernetes?

**Answer:**

In my experience, designing zero-downtime deployments for stateful applications requires careful planning because stateful applications maintain persistent data and cannot be treated like ordinary stateless microservices. First, I ensure that the application runs with multiple replicas wherever the architecture supports it and uses StatefulSets with PersistentVolumeClaims for persistent storage. I configure readiness and liveness probes so Kubernetes sends traffic only to healthy pods. I also use PodDisruptionBudgets (PDBs) to maintain minimum application availability during voluntary disruptions, along with rolling update strategies such as `maxUnavailable: 0` and controlled `maxSurge`. I configure graceful termination using preStop hooks and an appropriate terminationGracePeriodSeconds so that existing requests can finish before the pod terminates. For database schema changes, I follow backward-compatible migration strategies such as the expand-and-contract approach, where I first introduce compatible schema changes, deploy the updated application, migrate data if required, and remove old schema components only after confirming that the new version is stable. I also validate storage attachment, backup and recovery procedures, and application compatibility before deployment. In AWS EKS, I combine these Kubernetes configurations with Helm-based deployments and monitoring through Prometheus and Grafana to ensure application availability during releases.

**Important configurations:**

- StatefulSet for stateful workloads.
- PersistentVolumeClaims for persistent storage.
- Readiness and liveness probes.
- PodDisruptionBudget.
- RollingUpdate strategy.
- preStop hooks and graceful shutdown.
- Backward-compatible database migrations.
- Application health monitoring.

---

## 2. Terraform state is huge (200MB) and plan takes 12 minutes. How do you fix it?

**Answer:**

If my Terraform state file grows to 200MB and Terraform plan takes around 12 minutes, I would first investigate why the state has become so large and identify which resources and modules are contributing to it. A large state file can increase state refresh time, backend operations, locking duration and overall Terraform execution time. My first approach would be to review the current infrastructure architecture and split the state into smaller independent states based on logical boundaries such as networking, EKS, databases, security and application infrastructure. I would create separate Terraform root modules and remote state configurations using an S3 backend with DynamoDB-based locking where supported by the existing Terraform version and backend setup. I would also review module dependencies and avoid unnecessary cross-state dependencies. For resource migration, I would use Terraform state mv or the appropriate state migration workflow to move resources safely without destroying existing infrastructure. I would enable S3 versioning for state recovery, ensure state encryption, and restrict access through IAM policies. Additionally, I would use targeted resource operations only for exceptional troubleshooting situations rather than as a permanent optimization. Finally, I would investigate unnecessary data sources, excessive resource refresh operations and provider configurations. The goal is to reduce the amount of infrastructure Terraform processes during each plan while maintaining a clean and manageable infrastructure architecture.

**Important commands:**

```bash
terraform state list

terraform state show aws_instance.example

terraform state mv \
  aws_instance.example \
  module.compute.aws_instance.example

terraform plan

terraform state pull
```

**Best practices:**

- Split large states by infrastructure boundaries.
- Use reusable Terraform modules.
- Configure remote state in S3.
- Enable state versioning and encryption.
- Use least-privilege IAM permissions.
- Avoid unnecessary cross-state dependencies.
- Back up state before migration.

---

## 3. Pods are Running but users see 503 errors. Where do you debug?

**Answer:**

If Kubernetes pods are showing Running status but users are receiving HTTP 503 errors, I would not assume that the application is healthy just because the pods are running. Running only indicates that the containers have started; it does not guarantee that the application can serve requests. I would start troubleshooting from the external traffic entry point and move toward the application. First, I would check the AWS Application Load Balancer or NGINX Ingress Controller to verify target health, listener rules, target group configuration and backend connectivity. Next, I would inspect the Ingress resources and Kubernetes Service to verify that the service selectors match the pod labels and that the correct service port and targetPort are configured. I would check whether the service has healthy endpoints using `kubectl get endpoints` or EndpointSlices. If there are no endpoints, I would investigate readiness probes, selector mismatches or pod readiness issues. Then I would inspect pod logs, events and application metrics to identify exceptions, connection pool exhaustion, database connectivity problems or upstream service failures. I would also verify DNS resolution, network policies and security group connectivity where required. In my production EKS troubleshooting approach, I use CloudWatch, Prometheus, Grafana and centralized application logs to correlate the 503 response with application errors, latency and infrastructure metrics. Once the root cause is identified, I fix the configuration or application issue and validate the complete request flow from ALB to Ingress, Service and application pod.

**Important commands:**

```bash
kubectl get pods -n tcs-prod -o wide

kubectl get svc -n tcs-prod

kubectl get ingress -n tcs-prod

kubectl get endpoints -n tcs-prod

kubectl get endpointslices -n tcs-prod

kubectl describe pod <pod-name> -n tcs-prod

kubectl describe svc <service-name> -n tcs-prod

kubectl logs <pod-name> -n tcs-prod

kubectl get events -n tcs-prod --sort-by=.metadata.creationTimestamp

kubectl exec -it <pod-name> -n tcs-prod -- sh
```

**Troubleshooting flow:**

```text
User Request
     |
     v
AWS ALB / NGINX Ingress
     |
     v
Ingress Rules and Backend
     |
     v
Kubernetes Service
     |
     v
Endpoints / EndpointSlices
     |
     v
Readiness Probe
     |
     v
Application Pod
     |
     v
Database / Upstream Services
```

---

## 4. How do you manage secrets across 50+ services without exposing Vault access?

**Answer:**

When managing secrets across more than 50 microservices, I would avoid providing direct Vault credentials or administrative access to every application team or service. Instead, I would implement centralized secret management using HashiCorp Vault integrated with Kubernetes authentication. Each application would have its own Kubernetes ServiceAccount, and Vault would use Kubernetes authentication to verify the service identity and issue access according to its associated Vault policy. I would configure Vault policies so that each service can access only its required secrets instead of having access to all application credentials. For secret injection, I can use the Vault Agent Injector, which retrieves secrets from Vault and makes them available to application pods through mounted files or supported templates. Another option is the External Secrets Operator, which synchronizes secrets from an external secret manager into Kubernetes Secrets according to configured access policies. For AWS EKS environments, I can also integrate AWS Secrets Manager with IAM Roles for Service Accounts (IRSA) or EKS Pod Identity, allowing applications to retrieve only their authorized secrets. I would enable encryption, TLS communication, secret rotation, audit logging and access monitoring. This approach reduces hardcoded credentials in Git repositories, Docker images, Helm values and CI/CD pipelines while maintaining centralized control and auditability.

**Important components:**

- HashiCorp Vault.
- Kubernetes authentication.
- Vault Agent Injector.
- External Secrets Operator.
- Kubernetes ServiceAccounts.
- Vault policies and RBAC.
- AWS Secrets Manager.
- IRSA / EKS Pod Identity.
- Secret rotation and audit logging.

**Example Kubernetes ServiceAccount:**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payment-service
  namespace: tcs-prod
```

**Best practices:**

- Never hardcode secrets in Git.
- Never store credentials inside Docker images.
- Use service-specific Vault policies.
- Apply least-privilege access.
- Enable audit logging and secret rotation.
- Avoid exposing Vault root credentials to application teams.

---

## 5. How do you design GitOps for multiple teams with independent releases?

**Answer:**

For multiple development teams working on independent microservices, I would implement a GitOps-based deployment architecture using ArgoCD. The main objective is to separate application development, infrastructure configuration and deployment responsibilities while maintaining centralized visibility. I would maintain separate repositories or clearly separated directories for application source code, Helm charts and environment-specific Kubernetes manifests. Each team would manage its own application configuration and release changes through pull requests. Once the application pipeline successfully builds, tests and scans the Docker image, it pushes the image to a container registry such as Amazon ECR. The pipeline then updates the image tag in the corresponding GitOps repository. ArgoCD continuously monitors the repository and automatically synchronizes the desired Kubernetes state with the actual cluster state. For multiple teams, I would use ArgoCD ApplicationSets or the App-of-Apps pattern to manage multiple applications and environments efficiently. I would configure separate projects, namespaces, RBAC permissions and repository access so that one team cannot accidentally modify another team's applications. Infrastructure-level configurations such as networking, cluster policies and shared monitoring components would be maintained separately from application releases. I would also configure sync policies, health checks, deployment approvals and rollback procedures. This approach provides version-controlled deployments, auditability, consistent environments and independent release cycles without requiring teams to manually execute kubectl commands in production.

**GitOps architecture:**

```text
Developer
    |
    v
Application Git Repository
    |
    v
Jenkins / GitHub Actions
    |
    v
Build + Test + Security Scan
    |
    v
Docker Image
    |
    v
Amazon ECR
    |
    v
Update GitOps Repository
    |
    v
ArgoCD
    |
    v
Kubernetes EKS
    |
    v
Application Pods
```

**Important concepts:**

- ArgoCD App-of-Apps.
- ArgoCD ApplicationSets.
- Helm charts and Kustomize.
- Separate application and infrastructure repositories.
- Namespace-level isolation.
- RBAC and project-level permissions.
- Automated synchronization.
- Git-based rollback.

---

## 6. Image passed scans but got exploited. What did you miss?

**Answer:**

If a Docker image passes vulnerability scanning but the application is still exploited at runtime, I would investigate security gaps beyond image-level vulnerability scanning. Tools such as Trivy and other container scanners identify known vulnerabilities, exposed packages and certain configuration issues, but passing a scan does not guarantee that an application is completely secure. The attack could originate from a vulnerable application dependency, exposed API, leaked secret, insecure container configuration, excessive Kubernetes permissions or a runtime exploit. I would first inspect the application logs, container events and security alerts to understand how the exploitation occurred. Then I would review the Dockerfile and ensure that containers run as non-root users, use minimal base images, avoid unnecessary packages and do not contain credentials. At the Kubernetes level, I would enforce RBAC, Pod Security Standards, restricted security contexts, seccomp profiles, read-only root filesystems and restricted Linux capabilities. I would also scan dependencies and source code, sign container images, verify image provenance and use admission policies to prevent untrusted images from running. For runtime protection, I would consider tools such as Falco to detect suspicious system calls and unexpected container behavior. I would also rotate potentially exposed secrets, patch affected components and perform a root cause analysis. My approach is to implement defense in depth, covering build-time, deployment-time and runtime security rather than relying only on image scanning.

**Example secure container configuration:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
spec:
  containers:
    - name: app
      image: nginx:stable
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
        seccompProfile:
          type: RuntimeDefault
```

**Security practices:**

- Trivy image scanning.
- SAST and dependency scanning.
- Non-root containers.
- Read-only root filesystem.
- Kubernetes RBAC.
- Seccomp and Linux capabilities.
- Image signing and verification.
- Falco runtime monitoring.
- Secret rotation.
- Network policies.

---

## 7. How do you implement SLO-based alerting without alert fatigue?

**Answer:**

To implement SLO-based alerting, I would first understand the application's business requirements and define measurable Service Level Indicators (SLIs), such as availability, request success rate and response latency. Based on these indicators, I would establish Service Level Objectives (SLOs). For example, if an application has an availability SLO of 99.9% over a 30-day period, I would calculate the allowed error budget and monitor how quickly the application consumes it. Instead of triggering alerts for every minor CPU or memory fluctuation, I would configure alerts based on user-impacting symptoms such as increased HTTP 5xx errors, high latency and failed requests. I would use multi-window, multi-burn-rate alerting so that rapid error-budget consumption triggers immediate alerts, while slower degradation can be handled through less urgent notifications. Prometheus would collect application and infrastructure metrics, and Grafana would provide dashboards and alert visualization. Alertmanager could route notifications to the appropriate teams through email or supported incident-management integrations. I would also define alert severity levels, ownership and escalation policies. To reduce alert fatigue, I would eliminate duplicate alerts, configure meaningful thresholds, group related notifications and ensure that every critical alert has a documented action or runbook. This allows the team to focus on actual customer impact instead of reacting to every infrastructure metric.

**Example SLO:**

- Availability target: 99.9%.
- Measurement period: 30 days.
- Error budget: 0.1%.
- SLIs: Request success rate, availability and latency.
- Monitoring: Prometheus and Grafana.

**Prometheus alert example:**

```yaml
groups:
  - name: application-alerts
    rules:
      - alert: HighHTTP5xxRate
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: High HTTP 5xx error rate detected
          description: More than 5% of requests are failing.
```

---

## 8. CI builds 40 Docker images and takes 18 minutes. How do you optimize?

**Answer:**

If my CI/CD pipeline takes around 18 minutes to build 40 Docker images, I would first analyze the pipeline execution time to identify whether the bottleneck is dependency installation, Docker image building, testing, image scanning or pushing images to the registry. I would optimize the Dockerfiles by using multi-stage builds, smaller base images and properly ordered layers so that frequently changing application code does not invalidate dependency layers unnecessarily. I would enable Docker BuildKit and remote build caching so that unchanged layers can be reused across pipeline executions. I would also implement parallel builds for independent microservices instead of building all 40 images sequentially. Another important optimization is selective builds: when a developer changes only one microservice, the pipeline should identify the affected service and rebuild only its Docker image rather than rebuilding all 40 images. I would use path-based change detection in GitHub Actions or Jenkins to achieve this. I would also optimize dependency caching, use reusable pipeline stages and avoid repeatedly downloading the same dependencies. Once the images are built, I would push them to Amazon ECR using parallel execution where appropriate. Finally, I would monitor pipeline duration, cache hit rates and build resource utilization to measure the improvements. These optimizations reduce unnecessary build operations, improve developer productivity and make CI/CD pipelines more efficient.

**Docker BuildKit example:**

```bash
DOCKER_BUILDKIT=1 docker build \
  --cache-from=myapp:latest \
  --cache-to=type=inline \
  -t myapp:v2 .
```

**Dockerfile example:**

```dockerfile
# Build stage
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Runtime stage
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**Optimization techniques:**

- Docker BuildKit.
- Multi-stage Docker builds.
- Layer caching.
- Remote cache.
- Parallel builds.
- Selective microservice builds.
- Dependency caching.
- Smaller base images.
- Optimized CI/CD runners.

---

## 9. How do you upgrade a Kubernetes cluster with zero downtime?

**Answer:**

For a Kubernetes cluster upgrade with minimal or zero application downtime, I would follow a controlled rolling upgrade approach rather than upgrading all worker nodes simultaneously. First, I would review the Kubernetes version compatibility requirements, deprecated APIs, add-on compatibility and application dependencies. I would take necessary backups, including etcd backups for self-managed clusters and relevant persistent data backups, and verify the cluster's current health. In AWS EKS, I would upgrade the control plane first using the supported version upgrade sequence. After the control plane upgrade, I would upgrade compatible components such as VPC CNI, CoreDNS and kube-proxy. For worker nodes, I would use a rolling node replacement strategy. I would introduce new nodes with the required Kubernetes version, verify that they are Ready, and then cordon and drain the older nodes one by one. Before draining a node, I would ensure that workloads have sufficient replicas, readiness probes and appropriate PodDisruptionBudgets. I would also verify that sufficient cluster capacity is available so that pods can be rescheduled without resource pressure. After workloads move to the new nodes, I would monitor application availability, pod health, node status and service metrics through CloudWatch, Prometheus and Grafana. Once the new nodes and workloads are stable, I would terminate the old nodes.


# Senior DevOps Engineer Interview Questions & Answers (4+ Years Experience)

# 1. Load Balancing: What are the different types of load balancers available in AWS and Azure? Which load balancer would be appropriate for a Kubernetes cluster, and why?

### Answer:

Load balancing distributes incoming application traffic across multiple backend servers or application instances to improve availability, scalability, and performance.

### AWS Load Balancers

AWS provides the following load balancers through Elastic Load Balancing (ELB):

**1. Application Load Balancer (ALB)**
- Works at Layer 7 (Application Layer).
- Supports HTTP and HTTPS traffic.
- Supports host-based and path-based routing.
- Supports SSL/TLS termination.
- Commonly used for microservices and Kubernetes applications.

**2. Network Load Balancer (NLB)**
- Works primarily at Layer 4 (Transport Layer).
- Supports TCP, UDP and TLS listeners.
- Handles millions of requests with low latency.
- Supports static IP addresses.
- Suitable for high-performance and TCP-based applications.

**3. Gateway Load Balancer (GWLB)**
- Works at Layer 3.
- Used to deploy and scale virtual network appliances such as firewalls and intrusion detection systems.
- Supports transparent traffic inspection.

**4. Classic Load Balancer (CLB)**
- Legacy load balancer.
- Supports basic Layer 4 and Layer 7 load balancing.
- Generally, I would prefer ALB or NLB for new deployments.

### Azure Load Balancers

**1. Azure Application Gateway**
- Layer 7 load balancer.
- Supports HTTP/HTTPS routing.
- Provides path-based and host-based routing.
- Supports Web Application Firewall (WAF).
- Commonly used for web applications and ingress traffic.

**2. Azure Load Balancer**
- Layer 4 load balancer.
- Supports TCP and UDP.
- Available in public and internal configurations.
- Suitable for distributing traffic across virtual machines and backend pools.

**3. Azure Front Door**
- Global Layer 7 load balancing service.
- Provides global traffic routing, acceleration, and application delivery.
- Supports WAF and edge-based routing.

**4. Azure Traffic Manager**
- DNS-based global traffic distribution.
- Routes users based on priority, performance, geographic location, and other routing methods.

### Which Load Balancer Would You Use for Kubernetes?

For an AWS EKS cluster, I would generally use:

- **ALB:** When I need HTTP/HTTPS routing, host-based routing, path-based routing, and SSL termination.
- **NLB:** When I need Layer 4 load balancing, TCP/UDP traffic, static IPs, or high-performance network connectivity.

I would integrate ALB with Kubernetes using the AWS Load Balancer Controller.

For Azure AKS, I would use:
- Azure Application Gateway for Layer 7 ingress.
- Azure Load Balancer for Layer 4 services.
- Application Gateway for Containers or another supported ingress solution depending on the architecture.

### Real-Time Architecture

```text
              Internet
                  |
             Route 53
                  |
              AWS ALB
                  |
          Target Group
                  |
          Kubernetes Ingress
                  |
             K8s Service
                  |
          -----------------
          |       |       |
         Pod     Pod     Pod
```

**My approach:** I choose ALB when the application requires HTTP routing and NLB when the application needs Layer 4 connectivity. The selection depends on application traffic, performance, security, and networking requirements.

---

# 2. Kubernetes Networking: EKS Pods are failing due to IP address exhaustion. How would you troubleshoot and resolve a similar issue in OpenShift?

### Answer:

IP address exhaustion occurs when the Kubernetes networking layer cannot allocate additional IP addresses to new Pods.

In AWS EKS, this commonly happens because the AWS VPC CNI plugin allocates VPC IP addresses to Pods.

In OpenShift, the issue depends on the configured network provider, such as OVN-Kubernetes.

### Troubleshooting in OpenShift

**Step 1: Check Pod status**

```bash
oc get pods -A
```

Check whether Pods are stuck in Pending or ContainerCreating.

**Step 2: Describe the affected Pod**

```bash
oc describe pod <pod-name> -n <namespace>
```

Check events for errors related to:
- FailedCreatePodSandBox
- Failed to allocate IP address
- Network plugin failures
- CNI errors

**Step 3: Check node status**

```bash
oc get nodes -o wide
```

Check whether nodes are Ready and whether the problem affects specific nodes.

**Step 4: Check cluster network configuration**

```bash
oc get network.config.openshift.io cluster -o yaml
```

Review:
- Network type.
- Cluster network CIDR.
- Host prefix.
- Pod network configuration.

**Step 5: Check node and network health**

```bash
oc describe node <node-name>
```

Check node conditions, capacity, allocatable resources, and events.

For OVN-Kubernetes:

```bash
oc get pods -n openshift-ovn-kubernetes
```

```bash
oc logs -n openshift-ovn-kubernetes <ovn-pod-name>
```

Also inspect relevant node networking and OVN components.

### Resolution

Depending on the root cause, I would:

1. Verify whether the Pod CIDR has sufficient address capacity.
2. Check the configured cluster network CIDR and host prefix.
3. Check whether individual nodes have exhausted their Pod IP allocation.
4. Review node density and Pod scheduling distribution.
5. Scale the cluster by adding worker nodes if supported by the existing network configuration.
6. Review network provider configuration and supported IP allocation limits.
7. Plan a cluster network expansion or migration if the existing CIDR is insufficient.

**Important:** OpenShift network CIDR changes are not always possible in-place. I would verify the OpenShift version, network provider, and supported migration procedure before changing production networking.

### AWS EKS Comparison

In EKS, I would additionally investigate:

```bash
kubectl describe node <node-name>
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
```

Check the AWS VPC CNI:

```bash
kubectl get pods -n kube-system -l k8s-app=aws-node
```

I would also evaluate:
- ENI limits of the EC2 instance type.
- Available subnet IP addresses.
- VPC CNI configuration.
- Prefix delegation.
- `maxPods` configuration.

**My approach:** I first identify whether IP exhaustion is happening at the cluster CIDR, node-level allocation, or underlying network provider level. Then I apply the appropriate network expansion or node scaling solution.

---

# 3. Application Modernization: Suppose an application is currently running on a virtual machine and needs to be migrated to a cloud-based container platform. Which container platform would you recommend, and why?

### Answer:

First, I would assess the existing application before selecting a container platform.

I would evaluate:
- Application architecture.
- Programming language and runtime.
- Dependencies.
- Database connectivity.
- Storage requirements.
- Network requirements.
- Security requirements.
- Scaling requirements.
- Existing cloud infrastructure.

### Recommended Platform

For a customer already using AWS, I would generally recommend Amazon EKS.

EKS provides:
- Managed Kubernetes control plane.
- Container orchestration.
- Automatic workload scaling using HPA.
- Integration with AWS IAM.
- Integration with ALB and NLB.
- Integration with CloudWatch.
- Support for Helm and GitOps.
- High availability across Availability Zones.

For organizations requiring enterprise Kubernetes with hybrid or multi-cloud capabilities, I would also consider Red Hat OpenShift.

### Migration Approach

**Step 1: Application Assessment**

Understand the existing VM-based application and identify dependencies.

**Step 2: Containerization**

Create a Dockerfile.

Example:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

For production, I would use a trusted, pinned and scanned base image, a non-root user, and a minimal runtime image.

**Step 3: Build and Push Image**

```bash
docker build -t myapp:v1 .
```

```bash
docker tag myapp:v1 \
123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp:v1
```

```bash
docker push \
123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp:v1
```

**Step 4: Deploy to Kubernetes**

Create Kubernetes Deployment and Service manifests.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myapp:v1
          ports:
            - containerPort: 8080
```

**Step 5: Configure Production Requirements**

- Configure ConfigMaps and Secrets.
- Configure readiness and liveness probes.
- Configure resource requests and limits.
- Configure HPA.
- Configure Ingress and TLS.
- Configure persistent storage if required.
- Integrate monitoring and logging.

**Step 6: Testing and Traffic Migration**

Deploy the application in a lower environment, perform functional and performance testing, and gradually migrate traffic.

**My approach:** I would prefer EKS for an AWS-native environment because of its integration with AWS services, scalability, managed control plane, and Kubernetes ecosystem. However, the final decision depends on business requirements and existing infrastructure.

---

# 4. Increasing the Number of Pods per Node: Suppose a customer requests an increase in the maximum number of Pods per node from 110 to 500. How would you approach this requirement?

### Answer:

I would not directly change the maximum Pod count from 110 to 500 without evaluating the infrastructure and networking limitations.

The maximum number of Pods per node depends on:
- Kubernetes configuration.
- Kubelet `maxPods`.
- CNI plugin limitations.
- Available IP addresses.
- EC2 instance type.
- CPU and memory capacity.
- Network bandwidth.
- Node operating system and configuration.

### Step 1: Understand the Existing Configuration

```bash
kubectl get nodes
```

```bash
kubectl describe node <node-name>
```

Check:

```text
Capacity:
  pods: 110

Allocatable:
  pods: 110
```

Also inspect the kubelet configuration and node bootstrap configuration.

### Step 2: Check the EC2 Instance Type

In EKS, the AWS VPC CNI uses ENIs and IP addresses to provide Pod networking.

The number of Pods supported depends on the EC2 instance's networking capabilities.

For traditional secondary-IP allocation, the commonly used theoretical calculation is:

```text
Maximum Pods = (Number of ENIs × (IPs per ENI - 1)) + 2
```

This is an AWS VPC CNI sizing formula for applicable instance types and configurations, not a universal Kubernetes formula.

For example, if an instance supports:
- 4 ENIs.
- 15 IPv4 addresses per ENI.

Then:

```text
Maximum Pods = (4 × (15 - 1)) + 2

             = 58 Pods
```

Actual limits depend on the instance type and CNI configuration.

### Step 3: Evaluate Prefix Delegation

AWS VPC CNI supports prefix delegation for supported instance types and networking configurations.

Instead of allocating individual secondary IP addresses, the CNI can allocate IPv4 prefixes to ENIs.

Example:

```bash
kubectl set env daemonset aws-node \
-n kube-system ENABLE_PREFIX_DELEGATION=true
```

However, enabling prefix delegation alone does not guarantee support for 500 Pods.

I would verify:
- Instance type ENI and prefix limits.
- Subnet availability.
- Contiguous `/28` IPv4 blocks.
- CNI warm IP and prefix settings.
- Node bootstrap `maxPods`.
- Kubernetes and EKS supported limits.

### Step 4: Check Subnet IP Availability

```bash
aws ec2 describe-subnets \
--subnet-ids subnet-xxxxxxxx
```

Check the `AvailableIpAddressCount` field.

I would also check for fragmented subnet address space because prefix delegation requires suitable contiguous address blocks.

### Step 5: Evaluate Node Resources

If a node runs 500 Pods, it must have sufficient CPU, memory, disk, and network capacity.

For example:

```bash
kubectl top nodes
kubectl top pods -A
```

Also review:
- Pod CPU and memory requests.
- Pod limits.
- DaemonSet resource consumption.
- Kubelet performance.
- DNS and networking overhead.
- Application workload characteristics.

### Step 6: Update Node Configuration

If the instance type, CNI, subnet capacity, and Kubernetes version support the requirement, I would update the appropriate node bootstrap or managed node group configuration.

In EKS, the kubelet maximum Pod setting must be aligned with the actual CNI and infrastructure limits.

I would use a new launch template or node group configuration, validate it in a non-production environment, and roll out new nodes gradually.

### Important Consideration

Setting:

```text
--max-pods=500
```

does not create 500 available Pod IP addresses.

Kubelet capacity and CNI networking capacity must be compatible.

Also, EKS and Kubernetes have version- and configuration-dependent supported limits. I would verify the exact supported Pod density before committing to 500 Pods per node.

**My approach:** I would first perform a capacity assessment, validate CNI and instance networking limits, verify subnet IP capacity, and then test the configuration on a separate node group before implementing it in production.

---

# 5. Pod Failure Due to Storage Issues: How would you troubleshoot and resolve the problem?

### Answer:

Storage-related Pod failures commonly happen because of:
- PVC stuck in Pending.
- PV unavailable.
- StorageClass misconfiguration.
- EBS volume attachment failure.
- Insufficient disk space.
- Read-only filesystem.
- Volume mount errors.
- Filesystem corruption.
- Incorrect access mode.

### Step 1: Check Pod Status

```bash
kubectl get pods -n <namespace>
```

Check for:

```text
Pending
ContainerCreating
CrashLoopBackOff
```

### Step 2: Describe the Pod

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Check events such as:

```text
FailedMount
FailedAttachVolume
MountVolume.SetUp failed
Multi-Attach error
```

### Step 3: Check PVC

```bash
kubectl get pvc -n <namespace>
```

If the PVC is Pending:

```bash
kubectl describe pvc <pvc-name> -n <namespace>
```

Check:
- StorageClass.
- Requested capacity.
- Access mode.
- Provisioner.
- Volume binding mode.
- Events.

### Step 4: Check PV and StorageClass

```bash
kubectl get pv
kubectl get storageclass
```

```bash
kubectl describe pv <pv-name>
```

Check whether the volume is correctly provisioned and bound.

### Step 5: Check Node Disk Usage

If the issue is related to node storage:

```bash
df -h
```

```bash
df -i
```

```bash
du -sh /var/lib/containerd/*
```

Check:
- Disk capacity.
- Inode availability.
- Container runtime storage.
- Kubelet directories.
- Application logs.

### Step 6: Resolve Based on Root Cause

**Scenario 1: PVC Pending**

Verify the StorageClass, provisioner, and cloud storage permissions.

**Scenario 2: Volume Attachment Failure**

Check CSI driver health, volume attachment objects, node state, and cloud provider attachment limits.

For AWS EBS:

```bash
kubectl get pods -n kube-system | grep ebs
```

**Scenario 3: Disk Full**

Identify large files and unnecessary logs.

Clean up only safe, unused data. Configure log rotation and increase storage capacity if necessary.

**Scenario 4: PVC Expansion**

If the StorageClass supports volume expansion:

```bash
kubectl edit pvc <pvc-name> -n <namespace>
```

Update the requested storage size.

For example:

```yaml
spec:
  resources:
    requests:
      storage: 50Gi
```

Verify filesystem expansion and CSI driver support.

**Important:** I would never manually delete a production PV or PVC without checking its reclaim policy, backup status, and application data requirements.

**My approach:** I start with Pod events, PVC, PV, and StorageClass, then inspect CSI drivers and underlying storage infrastructure. I resolve the actual storage issue without risking persistent application data.

---

# 6. Cordon vs. Drain: What is the difference between the cordon and drain commands in Kubernetes? When would you use each?

### Answer:

Both commands are used for node maintenance, but they perform different operations.

### Cordon

Cordon marks a node as unschedulable.

It prevents new Pods from being scheduled on that node, but existing Pods continue running.

Command:

```bash
kubectl cordon <node-name>
```

Verify:

```bash
kubectl get nodes
```

The node status becomes:

```text
Ready,SchedulingDisabled
```

**Use cases:**
- Preparing a node for maintenance.
- Preventing new workloads from being scheduled.
- Investigating a node issue.
- Before upgrading a node.

### Drain

Drain safely evicts eligible Pods from a node so that the node can be maintained.

Command:

```bash
kubectl drain <node-name> \
--ignore-daemonsets
```

For workloads using emptyDir:

```bash
kubectl drain <node-name> \
--ignore-daemonsets \
--delete-emptydir-data
```

Drain respects PodDisruptionBudgets when performing eviction.

It may be blocked by:
- PodDisruptionBudgets.
- Pods not managed by controllers.
- Local storage restrictions.
- DaemonSets.
- Other eviction constraints.

### Difference

| Feature | Cordon | Drain |
|---|---|---|
| Stops new Pod scheduling | Yes | Yes |
| Evicts existing Pods | No | Yes |
| Used for maintenance | Yes | Yes |
| Respects PDB | Not applicable | Yes |
| Node becomes unschedulable | Yes | Yes |

### Real-Time Production Scenario

Suppose I need to upgrade a Kubernetes worker node.

First:

```bash
kubectl cordon worker-node-01
```

Then:

```bash
kubectl drain worker-node-01 \
--ignore-daemonsets
```

Perform maintenance or upgrade the node.

After maintenance:

```bash
kubectl uncordon worker-node-01
```

**My approach:** I use cordon when I only want to stop new workloads from reaching a node. I use drain when I need to safely move existing workloads before maintenance.

---

# 7. Blue-Green vs. Canary Deployment: What is the difference? Which approach would you prefer, and why?

### Answer:

Both Blue-Green and Canary are deployment strategies used to release new application versions while minimizing production risk.

### Blue-Green Deployment

In Blue-Green deployment, we maintain two identical environments.

- Blue represents the current production version.
- Green represents the new application version.

Example:

```text
             Users
               |
          Load Balancer
               |
         --------------
         |            |
      Blue           Green
      v1.0           v2.0
      Active         Standby
```

Initially, users access Blue.

We deploy and test the new version in Green. After successful validation, we switch traffic to Green.

If any issue occurs, we switch traffic back to Blue.

**Advantages:**
- Fast rollback.
- Minimal downtime.
- Easy validation before traffic switching.
- Clear separation between versions.

**Disadvantages:**
- Requires additional infrastructure capacity.
- Database compatibility can complicate rollback.
- Both environments must be maintained.

### Canary Deployment

In Canary deployment, we release the new version to a small percentage of users first.

Example:

```text
               Users
                 |
            Load Balancer
                 |
         ------------------
         |                |
       90%               10%
         |                |
       v1.0              v2.0
```

Initially, 90% of traffic goes to the old version and 10% to the new version.

If metrics are healthy, we gradually increase traffic.

For example:

```text
10% → 25% → 50% → 75% → 100%
```

We monitor:
- Error rates.
- Response time.
- CPU and memory.
- Application logs.
- Bus


# AWS DevOps Engineer – Scenario-Based Interview Questions & Answers
### Experience: 4 Years | AWS | DevOps | Cloud Infrastructure | CI/CD | Kubernetes

---

## 1. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐚 𝐬𝐜𝐚𝐥𝐚𝐛𝐥𝐞 𝐂𝐈/𝐂𝐃 𝐩𝐢𝐩𝐞𝐥𝐢𝐧𝐞 𝐟𝐨𝐫 𝐦𝐢𝐜𝐫𝐨𝐬𝐞𝐫𝐯𝐢𝐜𝐞𝐬?

**Answer:**

With around 4 years of DevOps experience, I would design a CI/CD pipeline that supports independent builds and deployments for multiple microservices.

I would use Jenkins or GitHub Actions for pipeline automation. Whenever developers push code to Git, a webhook triggers the pipeline.

My approach would be:

1. **Source Code Management:** Maintain application code in GitHub with separate branches for development and production.
2. **Parallel Builds:** Build independent microservices in parallel to reduce overall pipeline execution time.
3. **Code Quality:** Integrate SonarQube for static code analysis and identify code-quality issues.
4. **Testing:** Execute unit tests and integration tests before creating Docker images.
5. **Docker Build:** Build container images using Docker and tag them with application versions or build IDs.
6. **Image Scanning:** Use Trivy to scan images for vulnerabilities.
7. **Artifact Storage:** Push approved images to Amazon ECR.
8. **Deployment:** Deploy services to Amazon EKS using Helm charts or Kubernetes manifests.
9. **Rollback:** Implement rollback mechanisms using Helm rollback or previous stable image versions.

I would also implement caching, incremental builds and reusable pipeline stages to improve performance.

**Real-world example:** In a microservices environment, if one service changes, I would trigger its build and deployment independently instead of rebuilding the entire application.

---

## 2. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐥𝐨𝐠 𝐚𝐠𝐠𝐫𝐞𝐠𝐚𝐭𝐢𝐨𝐧 𝐚𝐧𝐝 𝐦𝐨𝐧𝐢𝐭𝐨𝐫𝐢𝐧𝐠?

**Answer:**

I would implement centralized logging and monitoring so that we can troubleshoot application and infrastructure issues from a single location.

For monitoring, I would use Prometheus and Grafana, along with AWS CloudWatch. For centralized logging, I would use the ELK Stack or Loki.

My approach would be:

1. **Log Collection:** Collect application and container logs from different Kubernetes pods and EC2 instances.
2. **Centralized Logging:** Use Fluent Bit or Filebeat to forward logs to Elasticsearch or Loki.
3. **Log Analysis:** Use Kibana or Grafana to search, filter and analyze application logs.
4. **Metrics Collection:** Use Prometheus to collect CPU, memory, network and application metrics.
5. **Visualization:** Create Grafana dashboards to monitor infrastructure and application health.
6. **Alerting:** Configure alerts for high CPU utilization, memory consumption, application failures and service downtime.
7. **Troubleshooting:** Correlate logs, metrics and traces to identify the root cause of production issues.

I would also use structured JSON logging with timestamps, service names and request IDs to make troubleshooting easier.

**Real-world example:** If an application becomes slow, I would first check Grafana for resource utilization, then analyze application logs to identify errors or bottlenecks.

---

## 3. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐚𝐮𝐭𝐨-𝐬𝐜𝐚𝐥𝐢𝐧𝐠 𝐢𝐧 𝐊𝐮𝐛𝐞𝐫𝐧𝐞𝐭𝐞𝐬?

**Answer:**

I would implement Kubernetes auto-scaling at both the pod level and infrastructure level to handle changing application traffic.

I would use Horizontal Pod Autoscaler and Cluster Autoscaler in an Amazon EKS environment.

My approach would be:

1. **Resource Requests and Limits:** Define CPU and memory requests and limits for every application container.
2. **HPA:** Configure Horizontal Pod Autoscaler to automatically increase or decrease pod replicas based on CPU and memory utilization.
3. **Custom Metrics:** For advanced workloads, use custom metrics such as request rate or queue length through an appropriate metrics adapter.
4. **Cluster Autoscaler:** Configure Cluster Autoscaler to add or remove worker nodes based on pending pod requirements and available resources.
5. **Load Balancing:** Use Kubernetes Services and AWS Load Balancer Controller to distribute application traffic.
6. **Scaling Limits:** Define minimum and maximum replica counts to prevent unnecessary resource consumption.
7. **Testing:** Perform load testing to validate scaling behavior and tune thresholds.

I would also configure readiness and liveness probes to ensure that only healthy pods receive traffic.

**Real-world example:** If application traffic increases and CPU utilization crosses the configured threshold, HPA increases the number of pods. If the existing worker nodes cannot accommodate them, Cluster Autoscaler adds additional nodes.

---

## 4. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐬𝐞𝐜𝐮𝐫𝐞 𝐬𝐞𝐜𝐫𝐞𝐭𝐬 𝐦𝐚𝐧𝐚𝐠𝐞𝐦𝐞𝐧𝐭?

**Answer:**

I would follow a centralized secrets-management approach to protect sensitive information such as database passwords, API keys, access tokens and application credentials.

I would primarily use AWS Secrets Manager or AWS Systems Manager Parameter Store.

My approach would be:

1. **Centralized Storage:** Store sensitive credentials in AWS Secrets Manager instead of application code or configuration files.
2. **IAM Permissions:** Use IAM roles and policies to provide access only to authorized applications and users.
3. **Runtime Injection:** Retrieve secrets at runtime rather than hardcoding them during the Docker image build process.
4. **Kubernetes Integration:** Integrate AWS Secrets Manager with EKS using the Secrets Store CSI Driver or External Secrets Operator.
5. **Encryption:** Use AWS KMS to encrypt secrets at rest.
6. **Rotation:** Enable automatic rotation for supported credentials and define a rotation strategy for other secrets.
7. **Auditing:** Use AWS CloudTrail to track access to sensitive resources.

I would also ensure that secrets are never exposed in Git repositories, Docker images, Jenkins console logs or application logs.

**Real-world example:** If an application running on EKS needs database credentials, I would allow it to retrieve the required secret through an authorized IAM role instead of storing the password directly in the deployment YAML file.

---

## 5. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐳𝐞𝐫𝐨-𝐝𝐨𝐰𝐧𝐭𝐢𝐦𝐞 𝐝𝐞𝐩𝐥𝐨𝐲𝐦𝐞𝐧𝐭𝐬?

**Answer:**

I would design deployments so that the existing application continues serving user requests while the new application version is being deployed.

In Kubernetes, I would primarily use rolling updates, but for critical applications, I would consider blue-green or canary deployments.

My approach would be:

1. **Rolling Updates:** Configure Kubernetes Deployments with appropriate `maxSurge` and `maxUnavailable` settings to gradually replace old pods.
2. **Readiness Probes:** Configure readiness probes to ensure that new pods receive traffic only after becoming healthy.
3. **Liveness Probes:** Use liveness probes to detect and restart unhealthy containers.
4. **Pod Disruption Budget:** Configure PDBs to maintain minimum application availability during voluntary disruptions.
5. **Blue-Green Deployment:** Maintain separate environments for old and new versions and switch traffic after validating the new version.
6. **Canary Deployment:** Release the new version to a small percentage of users before gradually increasing traffic.
7. **Rollback:** If errors or performance issues occur, immediately roll back to the previous stable version.

I would also monitor application health, error rates and response times throughout the deployment.

**Real-world example:** During an EKS deployment, Kubernetes gradually starts new pods and terminates old ones only after the new pods become ready. If the new version fails health checks, I can roll back to the previous deployment using Helm or Kubernetes rollout history.

---

## 6. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐫𝐞𝐮𝐬𝐚𝐛𝐥𝐞 𝐓𝐞𝐫𝐫𝐚𝐟𝐨𝐫𝐦 𝐢𝐧𝐟𝐫𝐚𝐬𝐭𝐫𝐮𝐜𝐭𝐮𝐫𝐞?

**Answer:**

I would use Terraform modules to create reusable and maintainable infrastructure components across multiple environments.

Instead of writing the same infrastructure code repeatedly, I would create separate modules for resources such as VPC, EC2, EKS, IAM, S3 and security groups.

My approach would be:

1. **Modular Structure:** Create reusable Terraform modules for individual AWS components.
2. **Environment Separation:** Maintain separate configurations and state files for Dev, UAT and Production environments.
3. **Remote Backend:** Store Terraform state in an S3 bucket.
4. **State Locking:** Use native S3 lock files with a supported Terraform version to prevent concurrent state modifications.
5. **Variables:** Use variables and environment-specific `.tfvars` files to manage configuration.
6. **Version Control:** Maintain Terraform code in GitHub and follow pull-request-based reviews.
7. **CI/CD Integration:** Integrate Terraform with Jenkins to automate `terraform fmt`, `validate`, `plan` and controlled `apply` operations.
8. **Drift Detection:** Run regular Terraform plans to identify differences between actual infrastructure and the Terraform configuration.

I would also avoid hardcoding credentials and use IAM roles for secure access to AWS.

**Real-world example:** If I need to create similar VPC infrastructure in Dev, UAT and Production, I can reuse the same VPC module with different CIDR ranges and environment-specific variables.

---

## 7. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐡𝐚𝐧𝐝𝐥𝐞 𝐩𝐫𝐨𝐝𝐮𝐜𝐭𝐢𝐨𝐧 𝐟𝐚𝐢𝐥𝐮𝐫𝐞𝐬 𝐚𝐮𝐭𝐨𝐦𝐚𝐭𝐢𝐜𝐚𝐥𝐥𝐲?

**Answer:**

I would implement automated health checks, monitoring, alerting and recovery mechanisms to minimize production downtime.

My approach would be:

1. **Health Monitoring:** Monitor application and infrastructure health using CloudWatch, Prometheus and Grafana.
2. **Automated Alerts:** Configure alerts for application failures, high resource utilization, pod crashes and service unavailability.
3. **Self-Healing:** Use Kubernetes liveness probes and Deployment controllers to restart unhealthy containers and maintain the desired number of replicas.
4. **Restart Policies:** Configure appropriate container restart policies to recover from application crashes.
5. **Automatic Rollback:** Integrate deployment validation with CI/CD pipelines and trigger rollback when defined health checks fail.
6. **High Availability:** Deploy applications across multiple availability zones to reduce infrastructure failure impact.
7. **Incident Analysis:** Collect logs, metrics and events to identify the root cause of failures.
8. **Prevention:** Document the incident, identify the underlying issue and implement preventive measures.

I would not rely only on automatic restarts because repeated failures may indicate an underlying application or infrastructure problem.

**Real-world example:** If an application pod crashes repeatedly, Kubernetes can restart the container. I would then check pod events, application logs and resource utilization to identify whether the issue is caused by memory limits, configuration errors or application defects.

---

## 8. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐚𝐫𝐭𝐢𝐟𝐚𝐜𝐭 𝐦𝐚𝐧𝐚𝐠𝐞𝐦𝐞𝐧𝐭?

**Answer:**

I would implement centralized artifact management to store, version, secure and distribute application build artifacts across different environments.

Depending on the application, I would use Amazon ECR for Docker images and Nexus Repository or JFrog Artifactory for application packages such as JAR and WAR files.

My approach would be:

1. **Artifact Creation:** Build application packages using Maven or Gradle as part of the CI pipeline.
2. **Versioning:** Assign unique version numbers or build IDs to every artifact.
3. **Repository Management:** Store Docker images in Amazon ECR and application packages in Nexus or Artifactory.
4. **Security Scanning:** Scan Docker images using Trivy before pushing approved images into production repositories.
5. **Access Control:** Configure repository permissions to ensure that only authorized users and pipelines can publish or download artifacts.
6. **Retention Policies:** Configure cleanup policies to remove outdated and unused artifacts.
7. **Deployment Traceability:** Maintain a connection between Git commits, build IDs, artifact versions and deployments.

I would prefer immutable version tags rather than relying on the `latest` tag for production deployments.

**Real-world example:** When a new application version is built, Jenkins creates a Docker image with a unique build tag, pushes it to Amazon ECR and deploys that exact image version to EKS. This makes it easier to identify and roll back to a previous release.

---

## 9. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐚𝐮𝐭𝐡𝐞𝐧𝐭𝐢𝐜𝐚𝐭𝐢𝐨𝐧 & 𝐚𝐮𝐭𝐡𝐨𝐫𝐢𝐳𝐚𝐭𝐢𝐨𝐧?

**Answer:**

I would implement a role-based access-control approach following the principle of least privilege.

Authentication verifies the identity of a user or service, whereas authorization determines what resources that identity is allowed to access.

My approach would be:

1. **IAM Users and Roles:** Use AWS IAM roles and policies to control access to AWS services.
2. **Least Privilege:** Grant only the minimum permissions required for a particular task.
3. **IAM Roles for Applications:** Use IAM Roles for Service Accounts (IRSA) or EKS Pod Identity to provide AWS permissions to Kubernetes workloads.
4. **Kubernetes RBAC:** Configure Roles, ClusterRoles and RoleBindings to control access to Kubernetes resources.
5. **Token-Based Authentication:** Use JWT or OAuth 2.0 where required for application-level authentication and authorization.
6. **Centralized Identity:** Integrate with an identity provider for centralized user authentication and access management.
7. **MFA:** Enable multi-factor authentication for privileged AWS accounts.
8. **Auditing:** Use CloudTrail to monitor AWS API activity and track access-related events.

I would regularly review IAM permissions and remove unnecessary access.

**Real-world example:** If an application running inside EKS needs access to an S3 bucket, I would assign an appropriate IAM role to its service account rather than providing static AWS access keys inside the container.

---

## 10. 𝐇𝐨𝐰 𝐰𝐨𝐮𝐥𝐝 𝐲𝐨𝐮 𝐝𝐞𝐬𝐢𝐠𝐧 𝐜𝐨𝐬𝐭-𝐨𝐩𝐭𝐢𝐦𝐢𝐳𝐞𝐝 𝐢𝐧𝐟𝐫𝐚𝐬𝐭𝐫𝐮𝐜𝐭𝐮𝐫𝐞?

**Answer:**

I would follow a cost-optimization approach that balances infrastructure performance, availability and operational expenses.

In AWS, I would regularly analyze resource utilization and identify opportunities to reduce unnecessary costs.

My approach would be:

1. **Right-Sizing:** Analyze EC2, EKS and RDS resource utilization and select appropriate instance types based on actual workload requirements.
2. **Auto-Scaling:** Configure Auto Scaling Groups and Kubernetes HPA to scale resources according to demand.
3. **Spot Instances:** Use EC2 Spot Instances for fault-tolerant and non-critical workloads.
4. **Reserved Capacity:** Use Savings Plans or Reserved Instances for predictable long-running workloads where appropriate.
5. **Storage Optimization:** Use S3 lifecycle policies to move infrequently accessed data to cost-effective storage classes.
6. **Monitoring:** Use AWS Cost Explorer and AWS Budgets to monitor spending and identify unexpected cost increases.
7. **Resource Cleanup:** Identify and remove unused EBS volumes, unattached Elastic IPs, outdated snapshots and idle resources after validating that they are no longer required.
8. **EKS Optimization:** Use appropriate node groups, resource requests and limits, and autoscaling to avoid over-provisioning Kubernetes worker nodes.

I would also review cost reports regularly and track spending across different AWS environments.

**Real-world example:** If a development EC2 instance is running continuously but is only required during working hours, I would automate its start and stop schedule. Similarly, I would use auto-scaling to avoid maintaining unnecessary compute capacity during low-traffic periods.

---

# Quick Revision – Tools and Technologies

| Area | Tools / Technologies |
|---|---|
| Cloud | AWS EC2, S3, IAM, VPC, EKS, ECR, RDS |
| CI/CD | Jenkins, GitHub Actions |
| Version Control | Git, GitHub |
| Build Tools | Maven, Gradle |
| Containers | Docker |
| Orchestration | Kubernetes, Amazon EKS, Helm |
| IaC | Terraform |
| Code Quality | SonarQube |
| Security | Trivy, IAM, AWS KMS |
| Artifact Management | Nexus, Amazon ECR, Artifactory |
| Monitoring | Prometheus, Grafana, CloudWatch |
| Logging | ELK Stack, Fluent Bit, Loki |
| Scripting | Bash, Shell, Python |
| Operating Systems | Linux, Windows |

---

# Interview Preparation Tips

For a 4-year experienced DevOps Engineer, focus on explaining:

1. **Architecture:** Explain how different DevOps tools communicate with each other.
2. **Implementation:** Explain what you personally configured or automated.
3. **Troubleshooting:** Describe how you investigate failures instead of just naming tools.
4. **Security:** Explain IAM roles, secrets management, vulnerability scanning and access control.
5. **Production Scenarios:** Be prepared to discuss deployments, rollback, monitoring, scaling and incident handling.
6. **Cost Optimization:** Explain how you identify unnecessary resource consumption.

**My interview answer strategy:**

For every scenario-based question, follow this structure:

- What is the problem?
- Which tools would I use?
- How would I implement the solution?
- How would I monitor and validate it?
- What would I do if something failed?

**Important:** Keep answers practical and aligned with your actual project experience. Clearly distinguish between what you have personally implemented and what you understand conceptually.

---

*End of README – AWS DevOps Engineer | 4 Years Experience*


# GitOps Interview Questions & Answers — 4+ Years of Experience

## 1. GitOps Fundamentals

### • What is GitOps, and how is it different from traditional CI/CD?

GitOps is a deployment approach where Git acts as the single source of truth for application configurations and infrastructure definitions. In a Kubernetes environment, tools like Argo CD continuously compare the desired state stored in Git with the actual cluster state and reconcile any differences. In traditional CI/CD, pipelines often push changes directly to the environment, whereas GitOps uses a pull-based model in which an agent inside the cluster pulls the desired configuration from Git. I prefer GitOps because it improves traceability, consistency, rollback, and deployment security.

### • What are the core principles of GitOps?

The core principles of GitOps are declarative configuration, version control, automated reconciliation, and continuous monitoring. We define the desired state using Kubernetes manifests, Helm charts, or Kustomize and store everything in Git. Changes are reviewed through pull requests, and a GitOps controller continuously compares the desired state with the actual cluster state. This makes deployments repeatable, auditable, and easier to recover when something goes wrong.

### • Why is Git considered the single source of truth?

Git is considered the single source of truth because it stores the approved configuration that defines how applications should run. Every change is version-controlled, reviewed, and tracked through commit history. If someone changes a Kubernetes resource manually, the GitOps controller can detect the difference and reconcile the cluster with the approved configuration. This helps maintain consistency across environments and provides a reliable way to review or revert changes.

## 2. GitOps Tools

### • What is the difference between Argo CD and Flux CD?

Argo CD and Flux CD are both Kubernetes-native GitOps tools that continuously reconcile cluster resources with configurations stored in Git. Argo CD provides a web UI, application health monitoring, sync status, and detailed deployment visibility, which makes it convenient for teams that prefer visual management. Flux CD is built around Kubernetes controllers and custom resources, with a strong focus on automation and composable reconciliation workflows. I would choose Argo CD when application visibility and UI-based troubleshooting are important, while Flux is a good option for teams that prefer a controller-driven, Kubernetes-native workflow. Both support GitOps automation and can be used in production environments.

### • How does Argo CD work internally?

Argo CD works through components such as the API server, repository server, application controller, and Redis cache. The repository server retrieves the application configuration from Git and renders manifests using tools such as Helm or Kustomize. The application controller compares these desired manifests with the live Kubernetes resources and identifies differences. The API server provides access to the UI, CLI, and API, while Redis helps cache application-related data. When a difference is detected, Argo CD marks the application as OutOfSync and can synchronize it automatically or manually, depending on the application configuration.

### • What is the role of a GitOps operator in Kubernetes?

A GitOps operator is responsible for continuously reconciling the Kubernetes cluster with the desired configuration stored in Git or another configured source. It monitors configuration changes, compares the desired and actual states, and applies the required updates. For example, Argo CD can deploy updated manifests after a Git commit, monitor application health, and restore the declared configuration when self-healing is enabled. This reduces manual deployments and helps keep environments consistent.

## 3. Deployment & Synchronization

### • What happens when someone manually changes a resource in Kubernetes?

When someone manually changes a Kubernetes resource using `kubectl`, Argo CD can detect the difference between the live resource and the desired configuration in Git. The application may become OutOfSync. If automated synchronization and self-healing are configured, Argo CD can reconcile the resource back to the Git-defined state. Otherwise, the change may remain until synchronization occurs. During troubleshooting, I compare the live resource with the Git manifest, identify the reason for the change, and make any required correction through a reviewed Git commit rather than relying on manual cluster modifications.

### • What is the difference between automated sync and manual sync in Argo CD?

With automated sync, Argo CD applies changes to the cluster when the desired configuration in Git differs from the live state, subject to the application's configuration and sync policies. With manual sync, the application may show OutOfSync, but an authorized engineer must trigger synchronization through the UI or CLI. Automated sync is useful for development and staging environments, while manual sync or controlled promotion workflows can be appropriate for production when additional approval is required. The choice depends on the team's release process and governance requirements.

### • What is self-healing in GitOps?

Self-healing is the ability of a GitOps controller to restore the cluster to its declared desired state when resources drift from the configuration in Git. In Argo CD, this behavior can be enabled through automated synchronization with the self-heal option. For example, if someone manually changes the replica count from three to one, Argo CD can restore it to three if the Git configuration specifies three replicas. This reduces configuration drift and helps maintain consistency, although it does not replace application monitoring or incident investigation.

### • How does pruning work in Argo CD?

Pruning removes Kubernetes resources managed by an Argo CD application when those resources are no longer defined in the desired configuration. For example, if a deployment manifest is removed from Git and pruning is enabled for the synchronization operation, Argo CD can delete the corresponding managed resource from the cluster. I use pruning carefully, especially in production, because an incorrect Git change could remove important resources. Before enabling it, I review the changes, understand resource ownership, and consider sync options, approval controls, and safeguards for critical resources.

## 4. Real-World Troubleshooting

### • Argo CD shows an application as OutOfSync. How would you troubleshoot it?

First, I check the application's sync status, health status, and diff in the Argo CD UI or CLI to identify which resources differ from Git. Then I verify whether a recent commit introduced configuration changes or someone modified resources directly in the cluster. I check the rendered Helm or Kustomize manifests, namespace, target cluster, resource ownership, and any ignored-difference rules. If the difference is expected, I update Git through the normal review process. If it is unintended, I correct the configuration and synchronize the application. I also check application-controller logs and Kubernetes events if the reason for the drift is unclear.

### • A deployment fails after a Git commit. How would you identify the root cause?

I start by identifying the latest commit and reviewing the changes to the manifests, Helm values, image tag, ConfigMaps, and Secrets references. Next, I check the Argo CD application status, synchronization result, and deployment health. I inspect Kubernetes events, pod status, container logs, and rollout history to identify issues such as invalid manifests, image-pull failures, insufficient resources, failed probes, or missing configuration. If necessary, I validate the manifests before applying them and compare the new deployment with the previous working version. Once the root cause is confirmed, I fix the configuration in Git or revert the faulty commit, then verify that the application becomes healthy.

### • Argo CD shows Synced, but the application is not working. What would you check?

A Synced status means the live resources match the desired configuration according to Argo CD's comparison rules; it does not guarantee that the application is functioning correctly. I first check the application's health status, pod readiness, container logs, Kubernetes events, and deployment rollout. Then I verify Service selectors, endpoints, Ingress or load balancer configuration, DNS, network policies, security groups where applicable, and connectivity to dependencies such as databases. I also check environment variables, secret references, application-level errors, and readiness and liveness probes. If Kubernetes resources look correct, I investigate application metrics and distributed traces to identify runtime issues.

### • How would you manage secrets securely in a GitOps workflow?

I avoid storing plaintext passwords, API keys, or tokens directly in Git because repository history can retain them even after deletion. Instead, I use a secret-management solution such as AWS Secrets Manager, HashiCorp Vault, or an encrypted GitOps secret workflow using tools such as External Secrets Operator or SOPS. For example, External Secrets Operator can retrieve secrets from AWS Secrets Manager and create Kubernetes Secrets based on configured resources. I apply least-privilege IAM permissions, restrict access through RBAC, encrypt data at rest and in transit, and rotate credentials regularly. I also ensure that CI/CD logs and Git diffs do not expose sensitive values.

## 5. Advanced Scenarios

### • How would you implement GitOps across multiple Kubernetes clusters?

I would create a centralized Git repository structure that separates shared configuration from environment-specific and cluster-specific configuration. I would use Helm charts or Kustomize overlays to maintain reusable templates and customize values for development, staging, and production. With Argo CD, I could manage applications across clusters by configuring the appropriate cluster destinations and using an ApplicationSet to generate applications for multiple clusters. I would configure cluster-specific access controls, RBAC, network connectivity, monitoring, and secrets management. Production changes would follow a controlled promotion process with pull-request reviews and health verification, while automated reconciliation would maintain the desired state across all clusters.

### • How would you roll back a faulty production deployment using GitOps?

In a GitOps workflow, I would roll back the configuration in Git rather than making an isolated manual change directly in the cluster. First, I would identify the faulty commit and assess the impact using Argo CD status, Kubernetes events, application logs, and monitoring metrics. Then I would revert the faulty commit or submit a reviewed change that restores the last known-good image tag and configuration. Once the change is merged, Argo CD would reconcile the production cluster with the corrected desired state. I would verify the rollout, pod readiness, application health, error rates, and business functionality. For a critical incident, I would follow the team's emergency change process and confirm whether database or other stateful changes require a separate recovery plan.



# AWS DevOps Interview Questions and Answers (4+ Years Experience)

## AWS & Linux

### 1. EC2 is running, but the application is unreachable. CPU and memory are normal. How would you troubleshoot?

**Answer:**

First, I would check whether the issue is at the application, network, or infrastructure level. I would verify the application process and listening port using `systemctl status` and `ss -tulnp`, and test locally using `curl localhost:<port>`. Next, I would validate the EC2 security group, network ACLs, route table, subnet configuration, and internet gateway or NAT gateway, depending on the architecture. I would also check the load balancer target health, listener rules, and health check configuration if traffic passes through an ALB. On the Linux side, I would review application logs, system logs, and firewall rules. Once the root cause is identified, I would fix the specific issue and validate application access from the client side rather than restarting services without evidence.

### 2. Linux reports “No space left on device,” but df -h shows free space. What's the issue?

**Answer:**

I would first suspect inode exhaustion or deleted files that are still held open by running processes. I would run `df -i` to check inode utilization and `df -hT` to verify filesystem capacity and mount points. If inodes are exhausted, a large number of small files may prevent new files from being created even when disk space is available. I would investigate directories containing excessive temporary files, cache files, or application-generated files using appropriate filesystem inspection commands. I would also use `lsof +L1` to identify deleted files that are still open by processes and consuming disk space. If a process is holding a deleted file, I would safely restart or reload the relevant service during an appropriate maintenance window. Finally, I would validate disk and inode availability and implement log rotation, cleanup policies, and monitoring to prevent recurrence.

### 3. An application fails after moving from a public to a private subnet. How would you debug it?

**Answer:**

I would compare the previous and current network configurations to identify dependencies on public internet access. First, I would check the private subnet's route table, security groups, network ACLs, and connectivity to required services. A private subnet typically does not have a direct route to an internet gateway, so if the application needs outbound internet access, I would verify whether a NAT gateway is configured and whether the route table points to it. I would also check DNS resolution, application environment variables, database connectivity, and access to AWS services such as S3 through VPC endpoints or appropriate network paths. If the application is behind an Application Load Balancer, I would validate target group health and security group rules between the load balancer and EC2 instances. After identifying the missing dependency or incorrect route, I would make the smallest required change and test application functionality and connectivity end to end.

## Docker & Kubernetes

### 1. A Docker container is running, but the application isn't accessible. What would you check?

**Answer:**

I would first verify that the application is actually running inside the container, because a running container does not necessarily mean the application is healthy. I would check `docker logs`, inspect the container configuration, and verify the listening port using tools available inside the container. Next, I would confirm that the application binds to `0.0.0.0` rather than only `127.0.0.1`, because binding to localhost can prevent external access. I would inspect the port mapping using `docker ps` and verify that the host port maps to the correct container port. I would also check host firewall rules, security groups if deployed on EC2, and Docker network connectivity if the application communicates with other containers. Once the issue is resolved, I would test the endpoint from both the host and the client side and add suitable health checks and monitoring.

### 2. Kubernetes Pods are running, but the Service returns 503 errors. How would you find the root cause?

**Answer:**

I would first identify which component is returning the 503 error, such as the ingress controller, load balancer, service mesh, or application itself. Then I would check the Service configuration, selectors, and EndpointSlices using `kubectl describe svc` and `kubectl get endpointslices`. I would verify that the Service selectors match the Pod labels and that the target port matches the application's actual listening port. Although Pods may show a Running status, they might not be Ready, which can prevent them from receiving traffic. I would inspect readiness probes, Pod events, container logs, and ingress or load balancer target health. I would also test connectivity from inside the cluster using a temporary diagnostic Pod. After identifying the issue, I would correct the Service or probe configuration, validate endpoint readiness, and test the application through the original entry point.

### 3. Pods enter CrashLoopBackOff after deployment. How would you troubleshoot and recover?

**Answer:**

I would begin by checking the Pod status, recent events, and container logs using `kubectl describe pod`, `kubectl logs`, and `kubectl logs --previous` to understand why the container is repeatedly restarting. Common causes include incorrect environment variables, missing secrets, application startup failures, dependency connectivity issues, incorrect commands, and failed liveness probes. I would also check whether the container was terminated due to an out-of-memory condition or an incorrect resource limit. If the problem started immediately after a new deployment, I would compare the new image, configuration, and deployment changes with the previous working version. If production impact is significant and the previous ReplicaSet is healthy, I would use `kubectl rollout undo deployment/<deployment-name>` after verifying the rollout history and deployment strategy. Finally, I would validate Pod readiness, application health, and traffic routing, then fix the underlying issue before attempting another release.

## Terraform & CI/CD

### 1. Terraform plans to recreate a production EC2 instance unexpectedly. What would you investigate before applying?

**Answer:**

I would not apply the plan until I understood why Terraform wants to replace the production instance. First, I would review the plan output to identify which attribute is marked as requiring replacement and determine whether the change is intentional. I would check recent code changes, provider versions, variable values, launch template settings, AMI IDs, and any immutable EC2 attributes that may have changed. Next, I would compare the Terraform state with the actual AWS resource to identify configuration drift or manual changes made outside Terraform. If the state is incorrect, I would investigate the state mapping and consider carefully using an import or state correction only after confirming the actual resource identity and taking a backup. I would also review lifecycle rules, dependencies, and the impact on availability, data, and attached storage. Once the root cause is clear, I would correct the configuration or state and review a fresh plan with the team before proceeding with any production change.

### 2. Jenkins succeeds, but the old application version is still running. How would you debug it?

**Answer:**

I would trace the deployment pipeline from source code to the running production workload instead of assuming that a successful Jenkins build means the latest version was deployed. First, I would verify the Git commit, build artifact, and Docker image tag generated by the pipeline. Next, I would confirm that the image was pushed to the correct registry and that the deployment stage updated the intended environment. In Kubernetes, I would inspect the Deployment image, rollout status, ReplicaSets, and Pod image IDs to verify which version is actually running. I would also check whether an immutable tag or digest was updated correctly, whether the image pull policy and registry configuration are appropriate, and whether the load balancer or Service is routing traffic to the expected Pods. If the pipeline deployed to the wrong namespace or environment, I would correct the deployment target. After fixing the issue, I would verify the running image digest and application version through a health endpoint or release identifier.

### 3. A new release breaks production. How would you roll back safely without unnecessary downtime?

**Answer:**

My first priority would be to restore service while minimizing customer impact. I would assess the failure using application logs, monitoring dashboards, error rates, and health checks, then determine whether rollback is safer than an immediate forward fix. For Kubernetes deployments, I would check the rollout history and use `kubectl rollout undo deployment/<deployment-name>` if the previous ReplicaSet is available and known to be healthy. I would ensure that the deployment strategy maintains sufficient healthy replicas and that readiness probes prevent unhealthy Pods from receiving traffic. For CI/CD-managed releases, I would trigger the approved rollback pipeline to redeploy the previously validated image by its immutable tag or digest. I would also check database migrations and backward compatibility, because rolling back application code may not reverse schema changes safely. After rollback, I would verify application availability, error rates, and critical business transactions. Finally, I would document the root cause, preserve relevant logs, and add appropriate automated tests or deployment checks before releasing the fix.


# 🚀 DevOps Interview Questions (4.5 Years Experience)

# Docker, Kubernetes, Jenkins, and Linux Scenario-Based Questions


## 🔥 LINUX SCENARIO QUESTIONS

## Scenario 1: One of our production servers is running out of disk space completely, and applications are crashing. How will you quickly identify what is consuming the space?
Answer: I will first run the df -h command to check partition usage. Then, I will use du -sh * | sort -hr to find the largest directories. If disk usage is still not matching, I will check for deleted files that are still held by open processes using lsof +L1 and restart those services.

## Scenario 2: The CPU utilization on a Linux server suddenly spiked to 100 percent. How will you troubleshoot this step by step?
Answer: I will use top or htop to identify the process consuming high CPU. Once the PID is found, I will use ps -fp  to check details about the process. If it is a Java application, I will take a thread dump to analyze which thread is causing the issue.

## 🐳 DOCKER SCENARIO QUESTIONS

## Scenario 3: Your Docker container is exiting immediately after starting up. How do you troubleshoot this issue?
Answer: Containers exit immediately if the main process (PID 1) stops. I will check the logs using docker logs . To debug, I will override the entrypoint or command to keep the container running interactively, like docker run -it --entrypoint /bin/bash .

## Scenario 4: You need to optimize a Docker image for a Node.js application because the current size is over 1GB. What steps will you take?
Answer: I will use a multi-stage build so that build tools are not present in the final production image. I will also use a lighter base image like alpine instead of the default ubuntu image, and make sure to include a .dockerignore file to exclude node_modules and logs.

## ☸️ KUBERNETES SCENARIO QUESTIONS

## Scenario 5: A deployment in Kubernetes is showing CrashLoopBackOff status. How will you debug this?
Answer: First, I will check the pod description using kubectl describe pod  to check for OOMKilled or configuration errors. Then, I will check previous container logs using kubectl logs  --previous to see application startup errors.

## Scenario 6: Your application pods cannot connect to an external database outside the Kubernetes cluster. How will you troubleshoot this networking issue?
Answer: I will check if the DNS resolution is working inside the pod by running an nslookup or curl command. Since external services are not managed by K8s, I will check the Endpoints and Service definitions created for the external IP, and also verify network policies if any are blocking egress traffic.

## 🛠️ JENKINS CI/CD SCENARIO QUESTIONS

## Scenario 7: A Jenkins pipeline failed halfway through a deployment stage, leaving the server in an inconsistent state. How do you handle rollbacks in Jenkins?
Answer: I design pipelines with error handling blocks using post { failure { ... } } or try-catch blocks in scripted/declarative pipelines. Inside the failure block, I trigger a rollback script or previous stable deployment artifact version.

## Scenario 8: Multiple Jenkins jobs are waiting in the queue because all build agents are busy. How do you optimize Jenkins scalability?
Answer: I would configure dynamic Jenkins agents using Kubernetes plugin. Instead of static VMs, Jenkins will spin up ephemeral pods inside a Kubernetes cluster as build agents on demand and terminate them after the job completes, saving resources and reducing queue time.


# 🚀 DevOps Interview – Internal Working Questions & Answers

## 1. How does Kubernetes decide which node to schedule a pod on?

When I create a Pod, the Kubernetes API Server stores the Pod object in etcd, but initially the Pod does not have a node assigned. The Kubernetes Scheduler watches for unscheduled Pods and evaluates the available nodes. First, it filters nodes based on requirements such as CPU and memory requests, node selectors, node affinity, taints and tolerations, topology constraints, and resource availability. After filtering, it scores the remaining nodes based on factors such as resource balance, affinity preferences, and topology. The scheduler then selects the highest-scoring suitable node and performs a binding operation through the API Server. The kubelet running on that node notices the Pod assignment, pulls the required container image, creates the containers through the container runtime, configures networking through the CNI plugin, mounts volumes, and starts the Pod. In production, I usually troubleshoot scheduling issues using `kubectl describe pod`, especially looking at scheduler events such as `Insufficient cpu`, `node(s) had taint`, or affinity-related failures.

---

## 2. What happens internally when you run `kubectl apply`?

When I run `kubectl apply -f deployment.yaml`, kubectl first reads and parses the manifest and identifies the Kubernetes API resource and its desired configuration. It authenticates with the API Server using the configured kubeconfig credentials and sends the request to the Kubernetes API Server. The API Server performs authentication, authorization, admission control, validation, and defaulting before persisting the object into etcd. Kubernetes then compares the desired state with the current state. Controllers such as the Deployment Controller detect the change and create or update ReplicaSets, which in turn create Pods. The Scheduler assigns those Pods to suitable nodes, and kubelets create the containers. So `kubectl apply` itself does not directly create containers; it submits the desired state to the control plane, and Kubernetes controllers continuously work to make the actual state match that desired state.

---

## 3. How does Kubernetes Service Discovery work?

Kubernetes Service Discovery allows applications to communicate with other workloads without knowing the individual Pod IP addresses. A Service provides a stable virtual IP and DNS name in front of a group of Pods selected using labels. When a Service is created, Kubernetes maintains EndpointSlice objects containing the backend Pod IPs and ports. CoreDNS watches Kubernetes resources and creates DNS records for Services. For example, a Pod can communicate with `payment-service.default.svc.cluster.local` instead of directly using a Pod IP. DNS resolves the Service name to the Service ClusterIP, and traffic is then forwarded to one of the healthy backend endpoints through kube-proxy or the relevant Kubernetes networking implementation. This is important because Pods are temporary and their IP addresses can change, while the Service provides a stable discovery mechanism.

---

## 4. What is the difference between readiness and liveness probes internally?

Readiness and liveness probes serve different purposes. A readiness probe determines whether a container is ready to receive application traffic. If the readiness check fails, Kubernetes removes the Pod from the Service's ready endpoints, so traffic is no longer routed to that Pod, but the container continues running. A liveness probe determines whether the container is still functioning correctly. If the liveness probe repeatedly fails, the kubelet considers the container unhealthy and restarts it according to the container restart policy. For example, during application startup, I may use a readiness probe so that traffic is not sent to the application until it is ready, while a liveness probe can detect an application that has become stuck. I also use startup probes for slow-starting applications so that liveness checks do not restart the application prematurely.

---

## 5. How does Horizontal Pod Autoscaler (HPA) make scaling decisions?

HPA continuously compares the current workload metrics with the configured target. For example, if I configure CPU utilization with a target of 70%, HPA obtains the current CPU metrics through the Kubernetes metrics pipeline and calculates the desired replica count. Conceptually, the calculation is based on the ratio between current utilization and target utilization multiplied by the current number of replicas. If the workload consistently exceeds the target, HPA increases replicas; if utilization falls sufficiently below the target, HPA can reduce replicas. HPA also considers configured minimum and maximum replicas and scaling behavior policies to avoid aggressive or unstable scaling. The HPA updates the workload's replica count, after which the Deployment Controller creates or removes Pods. In production, I verify HPA using `kubectl get hpa`, `kubectl describe hpa`, and metrics such as CPU, memory, or custom application metrics.

---

## 6. What happens internally when you run `docker run`?

When I execute `docker run`, Docker first checks whether the requested image exists locally. If it is unavailable, Docker contacts the configured registry and pulls the image and its layers. Docker then creates a container from the image by adding a writable container layer on top of the read-only image layers. It configures the container's namespaces and cgroups to provide process isolation and resource control. Docker also configures networking, mounts volumes if specified, applies environment variables and other runtime settings, and configures the container filesystem. Finally, the container runtime creates and starts the main process defined by the image's `ENTRYPOINT` and `CMD`. The Docker daemon then monitors the container lifecycle. If the main process exits, the container stops unless a restart policy is configured.

---

## 7. How does Docker layer caching work?

Docker images are built using multiple filesystem layers. Each Dockerfile instruction such as `FROM`, `COPY`, or `RUN` can create a layer, depending on the build operation. During a new build, Docker checks whether an existing layer can be reused based on the build instruction and relevant input files. If the previous layers have not changed, Docker can reuse them instead of executing the commands again. Once a particular layer becomes invalid, subsequent layers generally need to be rebuilt. This is why Dockerfile instruction ordering is important. For example, I normally copy dependency files such as `package.json` or `pom.xml` before copying the complete source code, install dependencies, and then copy application source. As a result, source-code changes do not unnecessarily invalidate the dependency-installation layer, which significantly improves CI/CD build time.

---

## 8. How does Terraform dependency graph (DAG) work internally?

Terraform builds a Directed Acyclic Graph, or DAG, from the resources and their dependencies defined in the configuration. Explicit dependencies can be created using `depends_on`, while Terraform can also automatically detect implicit dependencies through resource references. For example, if an EC2 instance references a security group's ID, Terraform understands that the security group must exist before the instance. Terraform uses this graph to determine which resources can be created, updated, or destroyed and which operations can safely run in parallel. Independent resources can be processed concurrently, while dependent resources wait for their prerequisites. During `terraform plan`, Terraform evaluates the desired configuration against the current state and builds the proposed changes. During `terraform apply`, Terraform walks the dependency graph and executes operations while respecting those relationships. This DAG-based execution is one reason Terraform can provision large infrastructures efficiently.

---

## 9. How does Terraform handle state locking and consistency?

Terraform uses the state file to track the relationship between the Terraform configuration and real infrastructure. In a team environment, I normally use a remote backend so that everyone works against the same state. State locking prevents multiple Terraform operations from modifying the same state simultaneously. For example, with an appropriate locking-capable backend, when one engineer runs `terraform apply`, Terraform acquires a lock before modifying the state. Another engineer attempting a conflicting operation will either wait or receive a lock error depending on the backend and configuration. Terraform updates the state after successfully completing infrastructure changes. If the operation fails, Terraform attempts to maintain an accurate state based on what it knows about the infrastructure, and I can use `terraform refresh` or subsequent plan operations to reconcile state and real resources where appropriate. In production, I avoid manually editing state and use commands such as `terraform state list`, `terraform state show`, and controlled state operations when required.

---

## 10. What happens internally in a CI/CD pipeline from commit → deploy?

A typical CI/CD pipeline starts when a developer pushes a commit or creates a pull request. The Git platform generates a webhook or event that triggers the CI/CD system. The pipeline checks out the specific commit and then performs stages such as dependency installation, compilation, unit testing, static code analysis, security scanning, and artifact or container-image creation. For containerized applications, the pipeline builds a Docker image, scans it using tools such as Trivy, and pushes the image to a registry such as ECR or another artifact repository. The deployment stage then updates the Kubernetes manifest, Helm values, or GitOps repository with the new image version. Kubernetes receives the desired state, creates new Pods, performs health checks, and gradually replaces the old Pods during a rolling deployment. In a production environment, I also include approval gates, secrets management, monitoring, deployment validation, and rollback mechanisms.

---

## 11. How does a pipeline handle parallel jobs and dependencies?

A CI/CD pipeline usually represents jobs as a dependency graph. Jobs that are independent can run simultaneously, while jobs that depend on previous stages wait until their dependencies complete successfully. For example, unit tests, linting, SAST scanning, and dependency scanning may run in parallel after the source checkout. The Docker build may depend on successful tests, and deployment may depend on successful build, security, and approval stages. Parallel execution reduces the total pipeline execution time because the pipeline is not unnecessarily waiting for unrelated tasks. Most CI/CD platforms provide mechanisms such as stages, `needs`, dependencies, matrices, or workflow conditions to control this behavior. In production pipelines, I use parallelization carefully so that failures are detected early without allowing deployment to proceed when a required security or test job fails.

---

## 12. How does AWS Load Balancer route traffic?

AWS Load Balancer routing depends on the type of load balancer being used. With an Application Load Balancer, the client connects to the load balancer's DNS name, and the ALB evaluates listeners, listener rules, host headers, paths, query conditions, and other configured conditions. It then selects an appropriate target from the target group. ALB continuously performs health checks against registered targets and avoids routing traffic to unhealthy targets. For example, `/api/*` can be routed to one target group while `/frontend/*` is routed to another. In Kubernetes on AWS, an AWS Load Balancer Controller can translate Kubernetes Ingress or Service resources into AWS load-balancing infrastructure. The load balancer therefore provides an external entry point while Kubernetes Services and Pods handle the internal application routing.

---

## 13. What happens internally when you hit a CloudFront URL?

When I access a CloudFront URL, the client first performs DNS resolution for the CloudFront hostname. The request reaches a nearby CloudFront edge location based on AWS's global network routing. CloudFront checks whether the requested object is already available in the edge cache. If there is a cache hit, CloudFront can return the cached response directly without contacting the origin. If there is a cache miss, CloudFront forwards the request to the configured origin, such as an S3 bucket, ALB, EC2 application, or another HTTP endpoint. The origin generates the response, CloudFront can cache it according to the configured cache policy and response headers, and the response is returned to the client. CloudFront can also apply TLS termination, compression, cache policies, origin request policies, and AWS WAF protections depending on the architecture.

---

## 14. How does DNS resolution work step by step?

When a user enters a domain such as `api.example.com`, the client first checks its local DNS cache and operating-system resolver information. If there is no cached answer, the request is sent to the configured recursive DNS resolver. The recursive resolver checks its own cache and, if necessary, starts the DNS resolution process. It may query a root DNS server to determine which nameserver is responsible for the top-level domain, such as `.com`. It then contacts the appropriate TLD nameserver to find the authoritative nameserver for `example.com`. Finally, the recursive resolver queries the authoritative nameserver for the actual record, such as an A, AAAA, CNAME, or other DNS record. The answer is returned to the client and cached according to its TTL. In AWS environments, Route 53 can provide authoritative DNS, private hosted zones, health checks, routing policies, and alias records.

---

## 15. How does Git merge and rebase differ internally?

Git merge and rebase both integrate changes but modify the commit history differently. During a merge, Git finds the common ancestor of the branches and creates a new merge commit when necessary, preserving the existing history of both branches. During a rebase, Git identifies the commits that exist on the current branch but not on the target branch, temporarily removes those commits, moves the branch pointer to the latest target commit, and then reapplies those changes as new commits. Because the commits are recreated, their commit hashes change. Merge therefore preserves the original branch topology, while rebase creates a more linear history. In production repositories, I generally avoid rebasing commits that have already been shared widely because rewriting public history can create problems for other developers.

---

## 16. How does Kubernetes handle pod failures and self-healing?

Kubernetes continuously compares the desired state with the actual state through its controllers. If a Pod managed by a Deployment crashes or is deleted, the ReplicaSet controller detects that the actual number of replicas is lower than the desired number and creates a replacement Pod. If the container itself crashes, the kubelet can restart the container according to the Pod's restart policy. Health probes also help Kubernetes detect application-level failures. Readiness failures remove a Pod from Service endpoints, while liveness failures can cause the container to restart. If a node fails, Kubernetes can eventually detect the node condition and reschedule workloads managed by controllers onto healthy nodes, subject to workload configuration and scheduling constraints. This controller-based reconciliation is the core mechanism behind Kubernetes self-healing.

---

## 17. What happens during a rolling deployment in Kubernetes?

During a rolling deployment, Kubernetes gradually replaces old Pods with new Pods rather than terminating all old Pods simultaneously. When I update a Deployment image from one version to another, the Deployment Controller creates a new ReplicaSet for the new version. New Pods are created and scheduled, while the old ReplicaSet is gradually scaled down according to settings such as `maxSurge` and `maxUnavailable`. Kubernetes uses readiness checks to determine whether new Pods are ready to serve traffic. Only healthy and ready Pods become Service endpoints. Once enough new Pods are available, old Pods are terminated progressively. If the new version fails to become healthy, the rollout can become stuck, and I can investigate using `kubectl rollout status`, `kubectl describe deployment`, Pod events, logs, and `kubectl rollout history`. If necessary, I can roll back to the previous revision.

---

## 18. How do logs, metrics, and traces work together in observability?

Logs, metrics, and traces provide different views of the same system. Metrics are numerical measurements such as CPU utilization, request rate, latency, error rate, and memory usage, which are useful for identifying trends and triggering alerts. Logs provide detailed event-level information such as application errors, request IDs, stack traces, and authentication failures. Traces follow a request across multiple services and show where time was spent, which is especially useful in microservices architectures. For example, if a dashboard shows increased API latency through metrics, I can use the trace to identify which microservice is causing the delay and then use the corresponding logs to understand the exact error or exception. In a production environment, I may use Prometheus and Grafana for metrics, CloudWatch or ELK/Loki for logs, and an OpenTelemetry-compatible tracing platform for distributed traces.

---

## 19. What happens when your system goes down - how do you approach it?

When a production system goes down, I first focus on restoring service safely rather than immediately making large changes. I start by confirming the scope and impact: whether the issue affects all users, one API, one service, one namespace, one node, or an entire environment. I check monitoring dashboards, alerts, recent deployments, application logs, Kubernetes events, Pod status, node health, load balancer health, DNS, networking, databases, and external dependencies. I compare the timeline with recent changes because deployments, configuration changes, certificates, secrets, infrastructure changes, and dependency failures are common causes. If a recent deployment is clearly responsible and rollback is safe, I roll back and validate recovery. For infrastructure or Kubernetes problems, I check events and resource conditions rather than restarting everything blindly. After service restoration, I verify key APIs and business transactions, monitor the system for stability, communicate the incident status, and then perform RCA with corrective and preventive actions.

---

## 20. What are the most common production mistakes in DevOps setups?

Some common production mistakes I have seen in DevOps environments are insufficient monitoring, missing alerts, incorrect Kubernetes resource requests and limits, weak health probes, improper secret management, manually changing production infrastructure, unreviewed Terraform changes, missing state locking, overly broad IAM permissions, insecure security groups, lack of backups, untested disaster recovery procedures, and deploying without proper rollback mechanisms. Another common issue is using mutable image tags such as `latest`, which makes deployments difficult to reproduce. CI/CD pipelines can also become risky when tests or security checks are optional or deployment credentials have excessive permissions. From an operational perspective, I prefer immutable versioned artifacts, least-privilege IAM, Terraform-managed infrastructure, centralized logging and monitoring, automated security scanning, proper readiness/liveness/startup probes, controlled deployments, and tested backup and recovery procedures. The goal is not just automation but making production changes predictable, observable, repeatable, and recoverable.

---

# 🔥 Quick Interview Summary

For a **4-year DevOps Engineer**, I would explain these concepts from an **internal-working + real-production troubleshooting** perspective rather than only giving definitions.

The common pattern across these technologies is **desired state, reconciliation, automation, dependency management, observability, and safe recovery**. Kubernetes continuously reconciles the desired workload state, Terraform reconciles infrastructure against configuration and state, CI/CD automates the software delivery lifecycle, AWS services handle scalable traffic delivery, and observability helps identify and troubleshoot failures. In production, my approach is to understand the system flow end-to-end, identify where the failure occurs, use metrics/logs/events/traces to isolate the root cause, restore service safely, and then implement preventive actions so the same issue does not repeat.

# 🧠 One-Line Interview Revision

| Topic                   | Key Internal Concept                                      |
| ----------------------- | --------------------------------------------------------- |
| Kubernetes Scheduling   | Filter → Score → Bind Pod to Node                         |
| `kubectl apply`         | Manifest → API Server → etcd → Controllers → Pod          |
| Service Discovery       | Service → EndpointSlice → DNS → Pod                       |
| Readiness               | Controls traffic                                          |
| Liveness                | Controls container restart                                |
| HPA                     | Metrics → Desired replicas → Scale                        |
| `docker run`            | Image → Container → Namespace/Cgroup → Process            |
| Docker Cache            | Reuse unchanged image layers                              |
| Terraform DAG           | Dependencies → Parallel execution                         |
| Terraform State         | State + Lock → Consistent infrastructure changes          |
| CI/CD                   | Commit → Build → Test → Scan → Artifact → Deploy          |
| Parallel Pipeline       | Independent jobs execute concurrently                     |
| AWS ALB                 | Listener Rules → Target Group → Healthy Target            |
| CloudFront              | Edge → Cache → Origin on miss                             |
| DNS                     | Resolver → Root → TLD → Authoritative DNS                 |
| Git Merge               | Preserves history + merge commit                          |
| Git Rebase              | Replays commits + rewrites hashes                         |
| Kubernetes Self-Healing | Controllers reconcile desired state                       |
| Rolling Deployment      | New ReplicaSet → Ready Pods → Old Pods removed            |
| Observability           | Metrics + Logs + Traces                                   |
| Production Incident     | Detect → Isolate → Recover → Validate → RCA               |
| Production Mistakes     | Security + Monitoring + Reliability + Change-control gaps |


# 🚀 DevOps Engineer Interview Questions & Answers

### Production-Oriented Interview Preparation | ~4 Years Experience

---

# ☸️ Kubernetes

## 1. What plugins do you use in Jenkins?

In my projects, I use plugins based on the CI/CD requirements. Commonly, I work with Git or GitHub integration plugins for source-code checkout and webhooks, Pipeline plugins for Jenkinsfile-based automation, Credentials Binding for securely accessing credentials, Docker-related plugins for container builds, Maven Integration for Java/Maven projects, SonarQube Scanner for code-quality analysis, and Kubernetes-related plugins when Jenkins agents are dynamically created in Kubernetes. I try to keep only the required plugins installed and regularly review them because outdated or unnecessary plugins can introduce security and maintenance issues.

---

## 2. What message/event do you get before there is something wrong with a Kubernetes pod?

Kubernetes generates events that help identify what is happening with a pod. I normally check the pod status and then inspect its events using `kubectl describe pod`. For example, `FailedScheduling` can indicate that the scheduler cannot place the pod, `Failed` or container runtime errors can indicate startup problems, `BackOff` events can appear when Kubernetes repeatedly fails to start a container, and image-related events can indicate problems pulling an image. For states such as `CrashLoopBackOff` and `ImagePullBackOff`, I use the events along with container logs to identify the actual root cause.

---

## 3. What is the difference between CrashLoopBackOff and ImagePullBackOff?

`CrashLoopBackOff` means the container was started but repeatedly exited or crashed, so Kubernetes keeps restarting it with an increasing backoff delay. I would check `kubectl logs`, previous container logs, the pod description, environment variables, configuration, probes, and application errors. `ImagePullBackOff` occurs when Kubernetes cannot successfully pull the required container image and is retrying with a backoff. In that case, I check the image name and tag, registry availability, image-pull secrets, node connectivity to the registry, and whether the image actually exists.

---

## 4. If a pod is in Pending state, what will you check?

If a pod is Pending, I first check `kubectl describe pod` and specifically look at the Events section because the scheduler usually provides a reason. I check whether there are enough CPU or memory resources, node selectors, affinity and anti-affinity rules, taints and tolerations, PVC availability, namespace resource quotas, and whether nodes are Ready. I also check whether the pod has scheduling constraints that prevent it from being placed on the available nodes. This helps me determine whether the problem is related to resources, storage, scheduling rules, or node conditions.

---

## 5. If a pod is Running but the application is not accessible, how will you troubleshoot?

I separate the problem into application, container, pod, service, and external-access layers. First, I check pod logs and confirm that the application is actually listening on the expected port. Then I verify the container port, readiness probe, Service selector, endpoints, and Service port/targetPort. I test connectivity from inside the cluster to determine whether the issue is with the application or networking. If the Service works internally but external access fails, I investigate the Ingress or LoadBalancer, security groups, network policies, DNS, and load-balancer configuration.

---

## 6. What happens when a Kubernetes pod gets OOMKilled?

`OOMKilled` means the container was terminated because it exceeded the memory limit assigned to it or the node experienced memory pressure. I first check the pod's resource requests and limits and inspect the previous container's termination reason. I also check application logs and memory usage to determine whether there is a memory leak, an unexpected workload spike, or an incorrectly configured memory limit. Depending on the root cause, I may optimize the application, adjust resource limits appropriately, or investigate node-level memory pressure rather than simply increasing the limit.

---

## 7. How do you check pod logs and events?

For logs, I generally use `kubectl logs <pod-name>` and, when required, specify the container with `-c`. If the container has restarted, I use `kubectl logs <pod-name> --previous` to inspect the logs from the previous instance. For events and detailed pod information, I use `kubectl describe pod <pod-name>`. I also check namespace-level events when troubleshooting scheduling or infrastructure-related problems.

---

## 8. What is the difference between kubectl logs and kubectl describe?

`kubectl logs` shows the output generated by the containerized application, so I use it mainly for application-level troubleshooting such as exceptions, connection errors, or startup failures. `kubectl describe` provides Kubernetes resource information, including container state, probes, mounts, node assignment, conditions, and Events. In a production incident, I usually use both because logs tell me what the application experienced while describe often tells me what Kubernetes was doing around the pod.

---

## 9. How do you troubleshoot a pod that keeps restarting?

I first check the current and previous container logs using `kubectl logs` and `kubectl logs --previous`. Then I use `kubectl describe pod` to check termination reasons, exit codes, events, and probe failures. I verify environment variables, ConfigMaps, Secrets, mounted volumes, application dependencies, resource limits, and liveness/startup probes. If the container is being killed because of memory usage, I investigate `OOMKilled`; if the application exits by itself, I inspect the exit code and application logs. My goal is to identify why the process exits rather than simply increasing restart-related settings.

---

## 10. What are liveness, readiness, and startup probes?

A liveness probe determines whether the application is still healthy and whether Kubernetes should restart the container. A readiness probe determines whether the application is ready to receive traffic; if it fails, Kubernetes removes the pod from the Service endpoints without necessarily restarting it. A startup probe is useful for applications that take a long time to initialize because it gives the application time to start before liveness checks become active. In production, I configure these probes based on actual application startup and health behavior rather than using arbitrary values.

---

## 11. What happens if a readiness probe fails?

When a readiness probe fails, Kubernetes considers the pod not ready to receive traffic. The pod can remain Running, but it is removed from the Service's ready endpoints, so traffic should no longer be routed to it through that Service. Kubernetes does not restart the container just because readiness failed. I would investigate the health endpoint, application startup, dependencies, database connectivity, configuration, and probe timing to understand why it became unready.

---

## 12. How do you troubleshoot a Kubernetes Service that is not routing traffic to pods?

I first check whether the Service exists and whether its selector matches the intended pods. Then I inspect the Service and its endpoints or EndpointSlices to verify that healthy pod IPs are registered. I check the pod labels, readiness status, Service `port` and `targetPort`, and whether the application is actually listening on the target port. If the endpoints are correct but traffic still fails, I investigate NetworkPolicies, kube-proxy/CNI issues, DNS, and the external load balancer if the Service is exposed outside the cluster.

---

## 13. How do you check whether the Service selector matches the pod labels?

I check the Service definition and identify its selector using `kubectl get svc <service-name> -o yaml`. Then I check the labels on the pods using `kubectl get pods --show-labels` or `kubectl get pod <pod-name> -o yaml`. The selector and pod labels must match for Kubernetes to associate those pods with the Service. I also verify the resulting endpoints because matching labels alone are not enough if the pods are not Ready.

---

## 14. What is the difference between ClusterIP, NodePort, and LoadBalancer?

ClusterIP is the default Service type and exposes the application internally within the Kubernetes cluster. NodePort exposes the Service through a port on each node, making it reachable externally if network access to the nodes is allowed. LoadBalancer typically provisions or integrates with an external cloud load balancer and provides external access through that load balancer. In cloud environments, I generally prefer LoadBalancer or an Ingress-based architecture depending on the application's routing requirements.

---

## 15. What happens if a pod is deleted? Who creates it again?

A standalone Pod does not automatically recreate itself when deleted. If the pod is managed by a controller such as a Deployment, the Deployment manages a ReplicaSet, and the ReplicaSet ensures that the desired number of pod replicas exists. Therefore, if one of those pods is deleted, the ReplicaSet creates a replacement pod. This is one reason we normally deploy production workloads through controllers instead of creating individual pods manually.

---

## 16. What is the difference between a Deployment, ReplicaSet, and Pod?

A Pod is the smallest deployable unit in Kubernetes and contains one or more containers that share networking and storage. A ReplicaSet maintains the desired number of pod replicas. A Deployment provides a higher-level mechanism for managing ReplicaSets and supports features such as rolling updates, revision history, scaling, and rollback. In normal application deployments, I use Deployments rather than managing ReplicaSets or Pods directly.

---

## 17. How do you perform a rollback of a Kubernetes Deployment?

Before rollback, I check the deployment history to identify the previous revision. I can use `kubectl rollout history deployment/<deployment-name>` and then perform `kubectl rollout undo deployment/<deployment-name>`. After that, I monitor the rollout using `kubectl rollout status`. In a production environment, I also validate pod health, readiness, application functionality, and traffic after the rollback rather than assuming that the command alone confirms recovery.

---

## 18. How do you check the Deployment rollout status?

I use `kubectl rollout status deployment/<deployment-name>` to monitor whether the new ReplicaSet and pods become ready. I also check `kubectl get deployment`, `kubectl get pods`, and the deployment events when necessary. If the rollout gets stuck, I inspect pod status, readiness probes, image pulls, resource constraints, and deployment events to identify the reason.

---

## 19. What is a ConfigMap and how is it different from a Secret?

A ConfigMap stores non-sensitive configuration such as application settings, environment-specific values, or configuration files. A Secret is intended for sensitive information such as passwords, tokens, and credentials. Both can be consumed as environment variables or mounted as files. I avoid storing sensitive values directly in ConfigMaps or Git repositories and use appropriate secret-management practices for production environments.

---

## 20. How do you update environment variables in a running Kubernetes application?

It depends on how the environment variables are managed. If they come from a ConfigMap or Secret, I update the corresponding resource and then ensure that the workload is restarted or otherwise refreshed so that the new environment is loaded by newly created containers. If the value is directly defined in the Deployment, I update the Deployment specification and Kubernetes performs a rollout when the pod template changes. I then monitor rollout status and validate that the application is using the new configuration.

---

# 🐳 Docker

## 21. What is the difference between CMD and ENTRYPOINT?

`ENTRYPOINT` defines the main executable that the container is intended to run, while `CMD` provides default arguments or a default command. In practice, I use ENTRYPOINT when I want the container to behave like a specific executable and CMD when I want to provide defaults that can be overridden easily. They can also be used together, where ENTRYPOINT defines the executable and CMD supplies its default arguments.

---

## 22. What is a multi-stage Docker build and why would you use it?

A multi-stage Docker build allows me to use separate build and runtime stages in the same Dockerfile. For example, I can compile a Java application in a Maven build image and then copy only the generated JAR into a lightweight runtime image. This keeps build tools and source code out of the final image, reducing image size and attack surface. It also makes deployments faster and improves container security.

---

## 23. How do you reduce the size of a Docker image?

I first inspect the image and identify unnecessary layers and packages. I use a suitable lightweight base image, multi-stage builds, `.dockerignore`, and combine related commands where appropriate. I avoid installing unnecessary tools in the runtime image and copy only the artifacts required to run the application. I also make sure package caches and temporary files are not unnecessarily retained in the final image.

---

## 24. What happens when a Docker container exits?

A container exists as long as its main process, PID 1, is running. When that process exits, the container stops. Docker does not automatically restart it unless a restart policy or an external orchestrator such as Kubernetes is configured to do so. I check the container's exit code and logs to understand why it stopped.

---

## 25. How do you troubleshoot a container that is running but the application is not responding?

I first check the container logs and inspect the running process. Then I verify that the application is listening on the expected port inside the container and that the Docker port mapping is correct. I test connectivity from inside the container and from the host. I also check application configuration, environment variables, dependencies, network connectivity, firewall rules, and whether the application is bound only to localhost instead of `0.0.0.0`.

---

## 26. What is the difference between a Docker volume and bind mount?

A Docker volume is managed by Docker and is generally preferred when I want persistent container data without managing the host path directly. A bind mount maps a specific host filesystem path into the container, giving me more direct control over the host files. Volumes are commonly used for application persistence, while bind mounts can be useful during development or when a specific host directory must be shared.

---

## 27. How do you check container logs?

I use `docker logs <container-name-or-id>` to inspect the standard output and error generated by the container. I may use options such as `-f` to follow logs or `--tail` to limit the output. For production workloads managed by Kubernetes, I normally use Kubernetes logging mechanisms and centralized logging rather than depending only on local Docker logs.

---

## 28. What is the difference between a Docker image and container?

A Docker image is an immutable package containing the application code, dependencies, libraries, and filesystem layers required to create a container. A container is a running or stopped instance created from that image. I can create multiple containers from the same image, with each container having its own runtime state while sharing the underlying image layers.

---

# ⚙️ Jenkins / CI-CD

## 29. Your Jenkins pipeline is failing. How will you troubleshoot it?

I start by identifying the exact stage and error message where the pipeline failed rather than rerunning it blindly. I check the Jenkins console logs, recent code changes, agent availability, credentials, environment variables, dependency or Maven failures, Docker build issues, and external service connectivity. If the failure is related to deployment, I separately validate the artifact, image, Kubernetes resources, and deployment events. Once I identify the root cause, I fix it, rerun the appropriate stage or pipeline, and verify the final deployment.

---

## 30. What happens if a Jenkins agent goes offline during a build?

The build can become interrupted or remain waiting depending on the stage and pipeline configuration. I first check whether the agent itself is unavailable because of infrastructure, network, resource exhaustion, or a Jenkins agent/service issue. I inspect the Jenkins node status and logs and verify connectivity between the controller and agent. If another suitable agent is available, the workload may be scheduled there depending on the pipeline configuration. For production CI/CD, I prefer reliable and scalable agents rather than depending on a single machine.

---

## 31. How do you securely store credentials in Jenkins?

I use the Jenkins Credentials Store rather than hardcoding passwords, tokens, or keys inside a Jenkinsfile. Credentials can be referenced through credential IDs and injected only into the required pipeline stage. I also follow least-privilege access and avoid printing secrets in console logs. For more mature environments, Jenkins can integrate with external secret-management systems so sensitive credentials are not unnecessarily stored directly in Jenkins.

---

## 32. What is the difference between Declarative and Scripted Pipeline?

Declarative Pipeline uses a structured and predefined syntax with sections such as `pipeline`, `stages`, `steps`, `environment`, and `post`, which makes it easier to read and maintain. Scripted Pipeline is Groovy-based and provides more programming flexibility for complex logic. For most standard CI/CD pipelines, I prefer Declarative Pipeline because it provides a clear structure while still allowing scripting where required.

---

## 33. How do you implement manual approval before production deployment?

I use a Jenkins `input` step between the deployment stages. For example, after successful build, testing, security scanning, and staging deployment, the pipeline pauses and requests approval from an authorized user or group before production deployment. I also configure appropriate permissions and timeout behavior so that an unattended pipeline does not remain blocked indefinitely.

---

## 34. How do you handle rollback if a production deployment fails?

My rollback approach depends on the deployment strategy. With Kubernetes Deployments, I can use the previous deployment revision and perform a rollout undo. If the issue is related to the application image, I can redeploy the previously known-good image. Before rollback, I assess the impact and confirm the previous version. After rollback, I monitor application health, logs, metrics, and user-facing traffic to ensure service has actually recovered.

---

## 35. How do you pass environment-specific variables in a pipeline?

I keep environment-specific configuration separate from the pipeline's core logic. Jenkins parameters, environment blocks, credentials, configuration files, or external configuration systems can be used depending on the requirement. For Kubernetes deployments, I commonly manage environment-specific values through Helm values files or environment-specific manifests. Sensitive values are always handled through credentials or secret-management mechanisms rather than being committed to Git.

---

## 36. What will you do if the pipeline is successful but the application is not deployed correctly?

A successful Jenkins pipeline only confirms that the configured pipeline steps completed successfully; it does not necessarily prove that the application is healthy. I first verify 

# 🚀 DevOps Production Interview Questions & Answers

## 1. Explain the complete CI/CD pipeline flow from code commit to production deployment.

In my projects, the CI/CD pipeline starts when a developer pushes code to Git or raises a pull request. A webhook triggers Jenkins or GitHub Actions, which checks out the latest code and starts the CI process. I first run code compilation and unit tests, and for Java applications I use Maven for the build. Then I perform code-quality and security checks using tools such as SonarQube and Trivy, depending on the project. After successful validation, I build a Docker image and tag it with a meaningful version or commit ID rather than relying only on `latest`. The image is pushed to a container registry such as ECR or Docker Hub. For deployment, Kubernetes manifests or Helm charts are updated with the new image version, and the application is deployed to the target environment, such as EKS. Kubernetes performs the rollout and health checks, while monitoring tools such as CloudWatch, Prometheus and Grafana help verify application health. For production, I normally include approval gates, proper environment separation, rollback capability and post-deployment validation. So overall, the flow is **Code Commit → Webhook → CI Build → Unit Tests → Code Quality/Security Scan → Docker Build → Image Registry → Deployment → Health Checks → Monitoring → Rollback if required**.

---

## 2. Your deployment succeeded, but users are getting 500 errors. How would you troubleshoot it?

If the deployment is showing as successful but users are receiving HTTP 500 errors, I would not assume that the deployment itself is healthy. I would first identify whether the issue is affecting all users or only a particular endpoint or percentage of traffic. Then I would check the application logs from the affected pods and look for exceptions, stack traces, configuration errors or dependency failures. I would verify the Kubernetes pod status, readiness and liveness probes, service endpoints and ingress or load-balancer configuration. I would also check whether there were any configuration or environment-variable changes during deployment, particularly database URLs, credentials, API endpoints or application properties. Next, I would verify connectivity to dependent services such as databases or external APIs. I would correlate the error timestamp with deployment and infrastructure logs. If the issue started immediately after the deployment and the previous version was healthy, I would consider rolling back to the last known-good version while continuing the investigation. After identifying the root cause, I would fix it, redeploy through the pipeline and perform proper validation before closing the incident.

---

## 3. A Kubernetes pod is continuously restarting. How would you identify the root cause?

When a pod continuously restarts, I first check the pod status and events to understand whether it is a `CrashLoopBackOff`, an image problem, a probe failure or an infrastructure issue. I would inspect the current container logs and also use the previous-container logs because the container may have already crashed. Then I would describe the pod and check Kubernetes events for messages related to failed probes, OOMKilled, scheduling issues or configuration problems. I would verify the container's exit code and reason for termination. If it is `OOMKilled`, I would investigate memory usage and container limits. If the application is exiting by itself, I would check application logs and startup configuration. For liveness or readiness probe failures, I would verify the endpoint, port, initial delay and timeout settings. I would also check ConfigMaps, Secrets, mounted volumes and dependent services. My approach is to correlate the restart time with logs and Kubernetes events rather than simply restarting the pod repeatedly. Once the root cause is identified, I fix the underlying issue and monitor the rollout to ensure the pod remains stable.

---

## 4. How does Kubernetes DNS work, and what happens when one service tries to communicate with another?

Kubernetes provides an internal DNS service, commonly CoreDNS, which allows applications to communicate using service names instead of hardcoded IP addresses. When I create a Kubernetes Service, DNS records are automatically created for that service. For example, if I have a service called `payment-service` in the `production` namespace, another pod can normally communicate with it using `payment-service`, or by using the fully qualified DNS name such as `payment-service.production.svc.cluster.local`. The application sends the request to that DNS name, and the pod's DNS configuration forwards the query to CoreDNS. CoreDNS resolves the service name to the Kubernetes Service IP. The Service then routes the request to one of its healthy backend pods based on its selector and endpoints. This gives us service discovery and allows pods to communicate without knowing individual pod IP addresses, which can change frequently.

---

## 5. What is the difference between Rolling, Blue-Green and Canary deployments? When would you use each?

A **Rolling deployment** gradually replaces the old application instances with the new version. It is commonly used with Kubernetes because it avoids taking the entire application offline and allows us to control how many replicas are updated at a time. A **Blue-Green deployment** maintains two environments: Blue represents the current production version and Green represents the new version. Once Green is fully tested, traffic is switched from Blue to Green, making rollback relatively quick. A **Canary deployment** sends only a small percentage of users or traffic to the new version initially, while the majority continues using the stable version. I would use Rolling deployments for normal application releases, Blue-Green when I need a clean environment and fast traffic switching or rollback, and Canary when I want to validate a release gradually using real production traffic and metrics before increasing the traffic percentage.

---

## 6. During a Canary deployment, error rates suddenly increase. How would you prevent the issue from reaching 100% of users?

During a Canary deployment, I would define success criteria before increasing traffic, such as HTTP 5xx rate, latency, CPU or memory usage and application-specific metrics. If the error rate suddenly increases, I would immediately stop the traffic progression so that the new version does not receive additional users. If the deployment is automated, the pipeline should have an automated analysis or monitoring gate that pauses or aborts the rollout when the defined thresholds are breached. I would compare the Canary version against the stable version using logs and metrics to identify what changed. If the issue is confirmed to be caused by the new release, I would route traffic back to the stable version and roll back the Canary. After fixing the problem, I would deploy a corrected version and repeat the Canary process with gradual traffic increases. The key principle is **detect early, stop traffic progression, isolate the faulty version and rollback quickly**.

---

## 7. Terraform says the infrastructure has changed manually. How would you identify and handle the drift?

When Terraform reports that infrastructure has changed outside Terraform, I first run `terraform plan` to understand exactly what differs between the Terraform configuration, state and actual infrastructure. I would identify whether the change is related to networking, security groups, EC2 configuration, IAM, Kubernetes resources or another component. I would then verify the actual AWS resource configuration through the AWS console or CLI and determine whether the manual change was intentional or accidental. If the manual change should not exist, I would allow Terraform to restore the configuration defined in code. If the manual change is valid and needs to become permanent, I would update the Terraform code accordingly and run the plan again before applying it. If a resource exists in AWS but is not managed by Terraform, I may use `terraform import` where appropriate. I also prefer controlling infrastructure through pull requests and Terraform pipelines to minimize future manual changes. The important thing is that I don't blindly run `terraform apply`; I first understand the drift and its impact.

---

## 8. Your Docker image is 2 GB and takes several minutes to deploy. How would you optimize it?

I would first inspect the image layers to identify which layers are consuming most of the space. Then I would use a smaller base image where it is compatible with the application. For example, instead of using a large general-purpose image, I may use a slim or minimal runtime image. I would use a multi-stage Docker build so that compilation tools, Maven dependencies and other build-time components remain in the builder stage and are not copied into the final runtime image. I would also optimize the Dockerfile ordering so that frequently changing application files do not unnecessarily invalidate dependency layers. I would use a proper `.dockerignore` to prevent files such as `.git`, local build artifacts, logs and unnecessary documentation from entering the build context. I would remove unnecessary packages and caches and ensure that only the required runtime artifacts are included. After optimization, I would verify the image size and deployment time and make sure functionality has not been affected.

---

## 9. CPU and memory look normal, but application response time has increased significantly. What would you investigate?

If CPU and memory are normal but latency has increased, I would investigate beyond basic infrastructure utilization. I would first check application logs and distributed tracing if available to identify where the request is spending time. I would look at database query latency, connection-pool exhaustion, slow external API calls, network latency and load-balancer metrics. I would also check whether the application is waiting for locks, threads or connections even though overall CPU and memory utilization appear normal. On Kubernetes, I would verify service endpoints, pod distribution, readiness status and any recent configuration changes. I would compare the current latency with historical metrics to identify when the degradation started and correlate that with deployments or infrastructure changes. I would also check whether traffic patterns or specific API endpoints have changed. The goal is to identify the bottleneck in the complete request path rather than assuming that normal CPU and memory means the infrastructure is healthy.

---

## 10. How would you configure a default data source so newly created Grafana panels automatically use it?

In Grafana, I would configure the required data source and mark it as the **default data source**. For example, if Prometheus is being used for Kubernetes monitoring, I would add Prometheus under the Grafana data-source configuration and select the option to make it the default. Once configured, newly created panels will automatically select that data source unless a different source is explicitly chosen. In a production environment, I would preferably manage Grafana configuration through provisioning or configuration-as-code rather than manually configuring every dashboard. This makes the setup repeatable across environments and avoids configuration drift. I would also validate that Grafana can successfully connect to the data source and query the required metrics before considering the configuration complete.

---

## 11. How would you configure an L7 load balancer for multiple microservices?

For multiple microservices, I would use an L7 load balancer such as an AWS Application Load Balancer because it supports HTTP and HTTPS Layer-7 routing. I would normally expose the Kubernetes workloads through an Ingress or AWS Load Balancer Controller. I can then define host-based or path-based routing rules. For example, `/users` can route to the user service, `/orders` to the order service and `/payments` to the payment service. I would configure HTTPS using a valid TLS certificate, typically through AWS Certificate Manager, and configure appropriate health checks for each target group. I would also consider security groups, access logging, WAF where required, timeouts and appropriate backend health checks. This approach allows multiple microservices to share the load balancer while routing requests to the correct backend service based on the HTTP request.

---

## 12. How would you securely manage database passwords, API keys and other secrets in a Kubernetes environment?

I would avoid storing passwords or API keys directly inside Docker images, source-code repositories or plain Kubernetes manifests. For Kubernetes workloads, I can use Kubernetes Secrets, but for production I prefer integrating Kubernetes with a dedicated secret-management system such as AWS Secrets Manager or another approved secrets manager. In AWS environments, applications can retrieve secrets securely using appropriate IAM permissions, and with EKS I can use mechanisms such as the Secrets Store CSI Driver where applicable. I would follow least-privilege access so that a workload receives only the secrets it actually needs. Secrets should also be encrypted at rest and protected through appropriate IAM and access controls. I would ensure that secrets are not exposed in CI/CD logs and avoid printing environment variables containing sensitive values. I would also establish a rotation process for database credentials and API keys. The main principle is to keep secrets outside the application code and control access through identity, encryption and least privilege.

---

## 13. Production is down at 2 AM. What is your approach from detection → investigation → mitigation → RCA?

During a production outage, my first priority is restoring service rather than immediately trying to find the perfect root cause. I would acknowledge the alert, assess the impact and identify which services or users are affected. I would check dashboards, application logs, Kubernetes status, load-balancer health, recent deployments and infrastructure metrics to quickly narrow down the problem. If a recent deployment caused the outage and rollback is safe, I would roll back to the last known-good version. Otherwise, I would apply the safest mitigation available, such as scaling a service, replacing unhealthy instances or correcting a configuration issue. Throughout the incident, I would communicate the status clearly to the relevant teams and stakeholders. Once the service is restored, I would perform a detailed RCA using logs, metrics, deployment history and timeline information. The RCA should explain the root cause, impact, detection gap, resolution and concrete preventive actions such as better monitoring, testing, automation or deployment safeguards. I focus on improving the system rather than assigning blame.

---

## 14. Your application suddenly receives 10x normal traffic. How would you design the infrastructure to handle it?

I would design the application with horizontal scalability and avoid depending on a single server. At the AWS layer, I would use a load balancer to distribute traffic across multiple healthy instances or Kubernetes pods. In EKS, I would configure Horizontal Pod Autoscaling based on appropriate metrics and ensure that the cluster itself can scale when additional nodes are required. I would use Cluster Autoscaler or Karpenter depending on the architecture and organizational standards. For databases, I would identify whether the workload is read-heavy, write-heavy or connection-heavy and consider appropriate scaling, read replicas or caching where applicable. I would also use services such as CloudFront or caching mechanisms for suitable workloads to reduce unnecessary requests reaching the backend. I would monitor request rate, latency, error rate, pod count, node utilization and database performance. I would also test the architecture through load testing before a major traffic event. The goal is to make scaling automatic while ensuring that downstream dependencies such as databases can also handle the increased load.

---

## 15. You have automated everything, but deployments are still failing frequently. What would you investigate?

If deployments are automated but still fail frequently, I would investigate the complete delivery process instead of assuming the automation itself is the problem. I would first analyze pipeline failure history and categorize failures into build failures, test failures, security scans, Docker builds, registry issues, infrastructure problems and Kubernetes deployment failures. I would check whether failures are deterministic or intermittent because flaky tests, unstable dependencies and network-related issues can create unreliable pipelines. I would also review resource limits, Jenkins agents, dependency versions, credentials, artifact availability and external service dependencies. For Kubernetes deployments, I would verify manifests, Helm values, probes, resource requests and limits and configuration changes. I would also check whether the pipeline is deploying untested or inconsistent artifacts across environments. Once the recurring failure patterns are identified, I would fix the root causes and add validation or automated checks to prevent the same failures from reaching later stages. For me, successful DevOps automation is not just about having a pipeline—it is about making the pipeline **reliable, repeatable, observable and capable of safely recovering from failures**.

---

# 🔥 Quick Interview Summary

For production-level DevOps scenarios, my general troubleshooting approach is:

**Detect → Assess Impact → Check Recent Changes → Check Logs & Metrics → Identify the Failing Layer → Mitigate → Validate → Root Cause Analysis → Prevent Recurrence**

I avoid making assumptions based on a single metric. I correlate **application logs, infrastructure metrics, Kubernetes events, deployment history and user impact** to identify the actual problem.

For deployments, I focus on:

**Build → Test → Scan → Package → Containerize → Push → Deploy → Health Check → Monitor → Rollback**

For production systems, my priorities are:

* **Availability**
* **Security**
* **Observability**
* **Automation**
* **Scalability**
* **Fast and safe rollback**
* **Root-cause prevention**

This approach reflects how I would handle DevOps responsibilities with around **4 years of hands-on experience**, while keeping production stability and controlled change as the primary focus.



# Production-Level DevOps Interview Questions & Answers

## AWS | Jenkins | Docker | Kubernetes | Terraform | CI/CD

### 1. Explain your production architecture end-to-end. Which AWS services do you use and why?

In my project, we follow a typical AWS-based application architecture where the application is deployed across multiple layers. The infrastructure is hosted in AWS, with services such as VPC, EC2, ALB, S3, IAM, CloudWatch, RDS and EKS depending on the application requirement. The VPC provides network isolation with public and private subnets, route tables, security groups and NAT/Internet Gateway. For containerized workloads, we use Docker images and deploy them on Kubernetes through EKS. The ALB acts as the entry point for HTTP/HTTPS traffic and distributes requests to the application workloads. S3 is used for object storage such as application artifacts, logs or static files, while RDS is used for relational database requirements. IAM controls access to AWS resources, and CloudWatch is used for monitoring, logs and alarms. From the DevOps side, the code goes through Git, Jenkins CI/CD, Maven build, security/quality checks, Docker image creation and deployment to the target environment. The overall architecture is designed around availability, security, scalability and controlled deployments.

---

### 2. Where do you use EC2? Why EC2 instead of ECS, EKS or Lambda?

I use EC2 mainly when I need more direct control over the operating system, compute resources, networking and installed dependencies. For example, EC2 can be used for Jenkins servers, application workloads or supporting infrastructure where we need OS-level access. I would choose EC2 when the workload requires persistent server-level configuration or when migrating an existing application that is not yet containerized. For containerized microservices, I would prefer EKS because Kubernetes provides orchestration, scaling, service discovery and deployment management. ECS can also be a good choice when we want AWS-managed container orchestration with less Kubernetes complexity. Lambda is more suitable for event-driven, short-running serverless workloads where we don't need to manage servers. So my choice depends on the workload rather than using EC2 everywhere.

---

### 3. Where do you use S3? What data is stored there and how is it secured?

In my projects, S3 can be used for storing application artifacts, static content, backups, logs or other object-based data. For example, Terraform remote state can also be stored in an S3 bucket, with appropriate state-locking mechanisms depending on the Terraform setup. From a security perspective, I keep the bucket private and avoid public access unless there is a specific business requirement. I use IAM policies and bucket policies to control access and follow the principle of least privilege. I also enable encryption at rest, preferably using SSE-S3 or SSE-KMS depending on the security requirement. For sensitive or critical data, I would also enable versioning, access logging where required, lifecycle policies and monitoring. I make sure applications access S3 through IAM roles rather than hardcoded AWS access keys.

---

### 4. An EC2 application becomes slow. How do you troubleshoot CPU, memory, disk and network?

I start by identifying whether the issue is limited to one instance or affecting multiple instances. I check CloudWatch metrics for CPU utilization, network traffic, disk-related metrics and application-level indicators. On the server, I use Linux commands such as `top`, `free`, `df`, `du`, `iostat` and `vmstat` to understand CPU, memory and disk usage. I check whether the disk is full, whether there is excessive I/O wait, whether a process is consuming abnormal resources and whether there is memory pressure or swapping. For networking, I check packet flow, network utilization, security groups, connectivity to dependent services and application response times. I also review application and system logs around the time the issue started. Once I identify the bottleneck, I take the appropriate action, such as restarting a faulty process, cleaning disk space, scaling the instance, fixing an application issue or increasing capacity. I then monitor the metrics again to confirm that performance has recovered.

---

### 5. Users are getting 502 errors through an ALB. How do you troubleshoot?

For an ALB 502 error, I first determine whether the problem is between the client and ALB or between the ALB and backend target. I check the ALB target group and verify the health status of the registered targets. Then I verify the listener configuration, target group port, protocol and health-check configuration. If the backend is running on EC2 or Kubernetes, I verify that the application is actually listening on the expected port and is reachable from the ALB. I check security groups and network connectivity as well. I also review ALB access logs and application logs to identify whether requests are reaching the backend. If it is an EKS workload, I additionally check the Kubernetes Service, Ingress configuration, endpoints and Pods. I would also check whether the application is closing connections unexpectedly or returning invalid responses. After fixing the root cause, I validate the target health and test the application through the ALB URL before considering the incident resolved.

---

### 6. How is IAM managed in your project? How do applications access AWS without storing access keys?

We follow least-privilege access wherever possible. Users and teams are given only the permissions required for their responsibilities, and applications should not have long-lived AWS access keys stored in source code or configuration files. For EC2, applications can use an IAM instance profile or role. In EKS, workloads can use IAM roles for service accounts or the newer EKS Pod Identity approach, depending on the setup. This allows the application to obtain temporary credentials automatically. For CI/CD tools such as Jenkins, I use an IAM role where possible or securely managed credentials when role-based access is not available. I also regularly review permissions and avoid using administrator-level access for normal application operations. The main objective is to eliminate hardcoded credentials and provide controlled, auditable access to AWS resources.

---

### 7. Explain your CI/CD flow from Git commit to production.

My CI/CD flow starts when a developer pushes code to the Git repository. A webhook triggers Jenkins, which starts the pipeline. The pipeline first checks out the required branch and performs the build using Maven for Java applications. We then run unit tests and quality checks such as SonarQube, and security scanning can be integrated using tools such as Trivy or other DevSecOps scanners. After a successful build, the application artifact can be published to Nexus where required. For containerized applications, the Docker image is built and tagged with an appropriate version or commit-based tag and pushed to the container registry. The deployment stage then updates the Kubernetes workload or the target environment. After deployment, I verify Pod status, application health, logs and endpoint availability. In production, I prefer controlled deployments with approvals where required, followed by monitoring through CloudWatch and Kubernetes/application metrics. This provides traceability from the original Git commit to the production deployment.

---

### 8. A Jenkins pipeline suddenly fails without a code change. What do you check?

If Jenkins fails without a code change, I first compare the current failed build with the last successful build. I check the exact stage and error message rather than immediately rerunning the pipeline. Then I verify Jenkins agent availability, disk space, CPU and memory because resource issues can cause unexpected failures. I check whether any plugin, JDK, Maven, Docker version or environment variable changed. I also verify external dependencies such as Git, Nexus, Docker registry, AWS or Kubernetes connectivity. If the failure is related to credentials, I verify whether the credential expired or its permissions changed. I check recent Jenkins configuration or plugin changes as well. If there is no obvious infrastructure issue, I reproduce the failing stage manually on the Jenkins agent. Once the root cause is identified, I fix the environment or dependency and rerun the build, making sure the pipeline itself remains reproducible.

---

### 9. Where do you securely store CI/CD passwords, tokens and API keys?

I never store passwords, API keys or tokens directly in the Jenkinsfile or Git repository. In Jenkins, I use the Jenkins Credentials store and reference credentials securely from the pipeline. Depending on the organization, secrets can also be managed using AWS Secrets Manager, HashiCorp Vault or another approved enterprise secrets-management solution. Access to the secrets is restricted according to the principle of least privilege. Sensitive values should also be masked in Jenkins console output so they are not exposed in logs. I also avoid passing secrets unnecessarily between pipeline stages and rotate credentials periodically. The important point is that credentials should be centrally managed, access-controlled, auditable and never hardcoded into application or pipeline code.

---

### 10. How do you build, tag, store and promote Docker images to production?

After a successful application build and quality checks, I create the Docker image using the application's Dockerfile. I avoid relying only on the `latest` tag because it doesn't provide reliable version traceability. Instead, I prefer immutable tags such as the Git commit ID, build number or application version. The image is scanned for vulnerabilities before being pushed to a container registry such as Amazon ECR or another approved registry. The same tested image should ideally be promoted across environments rather than rebuilding different images for each environment. For production, I deploy the exact image version that passed testing and validation. This provides traceability and makes rollback easier because I can identify and redeploy a previously validated image.

---

### 11. A container is Running, but the application isn't accessible. How do you troubleshoot?

A `Running` container only tells me that the container process hasn't stopped; it doesn't necessarily mean that the application is healthy or reachable. I first check the container logs to see whether the application started successfully. Then I verify which port the application is actually listening on inside the container and compare it with the Docker port mapping or Kubernetes Service configuration. I check whether the application is bound to the correct interface, because binding only to localhost can prevent external access. I also verify environment variables, configuration files and dependencies such as databases. If Kubernetes is involved, I check the Pod, Service, endpoints, readiness probe and network policies. I then test connectivity from inside the network or from another Pod. This helps me determine whether the problem is with the application itself, container networking or the external routing layer.

---

### 12. Where and why is Kubernetes used in your project?

Kubernetes is used for running and managing containerized applications, particularly when we have multiple services that need consistent deployment, scaling and service management. In AWS, EKS provides the managed Kubernetes control plane while we manage the workloads and required configurations. We use Kubernetes Deployments to manage application replicas, Services for internal connectivity and ConfigMaps/Secrets for configuration. Kubernetes also provides self-healing by recreating failed Pods and supports rolling deployments and scaling. For production workloads, this is useful because application availability and deployment consistency become easier to manage. Instead of manually managing individual containers on servers, Kubernetes gives us an orchestration layer for the complete application lifecycle.

---

### 13. A production Pod enters CrashLoopBackOff. What do you check?

When a Pod enters `CrashLoopBackOff`, I first check the Pod details and events using `kubectl describe pod` and review the container logs. I look for application startup errors, incorrect environment variables, missing configuration, dependency failures or invalid command/arguments. I also check the previous container logs because the current container may have already restarted. Then I verify ConfigMaps, Secrets, mounted volumes and service connectivity. I check whether the container is being killed due to an incorrect health probe or resource limits. If I see an OOMKilled status, I investigate memory consumption and resource limits. I also check whether the image version or deployment configuration changed in the latest release. Once I identify the cause, I fix the configuration or application issue, redeploy and monitor the Pod until it remains stable.

---

### 14. A Deployment needs 5 replicas, but only 3 are Ready. What do you investigate?

I first check the Deployment and ReplicaSet status to understand whether Kubernetes successfully created all five Pods. Then I check the status of each Pod and use events to identify scheduling, image-pull, resource or configuration problems. If two Pods are Pending, I investigate node capacity, CPU/memory requests, taints, affinity and scheduling constraints. If they are Running but not Ready, I check readiness probes and application health. I also check whether there is a problem pulling the container image or accessing Secrets and ConfigMaps. On the node side, I verify available resources and node health. Once the cause is identified, I correct the underlying issue rather than simply restarting Pods. Finally, I verify that all five replicas become Ready and that the application is receiving traffic correctly.

---

### 15. How do Kubernetes applications receive configuration and secrets?

For non-sensitive configuration, I use Kubernetes ConfigMaps. Examples include environment-specific application settings, URLs or feature configurations that are not confidential. For sensitive information such as passwords, tokens and credentials, I use Kubernetes Secrets or an external secrets-management solution such as AWS Secrets Manager depending on the architecture and security requirements. Applications can consume them through environment variables or mounted volumes. I make sure secrets are not committed to Git repositories in plain text. Access is controlled through Kubernetes RBAC and AWS IAM where applicable. In production, I also consider encryption and external secret-management solutions so that sensitive information is not unnecessarily stored or exposed within the application deployment process.

---

### 16. Where is Terraform used in your project? What infrastructure does it manage?

I use Terraform as Infrastructure as Code to provision and manage AWS infrastructure consistently. Depending on the project, Terraform can manage resources such as VPCs, subnets, route tables, security groups, EC2 instances, IAM roles, S3 buckets, RDS resources and EKS-related infrastructure. Instead of manually creating infrastructure through the AWS Console, we define the desired infrastructure in Terraform configuration files. Changes are reviewed through Git before being applied. I use variables and reusable modules where appropriate so that the same infrastructure patterns can be maintained across environments. Terraform also provides a clear history of infrastructure changes and helps reduce configuration inconsistencies between environments.

---

### 17. How does your team handle Terraform remote state, locking and concurrent changes?

For team-based Terraform usage, we store the Terraform state remotely rather than keeping it only on an engineer's local machine. In AWS environments, S3 is commonly used as the remote backend for state storage, with encryption and versioning enabled. State locking prevents multiple engineers or CI/CD jobs from modifying the same infrastructure simultaneously. Depending on the Terraform version and backend configuration, locking can be implemented using the supported locking mechanism for the chosen backend. We also use Git-based workflows so infrastructure changes are reviewed before applying them. In production, I prefer running Terraform through a controlled CI/CD process so that concurrent manual changes are minimized and there is a clear audit trail.

---

### 18. Someone manually changes Terraform-managed AWS infrastructure. How do you detect and handle the drift?

Terraform detects infrastructure drift during the planning phase by comparing the actual infrastructure with the desired configuration and the Terraform state. I would run `terraform plan` and review the proposed changes. If someone manually changed a Terraform-managed resource, Terraform will generally identify the difference and show what would need to change to bring the infrastructure back to the declared configuration. Before applying anything, I verify whether the manual change was intentional. If it was an approved change, I update the Terraform code so the configuration becomes the source of truth. If it was unauthorized, I revert it through Terraform after confirming the impact. I avoid blindly running `terraform apply` in production because I first need to understand why the drift happened and whether restoring the declared configuration could cause an outage.

---

### 19. A new production release causes errors. How do you safely roll back and verify recovery?

If a new release causes production errors, my first priority is to reduce customer impact. I check application health, error rates, logs and the deployment history to confirm that the problem correlates with the new release. If the previous version is known to be stable, I roll back to the last known-good version using the deployment mechanism. With Kubernetes, for example, we can use the Deployment rollout history and rollback capabilities or redeploy the previously validated image tag. After rollback, I verify that Pods become Ready and that traffic is successfully reaching the application. I then test critical application functionality and monitor metrics, logs and error rates to confirm recovery. After stabilization, I perform root-cause analysis and document the issue before attempting another release.

---

### 20. Production is down, but EC2 instances and Pods look healthy. What do you check next?

If the compute layer looks healthy but users cannot access the application, I move up the stack instead of assuming the infrastructure is fine. I check the ALB or load balancer health, listeners, target groups and routing configuration. Then I verify DNS resolution and whether the domain is pointing to the correct endpoint. For Kubernetes, I check Services, Ingress resources, endpoints and network policies. I also check security groups, NACLs and any recent networking changes. After that, I investigate dependent services such as databases, APIs, DNS, authentication services or external integrations. I review CloudWatch, ALB access logs and application logs to identify where the request is failing. The objective is to trace the request path from the user through DNS, load balancer, Kubernetes networking and application dependencies until I find the actual failure point.

---

### 21. Explain one production issue you handled: root cause → fix → verification → prevention.

One production issue I worked on was related to an OpenSearch cluster where the cluster entered a yellow state and a significant number of replica shards remained unassigned. The cluster had two data nodes, and resource utilization, particularly CPU, became very high as the workload increased. I first checked the clu


# 🚀 DevOps Production Troubleshooting Scenarios

## Introduction

For a DevOps Engineer with around 4 years of experience, production troubleshooting is not only about knowing commands. The interviewer wants to understand how I approach an incident, how I collect evidence, how I identify the most likely root cause, and how I choose a safe recovery action.

My general approach is:

**Understand the impact → Establish what changed → Gather evidence → Form a hypothesis → Take the safest action → Verify the result → Prevent recurrence**

---

# 1️⃣ Deployment Succeeded, But Traffic Is Still Going to the Old Version

### Question

> A deployment succeeded, but traffic is still going to the old version. Explain exactly where you start debugging.

### Answer

I would first confirm whether the deployment actually created and is serving the new application version. I would check the Deployment, ReplicaSets, Pods, container image and application version exposed by the application. In Kubernetes, I would start with commands such as `kubectl rollout status deployment/<name>`, `kubectl get pods`, and `kubectl describe deployment <name>`. I would verify that the new ReplicaSet has the expected number of ready Pods and that those Pods are running the new image.

If the new Pods are healthy, I would move one layer up and check the Kubernetes Service. I would verify the Service selector and compare it with the labels on the Pods. A very common issue is that the Service is still selecting old Pods because of incorrect or unchanged labels. I would also inspect the Service endpoints or EndpointSlices to confirm which Pod IPs are actually receiving traffic.

After that, I would check the Ingress or load balancer configuration. I would verify whether traffic is being routed to the correct Service, target group, port, or backend. If the environment uses blue-green or canary deployment, I would specifically check whether the routing rule, weight, or selector has actually been switched to the new version.

Finally, I would test the application directly against both the old and new Pods and compare the response version. I would also consider caching at the CDN, reverse proxy, or application layer if only some users are seeing the old version. My goal would be to identify exactly where the traffic path is still pointing to the old version rather than simply restarting the Pods.

---

# 2️⃣ Kubernetes Pods Are Healthy, But Users Receive 504 Errors

### Question

> A Kubernetes application is healthy according to `kubectl get pods`, but users report 504 errors. Walk me through your troubleshooting flow.

### Answer

I would first understand where the 504 is being generated. A 504 usually indicates that a proxy or gateway did not receive a response from its upstream within the expected time. Therefore, `kubectl get pods` showing `Running` and `Ready` does not prove that the complete request path is healthy.

I would start from the user-facing layer and move inward: **Load Balancer → Ingress → Service → Endpoints → Pod → Application → Dependencies**. I would check the load balancer or Ingress logs to identify whether the timeout is happening between the proxy and the backend. Then I would verify the Ingress configuration, Service ports, target ports and endpoints.

Next, I would test the Service from inside the cluster using `curl` or a temporary debugging Pod. If the Service responds quickly internally but users still receive 504s, I would focus on the Ingress, load balancer, network path, timeout configuration, or TLS layer. If the Service itself is slow, I would investigate the application.

I would then check application logs and metrics for increased response time, thread exhaustion, connection-pool exhaustion, CPU throttling, memory pressure, or slow database/API calls. I would also compare successful and failed requests. For example, if application requests are taking 60 seconds while the proxy timeout is 30 seconds, increasing the timeout might hide the symptom, but the real issue could be a slow database query.

So I would not assume that healthy Pods mean a healthy application. I would trace the request through every layer and use the evidence to identify where the timeout is occurring.

---

# 3️⃣ AWS Bill Spiked 3x Overnight

### Question

> Your AWS bill spiked 3x overnight. No deployments happened. What’s your step-by-step response?

### Answer

I would first treat this as both a **cost and potential security incident**. I would start with AWS Cost Explorer and compare the current spend with the previous day and previous period. I would identify which AWS service, account, region, and usage type caused the increase instead of assuming that EC2 is responsible.

Once I identify the service, I would investigate the corresponding resources and usage. For example, if EC2 cost increased, I would check whether new instances were launched, whether an Auto Scaling Group scaled unexpectedly, or whether expensive instance types were running. For EBS, I would check newly created volumes and snapshots. For data transfer, I would investigate unusual cross-region or internet traffic. For NAT Gateway costs, I would look for unexpected data processing.

Because there were no deployments, I would also investigate operational and security possibilities. I would review CloudTrail for unexpected resource creation or configuration changes and check IAM activity for suspicious access. I would look for resources created in unexpected regions or accounts and investigate whether credentials were compromised.

I would avoid deleting resources blindly because some resources may be legitimate and production-critical. I would first identify the exact source of the cost increase, contain any suspicious activity if required, and then take the safest corrective action. After resolving it, I would add cost alerts, budgets, anomaly detection and appropriate resource controls so that a similar increase is detected much earlier.

---

# 4️⃣ CI/CD Pipeline Takes 40+ Minutes

### Question

> CI/CD pipeline is taking 40+ minutes. Your CTO wants it under 10 minutes without adding hardware. What will you optimize?

### Answer

I would first measure where the 40 minutes are actually being spent rather than optimizing randomly. I would break the pipeline into stages such as source checkout, dependency installation, build, unit tests, static analysis, security scanning, Docker build, image push and deployment. I would identify the slowest stages using pipeline timing.

Then I would look for opportunities to run independent tasks in parallel. For example, unit tests, linting and some security checks may be able to run concurrently. I would also introduce caching for package dependencies, Docker build layers and other reusable artifacts where appropriate.

If dependency installation is taking several minutes, I would check whether dependencies are being downloaded from scratch on every build. For Docker builds, I would optimize the Dockerfile, use multi-stage builds and improve layer caching. I would also check whether the pipeline is rebuilding components unnecessarily.

For tests, I would identify slow or redundant tests and consider parallel execution or test splitting. For security and quality tools, I would determine whether every scan truly needs to run synchronously on every pipeline.

I would also look at deployment waits, unnecessary polling and repeated Git operations. My goal would not simply be to make one command faster; I would remove unnecessary work, parallelize independent work, cache reusable work and optimize the critical path.

---

# 5️⃣ Everything Is GREEN, But the System Is Slow

### Question

> An SRE says infrastructure is stable, the development team says the system is slow, and monitoring shows everything is GREEN. Who do you believe — and what do you check first?

### Answer

I would not immediately choose one team over another. I would trust the **user impact and the evidence**. If users are experiencing slowness, then something is wrong even if the current dashboards are green. Green monitoring only tells me that the monitored metrics are within their configured thresholds; it does not prove that the entire user experience is healthy.

I would first define what "slow" means. I would identify which API, endpoint, transaction or user journey is affected and compare current latency with the historical baseline. I would check metrics such as p50, p95 and p99 latency rather than looking only at average latency because averages can hide slow requests.

Then I would trace the request through the application and its dependencies. I would check application logs, distributed traces if available, database latency, external API calls, cache performance, connection pools, CPU throttling and network latency.

I would also verify whether monitoring is missing an important signal. For example, CPU may be normal while database queries are taking longer, or average latency may be green while p99 latency has significantly increased.

So I would not ask **"Who is right?"**. I would ask **"What does the evidence show?"** and work with both teams to isolate the bottleneck.

---

# 6️⃣ Terraform Apply Fails Because of Drift

### Question

> Terraform apply is failing due to drift, but the infrastructure is currently live and critical. How do you fix it without causing downtime?

### Answer

I would first avoid making changes directly to production until I understand the drift. I would run `terraform plan` and carefully compare the Terraform state, configuration and actual infrastructure. I would identify exactly which resource has drifted and determine whether the change was intentional or accidental.

If someone manually changed the infrastructure, I would determine whether the current live configuration is the desired state. If the live configuration is correct, I may update the Terraform configuration to match it and refresh or reconcile the state as appropriate. If the manual change is incorrect, I would plan how to bring the resource back under Terraform management safely.

For an important production resource, I would not blindly run `terraform apply` just to make the plan green. I would review the plan for destructive changes, replacements, dependency changes and changes to networking or security settings.

I would test the correction in a lower environment whenever possible and use a controlled change window for production. If necessary, I would use Terraform import or state-management operations to reconcile resources without recreating them. The key principle is to make Terraform understand the existing infrastructure rather than accidentally destroying and recreating a live resource.

After reconciliation, I would run another plan and verify that there are no unexpected changes before applying anything.

---

# 7️⃣ Rollback Script Fails During a Production Outage

### Question

> Your rollback script fails during a production outage. You have 5 minutes before SLA breach. Walk me through your decision.

### Answer

During an active outage with only five minutes before an SLA breach, I would prioritize **service restoration and risk control** over finding the perfect long-term fix. I would quickly determine why the rollback script failed and whether the failure is preventing a known safe recovery path.

If the previous application version is known to be healthy, I would use an approved alternative rollback mechanism rather than repeatedly running a broken script. For example, in Kubernetes I could use the deployment revision history and perform a controlled rollback if that is safe and consistent with the deployment process.

However, I would first consider whether the rollback has database or configuration dependencies. If the failed deployment included a backward-incompatible database migration, blindly rolling back the application could make the outage worse.

I would communicate the incident status and recovery action while executing the safest available option. After traffic is restored, I would verify application health, error rates, user transactions and dependency connectivity.

Once the immediate incident is resolved, I would investigate why the rollback mechanism failed and improve it through testing, automation and failure simulations. A rollback mechanism should itself be tested as part of the deployment strategy rather than only during an emergency.

---

# 8️⃣ Secret Accidentally Committed to GitHub

### Question

> A secret was accidentally committed to GitHub. It has already been cloned. What are your next exact steps?

### Answer

I would assume that the secret is **compromised** as soon as it has been committed and cloned. My first priority would be to revoke or rotate the exposed credential immediately rather than relying only on removing the file from Git.

For example, if it is an AWS access key, I would disable or delete the exposed access key and create a replacement with the minimum required permissions. I would also review CloudTrail and other relevant logs to determine whether the credential was used. If it is a database password, API token or another secret, I would rotate it at the source and update the application securely.

After containment, I would remove the secret from the repository and its history using an appropriate Git history-cleaning process, then force-update the repository if required according to the team's procedures. However, removing it from Git history is not considered remediation by itself because someone may already have cloned or copied it.

I would also search for the secret across repositories, CI/CD systems, artifacts and configuration files. Finally, I would introduce secret scanning, pre-commit checks and proper secret management using services such as AWS Secrets Manager or another approved secret-management solution.

The important point is: **rotate first, clean the repository second**.

---

# 9️⃣ Kubernetes Upgrade Breaks CoreDNS in Production

### Question

> A Kubernetes cluster upgrade works in staging but corrupts CoreDNS in production. How do you approach patching and restoring service?

### Answer

I would first focus on restoring DNS because CoreDNS is a critical cluster dependency. I would determine whether the issue affects all workloads or only specific namespaces or nodes. I would check the CoreDNS Pods, logs, events, ConfigMap, Service and EndpointSlices, and verify whether the `kube-dns` Service is pointing to healthy CoreDNS Pods.

I would test DNS resolution from inside the cluster using a temporary debugging Pod. For example, I would test service-name resolution and external DNS resolution separately. This helps determine whether the problem is CoreDNS itself, the Kubernetes Service, networking, or upstream DNS.

Since staging worked, I would compare the staging and production environments carefully. I would look for differences in Kubernetes versions, CoreDNS versions, configuration, CNI plugin versions, node configuration, network policies and cluster-specific settings.

If the upgrade introduced the problem and a known safe recovery path exists, I would follow the organization's rollback or recovery procedure rather than experimenting directly in production. Depending on the exact failure, that might involve restoring a compatible CoreDNS configuration/version or correcting the affected component.

After DNS is restored, I would verify service discovery, external DNS resolution and critical application flows. Before attempting the upgrade again, I would reproduce the production-specific condition in a test environment and validate the upgrade sequence, compatibility and rollback procedure.

The key lesson is that **"it worked in staging" does not prove production compatibility**. I would identify the environmental difference that allowed the production failure.

---

# 🔟 Tell Me About a Failure You Introduced

### Question

> Tell me a real scenario where YOU introduced a failure in infrastructure. What happened, what did you learn, and what changed after?

### Answer

One example I would discuss is a configuration change I made during an infrastructure update where a change to a security or networking configuration unintentionally affected application connectivity. The change itself appeared straightforward, but after deployment, the application started experiencing connectivity issues with a dependent service. I first verified the impact and compared the timing of the issue with the infrastructure change. I then checked application logs, network connectivity, security-group rules and the affected resource configuration and identified that the new rule did not allow the required communication path.

My immediate priority was to restore service safely. I reverted the problematic change and verified that connectivity and application functionality had recovered. After the incident, I reviewed why the change was not caught before production. The main lesson for me was that infrastructure changes should not be evaluated only from a syntax or Terraform-plan perspective; I also need to validate the actual communication flow and application dependency.

After that incident, I became more disciplined about testing infrastructure changes in a lower environment, reviewing Terraform plans carefully, using smaller changes, validating security-group and network dependencies, and having appropriate peer review before production changes. Where possible, I also added automated validation to the deployment process.

I would not present the failure as something that never happened. The important part is that I understood the root cause, took ownership, restored the service, and changed the engineering process so the same class of failure was less likely to happen again.

---

# 🎯 Interview Framework

For production troubleshooting questions, I would structure my answer around these steps:

| Step                | What I Focus On                                 |
| ------------------- | ----------------------------------------------- |
| **1. Impact**       | Who is affected and how severe is it?           |
| **2. Timeline**     | When did the problem start?                     |
| **3. Changes**      | What changed before the issue?                  |
| **4. Evidence**     | Logs, metrics, events, traces and configuration |
| **5. Hypothesis**   | What does the evidence suggest?                 |
| **6. Action**       | What is the safest corrective action?           |
| **7. Verification** | How do I know the issue is resolved?            |
| **8. Prevention**   | How do we prevent it from happening again?      |

## 🔥 What Interviewers Are Looking For

At around 4 years of experience, I should avoid answers that only sound like:

> "I will check the logs."

Instead, I should explain:

> **What am I looking for in the logs? What hypothesis does that create? What will I check next? What action will I take based on the evidence? How will I verify the fix?**

That difference demonstrates **real troubleshooting experience rather than command memorization**.

---

## Quick Rule to Remember

### **Don't troubleshoot from the tool. Troubleshoot from the symptom.**

For example:

**504 Error**

→ Where is the 504 generated?
→ Is the backend reachable?
→ Are Service endpoints correct?
→ Is the application responding slowly?
→ Is a dependency slow?
→ What changed?
→ What evidence confirms the root cause?
→ What is the safest recovery?
→ How do I verify the user journey?

That is the mindset expected from a production-focused DevOps Engineer.



# 🚀 DevOps Interview Questions & Answers — 4 Years Experience

This README contains real-world, scenario-based DevOps interview questions with practical answers suitable for a **4 years experienced DevOps Engineer**. The focus is on troubleshooting, AWS, Kubernetes, CI/CD, monitoring, scalability, security, and production problem-solving.

---

## 1. Your system processes large-scale data pipelines and suddenly latency increases significantly. How would you debug this issue?

I would first identify when the latency started and compare the current behavior with the normal baseline. I would check monitoring dashboards for CPU, memory, disk I/O, network utilization, application latency, request rate, error rate, queue depth, and database performance. Then I would identify which component is introducing the delay, whether it is the application, message queue, database, network, or downstream service. I would check application and infrastructure logs around the incident time and correlate them with recent deployments or configuration changes. For example, if the processing queue has grown significantly, I would check whether consumers are slow or insufficient in number and scale them horizontally if required. If the database is the bottleneck, I would investigate slow queries, connections, locks, and resource utilization. After identifying the root cause, I would apply the fix, monitor the system, and document the incident. Finally, I would add appropriate alerts and capacity planning so that the same issue can be detected earlier.

---

## 2. Design a reliable and scalable system to process millions of URLs daily — Crawl → Process → Store.

For millions of URLs, I would design the architecture to be asynchronous and horizontally scalable. I would start with an ingestion layer that receives URLs and puts them into a message queue such as Amazon SQS or Kafka. The crawler workers would consume URLs from the queue and fetch the required content. Instead of running everything on a single server, I would deploy multiple workers using Kubernetes or EC2 Auto Scaling so that the crawler can scale based on queue depth and workload. The processed data could then be sent to another queue for processing workers. Depending on the data requirements, I could use Amazon S3 for raw data, DynamoDB or RDS for structured metadata, and OpenSearch if search capabilities are required. I would use Terraform to provision the infrastructure and CI/CD through Jenkins or GitHub Actions for deployments. For reliability, I would use multiple Availability Zones, retries with exponential backoff, dead-letter queues, health checks, autoscaling, monitoring, and centralized logging. I would also control concurrency and implement rate limiting so that the crawler does not overload external websites.

---

## 3. Can you share an example of a time when you proactively identified a problem or opportunity and took the initiative to address it without being asked?

In one of my projects, I noticed that deployments were taking longer than expected and developers were frequently waiting for manual deployment activities. I analyzed the existing process and found that several deployment steps were being performed manually, which also increased the possibility of human errors. I took the initiative to automate the process by creating a CI/CD pipeline using Jenkins. I integrated source-code checkout, build, testing, Docker image creation, security scanning, and deployment into the pipeline. I also introduced environment-specific configuration and proper rollback handling. As a result, deployments became more consistent and significantly faster, while manual intervention was reduced. It also gave the team better visibility into deployment status and failures. This experience taught me that as a DevOps engineer, I should not only solve assigned problems but also proactively identify opportunities to improve reliability, automation, and developer productivity.

---

## 4. A production application is down. How would you investigate and troubleshoot the issue?

I would treat this as a production incident and first determine the scope and impact of the outage. I would check monitoring systems to confirm whether the application is completely unavailable or only partially affected. Then I would check the load balancer, target health, application servers or Kubernetes pods, networking, DNS, database, and dependent services. I would review application and infrastructure logs and check whether there was any recent deployment, configuration change, infrastructure modification, or certificate issue. For example, if the load balancer is returning 5xx errors, I would check target health and backend application logs. If the application pods are unavailable, I would investigate pod status, events, resource usage, and recent deployment changes. If the database is unavailable, I would check connectivity, connections, CPU, storage, and database logs. If a recent deployment caused the outage, I would roll back to the last known good version to restore service quickly. After recovery, I would perform a proper root-cause analysis and implement preventive measures such as better monitoring, health checks, automated rollback, and improved deployment strategies.

---

## 5. A CI/CD pipeline suddenly starts failing. How would you identify the root cause and resolve it?

I would start by checking the exact stage and error message where the pipeline failed rather than rerunning it blindly. I would compare the failed execution with the last successful build and identify changes in source code, dependencies, build agents, Docker images, credentials, environment variables, or pipeline configuration. I would check whether the issue is related to Git checkout, dependency installation, unit tests, Docker build, security scanning, artifact publishing, or deployment. I would also verify whether credentials or tokens have expired and whether external services are available. If the failure is caused by a recent code change, I would work with the development team to fix it. If the issue is with the Jenkins agent or infrastructure, I would troubleshoot the agent and required tools. Once the root cause is identified, I would fix it, rerun the pipeline, and verify the complete deployment flow. I would also add validation or monitoring where appropriate to prevent similar failures.

---

## 6. An EC2 instance becomes unreachable. What steps would you follow to troubleshoot it?

I would first determine whether the issue is with SSH connectivity, the application, or the entire instance. From the AWS console, I would check the instance state, system status checks, instance status checks, CPU utilization, network metrics, and recent events. I would verify that the Security Group allows SSH on port 22 from the required source and that the Network ACL is not blocking the traffic. I would also verify the route table, subnet, Internet Gateway or NAT configuration, and whether the instance has a valid public IP or reachable private network path. If the instance is running but SSH is failing, I would investigate whether the SSH service is down, the server is out of memory, disk space is exhausted, or file permissions have changed. If the instance fails system status checks, I would investigate underlying infrastructure or networking issues. Depending on the situation, I could use AWS Systems Manager Session Manager, EC2 recovery mechanisms, or detach and inspect the root volume. I would also check logs and monitoring data to identify the root cause before restoring the service.

---

## 7. How would you troubleshoot a server where CPU utilization suddenly reaches 100%?

I would first confirm the CPU spike using monitoring tools such as CloudWatch, Prometheus, or system-level commands. On Linux, I would use commands such as `top`, `htop`, `ps`, and `pidstat` to identify which process is consuming the CPU. I would check whether the spike is caused by the application, a scheduled cron job, a runaway process, a deployment, or a sudden increase in traffic. I would correlate the CPU spike with application logs and traffic metrics. If a particular process is consuming excessive CPU, I would investigate why it is behaving that way rather than simply restarting it. If the workload has legitimately increased, I would consider horizontal scaling or increasing the instance capacity. If the issue is caused by a bug or inefficient process, I would fix the application or configuration. After resolving the immediate issue, I would configure appropriate CPU alerts and review capacity planning so that the problem can be detected before it affects users.

---

## 8. A deployment is successful, but users are experiencing errors. How would you investigate the issue?

A successful deployment only confirms that the deployment process completed; it does not guarantee that the application is functioning correctly. I would first check application health, HTTP status codes, error rates, latency, and logs. I would compare the new version with the previous working version and check whether the errors started immediately after deployment. I would verify configuration values, environment variables, Secrets, ConfigMaps, database connectivity, API dependencies, and network connectivity. I would also check the load balancer target health and Kubernetes readiness and liveness probes if the application is running on Kubernetes. If the issue is clearly related to the new release, I would roll back to the previous stable version to minimize user impact and then investigate the root cause. Once fixed, I would redeploy and validate the application using smoke tests and monitoring. To reduce future risk, I would introduce automated testing, health checks, canary or blue-green deployments, and automated rollback mechanisms.

---

## 9. How would you design a highly available and fault-tolerant application on AWS?

I would design the application using multiple Availability Zones so that failure of one AZ does not bring down the entire application. I would place the application behind an Application Load Balancer and deploy multiple application instances using EC2 Auto Scaling Groups or Kubernetes on EKS. The instances would be distributed across multiple AZs and configured with health checks so unhealthy instances are automatically replaced. For the database, I would use a highly available architecture such as Amazon RDS Multi-AZ, depending on the application requirements. Static content could be stored in S3 and delivered through CloudFront. I would use Route 53 for DNS and health-based routing where required. Security Groups, IAM roles, encryption, Secrets Manager, and least-privilege access would be used for security. I would also configure CloudWatch monitoring, centralized logging, backups, and disaster recovery. Infrastructure would be managed using Terraform so the environment remains reproducible and consistent.

---

## 10. How would you monitor a production application and set up meaningful alerts?

I would implement monitoring across infrastructure, application, and business-critical metrics. For AWS infrastructure, I would use CloudWatch for metrics such as CPU, memory where available through agents, disk, network, ALB errors, request count, and latency. For Kubernetes environments, I would use Prometheus and Grafana to monitor nodes, pods, deployments, containers, resource utilization, and application metrics. I would centralize logs using tools such as CloudWatch Logs, ELK, Loki, or another centralized logging platform. I would configure alerts for meaningful conditions such as high error rate, increased latency, pod restart frequency, OOMKilled containers, unavailable targets, high CPU or memory utilization, disk exhaustion, and certificate expiry. I would avoid creating alerts for every small metric because excessive alerts create noise. Alerts should have clear thresholds, severity levels, ownership, and actionable information so that the on-call engineer can quickly understand what needs to be done.

---

## 11. What happens when you enter a website URL in your browser and press Enter?

When I enter a URL and press Enter, the browser first parses the URL and determines the protocol, domain, and port. It then needs to resolve the domain name to an IP address, so it checks browser and operating-system DNS caches before querying the configured DNS resolver. The DNS resolver eventually obtains the IP address from the authoritative DNS infrastructure. The browser then establishes a network connection to the server, typically using TCP for HTTP/1.1 or HTTP/2, while HTTPS additionally performs a TLS handshake to establish an encrypted connection and validate the server certificate. The browser then sends an HTTP request to the server. The request reaches components such as Route 53, CloudFront, a load balancer, reverse proxy, or application server depending on the architecture. The application processes the request, may communicate with databases or other services, and returns an HTTP response. Finally, the browser receives the response, downloads required resources such as HTML, CSS, JavaScript, images, and fonts, builds the DOM and CSSOM, executes JavaScript, and renders the webpage for the user.

---

## 12. How would you troubleshoot a Kubernetes Pod stuck in CrashLoopBackOff?

I would first identify the affected pod using `kubectl get pods` and then inspect its details using `kubectl describe pod <pod-name>`. I would check the container logs using `kubectl logs <pod-name>` and, if the container is restarting, use `kubectl logs <pod-name> --previous` to inspect logs from the previous crashed container. I would check the pod events for issues such as failed mounts, image problems, probe failures, scheduling problems, or permission issues. I would then verify the container command and arguments, environment variables, ConfigMaps, Secrets, mounted volumes, and application dependencies. I would also check whether the container is being killed because of insufficient memory by looking for `OOMKilled`, and I would verify CPU and memory requests and limits. If liveness or readiness probes are incorrectly configured, I would review their paths, ports, initial delays, and timeout values. I would also check whether the application can connect to required services such as databases or APIs. Once the root cause is identified, I would fix the configuration or application issue, redeploy the pod, and verify its health. I would also add appropriate monitoring and alerts to prevent repeated failures.

---

## 13. How would you secure a CI/CD pipeline and prevent secrets from being exposed?

I would follow a defense-in-depth approach for securing the CI/CD pipeline. First, I would never hardcode passwords, API keys, tokens, or cloud credentials in source code, Dockerfiles, Jenkinsfiles, or Git repositories. Instead, I would use a secure secrets management solution such as AWS Secrets Manager, HashiCorp Vault, or the CI/CD platform's credentials store. For AWS access, I would prefer IAM roles and temporary credentials over long-lived access keys wherever possible. I would implement least-privilege permissions for Jenkins agents, deployment users, and applications. I would restrict who can modify pipelines and approve production deployments and protect important branches. Secrets should be masked in pipeline logs and should never be printed using commands such as `echo`. I would also scan repositories and container images for accidentally committed secrets using security scanning tools. Docker images should be scanned for vulnerabilities using tools such as Trivy, and dependencies should also be checked. Finally, I would enable audit logging, rotate credentials regularly, separate environments, and use approval controls for production deployments. This ensures that even if one component is compromised, the potential impact is limited.

---

# 🎯 Interview Approach

For scenario-based DevOps questions, I generally structure my answer around **Detect → Investigate → Isolate → Fix → Verify → Prevent**.

For example, I would first identify the impact and collect metrics and logs. Then I would isolate the problematic component, whether it is the application, infrastructure, network, database, container, or deployment. I would apply the safest fix, verify that the service has recovered, and finally perform root-cause analysis and implement preventive measures.

As a 4-year experienced DevOps Engineer, I would focus not only on **which command I would run**, but also on **why I am running it, how I would minimize production impact, and what I would do to prevent the issue from happening again**.

---

## 🛠️ Technologies Covered

**Cloud:** AWS, EC2, VPC, IAM, ALB, Route 53, S3, CloudFront, RDS, CloudWatch
**Containers:** Docker
**Orchestration:** Kubernetes, EKS
**CI/CD:** Jenkins, GitHub Actions
**Infrastructure as Code:** Terraform
**Monitoring:** Prometheus, Grafana, CloudWatch
**Logging:** CloudWatch Logs, ELK/Loki
**OS:** Linux
**Security:** IAM, Secrets Management, Trivy, Least Privilege
**DevOps Practices:** CI/CD, HA, Fault Tolerance, Autoscaling, Monitoring, Incident Response, Disaster Recovery




# DevOps Interview – 20 Production Scenario Questions & Answers

## DevOps Interview Preparation – 4 Years Experience

These scenario-based questions focus on real-world troubleshooting across **AWS, Kubernetes, Terraform, Docker, CI/CD, Linux, networking, IAM, and monitoring**.

---

## 1. A production application becomes slow. How would you troubleshoot it?

**Answer:**
First, I would try to identify whether the issue is related to the application, infrastructure, database, or network. I would check monitoring dashboards for CPU, memory, disk, network, request latency, error rate, and traffic patterns. On the application side, I would check application logs and recent deployments to see whether the issue started after a code or configuration change. I would also check database connections, slow queries, connection pool usage, and load balancer metrics. On AWS, I would use CloudWatch and service-specific metrics, while in Kubernetes I would check pod resource usage, events, logs, and replica health. I would compare the current metrics with normal baseline behavior, identify the bottleneck, fix or mitigate it, and then monitor the application to confirm recovery.

---

## 2. EC2 is running, but the application is not accessible. What would you check?

**Answer:**
I would first verify whether the application process is actually running on the EC2 instance by checking the service status and listening ports using commands such as `systemctl status`, `ps`, and `ss -lntp`. Then I would check the EC2 security group to make sure the required application port is allowed from the expected source. I would also verify the subnet route table, Network ACLs, and whether the instance has the correct public IP or is behind a load balancer. On the server, I would check the OS firewall such as `iptables` or `ufw`, application logs, and whether the application is listening on `0.0.0.0` instead of only `localhost`. If the application is behind an ALB, I would additionally verify the target group health and listener configuration.

---

## 3. A Kubernetes Pod is in CrashLoopBackOff. How would you debug it?

**Answer:**
I would start by checking the pod status and events using `kubectl get pods` and `kubectl describe pod`. Then I would check the current and previous container logs using `kubectl logs <pod-name>` and `kubectl logs <pod-name> --previous`, because the container may be restarting before I can capture the current logs. I would look for issues such as application startup failures, incorrect environment variables, missing ConfigMaps or Secrets, incorrect commands or arguments, failed health probes, permission problems, or dependency failures. I would also verify the container image and configuration in the Deployment. If the pod is being killed because of resource limits, I would check memory and CPU usage. Once I identify the root cause, I would correct the configuration or application issue and verify that the pod becomes stable.

---

## 4. A Pod is getting OOMKilled repeatedly. What could be wrong?

**Answer:**
`OOMKilled` usually means the container exceeded the memory limit configured for it. I would first check the pod's resource requests and limits using `kubectl describe pod` and review its actual memory consumption through metrics such as `kubectl top pod`. I would then check application logs and memory usage patterns to determine whether the application has a memory leak or simply requires more memory during peak traffic. I would also verify whether multiple containers are sharing the pod and consuming memory. If the application legitimately requires more memory, I would increase the limit appropriately after capacity analysis. If there is a memory leak, increasing the limit would only hide the problem temporarily, so I would investigate the application behavior and fix the underlying issue.

---

## 5. Terraform state is locked while another engineer is deploying. What would you do?

**Answer:**
I would not immediately force-unlock the state because another deployment may currently be modifying the infrastructure. First, I would verify whether another Terraform operation is actually running and communicate with the engineer who owns the deployment. If the operation has completed but the lock remains due to an interrupted process, I would verify the lock information and then use `terraform force-unlock <LOCK_ID>` only after confirming that no active Terraform operation is using the state. In a production environment, I would prefer using a remote backend such as S3 with a proper locking mechanism so that multiple engineers can safely collaborate without corrupting the state.

---

## 6. Someone manually deleted an EC2 created by Terraform. What happens on the next `terraform apply`?

**Answer:**
Terraform compares the desired infrastructure defined in the configuration with the actual infrastructure and its state. If the EC2 instance was deleted manually, Terraform can detect that the resource represented in the state no longer exists during refresh. When I run `terraform plan`, Terraform will normally show that the instance needs to be created again because it is defined in the configuration but missing from the infrastructure. During `terraform apply`, Terraform will recreate the EC2 instance. Before applying, I would always review the plan carefully, especially if the deleted resource has dependencies or attached resources such as EBS volumes, Elastic IPs, or security groups.

---

## 7. `terraform apply` failed halfway. How would you recover safely?

**Answer:**
I would first avoid making manual infrastructure changes until I understand what Terraform successfully created and what failed. I would review the Terraform output and run `terraform plan` again to understand the current state versus the desired state. Terraform normally records successfully created resources in the state, so the next plan should identify the remaining changes. I would investigate the actual failure, such as IAM permissions, dependency issues, quota limits, invalid configuration, or a provider error, fix the root cause, and then run `terraform plan` again before applying. I would never blindly delete resources or manually modify the state unless there is a specific reason and I understand the consequences.

---

## 8. A Docker container exits immediately after starting. How would you troubleshoot it?

**Answer:**
I would first check the container status using `docker ps -a` and then inspect the logs using `docker logs <container>`. Since a container normally runs as long as its main process is running, I would check the Dockerfile's `CMD` and `ENTRYPOINT` to verify that the correct application command is being executed. I would also inspect the container exit code using `docker inspect` because it can provide useful information about why the process stopped. If necessary, I would start the image interactively with a shell to inspect the filesystem, environment variables, installed dependencies, and configuration. I would also verify that the application is not immediately terminating because of a configuration or dependency problem.

---

## 9. Your Docker image is 2 GB. How would you reduce its size?

**Answer:**
I would first identify what is consuming space using the Docker image history and inspect each layer with `docker history`. Then I would use a smaller base image where appropriate, such as Alpine or a slim distribution, while ensuring application compatibility. I would use a multi-stage Docker build so that compilers, build tools, and development dependencies remain in the builder stage and only the required runtime files are copied into the final image. I would also remove unnecessary packages, cache files, temporary files, and development dependencies. I would create a proper `.dockerignore` file to prevent unnecessary files such as `.git`, logs, local dependencies, and build artifacts from being copied into the image. Finally, I would rebuild and scan the image to verify both size and security improvements.

---

## 10. Two containers need to communicate. How would you configure Docker networking?

**Answer:**
I would create a user-defined Docker bridge network and attach both containers to that network. Containers connected to the same user-defined network can communicate with each other using their container or service names instead of relying on IP addresses. For example, in Docker Compose I would place both services on the same network and configure the application to connect to the database using the database service name. I would expose ports to the host only when external access is required. For internal communication between containers, publishing the port to the host is generally not necessary.

---

## 11. Your CI/CD pipeline suddenly fails after working for weeks. Where would you start?

**Answer:**
I would first identify exactly which stage of the pipeline is failing and compare the current failure with the last successful build. I would check whether there were recent changes in the source code, dependencies, Docker image, build agent, credentials, plugins, environment variables, or external services. I would review the pipeline logs carefully to identify the first actual error instead of focusing only on the final failure message. I would also check whether a dependency or tool version changed automatically. If the issue is related to infrastructure or credentials, I would verify those separately. After identifying the root cause, I would fix it, rerun the pipeline, and consider pinning dependency or tool versions if an unexpected version change caused the failure.

---

## 12. CI passed, but deployment failed in production. What would you investigate?

**Answer:**
I would treat CI and deployment as separate stages and first identify exactly where the deployment failed. I would check deployment logs, Kubernetes events, Helm output, cloud infrastructure logs, and application configuration. I would verify that the image generated by CI exists in the container registry and that production can pull it successfully. I would also check environment-specific ConfigMaps, Secrets, IAM permissions, network connectivity, resource limits, health probes, and deployment strategy. If the deployment reached Kubernetes but pods failed to become ready, I would inspect pod events and logs. I would compare the production configuration with the last successful deployment to determine what changed.

---

## 13. A bad version was deployed to production. How would you roll back?

**Answer:**
My first priority would be to reduce the impact on users. I would confirm that the deployed version is actually causing the issue and then roll back using the deployment mechanism used by the team. In Kubernetes, if the deployment history is available, I can use `kubectl rollout history` to identify the previous revision and `kubectl rollout undo deployment/<deployment-name>` to restore it. If Helm is being used, I would identify the previous successful release and perform a Helm rollback. In a CI/CD environment, I would also ensure that the previous known-good artifact is available. After rollback, I would monitor application health, logs, error rates, and user traffic before investigating the failed release in detail.

---

## 14. A Linux server shows 95% CPU usage. How would you find the root cause?

**Answer:**
I would first identify which process is consuming the CPU using commands such as `top`, `htop`, or `ps`. Then I would determine whether the high CPU is caused by the application, a system process, a scheduled job, or some unexpected process. I would check CPU usage over time using monitoring tools because a short spike may be different from sustained high utilization. I would also check application logs and recent deployments for changes that could explain the increase. If the process is legitimate but overloaded, I would investigate traffic, concurrency, and application performance. Depending on the root cause, I might optimize the application, stop an unnecessary process, scale the server, or scale the application horizontally.

---

## 15. The server disk is 100% full. What would you check?

**Answer:**
I would first identify which filesystem is full using `df -h`. Then I would determine which directories are consuming the most space using commands such as `du -sh` and investigate large log files, temporary files, application data, Docker images and containers, package caches, and old backups. I would also check whether deleted files are still being held open by running processes using tools such as `lsof`. I would avoid simply deleting files without understanding their purpose, especially in production. After safely cleaning unnecessary data, I would implement log rotation, retention policies, monitoring alerts, and appropriate storage expansion to prevent the issue from happening again.

---

## 16. Users cannot access the application through the Load Balancer, but backend instances are healthy. What would you verify?

**Answer:**
I would first verify the load balancer listener and listener rules to make sure the correct port and protocol are configured. Then I would check the target group and confirm that the backend instances are registered and passing health checks. I would verify that the security group attached to the load balancer allows incoming traffic and that the backend security group allows traffic from the load balancer security group on the application port. I would also check Network ACLs, route tables, DNS configuration, TLS certificates, and whether the listener is forwarding traffic to the correct target group. If health checks are passing but users still cannot connect, I would investigate DNS resolution, application-level errors, and load balancer access logs.

---

## 17. EC2 cannot connect to RDS. How would you troubleshoot it?

**Answer:**
I would first verify basic network connectivity and confirm that the EC2 instance and RDS instance are in the expected VPC and that the routing configuration is correct. Then I would check the RDS security group and make sure it allows the database port, such as 3306 for MySQL or 5432 for PostgreSQL, from the EC2 security group rather than unnecessarily opening it to the internet. I would verify the database endpoint, port, credentials, and whether the RDS instance is available. I would also check Network ACLs and DNS resolution from the EC2 instance. Finally, I would test connectivity using tools such as `nc` or the appropriate database client and review RDS and application logs for authentication or connection errors.

---

## 18. Your application needs S3 access. IAM role or access keys? Why?

**Answer:**
For an application running on AWS infrastructure such as EC2 or EKS, I would prefer using an IAM role rather than hard-coded access keys. IAM roles provide temporary credentials and remove the need to store long-lived credentials inside the application, Docker image, configuration files, or Git repository. I would follow the principle of least privilege and give the role only the S3 permissions required by the application, such as access to a specific bucket or prefix. For workloads running in EKS, I would use an appropriate pod-level IAM mechanism so that permissions can be scoped to the workload. This approach improves security and makes credential rotation much easier.

---

## 19. A secret was accidentally committed to GitHub. What would you do immediately?

**Answer:**
I would treat the secret as compromised immediately, even if the repository is private. My first action would be to revoke or rotate the exposed credential, because simply deleting the secret from the latest commit does not make the original credential safe. Then I would check audit logs to determine whether the credential was used and assess the potential impact. I would remove the secret from Git history where appropriate and ensure that future commits cannot expose similar secrets by using secret scanning and proper `.gitignore` rules. I would move application secrets to a secure secret-management solution such as AWS Secrets Manager or another approved secrets platform, and I would review the incident with the team to prevent recurrence.

---

## 20. Monitoring shows application failures, but infrastructure metrics look normal. How would you investigate?

**Answer:**
If CPU, memory, disk, and network metrics look normal, I would shift my investigation toward the application and its dependencies. I would check application logs, error rates, response codes, latency, traces, and recent application deployments or configuration changes. I would investigate dependencies such as databases, APIs, queues, caches, DNS, and authentication services because infrastructure health does not necessarily mean application health. I would also check whether failures are limited to a particular API, user flow, region, or dependency. In a Kubernetes environment, I would review pod logs, events, readiness probes, and service endpoints. I would correlate application failures with deployment and monitoring timelines to identify the actual root cause rather than assuming the infrastructure is responsible.

---

# Key Approach I Follow in Production Troubleshooting

As a DevOps Engineer with around 4 years of experience, my troubleshooting approach is generally **Identify → Isolate → Investigate → Fix → Verify → Prevent**.

First, I identify the exact impact and scope of the issue. Then I isolate whether the problem is related to the application, infrastructure, network, database, deployment, or configuration. I collect evidence from logs, metrics, events, and monitoring instead of making assumptions. Once the root cause is identified, I apply the safest fix or mitigation, verify that the application has recovered, and monitor it closely. Finally, I look for preventive actions such as better monitoring, alerting, automation, resource tuning, documentation, or process improvements so that the same issue is less likely to happen again.

# Technologies Covered

* AWS – EC2, RDS, S3, IAM, ALB
* Kubernetes – Pods, Deployments, Services, ConfigMaps, Secrets
* Docker – Images, Containers, Networking, Multi-stage Builds
* Terraform – State, Locking, Plan, Apply, Recovery
* CI/CD – Jenkins / GitHub Actions
* Linux – CPU, Memory, Disk, Processes
* Monitoring & Troubleshooting – Logs, Metrics, Events, Alerts
* Security – IAM Roles, Secrets Management, Least Privilege

# Interview Tip

For a 4-year experience interview, I would avoid giving only commands as the answer. Explain **what you would check, why you would check it, what evidence you expect to find, and what action you would take based on that evidence**. This demonstrates troubleshooting experience rather than just command knowledge.



# 🚀 DevOps Interview Series – 20 Production Scenarios

A practical collection of **real-world DevOps interview scenarios** covering AWS, Kubernetes, Docker, Terraform, CI/CD, Linux, networking, and production troubleshooting.

The answers follow a production-oriented troubleshooting approach:

> **Check First → Logs & Metrics → Commands/Tools → Root Cause → Safe Fix → Prevention**

---

# 1. A production application suddenly becomes slow. How would you troubleshoot it?

### 🔍 What I check first

I first determine whether the slowness is:

* Application-wide or affecting specific users
* Related to a recent deployment
* Related to infrastructure resources
* Related to database or external API dependencies

I would check the application's **availability, latency, error rate, and traffic**.

### 📊 Logs & Metrics

I would check:

* CloudWatch metrics
* Application logs
* ALB/NLB metrics
* CPU and memory
* Disk I/O
* Network utilization
* Database CPU/connections/latency
* Kubernetes metrics if applicable

Important metrics:

```text
Latency ↑
Error Rate ↑
CPU ↑
Memory ↑
Database Connections ↑
Request Count ↑
```

### 🛠️ Commands / Tools

```bash
top
htop
free -m
df -h
iostat
vmstat
```

For Kubernetes:

```bash
kubectl top pods
kubectl top nodes
kubectl get pods
kubectl logs <pod>
```

### 🎯 Root Cause

Possible causes could include:

* CPU/memory exhaustion
* Database bottleneck
* Increased traffic
* Slow API dependency
* Network latency
* Memory leak
* Recent bad deployment

### ✅ Safe Fix

I would first mitigate the impact:

* Scale application instances
* Increase capacity if required
* Roll back a problematic deployment
* Optimize database queries
* Resolve unhealthy targets

I would avoid making destructive changes without identifying the cause.

### 🛡️ Prevention

* CloudWatch monitoring
* Proper alerting
* Auto Scaling
* Application Performance Monitoring
* Load testing
* Capacity planning
* Production deployment monitoring

---

# 2. An EC2 instance is running, but users cannot access the application. What would you check?

### 🔍 What I check first

I verify:

```text
EC2 Status → Application → Port → Security Group → Network → DNS
```

First, I check whether the application is actually running on the EC2 instance.

### 📊 Logs & Metrics

I check:

* EC2 system status checks
* Application/service logs
* CPU and memory
* Security Group rules
* Network ACLs
* Route tables
* Load Balancer target health
* DNS records

### 🛠️ Commands

```bash
systemctl status nginx
systemctl status <application>
ss -lntp
curl localhost:8080
curl <private-ip>:8080
```

Check listening ports:

```bash
sudo ss -lntp
```

### 🎯 Root Cause

Common causes:

* Application is stopped
* Wrong port
* Security Group doesn't allow traffic
* NACL blocks traffic
* Application listens only on `127.0.0.1`
* Load Balancer target is unhealthy
* DNS points to the wrong endpoint

### ✅ Safe Fix

I would fix only the identified issue.

For example:

```text
Application listening on 8080
Security Group allows 80
```

Then either expose the correct port or configure the Load Balancer correctly.

### 🛡️ Prevention

* Health checks
* Infrastructure monitoring
* Proper Security Group design
* Automated deployment validation
* ALB target-health monitoring

---

# 3. Explain the complete CI/CD pipeline you worked with.

### 🔍 What I check first

I explain the pipeline from **code commit to production deployment**.

A typical pipeline I have worked with is:

```text
Developer
   ↓
GitHub
   ↓
Jenkins / GitHub Actions
   ↓
Build
   ↓
Unit Tests
   ↓
SonarQube
   ↓
Docker Build
   ↓
Trivy Security Scan
   ↓
Container Registry
   ↓
Kubernetes
   ↓
Argo CD / Deployment
   ↓
Production
```

### 📊 Logs & Metrics

At every stage I monitor:

* Build logs
* Test results
* SonarQube quality gate
* Docker build logs
* Security scan results
* Kubernetes deployment status
* Application health

### 🛠️ Commands / Tools

```bash
git
docker build
docker push
kubectl get pods
kubectl rollout status deployment/<name>
kubectl logs <pod>
```

### 🎯 Root Cause

If a pipeline fails, I identify the exact failed stage rather than rerunning the complete pipeline blindly.

### ✅ Safe Fix

For example:

```text
Build failed → Fix build
Test failed → Fix code/test
Security scan failed → Fix vulnerability
Deployment failed → Investigate Kubernetes
```

### 🛡️ Prevention

* Pipeline as Code
* Automated testing
* Security scanning
* Quality gates
* Deployment approvals
* Rollback strategy
* Monitoring after deployment

---

# 4. A Kubernetes Pod is stuck in CrashLoopBackOff. How would you troubleshoot it?

### 🔍 What I check first

I first inspect the Pod:

```bash
kubectl get pods
kubectl describe pod <pod-name>
```

Then I check logs:

```bash
kubectl logs <pod-name>
```

For the previous crashed container:

```bash
kubectl logs <pod-name> --previous
```

### 📊 Logs & Metrics

I check:

* Container logs
* Pod events
* Exit code
* Restart count
* CPU/memory
* Environment variables
* ConfigMaps
* Secrets
* Probes

### 🛠️ Commands

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.lastTimestamp
kubectl get deployment
kubectl get configmap
kubectl get secret
```

### 🎯 Root Cause

Common causes:

* Application crashes
* Incorrect environment variables
* Missing Secret/ConfigMap
* Database unavailable
* Incorrect command/entrypoint
* Failed health check
* Permission issue
* OOMKilled

### ✅ Safe Fix

I fix the underlying configuration/application issue and monitor:

```bash
kubectl rollout status deployment/<deployment>
kubectl get pods -w
```

### 🛡️ Prevention

* Proper health probes
* Resource requests/limits
* Centralized logging
* Monitoring
* Configuration validation
* Automated deployment testing

---

# 5. Deployment succeeded, but the application returns 502 Bad Gateway. What would you check?

### 🔍 What I check first

A successful deployment does not necessarily mean the application is reachable.

I check:

```text
Load Balancer
     ↓
Target
     ↓
Service
     ↓
Pod
     ↓
Application
```

### 📊 Logs & Metrics

I check:

* ALB access logs
* ALB target health
* Kubernetes Service
* Pod status
* Application logs
* Readiness probe
* Application listening port

### 🛠️ Commands

```bash
kubectl get pods
kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>
kubectl logs <pod>
```

Inside the Pod:

```bash
kubectl exec -it <pod> -- ss -lntp
```

### 🎯 Root Cause

Typical causes:

* Wrong Service `targetPort`
* Application listening on another port
* Pod not ready
* Failed readiness probe
* No Service endpoints
* Incorrect Ingress configuration
* Load Balancer target unhealthy

### ✅ Safe Fix

I correct the Service/Ingress/application configuration and verify:

```bash
kubectl get endpoints <service>
kubectl rollout status deployment/<deployment>
```

### 🛡️ Prevention

* Automated smoke tests
* Correct readiness probes
* Deployment validation
* Monitoring target health
* Infrastructure testing

---

# 6. Someone manually deletes a Terraform-managed EC2 instance. What happens on the next `terraform apply`?

### 🔍 What happens?

Terraform compares:

```text
Terraform State
      VS
Actual Infrastructure
```

Terraform still knows about the EC2 instance in its state, but the resource no longer exists in AWS.

During:

```bash
terraform plan
```

Terraform detects that the resource is missing.

### 📊 Check

```bash
terraform plan
```

The plan will normally show that Terraform needs to **create the missing instance again** to bring infrastructure back to the declared configuration.

### 🎯 Root Cause

Manual changes created **configuration drift**.

### ✅ Safe Fix

I would not immediately apply blindly in production.

First:

```bash
terraform plan
```

Review exactly what Terraform wants to recreate.

If correct:

```bash
terraform apply
```

### 🛡️ Prevention

* Restrict manual changes
* Infrastructure as Code
* IAM permissions
* Terraform Cloud/remote workflows
* Code review
* Drift detection
* CI/CD-based Terraform execution

---

# 7. How would you manage Terraform state when multiple engineers work on the same infrastructure?

### 🔍 What I check first

I would never use separate local state files for a shared production environment.

I would use a **remote backend** with locking.

A common AWS approach is:

```text
Terraform
    ↓
S3 Remote State
    +
State Locking
```

### 📊 What I monitor

* State access
* Locking
* State versioning
* Failed Terraform operations

### 🛠️ Example

```hcl
terraform {
  backend "s3" {
    bucket = "company-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "ap-south-1"
  }
}
```

### 🎯 Problem

Without state locking, two engineers could run:

```text
Engineer A → terraform apply
Engineer B → terraform apply
```

at the same time and potentially corrupt or conflict with state changes.

### ✅ Safe Fix

Use:

* Remote state
* State locking
* State versioning
* Separate environments
* CI/CD for production changes

### 🛡️ Prevention

* Pull requests
* Code review
* Remote backend
* State locking
* Least-privilege IAM
* No local production state

---

# 8. Terraform deployment failed halfway. How would you safely recover?

### 🔍 What I check first

I would **not immediately destroy everything**.

First:

```bash
terraform plan
terraform state list
```

I check:

* What resources were successfully created?
* Which resource failed?
* Whether the state is consistent
* The exact error message

### 📊 Logs & Output

I review:

* Terraform output
* AWS resource status
* Terraform state
* CloudTrail if necessary

### 🛠️ Commands

```bash
terraform state list
terraform plan
terraform show
```

If required:

```bash
terraform state show <resource>
```

### 🎯 Root Cause

Possible causes:

* AWS API error
* IAM permission issue
* Resource quota
* Invalid configuration
* Dependency issue
* Network failure

### ✅ Safe Fix

After fixing the actual problem:

```bash
terraform plan
terraform apply
```

Terraform is designed to reconcile the current infrastructure with the desired state.

I would use `terraform state rm` or `terraform import` only when I have confirmed that the state and real infrastructure are out of sync.

### 🛡️ Prevention

* Remote state
* State locking
* Smaller Terraform modules
* Validation
* CI/CD plan stage
* Review before apply

---

# 9. A Docker container keeps restarting. How would you troubleshoot it?

### 🔍 What I check first

I check the container status:

```bash
docker ps -a
```

Then inspect logs:

```bash
docker logs <container>
```

### 📊 Logs & Metrics

I check:

* Container logs
* Exit code
* Memory usage
* CPU
* Health check
* Environment variables
* Volumes
* Container command

### 🛠️ Commands

```bash
docker inspect <container>
docker logs --tail 100 <container>
docker stats
```

Check exit code:

```bash
docker inspect <container> \
  --format='{{.State.ExitCode}}'
```

### 🎯 Root Cause

Common reasons:

* Application crashes
* Wrong CMD/ENTRYPOINT
* Missing environment variables
* Missing files
* Permission issues
* OOMKilled
* Failed health check

### ✅ Safe Fix

Identify the application/container issue, fix it, rebuild the image if required, and redeploy.

### 🛡️ Prevention

* Proper health checks
* Resource limits
* Structured logging
* Container testing
* Image scanning
* CI/CD validation

---

# 10. CMD vs ENTRYPOINT in Docker — What's the difference?

### `CMD`

`CMD` provides the **default command or arguments**.

Example:

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

It can easily be overridden when running the container.

---

### `ENTRYPOINT`

`ENTRYPOINT` defines the main executable for the container.

Example:

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

Running:

```bash
docker run myimage
```

results in:

```text
python app.py
```

### Key Difference

| CMD                       | ENTRYPOINT                            |
| ------------------------- | ------------------------------------- |
| Default command/arguments | Main executable                       |
| Easily overridden         | Designed to remain fixed              |
| Often used for defaults   | Often used for application executable |

### Interview Example

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

This gives flexibility to change the Python script while keeping Python as the executable.

---

# 11. ConfigMaps vs Secrets in Kubernetes — when would you use each?

### ConfigMap

Used for **non-sensitive configuration**.

Examples:

```text
APP_ENV=production
LOG_LEVEL=INFO
API_URL=https://api.example.com
```

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
```

---

### Secret

Used for **sensitive values**.

Examples:

```text
Database password
API credentials
Tokens
Certificates
```

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
```

### Key Point

```text
ConfigMap → Non-sensitive configuration
Secret    → Sensitive configuration
```

Secrets should also be protected using appropriate RBAC and, for stronger security, encryption at rest and an external secret-management system such as AWS Secrets Manager or a vault solution.

---

# 12. A Kubernetes Pod was OOMKilled. How would you investigate and fix it?

### 🔍 What I check first

I check:

```bash
kubectl describe pod <pod-name>
```

Look for:

```text
Reason: OOMKilled
```

Then:

```bash
kubectl top pod <pod-name>
```

### 📊 Logs & Metrics

I check:

* Memory usage
* Memory limits
* Memory requests
* Container restart count
* Application memory behavior
* Node memory pressure

### 🛠️ Commands

```bash
kubectl describe pod <pod>
kubectl top pod <pod>
kubectl top nodes
kubectl get pod <pod> -o yaml
```

### 🎯 Root Cause

Possible causes:

* Memory limit too low
* Memory leak
* Sudden traffic increase
* Inefficient application
* Large workload
* Incorrect resource configuration

### ✅ Safe Fix

If the application legitimately requires more memory, I increase the limit appropriately.

For example:

```yaml
resources:
  requests:
    memory: "512Mi"
  limits:
    memory: "1Gi"
```

But I would **not simply increase the limit** without checking for an application memory leak.

### 🛡️ Prevention

* Memory monitoring
* Resource requests/limits
* HPA
* Load testing
* Application profiling
* Alerts on memory utilization

---

# 13. How would you deploy to Kubernetes with zero/minimal downtime?

### 🔍 What I check first

I make sure the application supports rolling deployments.

I would use:

* Multiple replicas
* Readiness probes
* RollingUpdate strategy
* Proper PodDisruptionBudget where appropriate
* Load Balancer

### 📊 Metrics

Monitor:

* Error rate
* Request latency
* Pod readiness
* CPU/memory
* HTTP 4xx/5xx

### 🛠️ Example

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

Readiness probe:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
```

### 🎯 Root Cause to Avoid

Downtime commonly happens when:

* Only one replica exists
* Readiness probe is missing
* New Pods receive traffic before they are ready
* Old Pods terminate too early

### ✅ Safe Fix

Use:

```text
Old Pods → Continue serving
              ↓
New Pod → Starts
              ↓
Readiness Check
              ↓
Traffic → New Pod
              ↓
Old Pod → Terminated
```

### 🛡️ Prevention

* Rolling deployments
* Health probes
* Multiple replicas
* Automated smoke tests
* Canary/blue-green deployments for critical applications
* Automated rollback

---

# 14. A Jenkins/GitHub Actions pipeline suddenly fails. How would you troubleshoot it?

### 🔍 What I check first

I identify **which stage failed**.

For example:

```text
Checkout
Build
Test
SonarQube
Docker Build
Security Scan
Push
Deploy
```

### 📊 Logs & Metrics

I inspect:

* Pipeline logs
* Runner/agent status
* Credentials
* Environment variables
* Docker registry
* Git repository
* External service availability

### 🛠️ Commands

Depending on the failed stage:

```bash
git status
docker version
docker login
docker build .
kubectl get pods
kubectl get nodes
```

### 🎯 Root Cause

Possible causes:

* Expired credentials
* Runner/agent issue
* Dependency failure
* Docker registry unavailable
* API changes
* Broken code
* Resource exhaustion

### ✅ Safe Fix

I compare the failed run with the **last successful pipeline**.

This quickly helps identify what changed.

### 🛡️ Prevention

* Pin dependencies
* Secret management
* Pipeline monitoring
* Automated testing
* Retry only transient operations
* Keep pipeline definitions in Git
* Maintain rollback options

---

# 15. How would you securely provide AWS credentials/secrets to CI/CD?

### 🔍 What I check first

I avoid hardcoding AWS credentials in:

```text
Git repositories
Dockerfiles
Jenkinsfiles
GitHub workflow files
Environment files
```

### Recommended AWS Approach

For AWS-hosted CI/CD, I prefer **IAM roles**.

For example:

```text
CI/CD
   ↓
IAM Role
   ↓
Temporary AWS Credentials
   ↓
AWS Services
```

For GitHub Actions, I would prefer **OIDC federation** so the workflow can assume an AWS IAM role without storing long-lived AWS access keys.

For Jenkins, depending on where Jenkins runs, I can use:

* IAM instance role
* IAM role for service accounts/workload identity where supported
* Jenkins credentials integration
* AWS Secrets Manager

### 🎯 Root Cause to Avoid

Long-lived access keys create a significant security risk if leaked.

### 🛡️ Prevention

* IAM least privilege
* Short-lived credentials
* OIDC
* Secrets Manager
* Credential rotation
* Secret scanning
* Never print secrets in pipeline logs

---

# 16. Linux CPU reaches 100%. Which commands and checks would you use?

### 🔍 What I check first

I identify which process is consuming CPU.

```bash
top
```

or:

```bash
htop
```

### 🛠️ Useful Commands

```bash
uptime
top
ps aux --sort=-%cpu | head
mpstat
vmstat
pidstat
```

Check load:

```bash
uptime
```

Check CPU information:

```bash
lscpu
```

### 📊 Metrics

I check:

* CPU utilization
* Load average
* Process CPU
* Number of processes
* Context switching
* I/O wait
* Memory/swap

### 🎯 Root Cause

Possible causes:

* CPU-intensive application
* Infinite loop
* Traffic spike
* Malware/process issue
* Insufficient CPU
* Background job

### ✅ Safe Fix

I identify the process before killing it.

If a known runaway process is causing the issue, I can stop/restart it safely.

For an application workload, I may scale horizontally or vertically.

### 🛡️ Prevention

* CPU alerts
* Auto Scaling
* Resource limits
* Performance monitoring
* Capacity planning

---

# 17. Production disk usage reaches 100%. What would you investigate before deleting anything?

### 🔍 What I check first

I **do not immediately delete files**.

First:

```bash
df -h
```

Then identify which filesystem is full.

```bash
du -sh /*
```

For a specific directory:

```bash
du -sh /var/*
```

Find large files:

```bash
find /var -type f -size +1G -ls
```

### 📊 What I investigate

* Application logs
* Docker images
* Docker containers
* Temporary files
* Core dumps
* Database files
* Deleted-but-open files
* Log rotation
* Backups

Check deleted files still held open:

```bash
lsof +L1
```

### 🎯 Root Cause

Common causes:

* Logs growing continuously
* Docker image/container buildup
* Missing log rotation
* Temporary files
* Application generating large files

### ✅ Safe Fix

I first determine whether the data is required.

Then:

* Rotate/compress logs
* Clean unused Docker resources
* Increase disk capacity
* Configure retention
* Move data to appropriate storage

### 🛡️ Prevention

* Log rotation
* Disk alerts
* Storage monitoring
* Retention policies
* Automated cleanup
* Capacity planning

---

# 18. What happens after a user enters a URL until the application responds?

### 🔍 Complete Request Flow

Suppose the user enters:

```text
https://example.com
```

The request generally follows:

```text
User
 ↓
DNS Resolution
 ↓
Route to Server/CDN
 ↓
Load Balancer
 ↓
Application Server
 ↓
Database / External Services
 ↓
Application Response
 ↓
Load Balancer
 ↓
User
```

### Step 1 – DNS

The browser resolves the domain using DNS.

```text
example.com
     ↓
IP Address
```

### Step 2 – Connection

The client establishes the network connection and, for HTTPS, performs TLS negotiation.

### Step 3 – Load Balancer

The request reaches a CDN and/or Load Balancer.

### Step 4 – Application

The Load Balancer forwards the request to a healthy application instance or Kubernetes Pod.

### Step 5 – Backend

The application may communicate with:

* Database
* Cache
* S3
* External APIs

### Step 6 – Response

The application generates the response and sends it back through the network to the user.

### 🛠️ Useful Tools

```bash
nslookup example.com
dig example.com
curl -v https://example.com
traceroute example.com
```

### 🛡️ Prevention / Observability

Monitor the entire request path:

```text
DNS → CDN → LB → Application → Database
```

Using metrics, logs, traces, and distributed tracing helps identify where latency or failures occur.

---

# 19. An EC2 application needs S3 access without storing AWS keys. How would you design it?

### 🔍 What I check first

I would **not create access keys and store them on the EC2 instance**.

Instead, I would attach an **IAM Role** to the EC2 instance through an instance profile.

### Recommended Architecture

```text
EC2 Application
      |
      ↓
IAM Role
      |
      ↓
Temporary Credentials
      |
      ↓
Amazon S3
```

### 🎯 IAM Policy

I would follow the principle of least privilege.

Instead of:

```text
s3:*
```

I would provide only the required permissions.

Example:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "arn:aws:s3:::my-app-bucket/*"
}
```

### 🛠️ Application

The AWS SDK automatically obtains temporary credentials from the EC2 instance's role.

No static AWS keys are required inside the application.

### 🛡️ Prevention

* IAM least privilege
* Bucket policies
* Block public access
* Encryption
* CloudTrail auditing
* Avoid long-lived credentials

---

# 20. A new deployment causes production errors. What rollback strategy would you use?

### 🔍 What I check first

I first determine whether the errors started immediately after the deployment.

I compare:

```text
Before Deployment
       VS
After Deployment
```

I check:

* Error rate
* HTTP 5xx
* Application logs
* Pod health
* CPU/memory
* Database compatibility
* Recent code/configuration changes

### 📊 Metrics & Logs

I monitor:

```text
Error Rate ↑
Latency ↑
5xx ↑
Healthy Pods ↓
```

### 🛠️ Kubernetes Rollback

First check rollout history:

```bash
kubectl rollout history deployment/<deployment>
```

Rollback:

```bash
kubectl rollout undo deployment/<deployment>
```

Monitor:

```bash
kubectl rollout status deployment/<deployment>
```

### 🎯 Root Cause

Possible causes:

* Application bug
* Configuration change
* Incompatible database migration
* Dependency issue
* Incorrect environment variable
* Infrastructure change

### ✅ Safe Fix

If the deployment is clearly responsible and production impact is significant, I would **rollback quickly first** to restore service.

Then investigate the failed release separately.

For larger systems, I would consider:

```text
Blue-Green Deployment
Canary Deployment
Rolling Deployment
```

### Example – Canary

```text
                 Load Balancer
                      |
              ┌───────┴───────┐
              ↓               ↓
          Version 1        Version 2
          95% traffic       5% traffic
                             
                       Monitor metrics
                              |
                    If healthy → increase
                    If unhealthy → rollback
```

### 🛡️ Prevention

* Automated smoke tests
* Canary deployments
* Blue-green deployments
* Health checks
* Automated rollback
* Deployment approvals
* Database backward-compatible migrations
* Monitoring and alerting

---

# 🎯 Production Troubleshooting Framework

When facing almost any DevOps production issue, I follow a structured approach:

```text
1. Understand the Impact
          ↓
2. Check What Changed
          ↓
3. Check Metrics
          ↓
4. Check Logs
          ↓
5. Reproduce / Isolate
          ↓
6. Identify Root Cause
          ↓
7. Apply the Safest Fix
          ↓
8. Verify Recovery
          ↓
9. Prevent Recurrence
```

## ⭐ Interview Tip

Instead of saying:

> "I will restart the server."

A stronger production answer is:

> "First, I would identify the scope and impact of the issue, check recent changes, review metrics and logs, isolate the root cause, and then apply the safest mitigation. After confirming recovery, I would implement monitoring or architectural changes to prevent the issue from recurring."

---

# 🧰 Important Commands Cheat Sheet

## Linux

```bash
top
htop
ps aux --sort=-%cpu
free -m
df -h
du -sh
iostat
vmstat
ss -lntp
lsof +L1
```

## Docker

```bash
docker ps
docker ps -a
docker logs <container>
docker inspect <container>
docker stats
docker images
```

## Kubernetes

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl get events
kubectl top pods
kubectl top nodes
kubectl get svc
kubectl get endpoints
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
```

## Terraform

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
terraform state show <resource>
terraform show
```

## AWS

```text
CloudWatch
CloudTrail
EC2
VPC
ALB/NLB
IAM
S3
RDS
Cost Explorer
Trusted Advisor
Systems Manager
AWS Config
```

---

# 🏆 Key DevOps Principle

> **Don't just fix the symptom. Find the root cause, restore service safely, and put controls in place so the same problem doesn't happen again.**

This mindset is especially important when answering **production scenario-based DevOps interviews**.



# ☁️ AWS & Terraform – Cloud Infrastructure Interview Scenarios

A collection of **real-world Cloud/DevOps interview scenarios** focused on AWS infrastructure, cost optimization, high availability, troubleshooting, and Terraform.

---

## 1. Your cloud infrastructure is becoming very expensive. How would you identify the cause?

### Answer

I would first identify **where the cost is coming from** instead of immediately reducing resources.

My approach would be:

1. Use **AWS Cost Explorer** to analyze costs by:

   * AWS Service
   * Region
   * Account
   * Environment
   * Usage Type
2. Use **Cost Allocation Tags** to identify which application or team is generating the cost.
3. Check common cost drivers:

   * Over-provisioned EC2 instances
   * Unused EBS volumes and snapshots
   * NAT Gateway data-processing charges
   * Excessive data transfer
   * Idle Load Balancers
   * Oversized RDS instances
   * Unused Elastic IPs
   * Excessive CloudWatch logs
4. Use **AWS Trusted Advisor** to identify idle or underutilized resources.
5. Review **CloudWatch metrics** such as CPU, memory, network, and request utilization.
6. After identifying the root cause, optimize using:

   * Right-sizing
   * Auto Scaling
   * Savings Plans / Reserved Instances where appropriate
   * Spot Instances for suitable workloads
   * Storage lifecycle policies
   * Removing unused resources

### Example

If EC2 costs have increased significantly, I would check whether instances are actually being utilized.

For example:

```text
EC2 Instance: m5.2xlarge
CPU Utilization: 5–10%
```

This could indicate that the instance is oversized and can potentially be moved to a smaller instance type.

### Key Point

> **First identify the cost source, then optimize it based on actual utilization.**

---

## 2. An AWS service you need is not available in your selected Region. What would you do?

### Answer

I would first verify the service's **regional availability** and determine whether the application has a strict regional dependency.

My approach would be:

1. Check whether the service is available in another AWS Region.
2. Evaluate whether we can deploy the service in another Region.
3. Check:

   * Data residency requirements
   * Compliance requirements
   * Latency
   * Data transfer costs
   * Service dependencies
4. If necessary, use a **multi-Region architecture**.
5. If the service must remain in the selected Region, evaluate an alternative AWS service or architecture.

### Example

Suppose an AWS service is unavailable in `ap-south-1`, but available in `us-east-1`.

I could:

```text
Application
    |
    +---- ap-south-1
    |
    +---- us-east-1
             |
             +---- Required AWS Service
```

I would then evaluate latency, compliance, and cross-region data-transfer costs before choosing this architecture.

### Key Point

> **I would not blindly change the Region. I would evaluate availability, compliance, latency, dependencies, and cost first.**

---

## 3. Your application has high latency for users in another country. What AWS infrastructure factors would you investigate?

### Answer

I would investigate the complete request path from the user to the application.

I would check:

1. **User location vs application Region**

   * Is the application deployed far away from the users?

2. **Amazon CloudFront**

   * Is CDN being used?
   * Are static assets cached at edge locations?

3. **Route 53**

   * Check DNS routing strategy.
   * Consider latency-based or geolocation routing if appropriate.

4. **Load Balancer**

   * Check ALB/NLB configuration and target health.

5. **Network latency**

   * Check VPC routing, NAT Gateway, Transit Gateway, VPN, etc.

6. **Backend services**

   * RDS latency
   * ElastiCache
   * External APIs
   * Cross-region calls

7. **Application architecture**

   * Check whether requests are making unnecessary cross-region calls.

### Example

If users in Europe are accessing an application hosted only in India:

```text
Europe User
     |
     | High network latency
     ↓
CloudFront
     |
     ↓
AWS Region: India
     |
     ↓
Application
```

I would consider **CloudFront** for static content and, depending on the application requirements, a multi-Region deployment.

### Key Point

> **I would identify where the latency occurs instead of assuming that the AWS Region alone is the problem.**

---

## 4. Your application is available in one AZ, but fails when that AZ becomes unavailable. What architectural problem does this indicate?

### Answer

This indicates a **single point of failure** and lack of **high availability**.

The application is dependent on only one Availability Zone.

A highly available architecture should distribute critical resources across multiple AZs.

### Current Architecture

```text
                Load Balancer
                     |
                     ↓
                  AZ-1
                     |
                Application
```

If AZ-1 fails, the application becomes unavailable.

### Improved Architecture

```text
                  ALB
                 /   \
                /     \
              AZ-1    AZ-2
               |        |
              EC2      EC2
```

I would use:

* Multi-AZ deployment
* Application Load Balancer
* Auto Scaling Group
* Multi-AZ RDS where applicable
* Replicated storage/services where required

### Key Point

> **The root problem is lack of redundancy across Availability Zones.**

---

## 5. Users report intermittent application failures. How would you determine whether the issue is infrastructure-related or application-related?

### Answer

I would troubleshoot systematically by checking the entire request path.

### Step 1 – Check Application Health

I would check:

```bash
kubectl get pods
kubectl get events
kubectl logs <pod-name>
```

For EC2-based applications, I would check application logs and service status.

### Step 2 – Check Infrastructure

I would investigate:

* EC2 health
* CPU and memory
* Disk utilization
* Network metrics
* Load Balancer health checks
* Target health
* Security Groups
* NACLs
* DNS
* Database connectivity

### Step 3 – Check AWS Monitoring

I would use:

* CloudWatch Metrics
* CloudWatch Logs
* CloudTrail
* ALB access logs
* VPC Flow Logs

### Step 4 – Correlate the Time

For example:

```text
10:00 AM → Application errors increase
10:00 AM → EC2 CPU = 95%
10:01 AM → ALB target failures increase
```

This strongly indicates an infrastructure/resource issue.

Alternatively:

```text
EC2 CPU = normal
Network = normal
ALB = healthy
Application logs = NullPointerException
```

This points more toward an application issue.

### Key Point

> **I would correlate application logs, infrastructure metrics, and timestamps before deciding where the problem exists.**

---

## 6. Your organization migrated to AWS, but infrastructure costs are higher than expected. What would you investigate?

### Answer

I would compare the **actual AWS architecture and usage** against the original migration estimates.

I would investigate:

### Compute

* EC2 instance sizing
* Idle instances
* Auto Scaling configuration
* On-demand vs Savings Plans
* Spot opportunities

### Storage

* Unused EBS volumes
* Old snapshots
* S3 storage classes
* Data retention policies

### Networking

This is an important area because unexpected costs can come from:

* NAT Gateways
* Cross-AZ traffic
* Cross-Region traffic
* Internet data transfer
* Transit Gateway

### Databases

I would check:

* RDS instance size
* Multi-AZ requirements
* Storage
* Read replicas
* Backup retention

### Monitoring

I would also check:

* CloudWatch Logs
* Metrics
* Log retention
* High-volume application logs

### Governance

I would implement:

* Cost Allocation Tags
* AWS Budgets
* Cost alerts
* Resource tagging standards
* Regular cost reviews

### Key Point

> **Migration to AWS does not automatically guarantee lower cost. The architecture and consumption model determine the actual cost.**

---

## 7. A developer says, “Cloud computing is always cheaper than on-premises infrastructure.” How would you evaluate this claim?

### Answer

I would explain that this statement is **not always true**.

Cloud provides benefits such as:

* Pay-as-you-go pricing
* Elastic scaling
* Reduced hardware management
* Faster provisioning
* Global infrastructure
* Managed services

However, cloud can become expensive if resources are poorly managed.

For example:

```text
On-Premises
    |
Fixed infrastructure cost
    |
Predictable workloads
```

versus:

```text
Cloud
    |
Pay for usage
    |
Can scale up/down
```

For a workload that runs continuously at high utilization for many years, properly optimized on-premises infrastructure could potentially be cheaper.

For highly variable workloads, cloud can provide significant economic benefits because we can scale resources according to demand.

### I would evaluate:

* Workload utilization
* Traffic patterns
* Infrastructure lifecycle
* Licensing
* Data transfer
* Storage
* Operational costs
* Staff requirements
* Availability requirements
* Long-term commitment

### Key Point

> **Cloud is not automatically cheaper; it provides flexibility and operational benefits, and cost depends on workload and architecture.**

---

# Terraform Interview Scenarios

## 8. What is the difference between `count` and `for_each` in Terraform?

### Answer

Both `count` and `for_each` are used to create multiple instances of a resource.

### `count`

`count` uses an integer value.

Example:

```hcl
resource "aws_instance" "web" {
  count = 3

  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

Terraform creates:

```text
aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
```

It is useful when resources are essentially identical and can be managed by numeric indexes.

---

### `for_each`

`for_each` works with a map or set.

Example:

```hcl
variable "instances" {
  type = map(string)

  default = {
    dev  = "t3.micro"
    test = "t3.small"
    prod = "t3.medium"
  }
}

resource "aws_instance" "web" {
  for_each = var.instances

  ami           = var.ami_id
  instance_type = each.value

  tags = {
    Name = each.key
  }
}
```

Terraform creates:

```text
aws_instance.web["dev"]
aws_instance.web["test"]
aws_instance.web["prod"]
```

### Main Difference

| Feature             | `count`           | `for_each`               |
| ------------------- | ----------------- | ------------------------ |
| Input               | Number            | Map / Set                |
| Resource addressing | Index             | Key                      |
| Example             | `[0]`, `[1]`      | `["dev"]`, `["prod"]`    |
| Best for            | Similar resources | Distinct named resources |
| Stability           | Index-based       | Key-based                |

### Interview Tip

I generally prefer **`for_each` when resources have meaningful identities**, because adding or removing an item doesn't cause the same index-shifting problems that can occur with `count`.

---

## 9. You have 100 instances in your network. How would you install or update software on all of them using Terraform/AWS automation?

### Answer

I would **not use Terraform to directly manage software installation on 100 running servers**.

Terraform is primarily an **Infrastructure as Code** tool.

For operating-system-level software management, I would use **AWS Systems Manager (SSM)**.

### Recommended Architecture

```text
                 Terraform
                     |
                     ↓
          AWS Infrastructure
                     |
                     ↓
            EC2 Instances
                     |
                     ↓
             AWS Systems Manager
                     |
          ┌──────────┴──────────┐
          ↓                     ↓
     Run Command           State Manager
          ↓                     ↓
    Install Software       Maintain State
```

### Option 1 – AWS Systems Manager Run Command

I can execute commands across multiple EC2 instances.

Example:

```bash
sudo yum update -y
sudo yum install nginx -y
```

I can target instances using:

* Instance IDs
* Tags
* Resource groups

For example:

```text
Environment = Production
```

Then SSM can target all instances with that tag.

---

### Option 2 – SSM State Manager

If I need the software to **remain installed and continuously managed**, I would use SSM State Manager.

For example:

```text
Desired State:
nginx = installed
nginx = running
```

SSM can periodically ensure that the instances remain in the desired state.

---

### Option 3 – Terraform + SSM

Terraform can provision the infrastructure and configure SSM-related resources.

For example:

```hcl
resource "aws_ssm_document" "install_nginx" {
  name          = "InstallNginx"
  document_type = "Command"

  content = <<DOC
{
  "schemaVersion": "2.2",
  "description": "Install Nginx",
  "mainSteps": [
    {
      "action": "aws:runShellScript",
      "name": "installNginx",
      "inputs": {
        "runCommand": [
          "sudo yum install -y nginx",
          "sudo systemctl enable nginx",
          "sudo systemctl start nginx"
        ]
      }
    }
  ]
}
DOC
}
```

Then I can execute the SSM document against the required instances.

### Important Consideration

All EC2 instances should have:

* SSM Agent installed
* IAM permissions through an instance profile
* Network connectivity to SSM endpoints

### Production Approach

For a large fleet, I would preferably use:

```text
Terraform
   ↓
Infrastructure
   ↓
Launch Templates / AMIs
   ↓
Auto Scaling Group
   ↓
AWS Systems Manager
   ↓
Software Configuration / Patching
```

For immutable infrastructure, I would also consider building a **golden AMI** with tools such as **EC2 Image Builder** or Packer and then rolling out the new AMI through an Auto Scaling Group.

### Key Point

> **Terraform should manage infrastructure; AWS Systems Manager, AMIs, or configuration-management tools should manage software on the instances.**



# 🚀 20 DevOps Interview Questions & Answers

## Kubernetes & Containers

### 1. Pod is Running but returning 503 — how do you debug at network, service, and ingress level?

If a Pod is in the `Running` state but the application is returning `503`, I first verify whether the application inside the Pod is actually healthy. I check the Pod logs using `kubectl logs` and test the application endpoint from inside the Pod using `curl`. Then I verify the Service configuration using `kubectl get svc` and `kubectl describe svc` and check whether the Service has healthy endpoints using `kubectl get endpoints` or `kubectl get endpointslices`. I make sure the Service selector matches the Pod labels and that the target port matches the container port. If the Service is working, I then check the Ingress configuration, ingress controller logs, backend service mapping, DNS, TLS configuration, and network policies. A 503 can occur when the ingress controller cannot reach a healthy backend, so I troubleshoot layer by layer: **Pod → Service → Endpoint → Ingress → Load Balancer → Client**.

### 2. How does Kubernetes scheduling work internally, and what are common causes of scheduling failures?

Kubernetes scheduling is mainly handled by the `kube-scheduler`. When a Pod is created, the API Server stores its desired state, and if the Pod does not have a node assigned, the scheduler evaluates available nodes. It first filters nodes that cannot run the Pod based on requirements such as CPU, memory, taints, affinity rules, and resource availability, and then scores the remaining nodes to select the most suitable one. Common scheduling failures include insufficient CPU or memory, node taints without matching tolerations, node selectors that do not match node labels, affinity or anti-affinity rules, unavailable persistent volumes, and resource quotas. I normally troubleshoot with `kubectl describe pod`, because the scheduler events usually explain why the Pod could not be scheduled.

### 3. How do you design zero-downtime deployments for stateful applications in Kubernetes?

For stateful applications, zero-downtime deployment requires more planning than a normal stateless Deployment because data consistency and application state must be protected. I generally use StatefulSets when appropriate, multiple replicas where the application supports replication, persistent volumes for durable data, readiness probes to prevent traffic from reaching an unready instance, and PodDisruptionBudgets to maintain availability during planned disruptions. For databases, I don't simply increase replicas because the database must support replication and consistency. I also use rolling or controlled upgrades, backup and restore procedures, proper storage configuration, and application-level health checks. Before production changes, I validate the upgrade in a lower environment and make sure that one healthy instance remains available while another instance is being updated.

### 4. Explain how CNI plugins work and how cross-node Pod communication happens.

A Kubernetes CNI plugin is responsible for providing network connectivity to Pods. When a Pod is created, the kubelet asks the container runtime to create the Pod sandbox, and the CNI plugin configures the Pod's network interface, IP address, routes, and connectivity according to the networking implementation. For communication between Pods on the same node, traffic can generally travel through the node's local networking components. For cross-node communication, the CNI provides the required routing or encapsulation mechanism so that traffic can move between nodes. In Amazon EKS, for example, the AWS VPC CNI assigns Pod IP addresses from the VPC networking model. When troubleshooting networking, I check Pod IPs, node routes, CNI Pods and logs, security groups, network policies, and connectivity using tools such as `kubectl exec` and `curl`.

### 5. How do you debug intermittent Pod restarts with no clear logs?

When a Pod restarts intermittently, I first check the restart count and Pod events using `kubectl get pods` and `kubectl describe pod`. I then check the previous container instance logs using `kubectl logs --previous`, because the current logs may not contain the information from the crashed container. I also check the container's termination reason and exit code to determine whether it was an application crash, `OOMKilled`, probe failure, or node-related issue. I review CPU and memory usage, resource limits, liveness and readiness probes, node conditions, and kubelet events. If the problem is still unclear, I correlate the restart time with application logs, infrastructure metrics, and monitoring data. This helps determine whether the root cause is application-level, resource-related, health-check-related, or infrastructure-related.

---

# CI/CD & Performance

### 6. CI pipeline builds 50 images and takes 20 minutes — how do you reduce it to less than 5 minutes?

If a CI pipeline builds 50 Docker images and takes around 20 minutes, I would first identify where the time is being spent rather than immediately changing the pipeline. I would enable parallel builds so independent images can be built simultaneously instead of sequentially. I would optimize Dockerfiles using multi-stage builds, smaller build contexts, proper layer ordering, and BuildKit caching. I would also reuse dependencies and Docker build cache between pipeline executions where possible. If the images are independent, I can split them into parallel jobs and only rebuild images whose source code has changed. I would also use appropriate CI runners with sufficient CPU and memory. With parallelization, caching, incremental builds, and optimized Dockerfiles, a significant reduction from 20 minutes toward the target can usually be achieved.

### 7. How do you design a secure CI/CD pipeline with integrated DevSecOps practices?

I design a secure CI/CD pipeline by adding security checks throughout the software delivery lifecycle rather than performing security only at the end. The pipeline starts with secure source-code practices and branch protection, followed by dependency and SAST scanning during the build. Docker images are scanned for vulnerabilities before being pushed to the registry, and infrastructure code such as Terraform is scanned for security misconfigurations. Secrets should never be hardcoded in Git or pipeline files; instead, I use a secure secrets-management solution and short-lived credentials wherever possible. Before deployment, I perform appropriate security and policy checks, and production deployment should require proper approvals. After deployment, I continue monitoring the application, infrastructure, and security events. The overall approach is **shift-left security combined with runtime security and continuous monitoring**.

### 8. Pipeline works in staging but fails in production — how do you systematically debug?

When a pipeline succeeds in staging but fails in production, I first compare the two environments instead of assuming the application code is the problem. I check the exact Git commit, Docker image, configuration, environment variables, secrets, IAM permissions, network connectivity, Kubernetes resources, and infrastructure differences. I verify that the same artifact tested in staging is being promoted to production rather than rebuilding it differently. I then check pipeline logs, Kubernetes events, application logs, and deployment status to identify the exact failure point. If the issue is configuration-related, I compare the relevant configuration values without exposing secrets. I also check production-specific dependencies such as databases, DNS, load balancers, security groups, and IAM permissions. Once the root cause is identified, I fix the configuration or infrastructure issue and improve the pipeline so that the same problem can be detected earlier.

---

# Cloud & Infrastructure

### 9. Design a multi-region, highly available architecture with failover and data consistency.

For a multi-region highly available architecture, I would deploy the application across at least two AWS regions and distribute traffic using a global DNS or traffic-management solution. Each region would have multiple Availability Zones, private subnets, load balancers, auto-scaling, and containerized or compute workloads. For data, the design depends on the application's consistency requirements. For example, a database can use an appropriate cross-region replication strategy, while object storage can use cross-region replication. DNS health checks or global traffic routing can redirect users from an unhealthy region to a healthy region. I would also define RPO and RTO requirements because there is always a trade-off between availability, consistency, complexity, and cost. The architecture should include automated backups, monitoring, disaster-recovery testing, and documented failover procedures rather than relying only on infrastructure redundancy.

### 10. Your AWS bill increased 3x overnight — how do you identify the root cause?

If the AWS bill suddenly increases three times overnight, I first determine which service, account, region, or resource caused the increase using AWS Cost Explorer and billing reports. I compare the current usage with the previous day's and look for unusual changes in services such as EC2, EKS, NAT Gateway, data transfer, S3, RDS, or load balancers. I then identify the specific resources responsible for the increased usage and check recent deployments, Terraform changes, autoscaling activity, and application traffic. For example, an incorrect auto-scaling configuration or large increase in NAT Gateway data processing could create unexpected costs. I also check CloudTrail and infrastructure changes to determine who or what introduced the change. After identifying the cause, I stop unnecessary resources if safe, correct the configuration, and introduce AWS Budgets, cost alerts, tagging, and monitoring to prevent similar incidents.

### 11. How do you handle infrastructure drift in Terraform across multiple teams?

I handle Terraform drift by making Terraform the source of truth for infrastructure and controlling how changes are made. I use remote state, state locking, Git-based workflows, pull requests, and CI/CD pipelines so that infrastructure changes are reviewed before being applied. I periodically run `terraform plan` to detect differences between the Terraform configuration, state, and actual infrastructure. If someone manually changes an AWS resource, Terraform should detect the difference during the next plan. Depending on the situation, I either revert the manual change through Terraform or intentionally update the Terraform configuration to represent the desired state. For multiple teams, I also separate ownership using modules, environments, and state files so that one team does not accidentally modify infrastructure owned by another team.

### 12. Terraform apply failed midway — how do you recover without corrupting state?

If `terraform apply` fails midway, I don't manually modify the state file or immediately run destructive commands. First, I identify which resources were successfully created or modified and inspect the Terraform state using `terraform state list` and `terraform show`. Terraform normally updates state as resources are successfully processed, so the state should represent the resources it knows about. I then run `terraform plan` to understand what Terraform currently thinks is different from the desired configuration. If a resource exists in AWS but is missing from state, I may need to import it using `terraform import` depending on the situation. I also verify the remote backend and locking status before retrying. After resolving the actual failure, I run `terraform plan` again and only then perform another `terraform apply`. I avoid manually editing the state file because that can introduce serious inconsistencies.

---

# Security & Secrets

### 13. How do you design secure secrets management across 100+ microservices?

For hundreds of microservices, I avoid storing secrets directly in source code, Docker images, Git repositories, or plain-text Kubernetes manifests. I would centralize secrets using a dedicated secrets-management solution such as AWS Secrets Manager or another enterprise-approved solution. Access should follow the principle of least privilege, where each workload receives only the secrets it actually requires. In Kubernetes, secrets can be integrated into workloads using appropriate mechanisms such as CSI-based secret integrations or Kubernetes Secrets with strong access controls and encryption. I also use IAM roles for workloads instead of embedding AWS access keys inside containers. Secrets should be rotated regularly, access should be audited, and production and non-production secrets should be separated. The objective is to make secrets secure, centrally managed, auditable, and automatically rotatable.

### 14. Your system passed all scans but got compromised — what security layers were missing?

If a system passes vulnerability scans but still gets compromised, I would assume that vulnerability scanning covered only part of the security model. Security requires multiple layers, including identity security, network controls, secrets protection, runtime security, access management, configuration security, monitoring, and incident response. The missing layer could be an overly permissive IAM policy, leaked credentials, an exposed service, weak authentication, compromised dependency, misconfigured cloud resource, or an attack that was not detectable through static vulnerability scanning. I would investigate logs, CloudTrail, application access logs, network activity, container activity, and authentication events to identify the attack path. After containment, I would rotate compromised credentials, patch the vulnerability if applicable, tighten IAM and network controls, improve runtime detection, and perform a post-incident review. The key lesson is that **passing a vulnerability scan does not mean the entire system is secure**.

---

# Observability & Reliability

### 15. How do you design observability — logs, metrics, and traces — for a distributed system?

For a distributed system, I design observability around three major signals: **logs, metrics, and traces**. Metrics provide numerical information about system health, such as CPU, memory, request rate, latency, and error rate. Logs provide detailed information about what happened inside an application or infrastructure component. Distributed tracing helps follow a request across multiple microservices and identify where latency or failures occur. In Kubernetes environments, I can use Prometheus for metrics, Grafana for dashboards, a centralized logging solution for logs, and OpenTelemetry-compatible tooling for traces. I also ensure that services have consistent labels, correlation IDs, structured logs, and meaningful dashboards. The objective is not simply to collect data but to quickly answer: **What is broken, where is it broken, why is it broken, and which users are affected?**

### 16. How do you implement SLO-based alerting without alert fatigue?

I start by defining meaningful Service Level Objectives based on user experience, such as availability, latency, or successful request percentage. Instead of creating alerts for every infrastructure metric, I focus alerts on conditions that indicate a real impact to the service or a high risk of violating the SLO. I use error budgets to determine how much unreliability is acceptable and prioritize alerts based on severity. For example, a temporary increase in CPU may not require an immediate page if the application is healthy, whereas a rapidly increasing error rate or SLO burn rate should trigger an alert. I also use appropriate warning and critical thresholds, deduplicate alerts, route them to the correct team, and regularly review noisy alerts. This approach keeps alerting focused on **actionable user-impacting problems rather than every metric fluctuation**.

### 17. Service latency spikes every 60 seconds — how do you debug the root cause?

If latency spikes exactly every 60 seconds, the regular interval itself is an important clue. I would first correlate the spike with application logs, metrics, traces, infrastructure metrics, and scheduled jobs. I would investigate whether a cron job, health check, database connection pool, cache refresh, garbage collection, DNS lookup, token refresh, or external API call is occurring every minute. I would also check CPU and memory usage during the spike and examine network and load-balancer metrics. Distributed tracing can help identify which downstream dependency becomes slow at that exact time. I would compare the timestamps across application and infrastructure logs to establish a clear correlation. Once the responsible component is identified, I would fix the underlying issue rather than simply increasing resources.

---

# Production & Incident Handling

### 18. Production is down — what are your first 5 steps under pressure?

When production is down, my first priority is to restore service safely while simultaneously identifying the root cause. First, I confirm the incident and determine the scope, such as whether all users or only a specific service are affected. Second, I check monitoring dashboards, alerts, load balancer health, Kubernetes status, and recent deployments to quickly identify obvious failures. Third, I communicate with the incident-response team and establish a clear owner and communication channel. Fourth, if a recent deployment is strongly correlated with the outage and rollback is safe, I consider rolling back to the last known good version. Fifth, I continue investigating logs, metrics, events, infrastructure, and dependencies while monitoring recovery. After service restoration, I perform a detailed root-cause analysis and document preventive actions so the same incident is less likely to happen again.

### 19. How do you design systems for graceful degradation during failures?

Graceful degradation means that when one component fails, the entire application should not necessarily become unavailable. I design systems with redundancy, timeouts, retries with backoff, circuit breakers, caching, queue-based processing, health checks, and appropriate fallback behavior. For example, if a recommendation service becomes unavailable, the main application can still display the core product information instead of returning an error to the user. In Kubernetes, I use multiple replicas, proper readiness and liveness probes, PodDisruptionBudgets, and appropriate autoscaling. For external dependencies, I use reasonable timeout values and avoid uncontrolled retries that can create cascading failures. The objective is to maintain the most important functionality even when non-critical components are degraded.

### 20. How do you ensure zero-downtime cluster upgrades in Kubernetes?

For zero-downtime Kubernetes upgrades, I first review the upgrade path and confirm compatibility of applications, APIs, Helm charts, controllers, CNI, CSI drivers, and other add-ons. I make sure applications have multiple replicas, correct readiness probes, appropriate PodDisruptionBudgets, and sufficient capacity to tolerate node replacement. I upgrade the control plane according to the platform's supported procedure and then upgrade worker nodes gradually rather than all at once. During node upgrades, Pods are safely drained and rescheduled onto healthy nodes. I continuously monitor node status, Pod health, application error rates, latency, and traffic. After the upgrade, I validate system components, workloads, services, ingress, networking, storage, and monitoring. The key principle is to maintain enough healthy capacity throughout the process so that application traffic continues without interruption



# Senior DevOps / SRE Interview Questions & Answers

## 𝗟𝗜𝗡𝗨𝗫 & 𝗦𝗬𝗦𝗧𝗘𝗠𝗦

### 1. How do you prove Linux OOM-killed a process?

I would first check the kernel logs because an OOM kill is recorded by the Linux kernel. Commands such as `dmesg -T | grep -i -E "oom|out of memory|killed process"` or `journalctl -k | grep -i oom` can show whether the kernel invoked the Out-Of-Memory killer and which process was terminated. I would also check memory usage using `free -h`, `vmstat`, `top`, or `ps` and compare it with historical monitoring data. In a containerized environment, I would additionally check whether the container or Pod was terminated with an `OOMKilled` reason. I would then identify whether the issue was caused by insufficient host memory, an application memory leak, excessive workload growth, or an incorrectly configured container memory limit.

---

### 2. Load avg 20 but CPU 25% — what’s the bottleneck?

A high load average with relatively low CPU utilization usually indicates that processes are waiting for something other than CPU, commonly disk I/O, network I/O, or other uninterruptible waits. I would check `top`, `vmstat`, `iostat`, and process states to determine whether many processes are in the `D` state. I would also examine disk latency, IOPS, filesystem performance, network connectivity, NFS/EBS performance, and database dependencies. A load average of 20 does not automatically mean the CPU is overloaded; it represents the number of runnable or uninterruptible tasks. Therefore, I would correlate load average with CPU utilization, I/O wait, memory pressure, and application behavior before identifying the actual bottleneck.

---

### 3. Memory leak vs cache/workload growth — how do you identify it?

I would monitor memory usage over time rather than looking at a single point in time. A memory leak generally shows continuously increasing memory consumption that does not decrease even when workload decreases or memory is released. Cache growth, on the other hand, may increase memory usage but should stabilize or be reclaimable when memory pressure occurs. I would compare application memory metrics with workload volume, request rates, cache size, garbage collection metrics, and process-level RSS usage. Tools such as `top`, `ps`, `/proc/<pid>/status`, application profilers, and APM tools can help identify the process responsible. I would also perform controlled testing by reducing traffic and observing whether memory is released. If memory continues increasing independently of workload, I would investigate a potential application memory leak.

---

### 4. What happens when file-descriptor limits are reached?

When a process reaches its file-descriptor limit, it cannot open additional files, sockets, pipes, or other file-descriptor-based resources. Applications may start producing errors such as `Too many open files`, and network connections may fail because sockets also consume file descriptors. I would verify the current limits using `ulimit -n` and inspect process usage through `/proc/<pid>/fd` or commands such as `lsof`. I would determine whether the issue is caused by an application leak, too many concurrent connections, or an unnecessarily low operating-system limit. The correct solution is not simply increasing the limit; I would first fix the underlying resource leak and then increase the appropriate system and service limits if the workload legitimately requires more descriptors.

---

### 5. IOPS normal but latency high — what do you check?

I would not assume that normal IOPS means the storage system is healthy because latency can increase even when the number of operations is within expected limits. I would check storage latency metrics, throughput, queue depth, burst credits where applicable, filesystem behavior, and individual request sizes. I would also investigate whether the application is performing synchronous or random I/O and whether there are downstream dependencies causing apparent storage latency. For AWS workloads, I would examine EBS volume metrics and instance-level limits, along with CloudWatch metrics. I would compare the affected resource against a healthy resource and correlate latency spikes with deployments, traffic patterns, database activity, or backup jobs.

---

# 𝗡𝗘𝗧𝗪𝗢𝗥𝗞𝗜𝗡𝗚

### 6. Service works in one AZ but fails in another — how do you isolate it?

I would compare the complete network path between the working and failing Availability Zones. I would check subnet route tables, security groups, Network ACLs, NAT gateways, VPC endpoints, load balancer targets, DNS resolution, and application configuration. I would test connectivity from resources in both AZs using tools such as `curl`, `nc`, `ping` where supported, `traceroute`, and DNS utilities. I would also compare VPC Flow Logs and application logs to identify whether packets are being rejected or whether the request reaches the application but fails later. If the issue is specific to one AZ, I would inspect AZ-specific resources such as NAT gateways, routes, targets, or infrastructure capacity rather than treating it as a global networking issue.

---

### 7. TCP connects but HTTP hangs — what can fail after the handshake?

A successful TCP connection only proves that the TCP connection was established; it does not prove that the HTTP application is functioning correctly. After the handshake, the server may fail to process the request because of application thread exhaustion, connection-pool exhaustion, TLS issues, proxy behavior, slow downstream services, database latency, or application-level deadlocks. I would use `curl -v`, application logs, reverse-proxy logs, packet captures where appropriate, and monitoring metrics to determine where the request stops progressing. I would also check whether the client is waiting for response headers, response data, or a downstream dependency.

---

### 8. How do you locate intermittent packet loss?

I would first establish whether packet loss occurs consistently between specific endpoints or only intermittently. I would use tools such as `ping`, `mtr`, `traceroute`, and application-level health checks from multiple locations. I would correlate packet loss with timestamps and inspect VPC Flow Logs, network-device metrics, load balancer metrics, and interface-level statistics. I would compare multiple AZs, subnets, instances, and network paths to determine whether the issue is endpoint-specific, AZ-specific, or network-path-specific. If packet loss occurs only for a particular application, I would also investigate security groups, Network ACLs, MTU mismatches, connection tracking, and application behavior.

---

### 9. Connection vs read timeout? How can retries cause a storm?

A connection timeout occurs when a client cannot establish a connection to the destination within the configured time. A read timeout occurs after the connection has been established but the client does not receive the expected response within the configured period. If many clients experience timeouts and automatically retry, the retries can increase traffic against an already unhealthy service. This creates a retry storm, which can consume threads, connections, CPU, database connections, and network resources and make the original problem worse. I would use appropriate timeout values, exponential backoff, jitter, retry limits, and circuit breakers to prevent uncontrolled retries.

---

### 10. DNS works in one region but fails in another — how do you debug?

I would first compare DNS resolution from both regions using tools such as `dig` and `nslookup`. I would check whether the records are different because of Route 53 routing policies such as latency-based, weighted, failover, or geolocation routing. I would verify Route 53 health checks, hosted-zone configuration, TTLs, resolver behavior, and regional endpoints. In private environments, I would also check Route 53 Resolver endpoints, forwarding rules, VPC DNS settings, and connectivity between the VPC and DNS infrastructure. I would compare the exact DNS response, nameserver response, and resolved IP address from both regions before investigating the application itself.

---

# 𝗞𝗨𝗕𝗘𝗥𝗡𝗘𝗧𝗘𝗦

### 11. Pods are Ready, but users see failures — where do you start?

I would start from the user-facing layer and work inward. First, I would check the load balancer, Ingress, Service, and endpoint configuration. I would verify whether the Service selector correctly matches the intended Pods and whether the Service has healthy endpoints. Then I would test the Service directly from inside the cluster and compare it with direct Pod connectivity. I would inspect HTTP status codes, application logs, Ingress/load-balancer logs, latency, and downstream dependencies. A Pod being Ready only means that its readiness condition passed; it does not guarantee that the complete user request path is functioning correctly.

---

### 12. Traffic increases 5× but HPA reacts late — why and how do you improve it?

HPA may react late because it depends on metrics collection and evaluation intervals, and CPU-based scaling may not immediately reflect request traffic. There can also be application startup time, image-pull time, scheduling delays, or insufficient cluster capacity. I would check the HPA configuration, target metrics, metrics-server availability, stabilization windows, scaling policies, Pod startup time, and Cluster Autoscaler behavior. For request-driven workloads, I could use custom or external metrics such as requests per second, queue depth, or active connections instead of relying only on CPU. I would also maintain an appropriate minimum replica count and configure scale-up policies to respond faster to large traffic increases.

---

### 13. What happens when a Kubernetes node fails?

When a node fails, the Kubernetes control plane detects that the node is no longer healthy and eventually marks it `NotReady`. Pods running on that node become unavailable. For workloads managed by Deployments, ReplicaSets, or StatefulSets, Kubernetes attempts to create replacement Pods on healthy nodes according to scheduling constraints. A Service stops routing traffic to endpoints that are no longer healthy. The exact recovery behavior depends on Pod disruption handling, workload controllers, storage, scheduling constraints, and cluster capacity. I would check node health, replacement Pod scheduling, persistent volumes, application availability, and whether sufficient capacity exists on the remaining nodes.

---

### 14. How can readiness-probe failures cause a partial outage?

A readiness probe determines whether a Pod should receive traffic. If the probe starts failing, Kubernetes removes that Pod from the Service endpoints even though the container may still be running. If enough Pods fail readiness simultaneously, the Service may have too few healthy endpoints or potentially no endpoints at all, resulting in partial or complete application failure. I would investigate the readiness endpoint, probe timeout, failure threshold, application startup behavior, dependencies, and resource pressure. I would ensure the readiness probe accurately represents the application's ability to serve traffic and avoid overly aggressive probe settings that can unnecessarily remove healthy Pods.

---

### 15. How do you reduce blast radius in a large multi-team cluster?

I would use strong workload isolation and controlled access. Namespaces can separate teams and environments, while RBAC ensures teams can access only the resources they own. ResourceQuotas and LimitRanges prevent one team from consuming excessive cluster resources. NetworkPolicies restrict unnecessary communication between workloads. Taints, tolerations, node affinity, and topology spread constraints can isolate critical workloads. PodDisruptionBudgets help protect availability during voluntary disruptions. I would also use separate node groups for workloads with different reliability or security requirements and apply admission policies to enforce standards. For highly sensitive or critical workloads, separate clusters may be preferable.

---

# 𝗖𝗜/𝗖𝗗 & 𝗥𝗘𝗟𝗘𝗔𝗦𝗘𝗦

### 16. Pipeline succeeds but users get 500s — how?

A successful pipeline only confirms that the defined CI/CD stages completed; it does not necessarily prove that the application is functioning correctly in production. I would first check whether the correct application version was deployed and whether the Kubernetes Deployment, Pods, Service, Ingress, and load balancer are healthy. I would inspect application logs and HTTP 5xx metrics and compare the failure timestamp with the deployment. I would also verify environment variables, ConfigMaps, Secrets, database connectivity, downstream APIs, and application dependencies. If the issue started immediately after deployment, I would compare the new version with the previous version and consider rolling back. I would then add post-deployment smoke tests and health checks so similar failures are detected automatically before the pipeline is marked successful.

---

### 17. Release fails during peak traffic — rollback, roll-forward, flag, or hotfix?

The decision depends on the failure type, business impact, and rollback safety. If the new release is clearly causing severe production impact and the previous version is known to be healthy, I would normally prioritize rollback. If the database schema or infrastructure changes are not backward compatible, rollback may not be safe and a roll-forward or hotfix may be required. Feature flags are useful when the problematic functionality can be disabled without reverting the entire release. During peak traffic, I would prioritize restoring service and minimizing user impact while communicating clearly with stakeholders. After stabilization, I would perform RCA and improve the deployment strategy.

---

### 18. CI fails 1/20 runs — how do you find the cause?

I would first identify whether the failures correlate with a particular runner, node, branch, dependency, time period, or stage. I would collect logs from successful and failed executions and compare them. I would investigate flaky tests, network dependencies, external services, resource exhaustion, race conditions, cache corruption, package repository availability, and runner health. If the same commit succeeds repeatedly but occasionally fails, that strongly suggests nondeterministic behavior rather than a code defect alone. I would reproduce the failure, isolate the unreliable component, and fix the underlying cause instead of simply adding automatic retries. Retries can be used carefully as a temporary mitigation for genuinely transient failures.

---

### 19. How would you design multi-region CI/CD with minimal impact?

I would keep the build process consistent while allowing deployment to each region independently. Application artifacts should be immutable and stored in a reliable artifact repository or replicated registry. The pipeline would deploy first to a lower-risk region or a small percentage of traffic, perform automated validation, and then progressively deploy to other regions. Infrastructure would be managed through Terraform or another IaC solution with separate state and environment boundaries. The deployment strategy should support rollback at the regional level so a failed deployment does not affect all regions. Health checks, observability, DNS or global load-balancing controls, and automated rollback would be integrated into the pipeline.

---

### 20. How would you validate an untested rollback?

I would never rely on a rollback procedure that has never been tested in an environment where it can be safely validated. I would reproduce the production architecture in a lower environment and intentionally deploy a known-bad version. Then I would execute the rollback procedure and verify application functionality, database compatibility, traffic routing, configuration, and monitoring. For Kubernetes, I would validate Deployment or Helm rollback behavior and ensure the previous image remains available. I would also test database rollback compatibility because application rollback can fail if schema changes are irreversible. Afterward, I would document the procedure and periodically test it through controlled production exercises or disaster-recovery drills.

---

# 𝗧𝗘𝗥𝗥𝗔𝗙𝗢𝗥𝗠 / 𝗜𝗮𝗖

### 21. How can Terraform plan succeed but apply cause an outage?

`terraform plan` is based on the configuration, current state, and information available during planning, but the real infrastructure can change between plan and apply. External changes, provider behavior, unknown values, race conditions, dependencies, or changes made by other systems can cause the actual apply to behave differently. A plan can also show a technically valid change that is operationally risky, such as replacing a production resource. I would use a reviewed and saved plan for production, protect critical resources, validate dependencies, and use appropriate lifecycle rules. I would also perform changes in stages and monitor the infrastructure during the apply.

---

### 22. How do you safely recover corrupted Terraform state?

I would first stop all Terraform operations to prevent further state changes. Then I would identify whether the state is actually corrupted or simply out of sync with the infrastructure. If using a remote backend, I would check state versioning and backups and restore the most recent known-good state. I would inspect the restored state and compare it with the real infrastructure before running another apply. If necessary, resources can be re-imported into Terraform state. I would avoid manually editing state unless absolutely necessary and would use Terraform state commands carefully. After recovery, I would investigate why the corruption occurred and improve backend access controls, locking, backup, and versioning.

---

### 23. How do you handle Terraform drift?

Terraform drift occurs when infrastructure changes outside Terraform and the real infrastructure no longer matches the Terraform state/configuration. I would detect drift through `terraform plan`, refresh-related operations, monitoring, or scheduled drift detection. I would then determine whether the manual change was intentional or unauthorized. If Terraform should remain the source of truth, I would update the Terraform configuration to represent the desired state and apply it. If the external change should be preserved, I may update the Terraform configuration or import the resource state as appropriate. For production environments, I would reduce manual changes through access controls, IaC policies, and automated drift detection.

---

### 24. How do you safely break-change a shared Terraform module?

I would avoid directly changing the module in a way that unexpectedly breaks existing consumers. First, I would identify all module consumers and understand the impact of the proposed change. I would introduce a new module version with clear versioning and document the breaking changes. Existing environments would continue using the current version while environments are migrated gradually. I would test the new version in development and staging before production. I would also use automated Terraform validation, plan reviews, and CI checks. Once all consumers are migrated successfully, the old version can eventually be deprecated.

---

### 25. How do you prevent accidental destruction of critical resources?

I would use multiple layers of protection. Terraform lifecycle rules such as `prevent_destroy = true` can protect especially critical resources. Production plans should require peer review and approval before apply. Remote state should have locking, versioning, and access controls. I would separate production state from lower environments and restrict who can execute production changes. Before applying destructive



# 🔍𝗗𝗲𝘃𝗢𝗽𝘀 𝗜𝗻𝘁𝗲𝗿𝘃𝗶𝗲𝘄 𝗤𝘂𝗲𝘀𝘁𝗶𝗼𝗻𝘀 𝗘𝘅𝗽𝗹𝗮𝗶𝗻𝗲𝗱 — 𝗢𝗻𝗲 𝗮𝘁 𝗮 𝗧𝗶𝗺𝗲!

𝗦𝗰𝗲𝗻𝗮𝗿𝗶𝗼 : 𝗔 𝘁𝗲𝗮𝗺𝗺𝗮𝘁𝗲 𝗮𝗰𝗰𝗶𝗱𝗲𝗻𝘁𝗮𝗹𝗹𝘆 𝗽𝘂𝘀𝗵𝗲𝗱 𝗞𝘂𝗯𝗲𝗿𝗻𝗲𝘁𝗲𝘀 𝘀𝗲𝗰𝗿𝗲𝘁𝘀 𝘁𝗼 𝗚𝗶𝘁 ? 𝗛𝗼𝘄 𝘄𝗶𝗹𝗹 𝘆𝗼𝘂 𝘁𝗮𝗰𝗸𝗹𝗲 𝘁𝗵𝗶𝘀 𝗶𝘀𝘀𝘂𝗲 ?

 ```
𝗦𝘁𝗲𝗽 𝟭: 𝗔𝘀𝘀𝗲𝘀𝘀 𝘁𝗵𝗲 𝗘𝘅𝗽𝗼𝘀𝘂𝗿𝗲 :
 1. Was the repository public or private?
 2. What kind of secret was exposed?
 • AWS Access Key
 • Kubernetes Secret manifest
 • Database password
 • API token
 • SSH private key
 3. Has anyone cloned or forked the repository?
 4. How long has the secret been exposed?
This helps determine the severity of the incident.

𝗦𝘁𝗲𝗽 𝟮: 𝗥𝗼𝘁𝗮𝘁𝗲 𝘁𝗵𝗲 𝗦𝗲𝗰𝗿𝗲𝘁 𝗜𝗺𝗺𝗲𝗱𝗶𝗮𝘁𝗲𝗹𝘆 (𝗛𝗶𝗴𝗵𝗲𝘀𝘁 𝗣𝗿𝗶𝗼𝗿𝗶𝘁𝘆)
* If an AWS Access Key was exposed:
 • Create a new Access Key.
 • Update applications to use the new key.
 • Disable and delete the compromised key.
* If it's a Kubernetes Secret containing API credentials:
 • Generate new credentials.
 • Update the Secret object.
 • Redeploy workloads if required.

𝗦𝘁𝗲𝗽 𝟯: 𝗥𝗲𝗺𝗼𝘃𝗲 𝘁𝗵𝗲 𝗦𝗲𝗰𝗿𝗲𝘁 𝗳𝗿𝗼𝗺 𝗚𝗶𝘁 :
If the secret has already been pushed, the secret should be removed from the repository history using tools designed for history rewriting, such as:
𝗴𝗶𝘁 𝗳𝗶𝗹𝘁𝗲𝗿-𝗿𝗲𝗽𝗼 (𝗿𝗲𝗰𝗼𝗺𝗺𝗲𝗻𝗱𝗲𝗱)
𝗕𝗙𝗚 𝗥𝗲𝗽𝗼-𝗖𝗹𝗲𝗮𝗻𝗲𝗿
After rewriting history: 𝗴𝗶𝘁 𝗽𝘂𝘀𝗵 --𝗳𝗼𝗿𝗰𝗲 (Be aware that collaborators will need to synchronize their local clones because history has changed.)

𝗦𝘁𝗲𝗽 𝟰: 𝗖𝗵𝗲𝗰𝗸 𝗥𝗲𝗽𝗼𝘀𝗶𝘁𝗼𝗿𝘆 𝗛𝗶𝘀𝘁𝗼𝗿𝘆 : 
Search the repository to ensure the secret doesn't exist elsewhere by using 𝗴𝗶𝘁 𝗹𝗼𝗴 command.

𝗦𝘁𝗲𝗽 𝟱: 𝗡𝗼𝘁𝗶𝗳𝘆 𝘁𝗵𝗲 𝗧𝗲𝗮𝗺

𝗦𝘁𝗲𝗽 𝟲: 𝗣𝗿𝗲𝘃𝗲𝗻𝘁 𝗜𝘁 𝗳𝗿𝗼𝗺 𝗛𝗮𝗽𝗽𝗲𝗻𝗶𝗻𝗴 𝗔𝗴𝗮𝗶𝗻 (𝗠𝗼𝘀𝘁 𝗜𝗺𝗽𝗼𝗿𝘁𝗮𝗻𝘁)
* 𝗨𝘀𝗲 𝗚𝗶𝘁 𝗽𝗿𝗲-𝗰𝗼𝗺𝗺𝗶𝘁 𝗵𝗼𝗼𝗸𝘀 and tools like 𝗚𝗶𝘁𝗹𝗲𝗮𝗸𝘀, 𝗚𝗶𝘁 𝗦𝗲𝗰𝗿𝗲𝘁𝘀 to block commits containing secrets.
* 𝗨𝘀𝗲 𝗮 𝗦𝗲𝗰𝗿𝗲𝘁 𝗠𝗮𝗻𝗮𝗴𝗲𝗿 : Instead of storing secrets in Git,use AWS Secrets Manager , AWS Systems Manager Parameter Store,HashiCorp Vault or External Secrets Operator for Kubernetes
* 𝗖𝗜/𝗖𝗗 𝗦𝗲𝗰𝗿𝗲𝘁 𝗦𝗰𝗮𝗻𝗻𝗶𝗻𝗴 :Run secret scanning during pull requests.
```

# Docker, Kubernetes, Terraform, CI/CD, Linux & Networking Interview Questions
## Senior DevOps Interview Preparation (Part 1)

---

# 🐳 DOCKER & CONTAINERS

# 1. What is the actual difference between ADD and COPY in a Dockerfile?

## Answer

Both `ADD` and `COPY` are Dockerfile instructions used to copy files from the host into the Docker image, but `ADD` provides additional functionality.

### COPY

- Simply copies files or directories from the local system to the image.
- Preferred for most use cases because it is predictable and secure.
- Does **not** extract archives or download files from URLs.

Example:

```dockerfile
COPY app.jar /app/
```

---

### ADD

In addition to copying files, `ADD` can:

- Automatically extract local `.tar` archives.
- Download files from remote URLs (although this is generally discouraged).

Example:

```dockerfile
ADD app.tar.gz /opt/
```

Docker automatically extracts `app.tar.gz` into `/opt`.

---

### Comparison

| Feature | COPY | ADD |
|----------|------|-----|
| Copy local files | ✅ | ✅ |
| Extract local tar files | ❌ | ✅ |
| Download remote URLs | ❌ | ✅ |
| Recommended for most cases | ✅ | ❌ |

---

### Best Practice

Use **COPY** unless you specifically need automatic archive extraction.

---

### Production Interview Answer

> I prefer `COPY` because it performs only file copying, making Dockerfiles more predictable and secure. I use `ADD` only when I intentionally need automatic extraction of local tar archives. Downloading files with `ADD` is generally avoided in production because it reduces build reproducibility.

---

# 2. How do multi-stage builds help reduce production image sizes?

## Answer

Multi-stage builds allow us to separate the build environment from the runtime environment.

Instead of shipping the entire build toolchain (Maven, Gradle, Node.js, compilers), we copy only the compiled application into a lightweight runtime image.

---

### Without Multi-Stage Build

```
Ubuntu
↓

JDK

↓

Maven

↓

Source Code

↓

Dependencies

↓

Application
```

Final image may exceed **800 MB**.

---

### With Multi-Stage Build

```
Stage 1

Maven

↓

Compile Application

↓

Generate JAR

------------------------

Stage 2

OpenJDK Slim

↓

Copy JAR Only

↓

Run Application
```

Final image may be **150–250 MB**.

---

### Benefits

- Smaller image size
- Faster deployments
- Reduced attack surface
- Faster image pull times
- Lower storage costs

---

### Example

```dockerfile
# Build Stage
FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /app

COPY . .

RUN mvn clean package

# Runtime Stage
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=builder /app/target/app.jar app.jar

ENTRYPOINT ["java","-jar","app.jar"]
```

---

### Production Interview Answer

> Multi-stage builds separate the build and runtime environments. I compile the application in the first stage using build tools such as Maven, then copy only the generated artifact into a lightweight runtime image. This significantly reduces image size, improves security, and speeds up deployments.

---

# 3. Which two Linux kernel mechanisms are responsible for container isolation and resource limits?

## Answer

Containers rely primarily on two Linux kernel features:

### 1. Namespaces

Namespaces provide **isolation**.

Each container gets its own:

- Process IDs (PID)
- Network stack
- Mount points
- Hostname
- IPC
- Users

Example:

```
Container A

PID 1

Container B

PID 1
```

Both containers think they are running their own PID 1 process.

---

### 2. Control Groups (cgroups)

cgroups control **resource allocation**.

They limit:

- CPU
- Memory
- Disk I/O
- Network bandwidth
- Processes

Example:

```yaml
resources:
  limits:
    cpu: "2"
    memory: "4Gi"
```

The kernel enforces these limits.

---

### Production Interview Answer

> Containers use Linux namespaces for process and network isolation, while cgroups enforce resource limits such as CPU and memory. Together, they provide secure isolation and controlled resource usage without requiring full virtual machines.

---

# 4. What is the difference between CMD and ENTRYPOINT?

## Answer

Both define the default command executed when a container starts.

---

### CMD

Provides a default command that users can easily override.

Example:

```dockerfile
CMD ["nginx","-g","daemon off;"]
```

Override:

```bash
docker run image ls
```

The `ls` command replaces the CMD.

---

### ENTRYPOINT

Defines the main executable.

Example:

```dockerfile
ENTRYPOINT ["python"]
```

Running:

```bash
docker run image app.py
```

Executes:

```
python app.py
```

---

### CMD + ENTRYPOINT Together

```dockerfile
ENTRYPOINT ["python"]

CMD ["app.py"]
```

Default:

```
python app.py
```

Override:

```bash
docker run image test.py
```

Executes:

```
python test.py
```

---

### Comparison

| Feature | CMD | ENTRYPOINT |
|----------|-----|------------|
| Default command | ✅ | ❌ |
| Main executable | ❌ | ✅ |
| Easily overridden | ✅ | ❌ |

---

### Production Interview Answer

> `ENTRYPOINT` defines the main executable that always runs, while `CMD` provides default arguments or commands that can be overridden. In production, I often use `ENTRYPOINT` for the application binary and `CMD` for default runtime arguments.

---

# ☸️ KUBERNETES

# 5. What is the core difference between a ClusterIP and a NodePort Service?

## Answer

### ClusterIP

- Default Service type.
- Accessible only within the Kubernetes cluster.
- Used for internal service-to-service communication.

Example:

```
Frontend

↓

Backend Service

↓

Database
```

---

### NodePort

- Exposes the Service on a static port (30000–32767) on every worker node.
- Accessible from outside the cluster.

Example:

```
Client

↓

NodeIP:30080

↓

Service

↓

Pods
```

---

### Comparison

| ClusterIP | NodePort |
|------------|----------|
| Internal only | External access |
| Default Service | Opens a port on each node |
| More secure | Primarily for development/testing |

---

### Production Interview Answer

> ClusterIP is used for internal communication between services inside the cluster, while NodePort exposes the service externally through a static port on every worker node. In production, I typically use ClusterIP with an Ingress Controller rather than exposing services directly through NodePort.

---

# 6. Why would you use a StatefulSet over a standard Deployment?

## Answer

A StatefulSet is designed for applications that require:

- Stable network identities
- Persistent storage
- Ordered deployment and scaling

Examples:

- PostgreSQL
- MySQL
- MongoDB
- Kafka

A Deployment is intended for stateless applications where Pods are interchangeable.

---

### Comparison

| Deployment | StatefulSet |
|------------|-------------|
| Stateless | Stateful |
| Random Pod names | Stable Pod names |
| Ephemeral storage | Persistent Volumes |
| Suitable for web apps | Suitable for databases |

---

### Production Interview Answer

> I use Deployments for stateless applications such as APIs and web services, and StatefulSets for databases or messaging systems that require stable identities and persistent storage.

# Kubernetes, Terraform & IaC Interview Questions
## Senior DevOps Interview Preparation (Part 2)

---

# ☸️ KUBERNETES

# 7. What is the function of the mutation phase in a Kubernetes Admission Controller?

## Answer

The **Mutation Admission Controller** intercepts API requests **before objects are stored in etcd** and can automatically modify or inject additional configurations into Kubernetes resources.

It runs **after authentication and authorization** but **before validation**.

### Request Flow

```
kubectl apply
      │
      ▼
Authentication
      │
      ▼
Authorization
      │
      ▼
Mutating Admission Controller
      │
      ▼
Validating Admission Controller
      │
      ▼
etcd
```

---

### Common Use Cases

- Inject sidecar containers (Istio, Linkerd)
- Add default labels and annotations
- Automatically inject resource requests/limits
- Add imagePullSecrets
- Enforce security settings
- Add tolerations or node selectors
- Inject environment variables

---

### Example

A user creates a Pod without CPU and memory limits:

```yaml
containers:
- name: app
  image: nginx
```

The Mutating Admission Controller automatically adds:

```yaml
resources:
  requests:
    cpu: "200m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

---

### Popular Mutating Admission Controllers

- MutatingAdmissionWebhook
- Istio Sidecar Injector
- Kyverno
- Open Policy Agent (OPA)
- Gatekeeper

---

### Production Interview Answer

> The Mutation Admission Controller modifies Kubernetes objects before they are persisted in etcd. It is commonly used to inject sidecars, resource limits, labels, annotations, security policies, and default configurations automatically, ensuring consistency across production workloads.

---

# 8. What is the exact difference between livenessProbe and readinessProbe?

## Answer

Both probes monitor container health but serve different purposes.

---

## Liveness Probe

Checks whether the application is **still running correctly**.

If the liveness probe fails:

- Kubernetes assumes the application is unhealthy.
- The container is restarted automatically.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
```

---

## Readiness Probe

Checks whether the application is **ready to serve traffic**.

If the readiness probe fails:

- The Pod is removed from the Service endpoints.
- No traffic is sent to the Pod.
- The container is **not restarted**.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
```

---

## Real Production Scenario

During application startup:

```
Pod Created

↓

Application Initializing

↓

Readiness = Failed

↓

Traffic NOT Sent

↓

Initialization Complete

↓

Readiness = Success

↓

Traffic Starts
```

---

If later the application hangs:

```
Application Frozen

↓

Liveness Fails

↓

Container Restarted
```

---

## Comparison

| Liveness Probe | Readiness Probe |
|----------------|-----------------|
| Detects unhealthy containers | Detects if application is ready |
| Restarts container | Stops traffic only |
| Used for recovery | Used for load balancing |
| Prevents hung applications | Prevents failed requests |

---

### Production Interview Answer

> Liveness probes determine whether a container should be restarted, while readiness probes determine whether a Pod should receive traffic. In production, readiness probes prevent users from hitting unready applications, and liveness probes recover applications that become unhealthy or unresponsive.

---

# 🌍 TERRAFORM / IaC

# 9. What is the primary purpose of the terraform.tfstate file?

## Answer

The **terraform.tfstate** file is Terraform's source of truth. It stores the current state of infrastructure so Terraform knows what resources already exist and how they map to the configuration.

Without the state file, Terraform cannot accurately determine which resources need to be created, updated, or destroyed.

---

## State File Contains

- Resource IDs
- Resource attributes
- Metadata
- Dependency information
- Outputs
- Module information

---

## Why is it Important?

Terraform compares:

```
Terraform Code

VS

terraform.tfstate

↓

Execution Plan
```

Without the state file, Terraform may attempt to recreate existing resources or fail to manage them correctly.

---

## Where Should It Be Stored?

For team environments:

- AWS S3 (Remote Backend)
- Azure Storage Account
- Google Cloud Storage
- Terraform Cloud

Use **DynamoDB** (AWS) for state locking.

---

## Best Practices

- Never commit the state file to Git.
- Enable S3 versioning.
- Encrypt the state file.
- Restrict IAM access.
- Enable state locking.

---

### Production Interview Answer

> The terraform.tfstate file is Terraform's source of truth. It records the actual infrastructure state, allowing Terraform to compare it with the desired configuration. In production, I store it remotely in an encrypted S3 bucket with versioning enabled and use DynamoDB for state locking.

---

# 10. When should you use count versus for_each to loop through resources?

## Answer

Both create multiple resource instances but differ in how they identify those instances.

---

## count

Uses numeric indexes.

Example:

```hcl
count = 3
```

Creates:

```
server[0]
server[1]
server[2]
```

---

### Best For

- Identical resources
- Simple scaling
- Fixed number of resources

---

## for_each

Uses unique keys.

Example:

```hcl
for_each = {
  dev = "t3.micro"
  prod = "t3.large"
}
```

Creates:

```
server["dev"]
server["prod"]
```

---

### Best For

- Resources with unique names
- Maps
- Sets
- Environment-specific resources

---

## Why count Can Become a Problem

Suppose:

```
count = 3
```

Resources:

```
server[0]

server[1]

server[2]
```

If you remove the second resource, indexes shift:

```
server[0]

server[1]
```

Terraform may destroy and recreate resources unnecessarily.

With **for_each**, keys remain stable.

---

## Comparison

| count | for_each |
|--------|----------|
| Index-based | Key-based |
| Better for identical resources | Better for unique resources |
| Index changes can recreate resources | Stable resource identity |

---

### Production Interview Answer

> I use `count` for creating identical resources, such as multiple EC2 instances with the same configuration. I use `for_each` when resources have unique names or configurations because stable keys prevent unnecessary resource recreation during updates.

---

# 11. How does state locking work, and why is it crucial in a team environment?

## Answer

State locking prevents multiple users or CI/CD pipelines from modifying the same Terraform state simultaneously.

Without locking:

```
Engineer A

terraform apply

↓

Engineer B

terraform apply

↓

State Corruption
```

---

### AWS Implementation

```
Terraform

↓

S3 Backend

↓

DynamoDB Lock Table
```

Terraform acquires a lock before making changes. Other users must wait until the lock is released.

---

### Benefits

- Prevents race conditions
- Prevents state corruption
- Ensures infrastructure consistency
- Safe collaboration

---

### Production Interview Answer

> State locking ensures only one Terraform operation can modify the state at a time. In AWS, I use an S3 backend for remote state storage and a DynamoDB table for state locking to prevent concurrent updates and state corruption.

---

# 12. What is the difference between `terraform plan` and `terraform apply -refresh-only`?

## Answer

### terraform plan

- Compares Terraform configuration with the current infrastructure.
- Shows proposed changes.
- Does not modify infrastructure or state.

Example:

```bash
terraform plan
```

---

### terraform apply -refresh-only

- Refreshes the Terraform state with the actual infrastructure.
- Updates only the state file.
- Does not create, modify, or destroy resources.

Example:

```bash
terraform apply -refresh-only
```

---

### When to Use refresh-only

- Manual infrastructure changes occurred.
- State drift is suspected.
- Need to synchronize state without applying configuration changes.

---

## Comparison

| terraform plan | terraform apply -refresh-only |
|----------------|-------------------------------|
| Shows planned changes | Updates state only |
| No changes applied | No infrastructure changes |
| Detects drift | Synchronizes state with reality |

---

### Production Interview Answer

> `terraform plan` previews the changes required to align infrastructure with the configuration, while `terraform apply -refresh-only` updates the Terraform state to reflect the current infrastructure without making any changes. I use `refresh-only` when I need to synchronize the state after manual changes or investigate state drift.


# CI/CD, Observability, Linux & Networking Interview Questions
## Senior DevOps Interview Preparation (Part 3)

---

# 🚀 CI/CD & OBSERVABILITY

# 13. What is the technical difference between Continuous Delivery and Continuous Deployment?

## Answer

Both Continuous Delivery and Continuous Deployment automate software delivery, but they differ in the final deployment step.

### Continuous Delivery

Every code change automatically goes through:

- Build
- Unit Testing
- Security Scanning
- Integration Testing
- Packaging

The application is **ready for production**, but deployment requires **manual approval**.

```
Developer

↓

Git Push

↓

CI Pipeline

↓

Tests

↓

Build

↓

Manual Approval

↓

Production
```

**Example:** Jenkins pipeline waits for manager approval before production deployment.

---

### Continuous Deployment

Everything is automated.

If all tests pass, the application is automatically deployed to production without human intervention.

```
Developer

↓

Git Push

↓

CI Pipeline

↓

Tests

↓

Production
```

---

### Comparison

| Continuous Delivery | Continuous Deployment |
|----------------------|------------------------|
| Manual production approval | Fully automated |
| Production-ready artifacts | Automatically deployed |
| More control | Faster releases |
| Common in enterprises | Common in SaaS companies |

---

### Production Interview Answer

> Continuous Delivery automates building, testing, and packaging but requires manual approval before production deployment. Continuous Deployment extends this by automatically deploying every successful build to production without human intervention. In enterprise environments, Continuous Delivery is more common because it provides better release control.

---

# 14. How do you efficiently use caching in a CI pipeline to speed up build times?

## Answer

Caching avoids downloading the same dependencies repeatedly, significantly reducing pipeline execution time.

---

### Common Cache Types

- Maven Repository (`~/.m2`)
- Gradle Cache
- npm Cache
- pip Packages
- Docker Layers
- Terraform Providers
- Sonar Scanner Cache

---

### Example (GitHub Actions)

```yaml
- uses: actions/cache@v3
  with:
    path: ~/.m2
    key: maven-cache
```

---

### Jenkins Example

Cache:

```
~/.m2

Docker Layers

Node Modules
```

instead of downloading every build.

---

### Docker Layer Cache

Without Cache:

```
Download Dependencies

↓

Compile

↓

Package
```

Every build repeats all steps.

With Cache:

```
Reuse Existing Layers

↓

Build Only Changed Layers
```

---

### Benefits

- Faster builds
- Reduced network traffic
- Lower cloud costs
- Faster developer feedback

---

### Best Practices

- Cache dependencies only
- Avoid caching build artifacts
- Use checksum-based cache keys
- Invalidate cache when dependency files change

---

### Production Interview Answer

> I cache dependency repositories such as Maven, npm, Docker layers, and Terraform plugins to reduce build time. Cache keys are tied to dependency files like `pom.xml` or `package-lock.json`, ensuring caches are refreshed only when dependencies change.

---

# 15. What is the difference between structured logging and unstructured plain-text logging?

## Answer

### Unstructured Logging

Logs are plain text.

Example:

```
User login failed for admin from IP 10.0.0.5
```

Problems:

- Difficult to search
- Difficult to filter
- Hard to analyze automatically

---

### Structured Logging

Logs are stored in JSON or key-value format.

Example:

```json
{
  "timestamp":"2026-08-05T10:15:20Z",
  "level":"ERROR",
  "user":"admin",
  "ip":"10.0.0.5",
  "service":"login-api",
  "message":"Authentication failed"
}
```

---

### Benefits

- Easy filtering
- Better querying
- Faster troubleshooting
- Machine-readable
- Works well with ELK/OpenSearch

---

### Comparison

| Structured | Unstructured |
|------------|--------------|
| JSON format | Plain text |
| Searchable | Difficult to search |
| Better analytics | Limited analysis |
| Production recommended | Small applications |

---

### Production Interview Answer

> Structured logging stores logs in JSON format with consistent fields such as timestamp, service, request ID, and log level. This makes searching and correlation much easier in tools like ELK or OpenSearch. Plain-text logging is harder to query and is generally avoided in large production environments.

---

# 16. In Prometheus, what is the difference between a Gauge and a Counter metric type?

## Answer

Prometheus provides different metric types for different monitoring use cases.

---

## Counter

A Counter only increases.

It can only:

- Increase
- Reset to zero after restart

Examples:

- HTTP requests
- Login attempts
- Errors
- API calls

Example:

```
100

↓

150

↓

210
```

Never decreases.

---

## Gauge

A Gauge can increase or decrease.

Examples:

- CPU usage
- Memory usage
- Active users
- Queue length
- Temperature

Example:

```
65%

↓

40%

↓

82%

↓

55%
```

---

### Comparison

| Counter | Gauge |
|----------|-------|
| Only increases | Increases & decreases |
| Request count | CPU usage |
| Error count | Memory usage |
| Login count | Queue size |

---

### Production Interview Answer

> I use Counters for cumulative values such as total requests or errors because they only increase. Gauges are used for values that fluctuate, such as CPU utilization, memory consumption, active sessions, or queue lengths.

---

# 🐧 LINUX & NETWORKING

# 17. What is the difference between a hard link and a soft (symbolic) link in Linux?

## Answer

A **hard link** points directly to the file's inode, while a **soft link** points to the file's path.

---

### Hard Link

- Shares the same inode
- Remains valid even if the original filename is deleted
- Cannot span different filesystems
- Cannot link directories

Example:

```bash
ln file.txt hardlink.txt
```

---

### Soft Link

- Points to the file path
- Breaks if the original file is removed
- Can cross filesystems
- Can link directories

Example:

```bash
ln -s file.txt softlink.txt
```

---

### Comparison

| Hard Link | Soft Link |
|------------|-----------|
| Same inode | Different inode |
| Survives original deletion | Breaks if target is deleted |
| Same filesystem only | Cross-filesystem supported |
| Files only | Files and directories |

---

### Production Interview Answer

> A hard link references the same inode as the original file, so deleting the original filename does not remove the data until all hard links are deleted. A symbolic link simply points to the file path and becomes invalid if the target file is removed.

---

# 18. How do you debug a network connectivity issue between two microservices using CLI tools?

## Answer

I follow a structured troubleshooting process.

### Step 1: Verify Pod Status

```bash
kubectl get pods
```

---

### Step 2: Verify Service

```bash
kubectl get svc
```

---

### Step 3: Verify Endpoints

```bash
kubectl get endpoints
```

Ensure the Service has healthy Pod endpoints.

---

### Step 4: Test DNS

```bash
nslookup service-name

dig service-name
```

---

### Step 5: Test Connectivity

```bash
curl http://service-name

wget

telnet

nc
```

---

### Step 6: Check Network Policies

```bash
kubectl get networkpolicy
```

---

### Step 7: Verify Logs

```bash
kubectl logs pod-name
```

---

### Step 8: Check Kubernetes Events

```bash
kubectl get events
```

---

### Production Interview Answer

> I verify Pod health, Service configuration, Endpoints, DNS resolution, and network policies before testing connectivity with tools like `curl`, `telnet`, or `nc`. I then review application logs and Kubernetes events to isolate whether the issue is related to networking, service discovery, or the application itself.

---

# 19. What does a 502 Bad Gateway error usually mean in an Nginx reverse proxy setup?

## Answer

A **502 Bad Gateway** means **Nginx successfully received the client's request but failed to obtain a valid response from the upstream backend server**.

---

### Common Causes

- Backend application is down
- Application crashed
- Wrong upstream IP or port
- Backend timeout
- Kubernetes Pods unhealthy
- Service has no endpoints
- Firewall or Security Group issue

---

### Troubleshooting Steps

Check Nginx logs:

```bash
tail -f /var/log/nginx/error.log
```

Check backend:

```bash
curl backend-service
```

Check Kubernetes:

```bash
kubectl get endpoints

kubectl describe svc
```

Check Pod health:

```bash
kubectl get pods
```

---

### Production Interview Answer

> A 502 Bad Gateway indicates that Nginx could not get a valid response from the upstream application. I check backend application health, Service endpoints, Pod readiness, Nginx logs, network connectivity, and timeout settings to identify the root cause.

---

# 20. Which DNS record type is used to map an alias name to a canonical domain name?

## Answer

The **CNAME (Canonical Name)** record maps one domain name to another.

Example:

```
api.example.com

↓

backend.example.com
```

DNS resolves:

```
api.example.com

↓

backend.example.com

↓

A Record

↓

IP Address
```

---

### Common DNS Records

| Record | Purpose |
|---------|----------|
| A | Maps domain to IPv4 address |
| AAAA | Maps domain to IPv6 address |
| CNAME | Maps one hostname to another |
| MX | Mail server |
| TXT | Verification, SPF, DKIM |
| NS | Name server |
| PTR | Reverse DNS lookup |

---

### Production Interview Answer

> A CNAME record maps one hostname to another canonical hostname instead of directly to an IP address. It is commonly used for aliases such as `www.example.com` pointing to `example.com` or application endpoints that resolve through cloud-managed DNS.


# DevOps Engineer – Scenario-Based Interview Questions
## Production Operations & Incident Management

---

# 1. How do you know your production environment still matches the operational standards that your team expects?

## Answer

In production, we continuously validate the environment against predefined operational standards rather than assuming it remains healthy. We rely on monitoring, automated compliance checks, Infrastructure as Code (IaC), configuration management, and regular audits.

### My Approach

### 1. Monitoring & Alerting

I monitor infrastructure and applications using tools like:

- Prometheus
- Grafana
- CloudWatch
- ELK/OpenSearch

Key metrics include:

- CPU & Memory utilization
- Disk usage
- Network latency
- Pod health
- Application response time
- Error rate
- Availability
- Throughput

Alerts are configured based on defined SLOs.

---

### 2. Infrastructure as Code Validation

Since infrastructure is managed using Terraform, I regularly run:

```bash
terraform plan
```

This helps detect infrastructure drift and verifies that production matches the desired configuration stored in Git.

---

### 3. Kubernetes Health Checks

I verify:

```bash
kubectl get nodes

kubectl get pods -A

kubectl get deployments

kubectl get events
```

I also check:

- Node health
- Pod readiness
- Replica availability
- Failed scheduling events

---

### 4. Security & Compliance

Regularly validate:

- IAM permissions
- RBAC roles
- Security Groups
- Network Policies
- Vulnerability scan reports
- Image scanning (Trivy)

---

### 5. Observability

I ensure dashboards display:

- Application availability
- API latency
- Error rates
- Pod restarts
- Deployment success rate
- Infrastructure health

---

### 6. Log Reviews

Using ELK/OpenSearch, I monitor:

- Application errors
- Authentication failures
- Database errors
- Container crashes
- JVM exceptions

---

### 7. Incident Review

After every production incident:

- Perform RCA
- Update monitoring rules
- Improve runbooks
- Add missing alerts
- Automate repetitive recovery tasks

---

## Production Interview Answer

> I ensure production continues to meet operational standards by combining proactive monitoring, Infrastructure as Code validation, Kubernetes health checks, security audits, observability dashboards, and periodic reviews. I also compare system performance against predefined SLIs and SLOs, perform infrastructure drift detection, and continuously improve monitoring based on production incidents.

---

# 2. Have you ever had multiple dashboards all telling different stories during the same incident?

## Answer

Yes. This is common in distributed systems because different monitoring tools collect different types of data at different intervals.

For example:

- Grafana shows high CPU usage.
- CloudWatch indicates healthy EC2 instances.
- Prometheus reports Pod restarts.
- ELK displays database timeout exceptions.
- AWS ALB shows increased HTTP 503 errors.

Each dashboard provides only part of the overall picture.

---

## How I Handle It

### Step 1: Identify the Source of Truth

I first determine which metric directly represents customer impact.

Examples:

- HTTP 5xx errors
- API response time
- Application availability
- Failed transactions

These metrics take priority over infrastructure metrics.

---

### Step 2: Correlate Data

I correlate:

```
Logs
↓

Metrics
↓

Events
↓

Traces
```

For example:

- Prometheus → CPU spike
- Grafana → Memory stable
- ELK → Database timeout
- CloudWatch → Increased RDS latency

The combined evidence identifies the root cause.

---

### Step 3: Check Timeline

Different tools refresh at different intervals.

Example:

```
CloudWatch

1 minute

Prometheus

15 seconds

Grafana

30 seconds
```

This timing difference can explain conflicting dashboards.

---

### Step 4: Validate Kubernetes Events

```bash
kubectl get events

kubectl describe pod
```

Events often reveal issues before dashboards update.

---

### Step 5: Verify Application Logs

Application logs usually confirm whether the issue is:

- Database
- Network
- Authentication
- Memory
- Deployment
- Configuration

---

## Real Example

During one incident:

- CPU usage was normal.
- Memory usage was normal.
- Pods were Running.
- Users still received HTTP 503 errors.

Investigation revealed that the Readiness Probe was failing because the application couldn't connect to the database. The Pods remained running but were removed from Service endpoints, causing the ALB to return 503 errors.

This showed why correlating multiple monitoring sources is essential.

---

## Production Interview Answer

> Yes, I've seen situations where different dashboards showed different symptoms of the same incident. Instead of relying on a single dashboard, I correlate metrics, logs, traces, Kubernetes events, and infrastructure data. My primary focus is always on customer-impact metrics such as availability, latency, and error rates before investigating underlying infrastructure issues.

---

# 3. During incidents, which sources of information do you trust the most?

## Answer

I don't rely on a single monitoring tool. Instead, I correlate multiple sources of information because each provides a different perspective.

### Priority Order

### 1. Application Logs ⭐⭐⭐⭐⭐

Application logs usually provide the most direct evidence.

Examples:

- Stack traces
- SQL errors
- Null pointer exceptions
- Authentication failures
- API failures

Tools:

- ELK
- OpenSearch
- CloudWatch Logs

---

### 2. Kubernetes Events ⭐⭐⭐⭐⭐

```bash
kubectl get events

kubectl describe pod
```

These reveal:

- Scheduling failures
- Image pull errors
- Probe failures
- Volume mount issues

---

### 3. Metrics ⭐⭐⭐⭐

Metrics help identify:

- CPU
- Memory
- Network
- Request rate
- Error rate
- Latency

Tools:

- Prometheus
- Grafana
- CloudWatch

---

### 4. Distributed Tracing ⭐⭐⭐⭐

For microservices:

- AWS X-Ray
- Jaeger
- OpenTelemetry

Tracing identifies which service introduces latency or failures.

---

### 5. Infrastructure Monitoring ⭐⭐⭐

Check:

- EC2 health
- RDS metrics
- EBS latency
- ALB Target Health
- Auto Scaling activity

---

### 6. CI/CD History ⭐⭐⭐

Review:

- Recent deployments
- Jenkins build history
- ArgoCD sync history
- Terraform changes

Many incidents are triggered immediately after deployments.

---

### 7. Cloud Audit Logs ⭐⭐⭐

CloudTrail helps determine:

- Infrastructure changes
- IAM modifications
- Security policy updates
- Manual production changes

---

## Production Incident Workflow

```
User Reports Issue
          │
          ▼
Application Logs
          │
          ▼
Kubernetes Events
          │
          ▼
Metrics (Prometheus/Grafana)
          │
          ▼
Tracing (X-Ray/Jaeger)
          │
          ▼
Infrastructure Health
          │
          ▼
CI/CD Changes
          │
          ▼
Root Cause Analysis
```

---

## Production Interview Answer

> During incidents, I trust application logs and Kubernetes events the most because they usually provide the earliest and most accurate indication of the root cause. I then correlate logs with metrics, distributed traces, infrastructure health, and deployment history. Rather than relying on a single dashboard, I combine multiple sources of information to accurately identify and resolve the issue while minimizing customer impact.



# DevOps Engineer – 2nd Round Interview (Scenario-Based)
## Part 1 (Questions 1–5)

---

# 1. Your EC2 instance suddenly stops responding to SSH. How do you debug it without a reboot?

## Answer

When an EC2 instance becomes unreachable over SSH, I avoid rebooting immediately because it may erase valuable diagnostic information. Instead, I troubleshoot systematically.

### Step 1: Verify EC2 Instance Status

Check:

- Instance State (Running/Stopped)
- System Status Checks
- Instance Status Checks

AWS Console:

```
EC2 → Instances → Status Checks
```

If either status check fails, it indicates an infrastructure or OS issue.

---

### Step 2: Verify Security Group

Ensure Security Group allows:

```
Inbound Rule

Port: 22

Source: My Public IP
```

Verify your current public IP hasn't changed.

---

### Step 3: Check Network ACL

Ensure:

- Port 22 inbound allowed
- Ephemeral ports (1024–65535) allowed outbound
- No DENY rule blocking traffic

---

### Step 4: Verify Route Table

Confirm the subnet has a valid route:

```
0.0.0.0/0

↓

Internet Gateway
```

For private subnets, verify VPN, Direct Connect, or Bastion Host connectivity.

---

### Step 5: Use EC2 Serial Console or SSM Session Manager

If enabled:

- AWS Systems Manager Session Manager
- EC2 Serial Console

These allow shell access without SSH.

---

### Step 6: Check Disk Space

If the root filesystem is full, SSH daemon may fail.

Commands:

```bash
df -h

du -sh /*
```

---

### Step 7: Check SSH Service

```bash
sudo systemctl status sshd

sudo journalctl -u sshd
```

Restart if required:

```bash
sudo systemctl restart sshd
```

---

### Step 8: Verify CPU & Memory

High CPU or memory exhaustion may make SSH unresponsive.

Check CloudWatch metrics:

- CPUUtilization
- Memory (if CloudWatch Agent installed)
- Disk I/O
- Network

---

### Step 9: Review System Logs

AWS Console:

```
Get System Log
```

Look for:

- Kernel panic
- Filesystem errors
- OOMKilled
- Boot issues

---

### Production Interview Answer

> I first verify instance health, Security Groups, NACLs, and routing. Then I use AWS Systems Manager Session Manager or the EC2 Serial Console for access without SSH. I inspect disk usage, SSH service status, CloudWatch metrics, and system logs. I only reboot after collecting enough evidence to identify the root cause.

---

# 2. A Docker container works locally but crashes immediately in production. What's your debugging approach?

## Answer

### Step 1: Check Container Status

```bash
docker ps -a
```

---

### Step 2: View Logs

```bash
docker logs <container-id>
```

Check for:

- Missing environment variables
- Database connection failures
- Missing files
- Startup exceptions

---

### Step 3: Verify Image Version

Ensure the correct image tag was deployed.

```bash
docker images
```

---

### Step 4: Inspect Environment Variables

```bash
docker inspect <container-id>
```

Compare production variables with local development.

---

### Step 5: Verify Mounted Volumes

Incorrect volume mounts often cause startup failures.

```bash
docker inspect
```

---

### Step 6: Test the Image Locally

Run the same image used in production:

```bash
docker run -it image:tag
```

---

### Step 7: Check Resource Limits

Container may be OOMKilled.

```bash
docker stats
```

---

### Step 8: Verify Network Connectivity

Check access to:

- Database
- Redis
- Kafka
- APIs

---

### Step 9: Compare Production Configuration

Validate:

- Secrets
- ConfigMaps
- Environment variables
- File permissions

---

### Production Interview Answer

> I inspect container logs, verify the deployed image version, compare production environment variables with local settings, validate mounted volumes and external dependencies, check resource usage for OOM issues, and reproduce the problem using the same production image locally. Most production failures are caused by configuration differences rather than application code.

---

# 3. Explain how a Kubernetes Service routes traffic to Pods. What happens if labels don't match?

## Answer

A Kubernetes Service provides a stable endpoint to access a dynamic set of Pods.

### Traffic Flow

```
Client
   │
   ▼
Service (ClusterIP)
   │
   ▼
Endpoints
   │
   ▼
Pods
```

The Service identifies Pods using **label selectors**.

Example:

Pod labels:

```yaml
labels:
  app: payment
```

Service:

```yaml
selector:
  app: payment
```

Because the labels match, Kubernetes automatically creates endpoints and routes traffic.

### If Labels Don't Match

If the Service selector doesn't match any Pod labels:

- No endpoints are created.
- Requests to the Service fail.
- Users may receive HTTP 503 or connection refused.

Check:

```bash
kubectl get endpoints
```

If you see:

```
ENDPOINTS: <none>
```

it usually indicates a selector mismatch.

### Production Interview Answer

> A Kubernetes Service uses label selectors to identify backend Pods and routes traffic through endpoints managed by kube-proxy. If the Service selector doesn't match Pod labels, no endpoints are created, so the Service cannot forward requests.

---

# 4. Your S3 bucket costs suddenly spiked 5x overnight. How do you investigate?

## Answer

### Step 1: Review AWS Cost Explorer

Identify:

- Which bucket
- Which storage class
- Which API operations
- Time of increase

---

### Step 2: Check S3 Storage Metrics

Review:

- Bucket size
- Object count
- Storage class distribution

---

### Step 3: Analyze Access Logs

Enable or inspect:

- S3 Server Access Logs
- CloudTrail Data Events

Look for:

- Excessive GET requests
- PUT requests
- LIST operations

---

### Step 4: Check Lifecycle Policies

Confirm objects are transitioning to cheaper storage classes (e.g., Glacier) as expected.

---

### Step 5: Investigate Large Uploads

Determine whether a backup job or application uploaded unexpected data.

---

### Step 6: Review Replication

Verify that Cross-Region Replication isn't duplicating excessive data.

---

### Step 7: Check Public Access

A publicly accessible bucket may experience unexpected downloads.

---

### Step 8: Enable AWS Budgets

Configure cost alerts to detect future anomalies early.

### Production Interview Answer

> I analyze Cost Explorer to identify the cost driver, review S3 storage metrics, inspect CloudTrail and access logs for unusual API activity, verify lifecycle policies and replication settings, and check for unexpected uploads or public access. I then implement budgets and alerts to prevent similar spikes.

---

# 5. What causes a Kubernetes node to go NotReady, and how do you recover it?

## Answer

A node enters the **NotReady** state when the control plane determines it cannot reliably schedule or run workloads.

### Common Causes

- Kubelet stopped
- Network failure
- Disk pressure
- Memory pressure
- PID pressure
- CNI plugin failure
- Container runtime failure
- Node disconnected from API Server

---

### Step 1: Verify Node Status

```bash
kubectl get nodes
```

---

### Step 2: Describe the Node

```bash
kubectl describe node <node-name>
```

Check:

- Conditions
- Events
- Resource pressure

---

### Step 3: Verify Kubelet

```bash
sudo systemctl status kubelet

sudo journalctl -u kubelet
```

---

### Step 4: Check Container Runtime

For containerd:

```bash
sudo systemctl status containerd
```

---

### Step 5: Verify Disk Usage

```bash
df -h
```

---

### Step 6: Check Memory

```bash
free -m
```

---

### Step 7: Verify CNI Plugin

Ensure the networking plugin (AWS VPC CNI, Calico, Cilium, etc.) is healthy.

```bash
kubectl get pods -n kube-system
```

---

### Step 8: Recover the Node

Depending on the cause:

- Restart kubelet
- Restart container runtime
- Free disk space
- Resolve network issues
- Replace or drain the node if necessary

```bash
kubectl drain <node-name>

kubectl delete node <node-name>
```

Cluster Autoscaler can provision a replacement node if configured.

### Production Interview Answer

> I inspect the node status and events, verify kubelet and the container runtime, check for disk, memory, or network issues, and ensure the CNI plugin is healthy. After resolving the root cause, I restore the node or replace it by draining and removing it, allowing the Cluster Autoscaler to provision a new one if enabled.

# DevOps Engineer – 2nd Round Interview (Scenario-Based)
## Part 2 (Questions 6–10)

---

# 6. Your IAM role has correct permissions but the API call still fails. What do you check?

## Answer

Even if the IAM role appears to have the required permissions, several other factors can cause API failures.

### Step 1: Verify the IAM Policy

Ensure the policy explicitly allows the required action.

Example:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject"
  ],
  "Resource": "*"
}
```

Look for:

- Explicit Deny statements
- Missing actions
- Incorrect resource ARNs

---

### Step 2: Check Resource-Based Policies

Some AWS services (S3, KMS, SNS, SQS, Lambda) also require resource policies.

Example:

- Bucket Policy
- KMS Key Policy
- Lambda Resource Policy

Even with IAM permissions, the resource policy can deny access.

---

### Step 3: Verify Trust Relationship

For assumed roles:

```
IAM Role
↓

Trust Policy

↓

EC2 / Lambda / EKS
```

Ensure the role trusts the service using it.

---

### Step 4: Check Service Control Policies (SCP)

If AWS Organizations is used:

```
Organization

↓

SCP

↓

Account

↓

IAM Role
```

An SCP can override IAM permissions.

---

### Step 5: Verify Region

Resources may exist in another region.

Example:

```
Bucket

ap-south-1

Application

us-east-1
```

---

### Step 6: Check Credentials

Verify:

```bash
aws sts get-caller-identity
```

This confirms which IAM role or user is making the request.

---

### Step 7: Review CloudTrail

CloudTrail shows:

- Which API failed
- Error code
- Principal
- Reason for denial

---

### Step 8: Validate Temporary Credentials

For STS AssumeRole:

- Session not expired
- Correct session token
- Proper role assumption

---

## Production Interview Answer

> I verify IAM policies, resource-based policies, trust relationships, SCPs, region configuration, and temporary credentials. I also use `aws sts get-caller-identity` to confirm the active identity and review CloudTrail logs to identify the exact authorization failure.

---

# 7. Explain how Terraform decides what to destroy and recreate vs update in-place.

## Answer

Terraform compares three things:

```
Terraform Configuration

↓

Terraform State

↓

Actual Infrastructure
```

This comparison creates an execution plan.

---

### Update In-Place

Terraform updates existing resources when supported.

Example:

```hcl
instance_type = "t3.medium"
```

Changing to

```hcl
instance_type = "t3.large"
```

results in:

```
Modify Existing EC2
```

No replacement required.

---

### Destroy and Recreate

Some attributes are immutable.

Examples:

- AMI ID
- Certain subnet changes
- Resource name (depending on provider)
- Availability Zone (for some resources)

Terraform output:

```
-/+

Destroy

Create
```

---

### Force Replacement

Terraform indicates:

```
forces replacement
```

Example:

```
~ ami = ami-123

→ ami-456

Forces replacement
```

---

### Dependencies

Terraform builds a dependency graph.

```
VPC

↓

Subnet

↓

EC2

↓

ALB
```

Resources are created and destroyed in dependency order.

---

## Production Interview Answer

> Terraform compares the desired configuration, the state file, and the actual infrastructure. It updates resources in place whenever possible, but if an immutable attribute changes, Terraform destroys and recreates the resource. The dependency graph ensures resources are processed in the correct order.

---

# 8. Two team members ran terraform apply at the same time. What happens, and how do you prevent it?

## Answer

Without state locking:

```
Engineer A

↓

terraform apply

↓

terraform.tfstate

↑

Engineer B

↓

terraform apply
```

Both users attempt to modify the same state file.

Possible outcomes:

- State corruption
- Duplicate resources
- Partial infrastructure
- Failed deployments

---

### Best Practice

Use a remote backend.

```
Terraform

↓

S3 Backend

↓

DynamoDB Lock Table
```

When Engineer A runs:

```
terraform apply
```

Terraform acquires a lock.

Engineer B receives:

```
Error acquiring state lock
```

and must wait until the first operation completes.

---

### Additional Protection

- CI/CD pipelines instead of manual applies
- Branch protection
- Pull request approvals
- Separate workspaces
- Least privilege IAM access

---

## Production Interview Answer

> In production, I use an S3 backend with DynamoDB state locking. If two engineers run `terraform apply` simultaneously, the second operation is blocked until the first releases the lock, preventing state corruption and conflicting infrastructure changes.

---

# 9. Explain the difference between Readiness and Liveness Probes with a real failure scenario.

## Answer

## Readiness Probe

Determines whether a Pod is ready to receive traffic.

If it fails:

- Pod continues running.
- Removed from Service endpoints.
- No traffic is sent.

---

### Example

Application startup:

```
Application

↓

Database Migration

↓

Warm Cache

↓

Ready
```

During initialization:

```
Readiness = Failed
```

Users are not routed to the Pod.

---

## Liveness Probe

Determines whether the application is healthy.

If it fails:

```
Restart Container
```

---

### Example

Application enters deadlock.

The process is still running but no longer responds.

```
Liveness Failed

↓

Kubelet Restarts Container
```

---

### Real Production Scenario

A Spring Boot application requires 60 seconds to initialize.

Without a readiness probe:

```
ALB

↓

Routes traffic

↓

Application still starting

↓

HTTP 500
```

With a readiness probe:

```
Traffic waits

↓

Application Ready

↓

Users receive successful responses
```

Later, the application hangs due to a memory leak.

```
Liveness Probe

↓

Restart Container
```

---

## Production Interview Answer

> Readiness probes determine whether a Pod can receive traffic, while liveness probes determine whether the application should be restarted. For example, during application startup, the readiness probe prevents traffic from reaching the Pod until initialization is complete. If the application later hangs because of a deadlock or memory leak, the liveness probe detects the failure and restarts the container automatically.

---

# 10. Your Jenkins pipeline works for one branch but fails for another with the same code. Why?

## Answer

Even if the application code is identical, branch-specific configurations often differ.

### Step 1: Compare Jenkinsfile

Check whether each branch has the same:

- Pipeline stages
- Environment variables
- Credentials
- Shared Libraries

---

### Step 2: Verify Branch Configuration

Multibranch Pipeline:

```
main

↓

feature/login

↓

release
```

Different branches may trigger different logic.

Example:

```groovy
if (env.BRANCH_NAME == "main")
```

---

### Step 3: Check Environment Variables

Missing variables:

```
AWS_REGION

DOCKER_TAG

ECR_REPOSITORY

JAVA_HOME
```

---

### Step 4: Verify Credentials

Ensure:

- AWS credentials
- Docker registry credentials
- Git credentials
- Kubernetes kubeconfig

are available to all branches.

---

### Step 5: Compare Build Agents

Different branches may run on different Jenkins agents.

Check:

- Installed tools
- Java version
- Docker version
- Available disk space

---

### Step 6: Review Shared Libraries

A branch may reference a different library version.

---

### Step 7: Check Branch Protection

Verify:

- Webhooks
- Git permissions
- Pipeline triggers

---

### Step 8: Review Build Logs

Compare:

```
Successful Branch

↓

Failed Branch
```

Identify differences in:

- Build stage
- Test stage
- Docker build
- Deployment

---

## Production Interview Answer

> I compare the Jenkinsfile, environment variables, credentials, shared libraries, and agent configurations across branches. I also verify branch-specific conditions in the pipeline and compare build logs. In most cases, the issue is caused by configuration differences rather than differences in the application code.


# DevOps Engineer – 2nd Round Interview (Scenario-Based)
## Part 3 (Questions 11–15)

---

# 11. Explain how Kubernetes handles a Rolling Update if the new Pod keeps crashing.

## Answer

A Rolling Update allows Kubernetes to replace old Pods with new ones gradually while minimizing downtime. It is managed by the **Deployment** controller.

### Normal Rolling Update Flow

```
Old Pods (v1)

↓

Create New Pod (v2)

↓

Readiness Probe Success

↓

Traffic Shifted

↓

Old Pod Deleted

↓

Repeat Until Complete
```

---

### If the New Pod Keeps Crashing

Suppose the new version has an application bug.

```
Deployment

↓

New Pod Created

↓

CrashLoopBackOff

↓

Readiness Probe Fails

↓

Pod Never Added to Service

↓

Old Pods Continue Serving Traffic
```

Since the new Pod never becomes **Ready**, Kubernetes does **not** send production traffic to it.

---

### How Kubernetes Detects the Failure

Deployment monitors:

- Readiness Probe
- Liveness Probe
- Pod Status
- Replica availability

Commands:

```bash
kubectl get pods

kubectl describe pod <pod-name>

kubectl logs <pod-name>
```

---

### Deployment Status

```bash
kubectl rollout status deployment myapp
```

Possible output:

```
Waiting for deployment to finish...
```

or

```
ProgressDeadlineExceeded
```

---

### Rollback

```bash
kubectl rollout undo deployment myapp
```

or

```bash
kubectl rollout undo deployment myapp --to-revision=3
```

---

### Production Best Practices

Configure:

```yaml
strategy:
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

Use:

- Readiness Probes
- Liveness Probes
- Startup Probes
- Canary Deployments
- Blue-Green Deployments

---

## Production Interview Answer

> During a Rolling Update, Kubernetes gradually creates new Pods and waits for them to become Ready before routing traffic. If the new Pods continuously crash or fail readiness checks, Kubernetes keeps serving traffic through the existing healthy Pods. I monitor the rollout using `kubectl rollout status`, inspect logs and events, identify the root cause, and roll back using `kubectl rollout undo` if required.

---

# 12. Your RDS database is hitting connection limits during peak traffic. How do you fix it?

## Answer

This usually indicates that the application is opening more database connections than the RDS instance can handle.

---

### Step 1: Confirm the Issue

Check CloudWatch Metrics:

- DatabaseConnections
- CPUUtilization
- FreeableMemory
- ReadIOPS
- WriteIOPS

---

### Step 2: Identify Connection Sources

Check:

- Application
- Lambda Functions
- Kubernetes Pods
- EC2 Instances

Look for connection leaks.

---

### Step 3: Use Connection Pooling

Instead of creating a new database connection for every request, configure connection pools.

Examples:

- HikariCP
- PgBouncer
- ProxySQL

---

### Step 4: Enable RDS Proxy

Architecture

```
Application

↓

RDS Proxy

↓

Amazon RDS
```

Benefits:

- Connection reuse
- Faster failover
- Better scalability

---

### Step 5: Scale the Database

Increase:

- Instance class
- CPU
- Memory

Example:

```
db.t3.medium

↓

db.r6g.large
```

---

### Step 6: Add Read Replicas

For read-heavy workloads:

```
Primary

↓

Read Replica 1

↓

Read Replica 2
```

---

### Step 7: Optimize Queries

Identify slow queries using:

- Performance Insights
- Slow Query Log

---

## Production Interview Answer

> I first verify CloudWatch metrics to confirm connection exhaustion, then investigate connection leaks in the application. I implement connection pooling or RDS Proxy, optimize slow queries, add read replicas for read-heavy workloads, and scale the database if necessary.

---

# 13. Explain the difference between a Kubernetes Deployment and a StatefulSet, with a real use case.

## Answer

## Deployment

Used for **stateless applications**.

Characteristics:

- Pods are interchangeable.
- Pod names are random.
- No stable storage.
- Easy horizontal scaling.

Examples:

- React
- Spring Boot APIs
- Node.js
- NGINX

Example:

```
Frontend

↓

Deployment

↓

ReplicaSet

↓

Pods
```

---

## StatefulSet

Used for **stateful applications**.

Characteristics:

- Stable Pod names
- Stable network identity
- Persistent storage
- Ordered deployment
- Ordered scaling

Examples:

- PostgreSQL
- MySQL
- MongoDB
- Kafka
- Elasticsearch

---

### Example

```
postgres-0

↓

PVC-0

↓

EBS Volume
```

Even after restart:

```
postgres-0

↓

Same Storage

↓

Same Network Identity
```

---

### Real Production Example

Microservices

```
API

↓

Deployment
```

Database

```
PostgreSQL

↓

StatefulSet

↓

Persistent Volume
```

---

## Production Interview Answer

> Deployments are designed for stateless applications where Pods are interchangeable, while StatefulSets provide stable identities and persistent storage for stateful workloads such as databases. In production, I deploy APIs using Deployments and databases like PostgreSQL using StatefulSets.

---

# 14. Your CloudWatch alarms didn't trigger during an actual outage. How do you investigate?

## Answer

### Step 1: Verify Alarm State

Check:

```
CloudWatch

↓

Alarms

↓

History
```

---

### Step 2: Verify Metrics

Ensure the monitored metric exists.

Example:

```
CPUUtilization

NetworkIn

5XXError

HealthyHostCount
```

---

### Step 3: Verify Threshold

Example:

Alarm:

```
CPU > 90%
```

Actual:

```
CPU = 85%
```

Alarm will never trigger.

---

### Step 4: Verify Evaluation Period

Example:

```
Threshold

90%

Evaluation Period

5 Minutes

```

If the outage lasted only 2 minutes, the alarm won't fire.

---

### Step 5: Check Missing Data Configuration

CloudWatch options:

- Treat as Missing
- Ignore
- Breaching
- Not Breaching

Incorrect settings can suppress alarms.

---

### Step 6: Verify SNS Notifications

Check:

- SNS Topic
- Email Subscription
- Slack Integration
- PagerDuty
- OpsGenie

---

### Step 7: Review IAM Permissions

Ensure CloudWatch can publish notifications.

---

## Production Interview Answer

> I review the alarm configuration, threshold, evaluation period, monitored metric, missing data handling, and alarm history. I also verify SNS delivery and notification integrations to ensure alerts reach the operations team.

---

# 15. Explain how DNS resolution fails inside a VPC with a private subnet setup.

## Answer

DNS failures inside a private subnet are usually related to networking or VPC DNS configuration.

---

### Normal Flow

```
Application

↓

CoreDNS

↓

Amazon Route53 Resolver

↓

Private DNS

↓

Target Resource
```

---

### Possible Causes

### 1. DNS Resolution Disabled

Check:

```
enableDnsSupport

enableDnsHostnames
```

Both should be enabled.

---

### 2. CoreDNS Failure

```bash
kubectl get pods -n kube-system
```

Check:

```
coredns

Running
```

---

### 3. Security Groups

Ensure DNS traffic is allowed:

```
UDP 53

TCP 53
```

---

### 4. Route Tables

Private subnet should reach:

- Route53 Resolver
- NAT Gateway (if Internet access is required)

---

### 5. DHCP Options Set

Incorrect DHCP configuration may point to invalid DNS servers.

---

### 6. Network ACL

Allow:

```
UDP 53

TCP 53
```

---

### Debug Commands

Inside a Pod:

```bash
nslookup kubernetes.default

dig google.com

cat /etc/resolv.conf
```

---

## Production Interview Answer

> I verify that DNS support and hostnames are enabled for the VPC, ensure CoreDNS is healthy, check security groups, NACLs, route tables, and DHCP options, and test DNS resolution using `nslookup`, `dig`, and `/etc/resolv.conf` from inside a Pod. This helps isolate whether the issue is with Kubernetes DNS, the VPC, or the application.


# DevOps Engineer – 2nd Round Interview (Scenario-Based)
## Part 4 (Questions 16–20)

---

# 16. A Terraform module works in Dev but fails in Prod with the same variables. What's your approach?

## Answer

Even if the Terraform code and variables are the same, differences in the production environment can cause failures. I follow a structured troubleshooting approach.

### Step 1: Review the Error Message

Run:

```bash
terraform plan

terraform apply
```

Check whether the failure is due to:

- Permission denied
- Resource already exists
- Dependency failure
- Quota exceeded
- Invalid configuration

---

### Step 2: Compare Environment Configurations

Verify:

- AWS Account ID
- AWS Region
- Backend Configuration
- Terraform Workspace
- Provider Version

Commands:

```bash
terraform workspace show

terraform providers
```

---

### Step 3: Check IAM Permissions

Production often has stricter IAM policies than Dev.

Verify:

- EC2 permissions
- VPC permissions
- IAM role permissions
- S3 backend access
- DynamoDB lock table access

---

### Step 4: Compare Existing Infrastructure

Production may already contain:

- VPC
- Subnets
- Security Groups
- IAM Roles

Terraform may attempt to recreate existing resources.

Use:

```bash
terraform state list

terraform import
```

if required.

---

### Step 5: Validate Module Inputs

Check:

```bash
terraform validate

terraform plan
```

Ensure all required variables are supplied.

---

### Step 6: Check Resource Limits

Production may have reached AWS service quotas.

Examples:

- VPC Limits
- EIP Limits
- EC2 Limits
- EBS Limits

---

### Step 7: Compare Terraform Versions

```bash
terraform version
```

Different Terraform or provider versions may behave differently.

---

### Step 8: Review Logs

Enable debugging:

```bash
export TF_LOG=DEBUG
terraform apply
```

---

## Production Interview Answer

> I first review the Terraform error message, compare Dev and Prod configurations, verify IAM permissions, ensure the correct workspace and backend are being used, check for existing resources that may require import, validate module inputs, review AWS service quotas, and enable Terraform debug logs if necessary. In production, environment differences are often the root cause rather than the Terraform module itself.

---

# 17. Explain how Kubernetes Secrets are stored, and why that matters for security.

## Answer

Kubernetes Secrets store sensitive information such as:

- Database passwords
- API Keys
- OAuth Tokens
- TLS Certificates
- SSH Keys

---

### Storage Flow

```
Secret YAML

↓

API Server

↓

etcd

↓

Pod
```

Secrets are stored inside **etcd**, the Kubernetes key-value database.

---

### Important Security Fact

Secrets are **Base64 encoded**, **not encrypted** by default.

Example:

```yaml
data:
  password: YWRtaW4xMjM=
```

Anyone with access to etcd can decode the value unless encryption at rest is enabled.

---

### Production Best Practices

✔ Enable Encryption at Rest

```text
API Server
↓

Encryption Provider
↓

Encrypted etcd
```

---

✔ Restrict access using RBAC

```yaml
Role

RoleBinding

ServiceAccount
```

---

✔ Never store secrets in Git

Instead use:

- HashiCorp Vault
- AWS Secrets Manager
- External Secrets Operator
- Azure Key Vault

---

✔ Rotate secrets regularly

---

### How Pods Consume Secrets

As Environment Variables

```yaml
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
```

Or

Mounted as files

```
/etc/secrets
```

---

## Production Interview Answer

> Kubernetes Secrets are stored in etcd and are Base64 encoded by default, which is not encryption. In production, I enable Encryption at Rest, enforce RBAC, avoid storing secrets in Git, integrate with AWS Secrets Manager or HashiCorp Vault, and rotate credentials regularly to ensure sensitive data remains protected.

---

# 18. Your Lambda function times out intermittently. How do you find the root cause?

## Answer

Intermittent Lambda timeouts usually indicate dependency, networking, or resource issues rather than problems with the Lambda service itself.

### Step 1: Review CloudWatch Logs

Check:

```
START

END

REPORT
```

Look for:

```
Task timed out after 30 seconds
```

---

### Step 2: Check CloudWatch Metrics

Review:

- Duration
- Errors
- Throttles
- Concurrent Executions

---

### Step 3: Verify Timeout Configuration

Example:

```
Lambda Timeout

30 seconds

Application Execution

35 seconds

↓

Timeout
```

Increase timeout if justified.

---

### Step 4: Check VPC Networking

If Lambda runs inside a VPC:

Verify:

- NAT Gateway
- Route Tables
- Security Groups
- Subnets

---

### Step 5: Investigate Downstream Services

Slow responses from:

- RDS
- DynamoDB
- External APIs
- Redis
- S3

can delay Lambda execution.

---

### Step 6: Check Cold Starts

Large deployment packages or VPC-enabled Lambdas may experience cold start delays.

Mitigation:

- Provisioned Concurrency
- Smaller packages
- Dependency optimization

---

### Step 7: Optimize Code

Identify:

- Infinite loops
- Long-running queries
- Unnecessary retries

Use AWS X-Ray for tracing.

---

## Production Interview Answer

> I analyze CloudWatch logs and metrics, verify timeout settings, inspect downstream service latency, review VPC networking, investigate cold starts, and use AWS X-Ray to trace the request path. Most intermittent timeouts are caused by slow dependencies or networking issues rather than Lambda itself.

---

# 19. Explain the tradeoffs between Self-Managed Kubernetes and Amazon EKS.

## Answer

| Feature | Self-Managed Kubernetes | Amazon EKS |
|----------|-------------------------|------------|
| Control Plane | Managed by you | Managed by AWS |
| Upgrades | Manual | AWS Managed |
| High Availability | Configure yourself | Built-in |
| Maintenance | High | Low |
| Cost | Lower infrastructure cost but higher operational effort | EKS control plane cost + reduced operational effort |
| Security | Fully managed by your team | AWS handles control plane security |
| Scaling | Manual configuration | Integrated with Cluster Autoscaler, Managed Node Groups, Fargate |
| Monitoring | Manual setup | Easy integration with CloudWatch and AWS services |

### When to Use Self-Managed Kubernetes

- On-premises deployments
- Full control over Kubernetes components
- Highly customized environments

### When to Use Amazon EKS

- Production workloads on AWS
- Reduced operational overhead
- Managed control plane
- Faster upgrades
- Better integration with AWS services

---

## Production Interview Answer

> Self-managed Kubernetes provides maximum flexibility but requires the team to manage the control plane, upgrades, security, backups, and high availability. Amazon EKS manages the control plane, reduces operational effort, integrates seamlessly with AWS services, and is generally my preferred choice for production workloads running on AWS.

---

# 20. Your CI/CD pipeline deploys successfully but users still see the old version of the application. How do you troubleshoot?

## Answer

A successful deployment doesn't always mean users are accessing the latest version. I investigate the entire deployment path.

### Step 1: Verify Deployment

```bash
kubectl rollout status deployment my-app

kubectl get pods
```

Ensure new Pods are running.

---

### Step 2: Verify Image Version

```bash
kubectl describe pod

kubectl get pods -o wide
```

Check the image tag.

Avoid using:

```
latest
```

Use immutable version tags:

```
v1.2.5

Build-125
```

---

### Step 3: Verify Rolling Update

```bash
kubectl rollout history deployment my-app
```

Confirm the new ReplicaSet is active.

---

### Step 4: Check Service Endpoints

```bash
kubectl get endpoints
```

Ensure traffic points to the new Pods.

---

### Step 5: Verify Ingress / Load Balancer

Check:

- ALB Target Groups
- NGINX Ingress
- AWS Load Balancer Controller

Healthy targets should point to the new Pods.

---

### Step 6: Clear Application Cache

Possible caches:

- Browser Cache
- CloudFront CDN
- Redis Cache
- API Gateway Cache

Invalidate cache if necessary.

---

### Step 7: Verify DNS

Ensure DNS still isn't pointing to an old environment.

---

### Step 8: Check Application Version

Expose a health endpoint:

```
/version
```

Example response:

```json
{
  "version":"1.2.5",
  "build":"125"
}
```

This confirms what version is actually serving traffic.

---

### Production Interview Answer

> I verify the deployment rollout, confirm the correct image tag is running, inspect ReplicaSets and Service endpoints, validate Ingress and Load Balancer routing, check for CDN or browser caching, verify DNS, and confirm the application version through a health endpoint. Successful deployment does not always guarantee users are receiving traffic from the latest application version.

---

# ⭐ Interview Tip

For scenario-based questions, interviewers expect you to follow a structured troubleshooting methodology:

1. **Identify the issue** using logs, metrics, and alerts.
2. **Validate the infrastructure** (network, IAM, storage, compute).
3. **Inspect the application** (logs, health checks, configuration).
4. **Implement the fix** with minimal downtime.
5. **Verify recovery** using monitoring and user validation.
6. **Perform RCA (Root Cause Analysis)** and implement preventive measures.

Following this approach demonstrates strong production experience and systematic problem-solving skills.



# DevOps Interview Questions & Answers (4 Years Experience)

---

# Kubernetes

## 1. Difference between a Deployment and a StatefulSet?

### Answer

A **Deployment** is used for **stateless applications** where Pods are interchangeable and do not require persistent identities. Examples include web applications, APIs, and microservices. Deployments support rolling updates, rollbacks, and automatically manage ReplicaSets.

A **StatefulSet** is used for **stateful applications** such as PostgreSQL, MySQL, MongoDB, Kafka, or Elasticsearch. Each Pod has a stable hostname, a unique network identity, and its own Persistent Volume that remains attached even if the Pod is recreated. StatefulSets also support ordered deployment and termination, which is important for clustered databases.

In production, I use Deployments for stateless workloads and StatefulSets for applications that require persistent storage and stable identities.

---

## 2. How does a Service discover and route traffic to Pods?

### Answer

A Kubernetes Service uses **labels and selectors** to identify the Pods that belong to it. When a Pod is created with matching labels, it is automatically added to the Service's Endpoints.

When a client sends a request to the Service, **kube-proxy** uses iptables or IPVS rules to distribute traffic across all healthy Pods associated with that Service. Pods are automatically added or removed from the endpoint list as they become ready or terminate.

For external traffic, requests typically follow this flow:

**Client → Load Balancer/Ingress → Service → Pod**

This provides a stable endpoint even though Pod IPs change over time.

---

## 3. How would you troubleshoot a Pod stuck in CrashLoopBackOff?

### Answer

I start by describing the Pod using:

```bash
kubectl describe pod <pod-name>
```

to review events and identify restart reasons.

Next, I inspect the application logs:

```bash
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
```

I then verify ConfigMaps, Secrets, environment variables, mounted volumes, image versions, startup commands, liveness and readiness probes, and resource limits.

I also check whether the application can connect to required services such as databases or APIs.

If the issue started after a deployment, I compare the current release with the previous working version and roll back if necessary.

---

# GitHub

## 4. Difference between Merge and Rebase?

### Answer

A **Merge** combines two branches by creating a new merge commit. It preserves the complete commit history and clearly shows when branches were integrated.

A **Rebase** moves commits from one branch onto another, creating a cleaner and more linear history by rewriting commit hashes.

In production, I generally use **Merge** for shared branches because it preserves history. I use **Rebase** on my local feature branch before creating a Pull Request to keep the commit history clean, but I avoid rebasing branches that others are already using.

---

## 5. How do you handle merge conflicts in a team workflow?

### Answer

When a merge conflict occurs, I first pull the latest changes from the target branch and attempt the merge or rebase.

Git highlights the conflicting files, and I manually review each conflict, discuss any business logic conflicts with the development team if needed, and resolve them carefully.

After resolving the conflicts, I test the application, commit the resolved changes, and push the updated branch.

To reduce future conflicts, I encourage developers to create small Pull Requests, rebase frequently, and integrate changes regularly.

---

## 6. GitFlow vs Trunk-Based Development — what's your branching strategy?

### Answer

**GitFlow** uses long-lived branches such as `main`, `develop`, `feature`, `release`, and `hotfix`. It is suitable for large projects with scheduled releases and strict release management.

**Trunk-Based Development** encourages developers to commit small changes frequently to a single main branch or very short-lived feature branches. It supports faster CI/CD and continuous delivery.

In my projects, I primarily follow a GitFlow-style workflow with feature branches, Pull Requests, code reviews, and release branches because it aligns well with controlled production deployments.

---

# Jenkins

## 7. Declarative vs Scripted Pipeline — how do you structure each?

### Answer

A **Declarative Pipeline** uses a structured syntax with predefined sections such as `pipeline`, `agent`, `stages`, and `steps`. It is easier to read, maintain, and is the preferred choice for most CI/CD pipelines.

A **Scripted Pipeline** is written entirely in Groovy and provides greater flexibility for complex workflows, conditional logic, loops, and dynamic behavior.

In production, I generally use Declarative Pipelines because they are standardized and easier for teams to maintain, while using Scripted syntax only for advanced use cases that require more flexibility.

---

## 8. How do you manage secrets/credentials in a pipeline?

### Answer

I never hardcode passwords, API keys, or tokens in Jenkinsfiles.

Instead, I store them securely in the Jenkins Credentials Store as Secret Text, Username/Password, SSH Keys, or AWS credentials.

The pipeline retrieves credentials using the `credentials()` function or the `withCredentials` block, ensuring secrets are injected only during execution and are masked in console logs.

For cloud-native deployments, I also integrate with AWS Secrets Manager or HashiCorp Vault where appropriate.

---

## 9. How do you trigger a pipeline automatically on a Git push?

### Answer

I configure a **Git Webhook** in GitHub or GitLab that sends an HTTP POST request to Jenkins whenever code is pushed.

Jenkins listens for the webhook, detects the repository event, and automatically triggers the appropriate pipeline.

This eliminates manual builds and enables fully automated Continuous Integration.

---

# AWS Infrastructure

## 10. How would you design a VPC for a 3-tier application?

### Answer

I would create a VPC spanning at least two or three Availability Zones for high availability.

Each Availability Zone contains:

- Public Subnet
- Private Application Subnet
- Private Database Subnet

The Application Load Balancer resides in the public subnets, application servers or EKS worker nodes run in private subnets, and the database resides in isolated private database subnets.

Internet access for private instances is provided through NAT Gateways, while Security Groups and Network ACLs restrict traffic between layers.

This architecture improves security, scalability, and fault tolerance.

---

## 11. ALB vs NLB — when do you use each?

### Answer

I use an **Application Load Balancer (ALB)** for HTTP and HTTPS applications because it supports Layer 7 features such as path-based routing, host-based routing, SSL termination, authentication, and AWS WAF integration.

I use a **Network Load Balancer (NLB)** for high-performance TCP or UDP workloads that require ultra-low latency, static IP addresses, or millions of concurrent connections.

Most web applications use ALB, while gaming servers, Kafka, VoIP, and financial applications often benefit from NLB.

---

## 12. IAM Roles vs Policies — how do you enforce least privilege?

### Answer

An **IAM Policy** defines what actions are allowed or denied on AWS resources.

An **IAM Role** is an identity that applications, EC2 instances, Lambda functions, or EKS Pods can assume to obtain temporary credentials.

To enforce least privilege, I create narrowly scoped policies granting only the permissions required for a specific workload and attach them to IAM Roles instead of users. This eliminates long-term credentials and minimizes security risks.

---

# Helm

## 13. Difference between a Helm Chart and a Helm Release?

### Answer

A **Helm Chart** is a reusable package containing Kubernetes manifests, templates, default values, and metadata required to deploy an application.

A **Helm Release** is a running instance of that chart installed in a Kubernetes cluster.

One chart can be installed multiple times as different releases with different configurations.

---

## 14. How do you manage environment-specific values (Dev/Stage/Prod)?

### Answer

I maintain separate values files for each environment.

Example:

```
values-dev.yaml

values-stage.yaml

values-prod.yaml
```

During deployment, I specify the appropriate values file:

```bash
helm upgrade --install app ./chart \
-f values-prod.yaml
```

This allows the same chart to be reused across environments while customizing replicas, resource limits, image tags, and environment-specific configurations.

---

## 15. How do you roll back a failed Helm deployment?

### Answer

First, I review the release history:

```bash
helm history <release-name>
```

Then I roll back to the previous stable revision:

```bash
helm rollback <release-name> <revision-number>
```

After rollback, I verify Pod health, application functionality, and Kubernetes events before investigating the root cause.

---

# Docker

## 16. COPY vs ADD in a Dockerfile — what's the difference?

### Answer

`COPY` simply copies files and directories from the local system into the Docker image.

`ADD` provides additional functionality such as automatically extracting local compressed archives and downloading files from URLs.

Since these extra features can introduce unexpected behavior, I use **COPY** in most cases and reserve **ADD** only when archive extraction is genuinely required.

---

## 17. How do you reduce Docker image size?

### Answer

I use **multi-stage builds** to separate the build environment from the runtime image.

Other optimizations include:

- Using lightweight base images such as Alpine or Distroless.
- Removing unnecessary build dependencies.
- Combining RUN commands to reduce layers.
- Using `.dockerignore` to exclude unnecessary files.
- Cleaning package caches after installation.

These practices improve deployment speed, reduce storage costs, and lower the attack surface.

---

## 18. CMD vs ENTRYPOINT — when do you use each?

### Answer

`ENTRYPOINT` defines the main executable that always runs when the container starts.

`CMD` provides default arguments to the ENTRYPOINT or specifies the default command if no ENTRYPOINT exists.

In production, I use ENTRYPOINT for the application executable and CMD for configurable default parameters, allowing users to override arguments without replacing the executable.

---

# Terraform

## 19. Do you know Terraform, and have you used it?

### Answer

Yes. I have used Terraform extensively to provision and manage AWS infrastructure including VPCs, subnets, EC2 instances, IAM roles, EKS clusters, security groups, Route 53 records, Application Load Balancers, and Amazon ECR repositories.

I organize Terraform code using reusable modules, store the remote state in Amazon S3 with DynamoDB state locking, and execute Terraform through Jenkins CI/CD pipelines. I also manage multiple environments using environment-specific variable files and follow Infrastructure as Code best practices to ensure consistent, repeatable, and version-controlled deployments.




# DevOps Interview Questions & Answers

# Ansible

## → Is Ansible inventory static or dynamic?

Ansible inventory is the list of managed hosts on which playbooks execute. It can be either **static** or **dynamic**.

A **static inventory** is a manually maintained file (INI or YAML format) containing server IPs, hostnames, and groups. It is suitable for environments where servers rarely change.

Example:
```ini
[web]
192.168.1.10
192.168.1.11

[db]
192.168.1.20
```

A **dynamic inventory** automatically retrieves hosts from cloud providers or external systems such as AWS, Azure, GCP, VMware, Kubernetes, or CMDBs. It is ideal for cloud environments where instances are frequently created or terminated.

For example, in AWS EC2, Ansible can automatically discover instances based on tags without manually updating the inventory file.

**Difference**

| Static Inventory | Dynamic Inventory |
|------------------|-------------------|
| Manually maintained | Automatically generated |
| Best for on-premises | Best for cloud environments |
| Requires manual updates | Updates automatically |
| Simple configuration | Requires inventory plugins or scripts |

---

## → Difference between shell module and command module?

Both modules execute commands on remote hosts, but they behave differently.

### Command Module

The `command` module executes commands directly without invoking a shell.

Example:

```yaml
- name: Check disk usage
  command: df -h
```

Characteristics:
- More secure
- Does not understand shell operators
- Cannot use pipes (`|`), redirects (`>`), variables (`$HOME`), or wildcards (`*`)

Example that will fail:

```yaml
command: cat file.txt | grep error
```

---

### Shell Module

The `shell` module executes commands through `/bin/sh`.

Example:

```yaml
- name: Find error logs
  shell: cat /var/log/app.log | grep ERROR
```

Characteristics:
- Supports pipes
- Supports redirection
- Supports environment variables
- Supports shell scripting

Example:

```yaml
shell: echo "Backup" > backup.txt
```

### Difference

| Command Module | Shell Module |
|---------------|--------------|
| Executes directly | Executes through shell |
| More secure | Less secure |
| No shell features | Supports shell features |
| Faster | Slightly slower |
| Preferred whenever possible | Use only when shell functionality is needed |

---

## → Write a playbook to copy a file and start a service.

```yaml
---
- name: Copy configuration file and restart nginx
  hosts: web
  become: yes

  tasks:

    - name: Copy nginx configuration
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'

    - name: Ensure nginx service is running
      service:
        name: nginx
        state: started
        enabled: yes
```

**Explanation**

- `hosts` specifies target machines.
- `become: yes` executes tasks with sudo privileges.
- `copy` module copies files from the control node to managed nodes.
- `service` module starts and enables the service.

---

## → What is a module in Ansible?

A module is a reusable unit of work in Ansible that performs a specific task on managed nodes. Instead of writing shell scripts, Ansible modules execute predefined operations such as installing packages, copying files, managing users, starting services, creating directories, or interacting with cloud resources.

Examples:

Install package

```yaml
- yum:
    name: httpd
    state: present
```

Copy file

```yaml
- copy:
    src: app.conf
    dest: /etc/app.conf
```

Create user

```yaml
- user:
    name: devops
    state: present
```

Start service

```yaml
- service:
    name: nginx
    state: started
```

Common modules include:

- copy
- file
- package
- yum
- apt
- service
- user
- group
- command
- shell
- git
- template
- cron

---

# Linux Scenarios

## → Scenario based questions on the find command.

The `find` command searches files and directories based on various criteria.

### Find a file by name

```bash
find /home -name "config.yaml"
```

---

### Find all log files

```bash
find /var/log -name "*.log"
```

---

### Find files modified in last 2 days

```bash
find /var/log -mtime -2
```

---

### Find files larger than 500 MB

```bash
find / -size +500M
```

---

### Find empty files

```bash
find /tmp -type f -empty
```

---

### Find directories only

```bash
find /opt -type d
```

---

### Delete files older than 30 days

```bash
find /backup -type f -mtime +30 -delete
```

---

### Change permissions of all shell scripts

```bash
find . -name "*.sh" -exec chmod +x {} \;
```

---

### Find files owned by a specific user

```bash
find /home -user ubuntu
```

---

### Find files containing a specific text

```bash
find /var/log -name "*.log" -exec grep -H "ERROR" {} \;
```

---

## → How do you check listening ports?

To identify which ports are listening for incoming connections:

Using ss (recommended)

```bash
ss -tuln
```

With process information

```bash
ss -tulpn
```

Using netstat

```bash
netstat -tulpn
```

Using lsof

```bash
lsof -i -P -n
```

To check a specific port:

```bash
ss -tulpn | grep 8080
```

---

## → How do you check running processes?

View all running processes

```bash
ps -ef
```

Interactive process monitor

```bash
top
```

Enhanced process monitor

```bash
htop
```

Search for a process

```bash
ps -ef | grep nginx
```

Using pgrep

```bash
pgrep nginx
```

Check CPU and memory usage

```bash
top
```

Kill a process

```bash
kill -9 PID
```

---

# F5 Load Balancer

## → What is an iRule?

An iRule is a TCL-based scripting language used in F5 BIG-IP to inspect, modify, and control traffic passing through the load balancer. It allows administrators to implement advanced traffic management logic beyond standard load balancing.

Common use cases include:
- URL redirection
- HTTP header manipulation
- Session persistence
- Traffic routing based on URI or client IP
- Blocking malicious requests
- Custom authentication

Example:

```tcl
when HTTP_REQUEST {
    if { [HTTP::uri] starts_with "/admin" } {
        pool admin_pool
    }
}
```

---

## → Types of load balancing methods and how they work.

### Round Robin

Requests are distributed equally among all servers in sequence.

Example:

```
Request1 → Server1
Request2 → Server2
Request3 → Server3
```

---

### Least Connections

New requests are sent to the server with the fewest active connections.

Useful when request durations vary.

---

### Ratio (Weighted Round Robin)

Servers receive traffic based on assigned weights.

Example:

```
Server1 Weight=3
Server2 Weight=1

Traffic:
75% → Server1
25% → Server2
```

---

### Fastest Response

Traffic is directed to the server responding the fastest.

---

### Observed

Considers both response time and active connections before selecting a server.

---

### Predictive

Uses historical performance data to predict which server will perform best.

---

### Dynamic Ratio

Server load is monitored dynamically (CPU, memory, etc.), and traffic is distributed accordingly.

---

## → Difference between Virtual Server, Pool, Pool Member and Node.

| Component | Description |
|-----------|-------------|
| **Virtual Server** | The client-facing IP address and port where incoming traffic arrives. |
| **Pool** | A logical collection of backend servers that provide the same application. |
| **Pool Member** | An individual server and port within a pool (for example, `10.0.0.10:80`). |
| **Node** | The actual backend server identified by its IP address. A node can belong to multiple pools. |

Flow:

```
Client
   |
Virtual Server
   |
Pool
   |
Pool Members
   |
Backend Nodes
```

---

# Jenkins

## → Freestyle vs Pipeline — what is the difference?

A **Freestyle Project** is the traditional Jenkins job where build steps are configured through the Jenkins UI. It is simple to create and suitable for basic automation, but it becomes difficult to manage as the CI/CD process grows. Configuration is stored in Jenkins rather than version control, making it harder to track changes and reproduce builds.

A **Pipeline** defines the entire CI/CD workflow as code using a `Jenkinsfile`. It supports multiple stages such as build, test, scan, package, and deployment. Pipelines are version-controlled, reusable, easier to maintain, and better suited for modern DevOps practices. They also support advanced features like parallel execution, conditional stages, shared libraries, and integration with Git.

| Freestyle | Pipeline |
|------------|----------|
| GUI-based configuration | Pipeline as Code |
| Limited flexibility | Highly flexible |
| Hard to version control | Stored in Git |
| Best for simple jobs | Best for complex CI/CD |
| Less reusable | Highly reusable |
| Limited stage visibility | Clear stage-wise visualization |

---

## → What are plugins and what types exist?

Plugins extend Jenkins functionality and allow integration with various DevOps tools and platforms. Jenkins has thousands of plugins that enable source code management, build automation, testing, security, notifications, cloud deployments, and reporting.

Common plugin categories include:

- **SCM Plugins:** Git, GitHub, GitLab, Bitbucket
- **Build Tools:** Maven, Gradle, Ant
- **Pipeline Plugins:** Pipeline, Blue Ocean, Shared Libraries
- **Cloud Plugins:** AWS, Azure, Kubernetes, Docker
- **Notification Plugins:** Slack, Microsoft Teams, Email Extension
- **Security Plugins:** Role-Based Authorization, LDAP, Active Directory, Credentials
- **Testing Plugins:** JUnit, TestNG, Cucumber
- **Code Quality Plugins:** SonarQube, Checkstyle, PMD
- **Artifact Repository Plugins:** Nexus Repository, JFrog Artifactory
- **Monitoring Plugins:** Prometheus Metrics, Monitoring Plugin

Plugins make Jenkins highly extensible, allowing organizations to integrate their complete DevOps toolchain into a single CI/CD platform.

---

# Scenario Question

## → A client is observing latency in an application. What steps do you take to identify the root cause?

When users report application latency, I follow a structured troubleshooting approach to isolate the bottleneck rather than making assumptions.

First, I verify whether the issue is widespread or limited to specific users, regions, APIs, or environments. I review monitoring dashboards such as Prometheus, Grafana, CloudWatch, or Datadog to check response time, request rate, error rate, CPU, memory, disk I/O, and network latency.

Next, I identify where the delay occurs:
- Check the load balancer for backend health, connection counts, and response times.
- Review application logs for slow requests, exceptions, or timeout errors.
- Analyze web server logs (Nginx/Apache) and application logs.
- Examine database performance by checking slow query logs, locks, CPU utilization, and connection pool usage.
- Verify Kubernetes or server health using `kubectl top`, `kubectl describe`, and pod logs to identify resource constraints or restarts.
- Check network connectivity, DNS resolution, firewall rules, and latency using tools such as `ping`, `traceroute`, `mtr`, and `curl`.

If infrastructure resources are saturated, I evaluate scaling options such as increasing pod replicas with HPA, adding EC2 instances, or resizing compute resources. If the issue is code-related, I work with developers to profile the application and optimize inefficient queries or business logic.

Finally, after implementing the fix, I validate that response times have returned to normal, continue monitoring to ensure stability, perform a root cause analysis (RCA), document the incident, and recommend preventive measures such as better monitoring, alerting, performance testing, or auto-scaling.


# DevOps Engineer Interview Questions (4 Years Experience)

---

# 1. How does a request flow from a browser to a Kubernetes Pod?

### Answer

When a user enters a URL, the browser queries DNS (Route 53) to resolve the domain name. The request reaches the Application Load Balancer (ALB), which forwards it to the Kubernetes Ingress Controller. The Ingress matches the host or path rules and routes the request to the appropriate Kubernetes Service. The Service uses kube-proxy to load balance traffic to one of the healthy Pods. The Pod processes the request, communicates with backend services if needed, and returns the response back through the same path.

---

# 2. What happens internally when you run a Docker container?

### Answer

When `docker run` is executed, Docker checks if the image exists locally. If not, it pulls it from the registry. Docker creates a writable container layer on top of the image, sets up namespaces and cgroups for isolation, configures networking and volumes, executes the ENTRYPOINT and CMD instructions, and starts the application process. Once the main process starts successfully, the container enters the Running state.

---

# 3. How does Kubernetes decide which node should run a Pod?

### Answer

The Kubernetes Scheduler evaluates all worker nodes and selects the most suitable one based on available CPU and memory, resource requests, node labels, taints and tolerations, node affinity, pod affinity/anti-affinity, and scheduling policies. After selecting a node, kubelet receives the Pod specification, pulls the image, and starts the container.

---

# 4. Difference between Readiness, Liveness, and Startup Probes.

### Answer

**Readiness Probe** checks whether the application is ready to receive traffic. If it fails, the Pod is removed from the Service endpoints.

**Liveness Probe** checks whether the application is still healthy. If it fails repeatedly, Kubernetes restarts the container.

**Startup Probe** is used for slow-starting applications. It disables Readiness and Liveness checks until the application has fully started, preventing unnecessary restarts.

---

# 5. Why would a Pod be Running but the application still be unavailable?

### Answer

A Pod can be Running while the application is unavailable due to failed Readiness Probes, incorrect Service selectors, missing Service Endpoints, application startup failures, database connectivity issues, ConfigMap or Secret misconfiguration, Ingress routing problems, or Load Balancer health check failures. I verify each layer systematically to identify the root cause.

---

# 6. Explain the complete lifecycle of a CI/CD pipeline from commit to production.

### Answer

Developers commit code to GitHub, triggering Jenkins via webhook. Jenkins checks out the code, builds it using Maven, runs unit tests, performs SonarQube analysis, builds a Docker image, scans it for vulnerabilities, pushes it to Amazon ECR, and deploys it to Amazon EKS using Helm or Kubernetes manifests. Post-deployment, health checks and smoke tests are executed. If successful, the deployment is completed; otherwise, the pipeline stops and alerts the team.

---

# 7. How does Terraform build and execute its dependency graph?

### Answer

Terraform analyzes resource references to automatically create a dependency graph. Resources without dependencies are created in parallel, while dependent resources are created in the correct order. If required, explicit dependencies can be defined using the `depends_on` argument.

---

# 8. What is Terraform Drift, and how do you handle it?

### Answer

Terraform Drift occurs when infrastructure is modified manually outside Terraform. I detect drift using `terraform plan`, which compares the Terraform state with the actual infrastructure. If the manual change is valid, I update the Terraform code. Otherwise, I run `terraform apply` to restore the desired state.

---

# 9. How does Terraform state locking work with S3 and DynamoDB?

### Answer

Terraform stores the state file in an Amazon S3 bucket. Before modifying the infrastructure, Terraform creates a lock entry in DynamoDB. While the lock exists, no other user or pipeline can update the same state file. Once the operation completes successfully, the lock is released automatically, preventing concurrent updates and state corruption.

---

# 10. How do you design reusable Terraform modules for enterprise projects?

### Answer

I create separate modules for resources such as VPC, EC2, IAM, Security Groups, EKS, and RDS. Common logic is placed inside modules, while environment-specific values are passed through variables or `.tfvars` files. Each environment maintains its own backend and state file. This approach reduces code duplication, improves consistency, and simplifies maintenance across Development, QA, UAT, and Production.

---

# 11. Explain the difference between Rolling, Blue-Green, and Canary deployments.

### Answer

**Rolling Deployment** gradually replaces old Pods with new ones without downtime. It is simple and is Kubernetes' default deployment strategy.

**Blue-Green Deployment** maintains two identical environments. The new version is deployed to the Green environment while Blue serves production traffic. Once validated, traffic is switched to Green, providing instant rollback if needed.

**Canary Deployment** releases the new version to a small percentage of users first (e.g., 5–10%). After monitoring for issues, traffic is gradually increased until all users are on the new version.

I generally use Rolling Deployments for regular releases, Blue-Green for critical production deployments requiring instant rollback, and Canary for high-risk changes where gradual exposure reduces business impact.

---

# 12. How would you implement a zero-downtime deployment?

### Answer

I ensure multiple replicas of the application are running and configure proper Readiness and Liveness Probes. During deployment, Kubernetes waits for new Pods to become Ready before terminating old Pods. For critical applications, I prefer Blue-Green deployment, where the new environment is fully validated before switching traffic through the Load Balancer or Kubernetes Service. If any issue occurs, traffic can immediately be redirected to the previous version without downtime.

---

# 13. How do you secure secrets across CI/CD, Kubernetes, and cloud services?

### Answer

Secrets are never hardcoded in source code or pipeline scripts. In Jenkins, I use the Credentials Store. In Kubernetes, sensitive data is stored as Kubernetes Secrets or integrated with AWS Secrets Manager or HashiCorp Vault. IAM Roles control access to cloud resources, and only authorized applications or users can retrieve secrets. I also enable Git secret scanning and rotate credentials periodically to improve security.

---

# 14. Explain IAM Roles vs IAM Policies with a real-world scenario.

### Answer

An **IAM Policy** defines permissions, such as allowing access to Amazon S3 or EC2. An **IAM Role** is an identity that can assume one or more policies and provides temporary credentials.

For example, an EC2 instance running an application needs to access an S3 bucket. Instead of storing AWS access keys on the server, I attach an IAM Role with an S3 access policy to the EC2 instance. The application automatically receives temporary credentials, improving security and eliminating long-term access keys.

---

# 15. How do you troubleshoot intermittent 503 errors in Kubernetes?

### Answer

I first check whether the Pods are Ready using `kubectl get pods`. Then I verify the Service endpoints, Service selectors, and Ingress configuration. I review application logs, Kubernetes Events, and Load Balancer target health. I also check whether backend services such as databases are available and whether resource limits are causing application instability. By validating each layer, I can quickly determine whether the issue lies in Kubernetes, networking, or the application itself.

---

# 16. How do you identify the bottleneck when an application becomes slow in production?

### Answer

I begin by reviewing Grafana dashboards for CPU, memory, network, and response time metrics. Then I analyze application logs in ELK, inspect Kubernetes Pods for resource utilization, verify database performance, check Load Balancer metrics, and review distributed traces if available. This systematic approach helps determine whether the bottleneck is in the infrastructure, network, application, or database.

---

# 17. Difference between logs, metrics, and traces. When do you use each?

### Answer

**Logs** provide detailed event information for debugging errors and application behavior.

**Metrics** are numerical values such as CPU usage, memory utilization, request rate, and latency, which are used for monitoring system health and triggering alerts.

**Traces** track a request across multiple services in a distributed application, helping identify where delays occur.

In production, I use metrics for monitoring, logs for troubleshooting, and traces for debugging microservices performance.

---

# 18. How do you design monitoring and alerting to reduce alert fatigue?

### Answer

I monitor only critical business and infrastructure metrics instead of generating alerts for every event. Alert thresholds are carefully tuned to minimize false positives. Related alerts are grouped, duplicate notifications are suppressed, and severity levels are defined for warning and critical conditions. Dashboards provide overall health visibility, while alerts are sent only for actionable issues through email, Slack, or Microsoft Teams. This ensures the team focuses on genuine production problems.

---

# 19. Explain a production incident you resolved and your RCA approach.

### Answer

During a production deployment, users started receiving **503 Service Unavailable** errors. I checked the Pods and found the readiness probes were failing. Application logs showed an incorrect database connection string in the ConfigMap. After updating the configuration and restarting the deployment, the Pods became Ready and traffic was restored. During the Root Cause Analysis (RCA), we identified a missing configuration validation step in the CI/CD pipeline. We added automated configuration checks before deployment to prevent similar incidents in the future.

---

# 20. If a deployment fails midway in production, how do you recover safely?

### Answer

I first stop the deployment to prevent further impact. I review deployment logs, Kubernetes Events, and monitoring dashboards to identify the failure. If the application is unhealthy, I immediately roll back using `kubectl rollout undo` or switch traffic back to the previous environment in a Blue-Green deployment. After service is restored, I perform RCA, fix the issue in a lower environment, validate the changes, and then redeploy following the standard release process. This approach minimizes downtime while ensuring production stability.

---


# BNP Paribas DevOps Interview Questions (4 Years Experience)

---

# Kafka

## 1. What would be your day-to-day role when it comes to Kafka?

### Answer

In my day-to-day activities, I monitor Kafka cluster health, broker availability, consumer lag, topic performance, and replication status. I troubleshoot producer or consumer issues, manage topic creation and configuration, monitor disk usage, ensure high availability, and work with development teams to resolve messaging-related production issues. I also use Grafana and Prometheus to monitor Kafka metrics and respond to alerts.

---

## 2. Can you tell me the core components of Kafka and what each component does?

### Answer

Kafka consists of **Producer, Broker, Consumer, Topic, Partition, ZooKeeper/KRaft, and Consumer Groups**. Producers publish messages to Topics. Topics are divided into Partitions for scalability. Brokers store the data. Consumers read messages from Topics. Consumer Groups enable load balancing across multiple consumers. ZooKeeper (or KRaft in newer versions) manages cluster metadata and leader election.

---

## 3. Do you have working experience on the ELK Stack?

### Answer

Yes. I have worked with the ELK Stack for centralized log management. Application and system logs were collected using Filebeat, processed through Logstash, stored in Elasticsearch, and visualized using Kibana. This helped us quickly troubleshoot production issues and analyze logs from multiple servers in one place.

---

## 4. What sort of improvements did you make in your real-time ELK Stack project?

### Answer

I optimized Logstash pipelines by reducing unnecessary filters, configured Index Lifecycle Management (ILM) to automatically archive old logs, improved Elasticsearch indexing performance, created Kibana dashboards for faster troubleshooting, and configured alerts for critical application errors. These improvements reduced storage costs and improved search performance.

---

## 5. How good are you in development?

### Answer

I am not a full-time developer, but I am comfortable with Python, Bash, and Shell scripting. I have written automation scripts for deployments, monitoring, log cleanup, health checks, backup automation, and CI/CD pipeline tasks. I can also understand application code sufficiently to troubleshoot deployment and infrastructure issues.

---

## 6. What kind of automation have you done?

### Answer

I have automated infrastructure provisioning using Terraform, application deployments using Jenkins and Kubernetes, configuration management using Ansible, Docker image creation, monitoring alerts, backup scripts, log rotation, server health monitoring, and scheduled maintenance tasks using Shell and Python scripts.

---

## 7. Can you explain analyzers, tokenizers, and token filters in Elasticsearch?

### Answer

An **Analyzer** processes text before indexing. It consists of a **Tokenizer**, which breaks text into individual tokens or words, and **Token Filters**, which modify those tokens by converting them to lowercase, removing stop words, or applying stemming. Together, they improve search accuracy.

---

## 8. How does Kafka handle data durability?

### Answer

Kafka ensures durability by writing messages to disk and replicating them across multiple brokers based on the configured replication factor. Even if one broker fails, another replica becomes the leader, ensuring that data is not lost.

---

## 9. When should an application consider using Kafka?

### Answer

Kafka should be used when applications require high-throughput, real-time messaging, event streaming, asynchronous communication, log aggregation, microservices communication, or processing large volumes of data with high reliability.

---

## 10. What is the purpose of the replication factor in Kafka?

### Answer

The replication factor determines how many copies of each partition are maintained across different brokers. Higher replication improves fault tolerance because data remains available even if one or more brokers fail.

---

# Terraform

## 11. What is Terraform?

### Answer

Terraform is an Infrastructure as Code (IaC) tool that allows us to provision and manage cloud infrastructure using declarative configuration files. It automates infrastructure deployment, ensures consistency, and supports multiple cloud providers.

---

## 12. Why do we use Terraform?

### Answer

Terraform eliminates manual infrastructure creation, improves consistency, enables version control, supports automation through CI/CD pipelines, and makes infrastructure repeatable across Development, QA, UAT, and Production environments.

---

## 13. Explain the Terraform workflow.

### Answer

The standard workflow is:

**Write Configuration → terraform init → terraform validate → terraform plan → terraform apply → terraform destroy (if required).**

---

## 14. What is a Terraform state file?

### Answer

The Terraform state file stores the mapping between Terraform configuration and the actual infrastructure. It enables Terraform to track existing resources and perform incremental updates instead of recreating everything.

---

## 15. What is remote state?

### Answer

Remote state stores the Terraform state file in a shared backend such as Amazon S3 instead of the local machine. This allows multiple team members to collaborate safely while maintaining a single source of truth.

---

## 16. Why do we use an S3 bucket and DynamoDB for Terraform state?

### Answer

Amazon S3 stores the remote Terraform state file, while DynamoDB provides state locking. State locking prevents multiple users from modifying the same infrastructure simultaneously and protects the state from corruption.

---

## 17. What is state locking in Terraform?

### Answer

State locking prevents concurrent Terraform operations on the same infrastructure. When one user runs `terraform apply`, Terraform locks the state so that no other user can modify it until the operation completes.

---

## 18. What is a Terraform provider?

### Answer

A provider is a plugin that enables Terraform to interact with a specific platform such as AWS, Azure, GCP, or Kubernetes. It exposes the resources and services that Terraform can manage.

---

## 19. What is a Terraform resource?

### Answer

A resource represents an infrastructure component managed by Terraform, such as an EC2 instance, VPC, S3 bucket, Security Group, or Kubernetes deployment.

---

## 20. What are variables and outputs in Terraform?

### Answer

Variables allow dynamic values to be passed into Terraform configurations, making the code reusable. Outputs expose resource information such as EC2 public IPs or VPC IDs so they can be referenced by other modules or displayed after deployment.

---

## 21. What are Terraform modules?

### Answer

Modules are reusable collections of Terraform resources. They reduce code duplication, improve maintainability, and enable the same infrastructure code to be reused across multiple environments.

---

## 22. What is the difference between terraform plan and terraform apply?

### Answer

`terraform plan` shows the changes Terraform intends to make without modifying infrastructure. `terraform apply` executes those changes and updates the actual infrastructure.

---

## 23. What is terraform init?

### Answer

`terraform init` initializes the Terraform working directory by downloading providers, configuring the backend, and preparing the environment before any other Terraform command is executed.

---

## 24. What is Terraform drift?

### Answer

Terraform drift occurs when infrastructure is manually modified outside Terraform, causing the actual infrastructure to differ from the Terraform state. Drift is detected during `terraform plan`.

---

## 25. How do you import an existing AWS resource into Terraform?

### Answer

I first define the resource in the Terraform configuration and then use the `terraform import` command to associate the existing AWS resource with the Terraform state. After importing, I run `terraform plan` to verify that the configuration matches the existing infrastructure.

---

# Ansible

## 26. Explain the structure of an Ansible playbook.

### Answer

An Ansible playbook consists of **Hosts**, **Variables**, **Tasks**, **Handlers**, and optionally **Roles**. Tasks define the actions to perform, handlers execute only when notified, and roles organize reusable automation code.

---

## 27. What is the ansible.cfg file?

### Answer

The `ansible.cfg` file is the main Ansible configuration file. It defines settings such as the inventory location, SSH user, private key path, timeout values, privilege escalation, and default behavior for Ansible execution.

---

## 28. How do you integrate Ansible with the ELK Stack?

### Answer

Ansible automates the installation and configuration of Elasticsearch, Logstash, Kibana, and Filebeat across multiple servers. It ensures consistent configurations, simplifies upgrades, and enables repeatable deployments.

---

# Monitoring

## 29. What are the components of the ELK Stack?

### Answer

The ELK Stack consists of **Elasticsearch** for storing and searching logs, **Logstash** for collecting and processing logs, and **Kibana** for visualizing and analyzing log data. Filebeat is commonly used to ship logs from servers to Logstash.

---

## 30. What is the difference between Grafana and the ELK Stack?

### Answer

Grafana is primarily used for monitoring and visualizing metrics from tools like Prometheus and CloudWatch. ELK focuses on centralized log management and log analysis. Grafana answers **"What is happening?"**, while ELK helps answer **"Why did it happen?"**. Together, they provide complete observability.

---


# Scenario-Based DevOps Interview Questions (4 Years Experience)

---

## 1. Your pod is running but returning 503. Is it the Pod or the Service? How do you tell in under 2 minutes?

### Answer

I troubleshoot layer by layer.

1. First, I check whether the Pod is actually Ready using `kubectl get pods`.
2. Then I verify the readiness probe status and application logs.
3. Next, I check the Service Endpoints using `kubectl get endpoints <service-name>`. If there are no endpoints, the Service isn't routing traffic to the Pods.
4. If endpoints exist, I test the Service internally using a temporary Pod or `kubectl port-forward`.
5. Finally, I check the Ingress or Load Balancer configuration.

If the Pod is healthy but the Service has no endpoints, it's a Service issue. If the Service has healthy endpoints but the application returns 503, it's an application or Pod issue.

---

## 2. Terraform apply failed halfway. State file is now out of sync. What is your exact recovery plan?

### Answer

First, I stop all further Terraform operations to avoid additional changes. I verify whether the state file is locked and release the lock only if no Terraform process is running. Next, I compare the Terraform state with the actual AWS resources using `terraform plan` and the AWS Console. If resources were created successfully but are missing from the state, I import them using `terraform import`. If the state is corrupted, I restore it from the latest S3 version backup. After confirming that the state matches the infrastructure, I run `terraform plan` again to ensure no unexpected changes exist before executing `terraform apply`.

---

## 3. Pipeline passed. Production still has old code. Name every possible reason and how you confirm each one.

### Answer

I verify the deployment step by step.

- Check whether Jenkins deployed the latest artifact.
- Verify the latest Docker image exists in ECR.
- Confirm Kubernetes pulled the latest image instead of using a cached image.
- Check whether the Deployment rollout completed successfully.
- Verify the image tag running inside the Pods.
- Check whether the Service is routing traffic to the new Pods.
- Verify Ingress and Load Balancer configuration.
- Check browser or CDN cache.
- Verify the application version directly inside the running container.

By checking each layer sequentially, I can quickly identify where the deployment failed.

---

## 4. EC2 is unreachable. You cannot SSH. Walk me through every single step you take.

### Answer

First, I verify that the EC2 instance is running and both system status checks are passing. Then I check the Security Group to ensure port 22 is allowed from my IP. Next, I verify the Network ACL, Route Table, Internet Gateway, and public IP assignment. If SSH is intentionally disabled, I connect using AWS Systems Manager Session Manager. If the instance is completely unreachable, I review the EC2 system logs from the AWS Console, check CloudWatch metrics, and, if necessary, detach the root volume and inspect it from another EC2 instance for further investigation.

---

## 5. Docker image is 2.1 GB. Deployment is too slow. How do you bring it under 300 MB without breaking the app?

### Answer

I would use a multi-stage Docker build so that build tools are excluded from the final image. I'd switch to a lightweight base image such as Alpine or a slim JRE, remove unnecessary packages and temporary files, use `.dockerignore` to exclude unwanted files, combine RUN commands to reduce layers, and copy only the final application artifact instead of the entire project. I would also scan the image for unused dependencies. These optimizations usually reduce the image size significantly while maintaining functionality.

---

## 6. AWS bill doubled this month. No new resources were added. How do you find the exact cause in under 10 minutes?

### Answer

I first open AWS Cost Explorer and compare this month's costs with the previous month. Then I group costs by Service, Region, and Usage Type to identify the source of the increase. I review CloudWatch metrics for abnormal traffic, verify Auto Scaling activity, inspect data transfer costs, check EBS snapshots, NAT Gateway usage, Load Balancer traffic, and S3 storage growth. Finally, I use Cost and Usage Reports to identify the exact resource responsible for the increased billing.

---

## 7. HPA is configured. Traffic spiked. Pods are not scaling. What are the 4 possible reasons?

### Answer

The most common reasons are:

1. Metrics Server is not running or not reporting metrics.
2. CPU or memory requests are not defined in the Pod specification.
3. HPA target thresholds have not been reached or are configured incorrectly.
4. Cluster Autoscaler cannot provision additional worker nodes due to resource limits or Auto Scaling constraints.

I verify each of these before concluding the issue.

---

## 8. A developer committed secret keys to GitHub at 2 PM. What do you do in the next 5 minutes?

### Answer

My immediate priority is to minimize the security risk.

1. Revoke or rotate the exposed AWS access keys immediately.
2. Remove the secret from Git history and the repository.
3. Force push the cleaned repository if approved.
4. Review CloudTrail logs for any unauthorized usage of the compromised credentials.
5. Inform the security team and document the incident.
6. Enable Git secret scanning and pre-commit hooks to prevent future secret leaks.

---

## 9. Your Grafana dashboard shows everything is green. But users are flooding support with complaints. What is missing in your observability setup?

### Answer

Infrastructure metrics alone are not enough. We also need **Application Performance Monitoring (APM)**, distributed tracing, synthetic monitoring, real user monitoring (RUM), business metrics, centralized logging, and user experience monitoring. CPU and memory can appear healthy while users experience API failures, slow transactions, or frontend issues. Complete observability requires metrics, logs, traces, and user experience data together.

---

## 10. You need to deploy to production with zero downtime. Your team has never done Blue-Green before. How do you design it?

### Answer

I would create two identical production environments: **Blue** (current production) and **Green** (new version). The new application is deployed to Green while Blue continues serving users. After validating Green through smoke tests, health checks, and monitoring, I switch the Load Balancer or Kubernetes Service to route traffic to Green. I continue monitoring the application, and if any issue occurs, I immediately switch traffic back to Blue. This approach provides zero downtime and instant rollback capability.

---


# Linux, Docker, Kubernetes & Client Communication Interview Questions (4 Years Experience)

---

# Linux & Troubleshooting

## 1. What is Exit Status 2 in Kubernetes?

### Answer

Exit Code **2** usually indicates that the application terminated due to an incorrect command, invalid arguments, or a shell/script execution error. I first check the container logs, startup command, entrypoint, environment variables, and Pod Events to identify the exact reason before redeploying.

---

## 2. What is Exit Status 143 in Kubernetes?

### Answer

Exit Code **143** means the container received a **SIGTERM** signal and shut down gracefully. This commonly happens during rolling updates, Pod deletion, node draining, or scaling events. It is usually expected behavior unless the application exits unexpectedly during normal operation.

---

## 3. If you installed a package on Linux and it worked yesterday but failed today, which logs would you check?

### Answer

I would first check the application logs and then review **system logs** using `journalctl`, `/var/log/messages`, `/var/log/syslog`, or service-specific logs. I would also verify whether any recent OS updates, permission changes, dependency updates, or disk space issues caused the package to stop working.

---

## 4. For a memory or CPU-related issue, what would be shown in logs or events?

### Answer

For high memory usage, I would check for **OOMKilled** events in Kubernetes or Out of Memory messages in Linux logs. For CPU issues, I would observe high CPU utilization in monitoring tools such as Prometheus, Grafana, or CloudWatch. In Kubernetes, Pod Events and `kubectl describe pod` often indicate resource-related problems.

---

## 5. A tool installed on a Linux server is running slowly. How would you troubleshoot and improve its performance?

### Answer

I would first check CPU, memory, disk I/O, and network utilization. Then I'd verify whether the server is running out of resources, inspect application logs for errors, identify long-running processes, check disk space, and review recent configuration changes. Based on the findings, I may increase resources, optimize the application configuration, or remove unnecessary background processes.

---

## 6. What is systemd?

### Answer

**systemd** is the Linux system and service manager responsible for starting, stopping, monitoring, and managing system services during boot and runtime. It uses **systemctl** commands to control services and **journalctl** to view service logs.

---

## 7. Which production issues have you faced, and how did you troubleshoot them?

### Answer

One production issue I handled involved users receiving **503 Service Unavailable** errors after deployment. I checked Kubernetes Pod status, reviewed readiness probe failures, inspected application logs, and identified an incorrect database configuration in the ConfigMap. After correcting the configuration and redeploying the application, all Pods became healthy and traffic was restored. We later added automated validation in the CI/CD pipeline to prevent similar issues.

---

# Docker & Containers

## 8. Explain the Docker container lifecycle.

### Answer

The Docker container lifecycle consists of **Created → Running → Paused (optional) → Stopped → Removed**. A container is created from an image, started to run the application, may be paused if required, stopped when the application exits or is terminated, and finally removed when it is no longer needed.

---

## 9. A Docker container is consuming high CPU and memory. How would you check and troubleshoot it?

### Answer

I would first use `docker stats` to monitor CPU and memory usage. Then I'd inspect application logs, verify resource limits, identify expensive processes inside the container, review recent deployments, and analyze application performance. If required, I would optimize the application or increase resource limits.

---

## 10. How do you use docker stats during troubleshooting?

### Answer

`docker stats` provides real-time CPU, memory, network, and disk I/O usage for running containers. During troubleshooting, I use it to quickly identify containers consuming excessive resources and determine whether performance issues are caused by resource exhaustion.

---

## 11. What is the purpose of a Docker image?

### Answer

A Docker image is a read-only template containing the application, runtime, libraries, and dependencies required to run a container. It ensures the application behaves consistently across Development, QA, UAT, and Production environments.

---

## 12. What is the Docker daemon?

### Answer

The Docker daemon (**dockerd**) is the background service responsible for building images, creating containers, managing networks, volumes, and communicating with the Docker CLI. All Docker commands are executed through the daemon.

---

## 13. What are Docker volumes used for?

### Answer

Docker volumes provide persistent storage for containers. Data stored in a volume remains available even if the container is deleted or recreated. They are commonly used for databases, log files, uploaded files, and application data.

---

# Kubernetes

## 14. Explain ClusterIP and NodePort. What is the difference between them?

### Answer

**ClusterIP** exposes a Service only within the Kubernetes cluster and is mainly used for internal communication between microservices. **NodePort** exposes the Service on a specific port of every worker node, allowing external access using the node's IP address and port.

---

## 15. What is a Deployment in Kubernetes?

### Answer

A Deployment manages stateless applications by maintaining the desired number of Pod replicas. It supports rolling updates, automatic rollback, self-healing, and scaling, ensuring high availability of the application.

---

## 16. What is a Pod Disruption Budget (PDB), and why is it important for production workloads?

### Answer

A Pod Disruption Budget specifies the minimum number of Pods that must remain available during voluntary disruptions such as node maintenance or cluster upgrades. It prevents too many Pods from being unavailable simultaneously, helping maintain application availability in production.

---

## 17. Explain PersistentVolume (PV) and PersistentVolumeClaim (PVC).

### Answer

A **PersistentVolume (PV)** is storage provisioned for Kubernetes clusters, while a **PersistentVolumeClaim (PVC)** is a request made by a Pod to use that storage. Kubernetes automatically binds the PVC to a matching PV, allowing data to persist even if the Pod is recreated.

---

## 18. Explain Kubernetes RBAC and how it controls access to cluster resources.

### Answer

RBAC (Role-Based Access Control) controls who can perform specific actions within a Kubernetes cluster. Permissions are defined using **Roles** or **ClusterRoles** and assigned to users or Service Accounts through **RoleBindings** or **ClusterRoleBindings**. This ensures users have only the permissions required for their responsibilities.

---

# Communication & Client Handling

## 19. Explain the email and enterprise involvement/escalation flow followed during a production issue.

### Answer

When a production issue occurs, the monitoring system generates an alert, and the incident is assigned to the DevOps or Operations team. After initial investigation, stakeholders including developers, project managers, support teams, and clients are informed based on the severity. Regular status updates are shared until the issue is resolved. Once service is restored, a Root Cause Analysis (RCA) is prepared and shared along with preventive actions to avoid recurrence.

---

## 20. Write an email to a client explaining the issue faced and the solution provided.

### Answer

**Subject:** Production Issue Resolved – Application Service Restored

Dear Team,

We identified an issue that affected application availability due to a configuration mismatch introduced during the recent deployment. Our team immediately investigated the issue, corrected the configuration, and successfully redeployed the application.

The application has now been fully restored, and all services are functioning normally. We have completed validation checks to ensure stability and are continuously monitoring the environment. Additionally, preventive validation has been added to our deployment pipeline to avoid similar issues in the future.

We apologize for the inconvenience caused and appreciate your patience. Please let us know if you observe any further issues.

Regards,

**DevOps Team**

---


# DevOps Interview Questions & Answers (4 Years Experience)

## 1. What are policies in Auto Scaling?

Amazon EC2 Auto Scaling uses scaling policies to automatically increase or decrease the number of EC2 instances based on application demand. The most commonly used policies are **Target Tracking Scaling**, **Step Scaling**, **Simple Scaling**, and **Predictive Scaling**. In my experience, I mostly use **Target Tracking Scaling**, where the Auto Scaling Group automatically maintains a target metric such as 60% CPU utilization. For applications with predictable traffic patterns, Predictive Scaling can be used, while Step Scaling is suitable when different scaling actions are required at different metric thresholds. These policies help maintain application availability while optimizing infrastructure costs.

---

## 2. How do path-based routing and host-based routing work in ALB, and which has priority?

Application Load Balancer (ALB) supports routing traffic based on host names and URL paths. **Host-based routing** directs requests based on the domain name, for example `api.example.com` and `app.example.com` can route to different target groups. **Path-based routing** directs requests based on the URL path such as `/api/*` or `/images/*`. ALB evaluates listener rules based on **priority numbers**, where a lower priority number is evaluated first. If multiple rules match, the rule with the highest priority (lowest number) is executed before the default rule. In production, I have used both host-based and path-based routing together to serve multiple microservices through a single ALB.

---

## 3. How can you give SSH access to an EC2 instance without sharing the PEM key?

Instead of sharing the PEM key, I prefer secure methods such as **AWS Systems Manager Session Manager**, **EC2 Instance Connect**, or creating individual SSH key pairs for each user. Session Manager is the most secure option because it provides shell access through the AWS Console or CLI without opening port 22 or distributing private keys. Another common approach is adding the user's public key to the `authorized_keys` file or integrating EC2 with IAM and Active Directory for centralized access management.

---

## 4. What is the Terraform lifecycle?

Terraform lifecycle is a meta-argument used to control how Terraform manages resources during creation, update, and deletion. The commonly used lifecycle rules are:

- **create_before_destroy** – Creates the new resource before deleting the old one, avoiding downtime.
- **prevent_destroy** – Prevents accidental deletion of critical resources like production databases.
- **ignore_changes** – Ignores specific attribute changes made outside Terraform.
- **replace_triggered_by** – Forces replacement when another dependent resource changes.

In production, I have frequently used `create_before_destroy` for zero-downtime deployments and `prevent_destroy` for critical infrastructure.

---

## 5. Difference between count and for_each in Terraform?

Both `count` and `for_each` are used to create multiple resource instances, but they work differently. `count` creates resources based on an integer value and identifies them using numeric indexes. It is suitable when all resources are similar. However, if an item is removed from the list, Terraform may recreate other resources because indexes change. `for_each` works with maps or sets and uses unique keys instead of indexes, making it more stable and easier to manage. For production infrastructure, I generally prefer `for_each` because resource identities remain consistent even when adding or removing items.

---

## 6. What is a data block, and how is it different from a dynamic block?

A **data block** is used to fetch information about existing infrastructure instead of creating new resources. For example, retrieving the latest AMI ID or existing VPC details. A **dynamic block** is used to generate nested configuration blocks inside a resource dynamically using loops. In simple terms, data blocks read existing resources, while dynamic blocks help write repetitive configurations more efficiently.

---

## 7. What are provisioners in Terraform?

Provisioners execute scripts or commands after a resource is created or before it is destroyed. The commonly used provisioners are `local-exec`, which runs commands on the local machine, and `remote-exec`, which executes commands on the remote server through SSH. Although provisioners are available, HashiCorp recommends avoiding them whenever possible because they are not idempotent. In my projects, I prefer using cloud-init, user data scripts, Ansible, or configuration management tools instead of provisioners.

---

## 8. What are the parameters of SonarQube and how do you test an application?

SonarQube analyzes code quality using parameters such as Project Key, Project Name, Source Directory, Language, Sonar Host URL, Authentication Token, Coverage Reports, Exclusions, and Quality Gate settings. During CI/CD, I integrate SonarQube after the build stage. The application is tested using unit tests (JUnit), code coverage (JaCoCo), static code analysis through SonarQube, dependency vulnerability scanning, and functional testing before deployment. The pipeline proceeds only if the Quality Gate passes successfully.

---

## 9. If production keys are exposed, how do you troubleshoot and resolve the issue?

If production keys are exposed, the first priority is containment. I immediately revoke or rotate the compromised credentials, disable access if necessary, and generate new keys. Next, I identify where the exposure occurred, such as GitHub, logs, or configuration files. I review AWS CloudTrail logs and application logs to check whether the keys were misused. After replacing the credentials, I update all dependent services, verify application functionality, and perform a security audit. Finally, I implement preventive measures such as AWS Secrets Manager, IAM roles, secret scanning, and CI/CD secret management to avoid similar incidents.

---

## 10. How do you upgrade a Kubernetes cluster without downtime?

A Kubernetes cluster can be upgraded without downtime by following a rolling upgrade strategy. First, verify compatibility between the current and target Kubernetes versions and take backups of etcd. Upgrade the control plane components first, followed by worker nodes one at a time. Before upgrading each worker node, use `kubectl drain` to safely evict workloads while respecting Pod Disruption Budgets. Upgrade kubelet and kubectl, restart the node, and then uncordon it using `kubectl uncordon`. Since Deployments use rolling updates and replicas are distributed across multiple nodes, applications remain available throughout the upgrade.

---

## 11. Which Kubernetes version have you used?

I have primarily worked with Kubernetes versions **1.26, 1.27, and 1.28** in production environments. My responsibilities included deploying applications using Deployments and Helm charts, managing Ingress controllers, ConfigMaps, Secrets, Horizontal Pod Autoscalers, monitoring with Prometheus and Grafana, and performing cluster upgrades while ensuring minimal downtime.

---

## 12. What are liveness and readiness probes?

Liveness and readiness probes are Kubernetes health checks. A **liveness probe** determines whether a container is alive. If the probe fails repeatedly, Kubernetes restarts the container automatically. A **readiness probe** determines whether the application is ready to receive traffic. If it fails, Kubernetes removes the pod from the service endpoints without restarting it. Using both probes ensures application reliability by preventing unhealthy or uninitialized pods from receiving production traffic.

---

## 13. What are static pods and how do you handle them?

Static pods are pods managed directly by the kubelet instead of the Kubernetes API server. Their manifests are stored on the node, usually under `/etc/kubernetes/manifests`. The kubelet continuously monitors this directory and automatically creates or recreates the pods if the manifest exists. Core Kubernetes components such as kube-apiserver, kube-controller-manager, kube-scheduler, and etcd are commonly deployed as static pods in kubeadm clusters. To manage static pods, I update or modify the manifest files on the node, and the kubelet automatically applies the changes.

---

## 14. Explain NGINX pod structure.

An NGINX pod typically consists of one or more containers. The main NGINX container serves HTTP requests on port 80 or 443. Configuration is usually provided through a ConfigMap and mounted as a volume. Logs are written to stdout and stderr, allowing Kubernetes logging systems to collect them. Persistent storage can be attached if required, although most NGINX pods are stateless. Liveness and readiness probes monitor the health of the web server, while Services expose the pod internally or externally. Multiple NGINX pods are managed through a Deployment for high availability and rolling updates.

---

## 15. Explain Kubernetes Deployment YAML file.

A Kubernetes Deployment YAML defines the desired state of an application. It starts with the API version and resource kind, followed by metadata containing the deployment name and labels. The `spec` section defines the number of replicas, selector labels, and pod template. The pod template specifies container images, ports, environment variables, resource requests and limits, ConfigMaps, Secrets, volume mounts, and health probes. The Deployment controller continuously ensures that the desired number of healthy pods are running and supports rolling updates and rollback features. This makes Deployments the preferred method for managing stateless applications in Kubernetes.

Example structure:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
      - name: nginx
        image: nginx:latest

        ports:
        - containerPort: 80

        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"

          limits:
            cpu: "500m"
            memory: "512Mi"

        readinessProbe:
          httpGet:
            path: /
            port: 80

        livenessProbe:
          httpGet:
            path: /
            port: 80
```

### Important sections:

- **apiVersion** – Kubernetes API version.
- **kind** – Resource type (Deployment).
- **metadata** – Name and labels.
- **replicas** – Number of pod replicas.
- **selector** – Matches pods managed by the deployment.
- **template** – Pod specification.
- **containers** – Container details.
- **image** – Docker image.
- **ports** – Exposed container ports.
- **resources** – CPU and memory requests/limits.
- **readinessProbe** – Checks if the application is ready for traffic.
- **livenessProbe** – Restarts unhealthy containers automatically.



# DevOps Interview Questions & Answers (4 Years Experience)

## GitLab CI/CD

---

## 1. Difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?

### Answer

Continuous Integration (CI), Continuous Delivery (CD), and Continuous Deployment are three important practices in a DevOps lifecycle that help automate software delivery while improving quality and reducing deployment risks.

**Continuous Integration (CI)** is the process of frequently integrating developers' code changes into a shared repository. In my current project, whenever a developer raises a Merge Request or pushes code to the feature branch, GitLab automatically triggers a pipeline. The pipeline performs several activities such as code checkout, dependency installation, unit testing, static code analysis using SonarQube, security scanning, Docker image creation, and artifact generation. The primary objective of CI is to detect integration issues early instead of discovering them during release. Since multiple developers work on the same microservices, CI helps us identify compilation errors, dependency conflicts, or test failures immediately after code is committed.

**Continuous Delivery** is the next stage after Continuous Integration. Once the application has been successfully built and tested, it is automatically deployed to environments such as Development or UAT. However, deployment to Production still requires a manual approval from the Release Manager or Product Owner. In our project, after all automated quality gates pass, GitLab pauses the pipeline at the Production stage and waits for an authorized approver. This gives the business team an opportunity to validate the release, schedule deployments during maintenance windows, and ensure all compliance requirements are met before releasing the application to customers.

**Continuous Deployment** goes one step further by eliminating the manual approval process. Once all automated validations such as unit tests, integration tests, security scans, performance checks, and deployment verification succeed, the application is automatically deployed to Production without human intervention. Continuous Deployment is commonly used in organizations with highly mature DevOps practices and comprehensive automated testing. Although our Production deployments require manual approval due to business compliance requirements, our Development and UAT environments follow an automated Continuous Deployment approach where every successful pipeline automatically deploys the latest version.

In simple terms, Continuous Integration focuses on automatically building and testing code whenever changes are committed. Continuous Delivery ensures the application is always in a deployable state while requiring manual approval before Production deployment. Continuous Deployment automates the complete software release process, including deployment to Production, without any manual intervention.

---

## 2. Explain your current CI/CD pipeline flow.

### Answer

In my current project, we use **GitLab CI/CD** to automate the complete application delivery process from source code commit to deployment on Amazon EKS. The objective of the pipeline is to reduce manual effort, improve deployment consistency, and ensure every release passes predefined quality and security checks before reaching Production.

The pipeline starts when a developer creates a Merge Request or pushes code to the feature branch. GitLab automatically triggers the pipeline based on the `.gitlab-ci.yml` configuration file. During the first stage, the pipeline checks out the source code from the Git repository and installs the required dependencies. The application is then compiled and unit tests are executed to validate that the new code does not introduce compilation or functional issues.

After successful compilation, the pipeline performs static code analysis using SonarQube. We have configured Quality Gates to verify code coverage, code duplication, security vulnerabilities, bugs, and code smells. If the Quality Gate fails, the pipeline immediately stops, preventing low-quality code from moving to the next stage.

Once the quality checks pass, the application is packaged, and a Docker image is built using a multi-stage Dockerfile. The Docker image is then scanned for vulnerabilities before being pushed to Amazon Elastic Container Registry (ECR). This ensures that vulnerable operating system packages or libraries are identified before deployment.

The deployment stage uses Kubernetes manifests or Helm charts to deploy the application into the Development environment running on Amazon EKS. After deployment, automated smoke tests and health checks verify that the application is functioning correctly. If all validations succeed, the pipeline automatically proceeds to deploy the application to the UAT environment.

Production deployment is controlled through a manual approval stage. Once business approval is received, the same tested Docker image is deployed to the Production EKS cluster using a rolling deployment strategy. During deployment, Kubernetes gradually replaces old Pods with new ones while continuously monitoring health probes. This approach minimizes downtime and allows users to continue accessing the application during the deployment process.

After deployment, application health is continuously monitored using Prometheus, Grafana, and AWS CloudWatch. If abnormal error rates, Pod failures, or resource utilization issues are detected, Kubernetes automatically restarts unhealthy Pods, and if required, we can quickly perform a rollback to the previous stable ReplicaSet.

This automated CI/CD pipeline has significantly reduced manual deployment effort, improved release consistency, minimized production failures, and enabled multiple deployments per week while maintaining high application availability.

---

## 3. What are the stages in your CI/CD pipeline?

### Answer

Our GitLab CI/CD pipeline consists of multiple stages, each designed to validate a specific aspect of the application before allowing it to move to the next phase. The pipeline follows a quality-first approach where each stage acts as a checkpoint, ensuring only stable and secure code progresses through the deployment lifecycle.

The first stage is **Source Checkout**, where GitLab retrieves the latest code from the repository based on the branch or Merge Request that triggered the pipeline. This ensures the pipeline always works with the most recent version of the application.

The second stage is **Build**, where the application is compiled and all project dependencies are downloaded. For Java applications, we use Maven or Gradle, while Node.js applications use npm or yarn. This stage ensures the application can be successfully compiled without dependency issues.

The third stage is **Unit Testing**, where automated unit tests verify the functionality of individual components. Running unit tests during every pipeline execution helps us identify coding errors early in the development lifecycle.

Next comes **Static Code Analysis** using SonarQube. During this stage, the code is analyzed for bugs, vulnerabilities, code smells, duplicated code, and test coverage. We have configured SonarQube Quality Gates so that any critical issues automatically fail the pipeline.

The fifth stage is **Security Scanning**, where we scan dependencies and Docker images for known vulnerabilities. This helps ensure that insecure libraries or outdated packages do not reach production.

After successful validation, the pipeline enters the **Docker Build** stage. Here, a Docker image is created using a multi-stage Dockerfile to optimize image size and improve security. Once built, the image is tagged using the Git commit ID or release version and pushed to Amazon Elastic Container Registry (ECR).

The next stage is **Deployment to Development**, where Kubernetes deploys the latest Docker image into the Development EKS cluster. Automated smoke tests verify that the application starts successfully, APIs respond correctly, and basic functionality works as expected.

Once Development validation succeeds, the pipeline deploys the application to the **UAT environment**, where testers and business users perform functional and user acceptance testing. This environment closely mirrors Production, allowing comprehensive validation before release.

The final stage is **Production Deployment**. This stage requires manual approval from the Release Manager. Once approved, Kubernetes performs a rolling deployment, gradually replacing existing Pods with the new version while continuously monitoring application health. After deployment, monitoring tools such as Prometheus, Grafana, and CloudWatch confirm that the application is healthy and performing as expected.

By organizing the pipeline into clearly defined stages, we ensure that code quality, security, testing, and deployment validations are completed before any release reaches Production, significantly reducing deployment risks and improving software reliability.



---

## 4. What problems does your CI/CD pipeline solve?

### Answer

Before implementing CI/CD, our development and deployment process involved several manual activities. Developers would manually build the application on their local systems, operations teams would manually copy artifacts to servers, execute deployment scripts, and verify the application after deployment. This process was time-consuming, inconsistent, and highly prone to human error. Different environments often had configuration differences, resulting in "it works on my machine" issues. Deployments also required significant coordination between development, QA, and operations teams, making releases slow and increasing the risk of production failures.

Our GitLab CI/CD pipeline solved these challenges by automating the entire software delivery lifecycle. Whenever a developer pushes code or raises a Merge Request, the pipeline automatically builds the application, executes unit tests, performs static code analysis using SonarQube, scans dependencies and Docker images for vulnerabilities, builds a Docker image, pushes it to Amazon ECR, and deploys it to the Development environment. This ensures that every code change goes through the same standardized process, eliminating inconsistencies caused by manual deployments.

The pipeline also significantly improved code quality. Earlier, developers sometimes merged code without running sufficient tests, leading to production defects. Now, every commit must pass automated quality gates before it can be merged. SonarQube checks for bugs, code smells, security vulnerabilities, duplicated code, and code coverage. If any critical issue is detected, the pipeline fails immediately, preventing low-quality code from progressing further.

Another major improvement was deployment consistency. Since all environments use the same Docker image and Kubernetes manifests, we no longer face configuration mismatches between Development, UAT, and Production. Every deployment is repeatable, version-controlled, and fully traceable. If an issue occurs, we can quickly identify the exact commit, pipeline, Docker image, and deployment responsible for the release.

The CI/CD pipeline has also reduced deployment time significantly. Previously, deployments could take several hours because of manual approvals, artifact copying, and verification. Today, most deployments complete within minutes, allowing the team to release features more frequently while maintaining high quality. Automated rollback capabilities and continuous monitoring further reduce the impact of production issues, enabling faster recovery whenever incidents occur.

Overall, the CI/CD pipeline has improved development speed, software quality, deployment reliability, collaboration between teams, and application availability while reducing manual effort and operational risks.

---

## 5. How do you troubleshoot and resolve pipeline failures?

### Answer

Whenever a CI/CD pipeline fails, I follow a structured troubleshooting approach instead of rerunning the pipeline immediately. The first step is to identify the exact stage where the failure occurred because different stages indicate different categories of problems. For example, failures during the build stage usually indicate compilation issues or dependency conflicts, whereas failures during deployment often point to Kubernetes configuration problems, infrastructure issues, or application startup failures.

I begin by reviewing the GitLab pipeline logs to understand the exact error message. The logs usually indicate whether the issue occurred during dependency installation, code compilation, unit testing, SonarQube analysis, Docker image creation, security scanning, image push to Amazon ECR, or Kubernetes deployment. Rather than focusing only on the final error message, I carefully examine the complete log because the root cause often appears several lines before the actual failure.

If the failure occurs during the build stage, I verify whether any recent code changes introduced compilation errors or dependency issues. I also check whether external package repositories are available and whether build dependencies are compatible. For test failures, I analyze the failed test cases, reproduce the issue locally if required, and determine whether the failure is caused by application logic, test data, or environmental changes.

If the Docker build fails, I review the Dockerfile for syntax errors, invalid base images, permission issues, or missing application artifacts. When the pipeline cannot push the image to Amazon ECR, I verify IAM permissions, authentication tokens, repository availability, and network connectivity between GitLab runners and AWS.

Deployment failures require additional investigation. I check the Kubernetes deployment status using tools such as `kubectl describe`, Kubernetes Events, Pod logs, and ReplicaSet status. Common issues include incorrect image tags, failed health probes, missing ConfigMaps or Secrets, insufficient cluster resources, or networking problems. I also review Prometheus and Grafana dashboards to determine whether the failure is related to infrastructure or application behavior.

If the failure is caused by temporary external issues such as network interruptions or AWS service availability, I validate the environment before restarting the pipeline. However, I avoid repeatedly rerunning failed pipelines without understanding the root cause because this can waste build resources and delay releases.

After resolving the issue, I document the root cause, update the team's knowledge base, and implement preventive measures wherever possible. For example, if a dependency issue caused the failure, I may introduce dependency version locking. If a deployment failed due to missing configuration, I update validation checks to detect the issue earlier in the pipeline. This continuous improvement approach reduces recurring failures and makes the CI/CD process more reliable over time.

---

## 6. Describe a GitLab pipeline failure and how you fixed it.

### Answer

One production issue I encountered involved a GitLab deployment pipeline that consistently failed during the Kubernetes deployment stage, even though the application had compiled successfully, passed all unit tests, cleared SonarQube Quality Gates, and the Docker image had been pushed successfully to Amazon ECR. Initially, the pipeline appeared healthy until the deployment stage, where Kubernetes reported that the Deployment had exceeded its progress deadline.

Instead of rerunning the pipeline, I investigated the Kubernetes cluster. I checked the Deployment status, ReplicaSets, and Pod Events. I discovered that the newly created Pods were repeatedly entering the **CrashLoopBackOff** state. The application itself was failing during startup because it could not locate one of the required environment variables that was supposed to be provided through a Kubernetes Secret.

After reviewing the deployment manifest, I noticed that the Secret had been created in the Development namespace but was missing from the UAT namespace. Since the deployment pipeline promoted the same Docker image across multiple environments, the application started successfully in Development but failed immediately in UAT because the required Secret did not exist.

To resolve the issue, I created the missing Kubernetes Secret in the correct namespace and redeployed the application. The Pods started successfully, passed readiness and liveness probes, and the pipeline completed without further issues.

To prevent similar incidents, we improved our deployment process by introducing a validation stage before deployment. The pipeline now automatically verifies the existence of required ConfigMaps, Secrets, namespaces, and other Kubernetes resources before deploying the application. If any required resource is missing, the pipeline fails immediately with a clear error message, preventing failed deployments and reducing troubleshooting time.

This incident reinforced the importance of validating environment-specific configurations before deployment rather than assuming all Kubernetes resources are identical across environments.

---

## 7. Which Git branching strategy do you use?

### Answer

In my current project, we primarily follow a modified **GitFlow branching strategy** because it provides a structured approach for managing feature development, testing, releases, and production support. Since multiple developers work simultaneously on different microservices and features, having a well-defined branching strategy helps avoid conflicts and ensures that production code remains stable.

The `main` branch always represents the production-ready version of the application. Direct commits to this branch are not permitted. Every production release is deployed from the `main` branch after passing all quality checks and obtaining the required approvals.

Developers create individual **feature branches** from the `develop` branch for each new feature, enhancement, or bug fix. They perform development, testing, and code commits within their feature branch. Once development is complete, they raise a Merge Request to merge their changes into the `develop` branch. The Merge Request automatically triggers the GitLab CI/CD pipeline, which executes unit tests, static code analysis, security scanning, and build validation.

For production releases, we create a **release branch** from the `develop` branch. QA teams perform final testing in this branch, and only critical bug fixes are permitted. Once testing is completed successfully, the release branch is merged into both `main` and `develop` to ensure that production changes are synchronized with ongoing development.

If a critical production issue occurs, we create a **hotfix branch** directly from `main`. After resolving and validating the issue, the hotfix is merged back into both `main` and `develop` so that future releases also contain the fix.

This branching strategy provides better isolation between development and production, supports parallel feature development, simplifies release management, and ensures that only thoroughly tested code reaches production. It also integrates well with GitLab Merge Requests, mandatory code reviews, and automated CI/CD pipelines, making the overall software delivery process more reliable and predictable.


```markdown id="8fw3kd"
```
---

## 8. How do you manage Git branches?

### Answer

In my current project, we follow a structured Git branching strategy to ensure smooth collaboration among developers and maintain code stability across different environments. Since multiple developers work on different features, bug fixes, and production issues simultaneously, proper branch management is essential to avoid merge conflicts and ensure that only tested code reaches production.

Every new feature or bug fix begins with creating a dedicated feature branch from the `develop` branch. Developers work independently on their assigned branches without affecting the code being developed by others. We follow a naming convention such as `feature/login-enhancement`, `bugfix/payment-timeout`, or `hotfix/api-failure`, making it easy to identify the purpose of each branch.

Developers commit code frequently with meaningful commit messages rather than large, infrequent commits. Before raising a Merge Request, they synchronize their branch with the latest changes from the `develop` branch to minimize merge conflicts. If conflicts occur, they resolve them locally, test the application thoroughly, and only then push the updated branch.

Once development is complete, a Merge Request is created. GitLab automatically triggers the CI/CD pipeline, which performs code compilation, unit testing, SonarQube analysis, security scanning, and Docker image creation. The Merge Request cannot be merged unless all pipeline stages pass successfully. This ensures that only validated code progresses to the shared branch.

Code reviews are mandatory in our project. At least one or two senior developers review the code for functionality, coding standards, security, maintainability, and performance before approving the merge. Direct commits to protected branches such as `main` and `develop` are not allowed, ensuring that every change is reviewed and validated through the CI/CD process.

After successful deployment and release, feature branches are deleted to keep the repository clean. However, release tags remain available, allowing us to identify the exact version deployed to Production whenever rollback or auditing is required. This structured branch management process improves collaboration, reduces integration issues, and maintains a clean and organized Git repository.

---

## 9. Do you use any backup/recovery before deleting stale branches?

### Answer

Yes. Although deleting stale branches helps keep the repository clean and improves maintainability, we never delete branches without ensuring that the required code has been preserved. Before deleting any branch, we first verify whether its changes have already been merged into the appropriate target branch, such as `develop` or `main`. GitLab provides merge history, which allows us to confirm that all commits are safely included in the main codebase.

For release branches and production deployments, we always create Git tags before deletion. Tags serve as permanent references to important releases and allow us to recreate the exact source code corresponding to any production deployment. This is extremely useful during production rollbacks, audits, and troubleshooting because we can identify the precise version that was deployed.

For long-running feature branches, we review open Merge Requests and pending work before deletion. If the feature is incomplete or may be required later, we communicate with the development team before taking any action. In some cases, branches are archived instead of being deleted immediately, especially if they contain work that may be resumed in the future.

Git itself also provides an additional safety mechanism through commit history and reflog. Even if a branch is accidentally deleted, it can often be recovered if the commits still exist in the repository history. However, we do not rely solely on recovery mechanisms. Our standard practice is to verify merge status, maintain release tags, and obtain team confirmation before deleting stale branches.

By following this controlled approach, we maintain a clean repository while ensuring that valuable development work is never lost.

---

## 10. Explain your code review and merge approval process.

### Answer

In my current project, every code change follows a structured review and approval process before it can be merged into the shared branch. This process improves code quality, ensures compliance with development standards, and reduces the risk of introducing defects into production.

Once a developer completes a feature or bug fix, they push their changes to their feature branch and create a Merge Request in GitLab. Creating the Merge Request automatically triggers the GitLab CI/CD pipeline. The pipeline performs code compilation, unit testing, static code analysis using SonarQube, security scanning, and Docker image creation. If any stage fails, the Merge Request cannot proceed until the issues are resolved.

After the pipeline completes successfully, the Merge Request is assigned to one or more reviewers, typically senior developers or technical leads. During the review, they examine the code for correctness, readability, maintainability, adherence to coding standards, performance considerations, and security best practices. They also verify that the implementation aligns with business requirements and architectural guidelines.

If reviewers identify any issues, they provide comments directly within the Merge Request. The developer addresses the feedback, updates the code, and pushes the revised changes. The CI/CD pipeline executes again automatically to validate the updated implementation. This review cycle continues until all concerns are resolved.

Once all required reviewers approve the Merge Request and all pipeline stages pass successfully, the code is merged into the target branch. Protected branch policies prevent direct commits to important branches such as `main` and `develop`, ensuring that every code change undergoes the same validation and approval process.

This structured workflow has significantly improved collaboration within the team, reduced production defects, increased code consistency, and ensured that every deployment is based on thoroughly reviewed and tested code.

---

## 11. Difference between Git Merge and Git Rebase? When do you use each?

### Answer

Both Git Merge and Git Rebase are used to integrate changes from one branch into another, but they achieve this in different ways and serve different purposes.

**Git Merge** combines the histories of two branches by creating a new merge commit. The complete development history is preserved, making it easy to understand when different branches were integrated. Since Merge does not rewrite commit history, it is considered safer for shared branches that multiple developers are using. In our project, Merge is primarily used when integrating feature branches into the `develop` branch through Merge Requests because it maintains a clear history of collaboration.

**Git Rebase**, on the other hand, rewrites commit history by moving commits from one branch onto the latest commit of another branch. Instead of creating a merge commit, Rebase creates a linear project history that is easier to read. Before creating a Merge Request, developers often rebase their feature branch onto the latest `develop` branch to incorporate recent changes and reduce merge conflicts. Since Rebase modifies commit history, it should only be performed on local or private branches that are not shared with other developers.

In my project, I typically use Rebase during active development to keep my feature branch updated with the latest code from `develop`. Once the feature is complete, I raise a Merge Request, where GitLab performs the final merge after successful review and pipeline validation. This approach combines the benefits of a clean development history while preserving collaboration history in the shared repository.

---

## 12. What is Git?

### Answer

Git is a distributed version control system that helps developers manage source code efficiently while enabling multiple team members to work on the same project simultaneously. Unlike traditional version control systems that rely on a centralized server, Git allows every developer to have a complete copy of the repository, including its full commit history. This distributed architecture enables developers to work offline, create branches independently, and synchronize their changes whenever required.

In my current project, Git is an essential part of our DevOps workflow. Every application, infrastructure configuration, Kubernetes manifest, Terraform module, and CI/CD pipeline definition is maintained in Git repositories. Developers create feature branches for new development, commit changes with meaningful messages, and raise Merge Requests for review. GitLab CI/CD automatically builds, tests, and validates the application whenever new commits are pushed, ensuring that every code change follows the same quality assurance process.

Git also provides complete traceability. Every commit records who made the change, when it was made, and why it was introduced. If an issue is discovered in Production, we can quickly identify the responsible commit, compare changes between releases, or revert problematic commits if necessary. This significantly improves troubleshooting and accountability.

Another major advantage of Git is its powerful branching and merging capabilities. Multiple developers can work on different features simultaneously without affecting each other's work. Once development is complete and the code has passed reviews and automated testing, the changes are merged into the main development branch. This enables parallel development while maintaining code stability and reducing integration conflicts.

Overall, Git serves as the foundation of our software development lifecycle by providing version control, collaboration, change tracking, release management, and seamless integration with automated CI/CD pipelines.

---

## 13. Difference between Declarative and Scripted Pipelines in Jenkins?

### Answer

Jenkins supports two primary pipeline syntaxes: **Declarative Pipeline** and **Scripted Pipeline**. Both achieve the same objective of automating CI/CD workflows, but they differ in syntax, flexibility, and complexity.

A **Declarative Pipeline** follows a structured and predefined syntax. It is easier to read, maintain, and understand because the pipeline stages, environment variables, agents, post-build actions, and conditions are organized in a standardized format. Since the syntax is more restrictive, it reduces the chances of programming errors and improves consistency across projects. In my experience, Declarative Pipelines are ideal for most enterprise CI/CD workflows because they are easier for teams to maintain and onboard new engineers.

A **Scripted Pipeline** is written using the full Groovy programming language and provides much greater flexibility. It allows developers to implement complex logic, loops, conditional execution, exception handling, dynamic stage generation, and reusable functions. However, because it behaves like a programming language, Scripted Pipelines are generally more difficult to understand, debug, and maintain. Small syntax mistakes can also make troubleshooting more challenging.

In my projects, we primarily use **Declarative Pipelines** because our CI/CD process follows a predictable sequence of stages such as source checkout, build, unit testing, SonarQube analysis, security scanning, Docker image creation, image push to Amazon ECR, Kubernetes deployment, and post-deployment verification. Declarative syntax makes these stages easy to visualize and maintain. However, when implementing highly customized workflows, dynamic deployments, or advanced automation logic, I have used Scripted Pipeline features within Declarative Pipelines through Groovy scripting.

From an interview perspective, I usually explain that Declarative Pipelines are preferred for standard enterprise CI/CD implementations because of their readability and maintainability, while Scripted Pipelines are chosen only when advanced programming logic or dynamic behavior is required.


# Terraform

---

## 1. Why is Terraform used?

### Answer

In my current project, Terraform is our primary **Infrastructure as Code (IaC)** tool used to provision, configure, and manage AWS infrastructure in a consistent, repeatable, and automated manner. Instead of manually creating resources through the AWS Management Console, we define the entire infrastructure using Terraform code. This includes resources such as VPCs, Subnets, Internet Gateways, NAT Gateways, Route Tables, Security Groups, EC2 instances, IAM Roles, Application Load Balancers, Auto Scaling Groups, Amazon EKS clusters, Amazon RDS databases, and S3 buckets.

Before Terraform was introduced, infrastructure provisioning was largely manual. Engineers had to create resources one by one through the AWS Console, which was time-consuming and often resulted in inconsistencies between Development, UAT, and Production environments. Manual provisioning also increased the chances of configuration errors, missing security rules, and undocumented infrastructure changes.

Terraform solved these challenges by allowing us to define infrastructure declaratively using HCL (HashiCorp Configuration Language). Every infrastructure change is stored in GitLab, reviewed through Merge Requests, and deployed through the CI/CD pipeline. This provides version control, peer review, auditability, and consistency across environments. If a new environment needs to be created, Terraform can provision the complete infrastructure within minutes using the same codebase, ensuring that every environment is identical.

Another significant advantage is idempotency. Terraform compares the desired state defined in the code with the existing infrastructure and modifies only the resources that require changes. This minimizes unnecessary updates and reduces deployment risks. Terraform also supports modular design, allowing us to reuse infrastructure components across multiple projects, which improves maintainability and reduces code duplication.

Overall, Terraform has significantly improved deployment consistency, reduced manual effort, accelerated environment provisioning, and enabled our infrastructure to be managed using the same DevOps practices as application code.

---

## 2. Advantages over manual infrastructure provisioning?

### Answer

Terraform provides several advantages over manual infrastructure provisioning, especially in large-scale cloud environments where consistency, automation, and reliability are essential. In my experience, one of the biggest benefits is **consistency**. When infrastructure is created manually through the AWS Console, different engineers may configure resources differently, leading to configuration drift between environments. Terraform eliminates this problem because every environment is created using the same code.

Another major advantage is **automation**. Previously, provisioning a complete environment could take several hours or even days because engineers had to manually create networking components, IAM roles, compute instances, databases, and security configurations. With Terraform, the same infrastructure can be provisioned automatically within minutes using a single pipeline execution. This significantly reduces deployment time and improves operational efficiency.

Terraform also provides **version control**. Since all infrastructure code is stored in GitLab, every change is tracked, reviewed, and approved before being applied. We always know who modified the infrastructure, when the change was made, and why it was introduced. If required, we can review previous versions or revert changes using Git history.

One of the most valuable features is **state management**. Terraform maintains a state file that records the current infrastructure. During every execution, Terraform compares the desired configuration with the existing infrastructure and performs only the necessary modifications. This prevents unnecessary resource recreation and minimizes downtime during infrastructure updates.

Terraform also improves disaster recovery. If an environment is accidentally deleted or a new environment is required, we do not need to recreate resources manually. We simply execute the Terraform code, and the complete infrastructure is recreated consistently. This capability has greatly simplified environment provisioning for development, testing, and production.

Finally, Terraform integrates seamlessly with GitLab CI/CD, allowing infrastructure deployments to follow the same automated review and approval process as application deployments. This reduces manual intervention, improves governance, and ensures that infrastructure changes are implemented safely and consistently.

---

## 3. Experience with Terraform modules?

### Answer

Yes. In my current project, we extensively use Terraform Modules to improve code reusability, maintainability, and standardization. Instead of writing the same infrastructure code repeatedly for every environment or application, we created reusable modules that encapsulate common infrastructure components. These modules are then invoked multiple times with different input variables depending on the environment or application requirements.

For example, we have separate modules for VPC creation, Security Groups, IAM Roles, EC2 instances, Amazon EKS node groups, Application Load Balancers, Auto Scaling Groups, Amazon RDS databases, and Amazon S3 buckets. Each module contains all the required resource definitions, while environment-specific values such as CIDR ranges, instance types, subnet IDs, security group rules, and tags are passed through variables.

This modular approach significantly reduced code duplication and made our infrastructure easier to maintain. If a security enhancement or configuration change is required, we update the module once, and the change can be applied consistently across all environments after proper testing. This also improves standardization because every team provisions infrastructure using the same approved modules instead of writing custom Terraform code.

Modules also simplified onboarding new team members. Instead of understanding hundreds of Terraform resource definitions, engineers only needed to understand how to consume existing modules by providing the required variables. This reduced development effort and improved deployment consistency across multiple AWS accounts and environments.

In addition, our modules are version-controlled through GitLab repositories. Before upgrading a module version, we validate the changes in lower environments to ensure there are no unexpected impacts. Using reusable Terraform modules has significantly improved scalability, maintainability, and governance of our Infrastructure as Code implementation.

---



---

## 4. How do you manage Terraform state files?

### Answer

Managing the Terraform state file is one of the most critical aspects of working with Terraform because the state file acts as the source of truth for all infrastructure managed by Terraform. It maintains the mapping between the infrastructure defined in the Terraform configuration and the actual resources running in AWS. Without a properly managed state file, Terraform cannot determine which resources need to be created, updated, or deleted, increasing the risk of infrastructure inconsistencies.

In my current project, we never store the Terraform state file (`terraform.tfstate`) locally because multiple DevOps engineers work on the same infrastructure. Instead, we use a **remote backend** with an **Amazon S3 bucket** to store the state file centrally. This allows all team members and GitLab CI/CD pipelines to work with the same state, ensuring consistency across deployments. Since the state file contains sensitive information such as resource IDs, ARNs, IP addresses, and sometimes metadata about infrastructure, the S3 bucket is configured with server-side encryption using AWS KMS, versioning enabled, and restricted IAM permissions so that only authorized users and CI/CD pipelines can access it.

To prevent multiple engineers from modifying the infrastructure simultaneously, we use **Amazon DynamoDB** for state locking. Whenever a Terraform operation such as `terraform apply` starts, Terraform automatically acquires a lock in the DynamoDB table. This prevents another user or pipeline from executing Terraform against the same state file until the first operation completes. This mechanism eliminates race conditions and protects the infrastructure from corruption caused by concurrent updates.

We also separate infrastructure for different environments using **Terraform Workspaces** or separate backend configurations, depending on the project. Development, UAT, and Production environments maintain independent state files, ensuring that changes made to one environment cannot accidentally impact another. This isolation improves safety and simplifies environment-specific deployments.

As part of our GitLab CI/CD process, every infrastructure change follows a controlled workflow. Developers first execute `terraform fmt` and `terraform validate` to verify formatting and syntax. The pipeline then runs `terraform plan`, allowing reviewers to see exactly which infrastructure changes will occur. Only after the Merge Request is approved does the pipeline execute `terraform apply`. This review process minimizes the risk of unintended infrastructure modifications.

Another important practice is enabling **S3 bucket versioning**. If a state file is accidentally overwritten or corrupted, previous versions can be restored quickly without rebuilding the infrastructure. We also perform regular backups and restrict direct manual editing of the state file because modifying it outside Terraform can introduce inconsistencies.

Overall, using a remote S3 backend, DynamoDB state locking, encrypted storage, versioning, isolated environments, and CI/CD-based deployments has enabled us to manage Terraform state securely and reliably while supporting multiple engineers working on the same infrastructure.

---

## 5. Challenges faced in Terraform and how you resolved them?

### Answer

During my experience with Terraform, I have encountered several real-world challenges while managing AWS infrastructure. One of the most common issues was **Terraform drift**, where infrastructure was manually modified through the AWS Management Console instead of Terraform. For example, a support engineer temporarily opened an additional Security Group rule to troubleshoot an application issue. Since this change was not reflected in the Terraform code, the next `terraform plan` detected it as drift and attempted to revert the manual modification.

To resolve this, we first verified whether the manual change was intended to become permanent. If it was a valid infrastructure change, we updated the Terraform configuration accordingly and applied the new configuration so that the code remained the single source of truth. If the manual modification was temporary or unauthorized, Terraform safely restored the infrastructure to its expected state. We also educated teams to avoid manual production changes and introduced stricter IAM permissions so that infrastructure modifications were performed only through Terraform.

Another challenge involved **state lock conflicts**. Occasionally, a GitLab pipeline would be interrupted due to network issues or manual cancellation while Terraform was executing. Since Terraform had already acquired the DynamoDB lock, subsequent pipeline executions failed with a "State Locked" error. Before removing the lock, we always verified that no Terraform process was still running. Once confirmed, we safely released the stale lock using `terraform force-unlock` and reran the pipeline. This prevented accidental corruption of the shared state file.

I also encountered dependency-related challenges when provisioning complex AWS resources. For example, an Application Load Balancer depended on Security Groups, Subnets, Target Groups, and VPC resources. During one deployment, Terraform attempted to create resources before their dependencies were fully available, causing intermittent failures. To resolve this, we used explicit `depends_on` relationships where necessary and designed our Terraform modules to expose required outputs so that dependent resources were created in the correct order. This significantly improved deployment reliability.

Another challenge involved managing infrastructure across multiple environments. Initially, environment-specific values such as CIDR blocks, instance sizes, and subnet IDs were hardcoded, making maintenance difficult. We refactored the code to use reusable Terraform modules and environment-specific variable files. This reduced duplication, simplified deployments, and ensured that Development, UAT, and Production environments followed the same architecture while still allowing environment-specific customization.

We also experienced issues when team members were using different Terraform versions. Differences in provider versions occasionally caused unexpected plan outputs or compatibility issues. To solve this, we standardized Terraform and provider versions using version constraints in the configuration and ensured that all GitLab runners used the same Terraform version. This eliminated inconsistencies between local development environments and CI/CD pipelines.

From these experiences, I learned that successful Terraform implementation is not only about writing Infrastructure as Code but also about following operational best practices such as centralized state management, version control, module reuse, peer reviews, automated CI/CD deployments, state locking, and minimizing manual infrastructure changes. These practices have made our infrastructure deployments more reliable, repeatable, and easier to maintain.

---


# Docker

---

## 1. What is Docker and why is it used?

### Answer

Docker is an open-source containerization platform that enables developers to package an application along with all its dependencies, libraries, runtime, and configuration files into a lightweight, portable container. The main advantage of Docker is that the application behaves consistently across different environments, whether it is running on a developer's laptop, a testing server, or a production Kubernetes cluster.

In my current project, we use Docker extensively as part of our CI/CD pipeline. Whenever developers commit code to GitLab, the pipeline automatically builds the application, creates a Docker image, scans it for vulnerabilities, pushes it to Amazon Elastic Container Registry (ECR), and deploys it to Amazon EKS. This ensures that the exact same Docker image tested in the Development environment is promoted to UAT and eventually Production, eliminating environment-specific issues.

Before adopting Docker, applications were deployed directly on virtual machines. Different servers often had different versions of Java, Node.js, Python, or operating system libraries, resulting in compatibility issues and deployment failures. Docker solved this problem by packaging the application together with its runtime environment. Since the container includes everything the application needs to run, it behaves identically across all environments.

Another major advantage is resource efficiency. Unlike virtual machines, Docker containers share the host operating system kernel, making them significantly lighter and faster to start. A single server can run multiple isolated containers with lower CPU and memory overhead. This enables better resource utilization and faster application scaling, especially in Kubernetes environments.

Docker also simplifies deployments and rollback procedures. Every image is versioned using tags, allowing us to deploy a specific application version whenever required. If a deployment introduces an issue, Kubernetes can quickly roll back to the previous stable Docker image without rebuilding the application. This has significantly improved release reliability and reduced deployment risks in our production environment.

Overall, Docker has become a fundamental component of our DevOps workflow by improving application portability, deployment consistency, scalability, resource utilization, and integration with Kubernetes and CI/CD pipelines.

---

## 2. Difference between ENTRYPOINT and CMD?

### Answer

Both **ENTRYPOINT** and **CMD** are Dockerfile instructions that define what happens when a container starts, but they serve different purposes and are often used together.

The **ENTRYPOINT** instruction specifies the main executable that should always run when the container starts. It defines the primary purpose of the container and cannot be easily overridden unless explicitly specified using the `--entrypoint` option during container execution. In production environments, ENTRYPOINT is commonly used to start the application itself, ensuring that the container consistently performs its intended function.

The **CMD** instruction, on the other hand, provides default arguments for the ENTRYPOINT command or specifies a default command if ENTRYPOINT is not defined. Unlike ENTRYPOINT, CMD can easily be overridden when starting the container by providing a different command. This makes CMD useful for supplying configurable runtime parameters while keeping the main application unchanged.

In my projects, we usually combine both instructions. For example, the ENTRYPOINT starts the Java application, while CMD supplies the default JVM options or application parameters. This provides flexibility because operations teams can override only the runtime arguments without modifying the Docker image itself.

A practical example would be a Spring Boot application. The ENTRYPOINT launches the Java runtime and application JAR, while CMD specifies default JVM memory settings. If we need different memory allocation for Production compared to Development, we can override the CMD values without rebuilding the Docker image.

Using ENTRYPOINT and CMD correctly makes Docker images more reusable, configurable, and easier to manage across different deployment environments.

---

## 3. Difference between Docker images and containers?

### Answer

A Docker **Image** is a read-only template that contains everything required to run an application, including the operating system libraries, runtime, application code, dependencies, environment configuration, and startup instructions. Images are created from Dockerfiles and stored in container registries such as Amazon Elastic Container Registry (ECR) or Docker Hub. Once an image is built, it remains unchanged unless a new version is created.

A Docker **Container** is a running instance of a Docker image. When a container starts, Docker creates a writable layer on top of the image where temporary files, logs, and runtime changes are stored. Multiple containers can be created from the same image, each running independently with its own processes, networking, and filesystem.

In our project, every successful GitLab pipeline builds a Docker image and pushes it to Amazon ECR with a unique version tag based on the Git commit ID. Kubernetes then pulls that image from ECR and creates multiple container instances depending on the required number of replicas. For example, a Deployment configured with three replicas creates three separate containers from the same Docker image. Although all three containers originate from the same image, each container operates independently and can be restarted or replaced without affecting the others.

One important difference is persistence. Docker images are immutable and serve as reusable templates, whereas containers are temporary runtime instances. If a container is deleted, any changes made inside the container are lost unless external persistent storage such as Kubernetes Persistent Volumes or Amazon EFS is used.

Understanding this distinction is important because CI/CD pipelines primarily produce Docker images, while Kubernetes manages the lifecycle of Docker containers during application deployment and scaling.

---

## 4. What are multi-stage builds?

### Answer

Multi-stage builds are a Docker feature that allows multiple build stages within a single Dockerfile. The primary objective is to create smaller, more secure, and production-ready Docker images by separating the build environment from the runtime environment.

In traditional Docker builds, all build tools, compilers, package managers, source code, and temporary files remain inside the final Docker image. This increases the image size, introduces unnecessary security vulnerabilities, and slows down image downloads during deployments. Multi-stage builds solve this problem by performing the application compilation in one stage and copying only the required runtime artifacts into the final production image.

In my current project, our Java Spring Boot applications are built using Maven. The first stage of the Dockerfile uses a Maven image to download dependencies and compile the application. After the build completes, only the generated JAR file is copied into a lightweight OpenJDK runtime image. Since Maven, source code, build caches, and temporary files are excluded from the final image, the production image becomes significantly smaller and more secure.

This approach provides several advantages. Smaller Docker images are transferred faster between GitLab runners, Amazon ECR, and Kubernetes nodes, reducing deployment time. Fewer installed packages also reduce the attack surface because unnecessary build tools are not included in production containers. Additionally, smaller images consume less storage and improve Kubernetes startup times.

Multi-stage builds have become one of our standard Docker best practices because they improve performance, reduce security risks, and produce clean production images suitable for enterprise deployments.

---


---

## 5. How do you reduce Docker image size and why?

### Answer

Reducing Docker image size is an important best practice because smaller images are faster to build, transfer, store, and deploy. In our production environment, every successful GitLab CI/CD pipeline builds a Docker image, pushes it to Amazon Elastic Container Registry (ECR), and Kubernetes pulls the image before creating Pods. If the image size is unnecessarily large, deployments become slower, consume more network bandwidth, occupy additional storage in the container registry, and increase application startup time. Therefore, image optimization is a regular part of our Docker development process.

The first optimization technique we use is **multi-stage builds**. During the build stage, all development tools such as Maven, Gradle, Node.js, or build dependencies are available to compile the application. Once the build is complete, only the final executable artifact, such as a JAR file or compiled application, is copied into a lightweight runtime image. This removes unnecessary source code, build tools, caches, and temporary files from the final image, significantly reducing its size.

Another important practice is selecting **lightweight base images**. Instead of using large operating system images, we prefer minimal runtime images such as Alpine Linux or slim variants whenever they are compatible with the application. These images contain only the essential packages required to run the application, reducing both image size and the attack surface.

We also optimize the Dockerfile by combining related commands into fewer layers. Every instruction in a Dockerfile creates a new layer, so minimizing unnecessary layers helps reduce the overall image size. Temporary files, package manager caches, and unnecessary installation artifacts are removed within the same layer to prevent them from remaining in the final image.

Another optimization involves using a `.dockerignore` file. Similar to `.gitignore`, this file prevents unnecessary files such as Git repositories, local IDE configurations, documentation, logs, temporary files, and test reports from being copied into the Docker build context. Excluding these files reduces both build time and image size.

Finally, we regularly scan our Docker images using vulnerability scanning tools integrated into the CI/CD pipeline. During this process, we also identify unnecessary packages and outdated libraries that can be removed or upgraded. Smaller images not only improve deployment speed but also reduce the number of installed packages, thereby lowering the potential attack surface.

By following these optimization techniques, we have reduced image sizes significantly, resulting in faster Kubernetes deployments, lower storage costs, quicker image downloads, and improved overall application performance.

---

## 6. How do you optimize Docker images for performance and security?

### Answer

Optimizing Docker images involves improving both runtime performance and container security because production containers should be efficient, lightweight, and resistant to security vulnerabilities. In my current project, Docker image optimization is integrated into our DevOps pipeline and follows multiple best practices before an image is deployed to Amazon EKS.

From a performance perspective, we first use **multi-stage Docker builds** so that only the application runtime artifacts are included in the final image. Build tools such as Maven, Gradle, source code, and temporary files remain in the build stage and are excluded from the production image. This significantly reduces image size, allowing Kubernetes nodes to download images faster and start Pods more quickly.

We also choose lightweight base images wherever possible. Smaller runtime images consume fewer system resources and reduce startup times. Additionally, we carefully structure the Dockerfile to maximize layer caching. Instructions that change infrequently, such as dependency installation, are placed before frequently changing application source code. This enables Docker to reuse cached layers during subsequent builds, reducing pipeline execution time.

From a security perspective, one of our key practices is avoiding running containers as the root user. Instead, we create a dedicated non-root user inside the Docker image and configure the application to run with minimal privileges. This significantly reduces the impact of potential container compromises.

We also ensure that only required packages are installed inside the image. Unnecessary utilities, editors, debugging tools, and package managers are excluded from the final runtime image. Fewer installed packages mean fewer potential vulnerabilities and a smaller attack surface.

Every Docker image is scanned automatically during the GitLab CI/CD pipeline using container vulnerability scanning tools. The scan identifies outdated operating system packages, vulnerable libraries, and known CVEs. If critical vulnerabilities are detected, the pipeline fails, preventing insecure images from reaching Production.

Sensitive information such as database passwords, API keys, or AWS credentials is never embedded inside Docker images. Instead, Kubernetes Secrets, AWS Secrets Manager, or environment variables are used to inject configuration securely at runtime. This ensures that images remain generic and reusable while protecting confidential information.

Finally, we regularly update base images to include the latest security patches and operating system updates. Even if the application code has not changed, rebuilding Docker images periodically ensures that newly discovered vulnerabilities are addressed before deployment.

By combining lightweight images, efficient layer caching, non-root execution, vulnerability scanning, secret management, and regular updates, we create Docker images that are both performant and secure for enterprise production environments.

---

## 7. Explain the Dockerfile creation process.

### Answer

A Dockerfile is a text file containing a sequence of instructions that Docker follows to build a container image. In my current project, every microservice has its own Dockerfile, which is maintained alongside the application source code in GitLab. During the CI/CD pipeline, GitLab automatically reads the Dockerfile, builds the image, scans it for vulnerabilities, and pushes it to Amazon Elastic Container Registry (ECR) before deployment to Amazon EKS.

The Dockerfile creation process begins by selecting an appropriate **base image**. The choice depends on the application's technology stack. For example, Java applications use OpenJDK runtime images, while Node.js applications use official Node runtime images. Choosing a minimal and secure base image helps improve performance and reduce vulnerabilities.

The next step is configuring the application environment. This includes defining the working directory, copying dependency files, installing required packages, and downloading application dependencies. To improve Docker layer caching, dependency installation is performed before copying the complete application source code whenever possible. This allows Docker to reuse cached dependency layers if only the application code changes.

After dependencies are installed, the application source code is copied into the image, and the application is compiled if necessary. For Java applications, we commonly use multi-stage builds where Maven compiles the project in the first stage, and only the generated JAR file is copied into the final runtime image.

The Dockerfile also specifies runtime configuration such as environment variables, exposed ports, health checks where appropriate, and the command used to start the application. We generally use ENTRYPOINT to define the main application executable and CMD to provide configurable runtime parameters.

Before finalizing the Dockerfile, we review it against security best practices. We avoid running containers as the root user, remove unnecessary packages, clean temporary files, minimize image layers, and ensure that sensitive information is never hardcoded inside the image.

Once the Dockerfile is committed to GitLab, the CI/CD pipeline automatically builds the Docker image. After successful vulnerability scanning, the image is tagged using the application version or Git commit ID and pushed to Amazon ECR. Kubernetes then pulls the same immutable image for deployment across Development, UAT, and Production environments.

By following this standardized Dockerfile creation process, we ensure that every application is packaged consistently, securely, and efficiently, making deployments reliable and repeatable across all environments.

---


# Kubernetes (K8s)

---

## 1. What is Kubernetes and why is it used?

### Answer

Kubernetes, commonly referred to as K8s, is an open-source container orchestration platform used to automate the deployment, scaling, management, and monitoring of containerized applications. While Docker is responsible for creating and packaging applications into containers, Kubernetes manages those containers in production environments. It ensures that applications remain highly available, scalable, and self-healing without requiring manual intervention.

In my current project, we use **Amazon Elastic Kubernetes Service (EKS)** to host our microservices. Every successful GitLab CI/CD pipeline builds a Docker image, pushes it to Amazon Elastic Container Registry (ECR), and deploys the latest version to the EKS cluster. Kubernetes manages the complete lifecycle of these containers, including scheduling Pods on worker nodes, monitoring their health, restarting failed containers, scaling applications based on workload, and performing rolling deployments with minimal downtime.

One of the primary reasons we use Kubernetes is its **self-healing capability**. If a Pod crashes due to an application failure or node issue, Kubernetes automatically creates a new Pod to replace it. This happens without any manual intervention, ensuring that the desired number of application instances is always maintained. This significantly improves application availability and reduces operational effort.

Another important feature is **automatic scaling**. During periods of high user traffic, Kubernetes can increase the number of running Pods using the Horizontal Pod Autoscaler (HPA). When traffic decreases, it automatically reduces the number of Pods to optimize resource utilization. Combined with the Cluster Autoscaler, Kubernetes can also add or remove worker nodes based on resource requirements, making the platform highly scalable.

Kubernetes also simplifies application updates. Instead of shutting down the application during deployment, it performs rolling updates by gradually replacing old Pods with new ones while continuously monitoring health checks. If the new version fails, Kubernetes supports automatic rollback to the previous stable version, minimizing downtime and reducing deployment risks.

Overall, Kubernetes has become a critical component of our DevOps architecture because it provides container orchestration, high availability, automatic scaling, self-healing, service discovery, load balancing, and seamless integration with CI/CD pipelines, enabling us to manage production workloads efficiently.

---

## 2. Explain Kubernetes architecture.

### Answer

Kubernetes follows a **master-worker architecture**, where the Control Plane manages the cluster, and Worker Nodes run the actual application workloads. Understanding this architecture is important because every Kubernetes operation involves interaction between these components.

The **Control Plane** is responsible for managing the entire Kubernetes cluster. It contains several core components. The **API Server** acts as the central entry point for all cluster operations. Whenever we execute commands using `kubectl` or when GitLab deploys an application, the request is sent to the API Server, which validates and processes it.

The **etcd** database stores the complete state of the Kubernetes cluster, including information about Pods, Deployments, Services, ConfigMaps, Secrets, Nodes, and other Kubernetes resources. Since etcd contains the cluster configuration, its availability and backup are critical for cluster recovery.

Another important component is the **Scheduler**, which determines the most suitable worker node for every newly created Pod. It considers factors such as CPU availability, memory utilization, node affinity, taints, tolerations, and resource requests before assigning a Pod to a node.

The **Controller Manager** continuously monitors the desired state of the cluster and compares it with the actual state. If a Pod crashes or a node becomes unavailable, the Controller Manager automatically creates replacement Pods to restore the desired number of replicas. This is one of the reasons Kubernetes is considered self-healing.

The **Worker Nodes** execute the application workloads. Every worker node contains the **Kubelet**, which communicates with the Control Plane and ensures that containers are running as instructed. The **Container Runtime**, such as containerd, is responsible for pulling Docker images from Amazon ECR and running the containers. **Kube Proxy** manages networking and load balancing between Pods by maintaining network rules for Services.

In our Amazon EKS environment, AWS manages the Control Plane, while we manage the worker nodes using managed node groups. Applications are deployed through Kubernetes Deployments, and traffic is routed through Kubernetes Services and AWS Application Load Balancers. Prometheus and Grafana continuously monitor the cluster, while Cluster Autoscaler automatically adjusts node capacity based on workload.

This architecture enables Kubernetes to provide scalability, high availability, fault tolerance, and automated container management, making it suitable for enterprise production environments.

---

## 3. Difference between ConfigMap and Secret?

### Answer

Both ConfigMaps and Secrets are Kubernetes resources used to externalize application configuration, but they are designed for different types of data. Understanding the distinction is important because it directly affects application security and configuration management.

A **ConfigMap** is used to store non-sensitive configuration data such as application properties, environment variables, feature flags, URLs, log levels, timeout values, or configuration files. By storing configuration outside the application image, the same Docker image can be deployed across Development, UAT, and Production while using different configuration values for each environment. This improves flexibility and reduces the need to rebuild Docker images whenever configuration changes.

A **Secret**, on the other hand, is specifically designed to store sensitive information such as database passwords, API keys, authentication tokens, SSL certificates, or cloud credentials. Although Kubernetes Secrets are encoded using Base64 by default, in production environments we integrate them with AWS Secrets Manager and enable encryption at rest using AWS KMS to provide stronger security. Access to Secrets is also restricted using Kubernetes RBAC policies so that only authorized Pods can retrieve them.

In my project, ConfigMaps are used to store configuration such as application endpoints, logging configurations, JVM options, and environment-specific settings. Secrets are used for database credentials, third-party API tokens, OAuth client secrets, and SSL certificates. During deployment, Kubernetes injects these values into the application as environment variables or mounted files, allowing the application to retrieve configuration securely at runtime.

Another advantage of separating configuration from application code is operational flexibility. If a configuration value changes, we can update the ConfigMap or Secret and restart the affected Pods without rebuilding or modifying the Docker image. This simplifies configuration management across multiple environments.

From a security perspective, we follow the principle that **sensitive information should never be stored in ConfigMaps or hardcoded inside Docker images**. Instead, all confidential information is stored in Secrets or external secret management systems, ensuring that application credentials remain protected throughout the deployment lifecycle.

---


---

## 4. Explain Kubernetes configuration changes/deployments you handled.

### Answer

In my current project, I am responsible for deploying and managing multiple microservices running on Amazon EKS. Most configuration changes are performed through Kubernetes manifests or Helm charts and are deployed using our GitLab CI/CD pipeline. Since all Kubernetes configurations are stored in Git repositories, every change goes through code review, approval, and automated deployment, ensuring consistency across Development, UAT, and Production environments.

One of the common activities I handle is updating **Deployments** whenever a new application version is released. After the GitLab pipeline builds the Docker image and pushes it to Amazon ECR, the Kubernetes Deployment manifest is updated with the new image tag. Kubernetes performs a rolling update, gradually replacing old Pods with new ones while continuously monitoring readiness and liveness probes. This approach ensures that users experience minimal or no downtime during deployments.

I also frequently manage **ConfigMaps** and **Secrets**. For example, when application properties such as API endpoints, logging levels, or feature flags need to change, I update the ConfigMap rather than rebuilding the Docker image. Similarly, when database passwords or API credentials are rotated, I update the Kubernetes Secret or AWS Secrets Manager integration. After these changes, the affected Pods are restarted so they can consume the updated configuration.

Another area I regularly work on is resource optimization. Based on Prometheus and Grafana monitoring data, I update CPU and memory requests and limits to ensure applications have sufficient resources without overprovisioning the cluster. I have also configured Horizontal Pod Autoscaler (HPA) for several services to automatically increase or decrease the number of Pods based on CPU utilization and application traffic.

Health probe configuration is another important responsibility. During one deployment, users experienced intermittent request failures because traffic was reaching the application before it had fully initialized. I resolved this by configuring appropriate readiness probes and startup probes so Kubernetes would route traffic only after the application was completely ready to serve requests. This significantly improved deployment stability.

I have also managed Kubernetes Ingress resources integrated with the AWS Application Load Balancer. When new APIs or services are introduced, I update Ingress rules, SSL certificates, and routing configurations to ensure secure HTTPS communication. Throughout all configuration changes, we validate updates in Development and UAT before promoting them to Production, minimizing deployment risks.

Overall, my Kubernetes responsibilities include application deployments, configuration management, scaling adjustments, resource optimization, health check tuning, Ingress updates, and production troubleshooting while following GitOps and CI/CD best practices.

---

## 5. How do you troubleshoot Pod issues?

### Answer

When a Kubernetes Pod encounters an issue, I follow a systematic troubleshooting approach rather than making assumptions. My objective is first to identify whether the problem is related to the application, Kubernetes configuration, networking, storage, or the underlying infrastructure. A structured approach helps minimize downtime and ensures the root cause is identified quickly.

The first step is to check the Pod status using Kubernetes. States such as **Pending**, **CrashLoopBackOff**, **ImagePullBackOff**, **ErrImagePull**, **OOMKilled**, or **ContainerCreating** provide an initial indication of the problem. I then examine the Pod events to identify scheduling failures, image pull issues, insufficient resources, or probe failures.

If the Pod is running but the application is not functioning correctly, I review the container logs. The logs often reveal application startup failures, missing environment variables, configuration issues, database connectivity problems, or runtime exceptions. If the application terminates before logs are generated, I inspect the previous container logs to understand why the container exited unexpectedly.

For Pods stuck in the **Pending** state, I verify whether sufficient CPU and memory are available on the worker nodes. I also check node taints, tolerations, node selectors, resource quotas, and Persistent Volume availability. In some cases, the Cluster Autoscaler may need to provision additional worker nodes before the Pod can be scheduled.

If the Pod cannot pull its Docker image, I verify that the image exists in Amazon ECR, confirm the image tag is correct, and ensure the worker nodes have the required IAM permissions to access the registry. I also check network connectivity between the EKS cluster and Amazon ECR.

Networking issues require validating Kubernetes Services, Endpoints, DNS resolution, Ingress resources, and Network Policies. If an application cannot communicate with another service, I verify that the Service selector matches the Pod labels and confirm that the endpoints have been created correctly.

Resource-related issues are another common cause of Pod failures. If the Pod is repeatedly being terminated due to insufficient memory, Kubernetes marks it as **OOMKilled**. In such cases, I review Prometheus and Grafana metrics, adjust resource requests and limits, and work with the development team to optimize application memory consumption if necessary.

If the issue is not immediately apparent, I investigate the worker node itself by reviewing kubelet logs, node conditions, disk utilization, CPU usage, and system events. Sometimes infrastructure issues such as node failures, disk pressure, or network problems can indirectly affect Pod health.

Throughout the troubleshooting process, I rely on Kubernetes Events, Prometheus, Grafana, CloudWatch logs, and centralized ELK logging to correlate application behavior with infrastructure events. This structured methodology enables me to diagnose and resolve Pod issues efficiently while minimizing production downtime.

---

## 6. Difference between Deployment, StatefulSet, and DaemonSet?

### Answer

Deployment, StatefulSet, and DaemonSet are Kubernetes workload controllers, but they are designed for different types of applications and operational requirements. Choosing the appropriate controller depends on whether the application is stateless, stateful, or infrastructure-related.

A **Deployment** is used for **stateless applications** where individual Pods are interchangeable. Examples include web applications, REST APIs, frontend services, and microservices. Deployments support rolling updates, automatic rollbacks, scaling, and self-healing. In my project, almost all Spring Boot microservices are deployed using Deployments because each Pod is identical and any Pod can handle incoming requests without maintaining user-specific state.

A **StatefulSet** is designed for **stateful applications** that require stable network identities, persistent storage, and predictable Pod naming. Unlike Deployments, StatefulSets create Pods in a specific order and maintain the same identity even after restarts. They are commonly used for databases such as MySQL, PostgreSQL, MongoDB, Cassandra, Kafka, or Elasticsearch. Each Pod receives its own Persistent Volume, ensuring that application data is preserved even if the Pod is recreated. Although our production databases are managed using Amazon RDS, I have worked with StatefulSets while deploying stateful applications in Kubernetes test environments.

A **DaemonSet** ensures that exactly one Pod runs on every worker node in the cluster. Whenever a new node joins the cluster, Kubernetes automatically schedules a DaemonSet Pod on that node. DaemonSets are typically used for infrastructure components rather than business applications. Examples include Fluentd or Fluent Bit for log collection, Prometheus Node Exporter for infrastructure monitoring, security agents, and networking plugins. In our EKS cluster, Node Exporter and Fluent Bit are deployed as DaemonSets so that every worker node continuously exports system metrics and forwards logs to centralized logging systems.

In summary, I use **Deployments** for stateless business applications, **StatefulSets** for applications requiring persistent identity and storage, and **DaemonSets** for cluster-wide infrastructure services that must run on every node.

---

## 7. How do you manage scaling and high availability?

### Answer

Ensuring scalability and high availability is one of the primary reasons we use Kubernetes in production. In my current project, we achieve this through a combination of Kubernetes features, AWS infrastructure, and continuous monitoring.

For application scaling, we use the **Horizontal Pod Autoscaler (HPA)**. Based on metrics such as CPU utilization, HPA automatically increases or decreases the number of application Pods. For example, if CPU utilization exceeds our configured threshold during periods of high traffic, Kubernetes automatically creates additional Pods to distribute the workload. Once traffic decreases, the extra Pods are removed to optimize resource utilization.

At the infrastructure level, we use the **Cluster Autoscaler** with Amazon EKS. If HPA creates additional Pods but the cluster lacks sufficient CPU or memory to schedule them, the Cluster Autoscaler automatically provisions new EC2 worker nodes. Similarly, when cluster utilization decreases, unnecessary nodes are removed to reduce infrastructure costs.

To ensure application availability, every Deployment is configured with multiple replicas distributed across multiple Availability Zones. If a worker node fails, Kubernetes automatically reschedules the affected Pods onto healthy nodes. We also configure Pod Anti-Affinity rules where appropriate to prevent multiple replicas from running on the same node, reducing the impact of individual node failures.

Health monitoring plays a significant role in maintaining availability. We configure **liveness probes**, **readiness probes**, and **startup probes** for all critical applications. Readiness probes ensure traffic is routed only to healthy Pods, while liveness probes automatically restart unhealthy containers. Startup probes provide additional time for applications with longer initialization periods before Kubernetes begins health monitoring.

Deployments use a **rolling update strategy**, allowing Kubernetes to gradually replace existing Pods with new versions while maintaining application availability. If any issues are detected during deployment, Kubernetes can roll back to the previous ReplicaSet, minimizing user impact.

Continuous monitoring is implemented using Prometheus, Grafana, and AWS CloudWatch. We monitor CPU usage, memory consumption, Pod restarts, response times, request rates, and application error rates. Alerts are configured so that the operations team is notified immediately whenever predefined thresholds are exceeded.

By combining Horizontal Pod Autoscaler, Cluster Autoscaler, multi-replica deployments, Multi-AZ worker nodes, health probes, rolling updates, automatic rollbacks, and proactive monitoring, we maintain a highly available and scalable Kubernetes platform capable of handling production workloads efficiently while minimizing downtime.

---


# AWS

---

## 1. Which AWS services have you worked with?

### Answer

During my 4 years as a DevOps Engineer, I have worked extensively with AWS services to build, deploy, secure, monitor, and maintain cloud infrastructure for enterprise applications. My primary responsibility has been automating infrastructure provisioning using Terraform, deploying containerized applications on Amazon EKS, implementing CI/CD pipelines, monitoring production workloads, and ensuring high availability and security.

One of the core services I use is **Amazon EC2**, where I have provisioned Linux instances for Jenkins servers, self-hosted GitLab runners, monitoring tools, and utility servers. I have configured Auto Scaling Groups to automatically adjust the number of EC2 instances based on workload and integrated them with Application Load Balancers to distribute traffic efficiently.

For containerized workloads, I have extensive experience with **Amazon EKS (Elastic Kubernetes Service)**. Our microservices run on EKS clusters, where I manage Deployments, Services, Ingress resources, ConfigMaps, Secrets, Horizontal Pod Autoscaler (HPA), and Cluster Autoscaler. Docker images are stored in **Amazon Elastic Container Registry (ECR)** and are automatically deployed through GitLab CI/CD pipelines.

I have worked extensively with **Amazon S3** for storing Terraform remote state files, application artifacts, deployment packages, backup files, and log archives. S3 bucket versioning, lifecycle policies, server-side encryption, and IAM access controls are configured to improve security and manage storage efficiently.

Networking is another major area of my experience. I have created and managed **Amazon VPCs**, public and private subnets, Internet Gateways, NAT Gateways, Route Tables, Security Groups, Network ACLs, and VPC Endpoints. These components ensure secure communication between applications while preventing unnecessary internet exposure.

For identity and access management, I regularly configure **AWS IAM** users, roles, instance profiles, policies, and cross-service permissions. We follow the principle of least privilege by granting only the minimum permissions required for applications and CI/CD pipelines.

Our production databases are hosted on **Amazon RDS**, primarily using MySQL and PostgreSQL. I have worked on database connectivity, backup configuration, Multi-AZ deployments, security group management, and credential management through AWS Secrets Manager.

Monitoring and logging are handled using **Amazon CloudWatch**, Prometheus, Grafana, and the ELK Stack. CloudWatch collects EC2 metrics, application logs, alarms, and dashboard metrics, while Prometheus and Grafana provide detailed Kubernetes monitoring.

I have also worked with **Route 53** for DNS management, **AWS Secrets Manager** for secure credential storage, **AWS KMS** for encryption, **Application Load Balancer (ALB)** for traffic distribution, **Auto Scaling Groups**, and **CloudTrail** for auditing infrastructure changes.

Overall, my AWS experience covers infrastructure provisioning, container orchestration, networking, security, monitoring, automation, storage, database management, and CI/CD integration across Development, UAT, and Production environments.

---

## 2. What AWS improvements or changes have you implemented?

### Answer

During my current project, I have implemented several AWS improvements focused on automation, security, performance, scalability, and operational efficiency. Most of these improvements were introduced to reduce manual effort, improve deployment reliability, and optimize cloud infrastructure costs.

One of the biggest improvements was migrating manual infrastructure provisioning to **Terraform**. Previously, engineers created AWS resources manually using the AWS Management Console, resulting in inconsistent configurations across environments. By implementing Infrastructure as Code, we standardized infrastructure provisioning, introduced version control, enabled peer reviews through GitLab Merge Requests, and significantly reduced deployment time.

I also contributed to migrating several applications from traditional EC2 deployments to **Amazon EKS**. Containerizing applications with Docker and deploying them on Kubernetes improved resource utilization, enabled automatic scaling, simplified rolling deployments, and reduced operational overhead. The migration also improved deployment consistency because every environment used the same Docker images.

To improve deployment automation, I enhanced our **GitLab CI/CD pipelines** by integrating Docker image creation, vulnerability scanning, SonarQube code analysis, Terraform validation, Kubernetes deployment, and post-deployment health verification. These changes reduced manual deployments, minimized production errors, and accelerated release cycles.

On the infrastructure side, I implemented **Horizontal Pod Autoscaler (HPA)** and **Cluster Autoscaler** in Amazon EKS. Applications now automatically scale based on CPU utilization, while worker nodes are added or removed dynamically depending on workload. This improved application availability during traffic spikes while reducing unnecessary infrastructure costs during low-traffic periods.

I also strengthened cloud security by replacing hardcoded credentials with **AWS Secrets Manager** and Kubernetes Secrets. IAM policies were reviewed and refined to enforce the principle of least privilege. Sensitive S3 buckets were encrypted using AWS KMS, and unnecessary public access was removed.

Monitoring was another area of improvement. I configured CloudWatch dashboards, Prometheus metrics, Grafana dashboards, and alerting rules to proactively monitor application health, Kubernetes cluster performance, resource utilization, and infrastructure availability. This significantly reduced Mean Time to Detect (MTTD) and improved incident response times.

Additionally, I optimized storage costs by implementing S3 lifecycle policies that automatically moved older log files and backups to lower-cost storage classes. Regular cleanup of unused EBS volumes, snapshots, and obsolete Docker images further reduced AWS operational costs.

These improvements collectively enhanced deployment speed, infrastructure consistency, security, monitoring capabilities, scalability, and overall operational efficiency within our AWS environment.

---

## 3. Explain your experience with EC2, S3, IAM, and VPC.

### Answer

I have hands-on experience with Amazon EC2, S3, IAM, and VPC, as these services form the foundation of our AWS infrastructure.

For **Amazon EC2**, I have provisioned Linux instances using Terraform for Jenkins servers, GitLab runners, monitoring tools, bastion hosts, and utility servers. My responsibilities include selecting appropriate instance types, configuring security groups, attaching IAM roles, managing EBS volumes, enabling CloudWatch monitoring, and integrating instances with Auto Scaling Groups and Application Load Balancers. I have also performed operating system patching, troubleshooting, and performance monitoring of EC2 instances.

With **Amazon S3**, I primarily use it for storing Terraform remote state files, CI/CD build artifacts, application backups, log archives, and static content. I have configured bucket versioning, lifecycle policies, server-side encryption using AWS KMS, access logging, and IAM-based access controls. S3 versioning has been especially useful for recovering previous Terraform state files whenever accidental modifications occurred.

Regarding **AWS IAM**, I regularly create and manage IAM users, groups, roles, and policies. Rather than embedding AWS credentials inside applications, we assign IAM Roles to EC2 instances, EKS worker nodes, and Kubernetes service accounts. This allows applications to securely access AWS services without exposing long-term credentials. I also review IAM policies to ensure least privilege access and periodically remove unused permissions to strengthen security.

Networking is an area where I have substantial practical experience. I have created and managed **Amazon VPCs** with public and private subnets distributed across multiple Availability Zones. I configure Internet Gateways, NAT Gateways, Route Tables, Security Groups, Network ACLs, and VPC Endpoints to ensure secure communication between application components. Our EKS worker nodes and Amazon RDS databases are deployed within private subnets, while Application Load Balancers are deployed in public subnets to receive internet traffic securely.

These AWS services work together to provide a secure, scalable, and highly available cloud infrastructure that supports our containerized applications and automated DevOps workflows.

---



# AWS (Continued)

---

## 4. How do you monitor applications and infrastructure?

### Answer

Monitoring applications and infrastructure is a critical part of my responsibilities as a DevOps Engineer because proactive monitoring helps identify issues before they impact end users. In my current project, we use a combination of **Amazon CloudWatch, Prometheus, Grafana, and the ELK Stack** to monitor infrastructure, Kubernetes clusters, applications, and logs. This layered monitoring approach provides complete visibility into the health and performance of our production environment.

For AWS infrastructure, **Amazon CloudWatch** is our primary monitoring service. It collects metrics from EC2 instances, Application Load Balancers, Auto Scaling Groups, RDS databases, and EKS worker nodes. We monitor CPU utilization, memory usage (through CloudWatch Agent), disk utilization, network throughput, EBS performance, and instance health. CloudWatch Alarms are configured with thresholds for critical metrics, such as high CPU utilization, low disk space, or unhealthy instances. When these thresholds are exceeded, notifications are sent to the operations team through Amazon SNS, enabling rapid incident response.

For Kubernetes monitoring, we use **Prometheus** to collect metrics from Pods, Deployments, Nodes, Services, and other Kubernetes resources. Prometheus continuously scrapes metrics exposed by applications and infrastructure components. These metrics are then visualized using **Grafana dashboards**, which provide real-time insights into application performance, Pod health, CPU and memory utilization, request rates, response times, container restarts, and resource consumption. Grafana dashboards help us quickly identify performance bottlenecks and capacity issues.

Log management is handled using the **ELK Stack (Elasticsearch, Logstash, and Kibana)**. Application logs, Kubernetes logs, and system logs are centralized into Elasticsearch through Fluent Bit or Logstash. Kibana provides powerful search and visualization capabilities, allowing us to troubleshoot production issues by filtering logs based on timestamps, services, error messages, or transaction IDs. Centralized logging eliminates the need to log in to individual servers, making troubleshooting much faster.

We also implement **health checks** within Kubernetes using liveness, readiness, and startup probes. These probes continuously monitor application health and ensure that only healthy Pods receive production traffic. If a Pod becomes unhealthy, Kubernetes automatically restarts it, reducing manual intervention and improving application availability.

For production incident management, monitoring tools are integrated with alerting mechanisms that notify the DevOps team whenever predefined thresholds are exceeded. Alerts are prioritized based on severity so that critical production issues receive immediate attention. During incidents, we correlate CloudWatch metrics, Prometheus dashboards, and ELK logs to quickly identify the root cause and implement corrective actions.

Overall, our monitoring strategy combines infrastructure metrics, Kubernetes metrics, centralized logging, health checks, and automated alerting to ensure high application availability, faster troubleshooting, and proactive infrastructure management.

---

## 5. Have you worked on AWS cost optimization?

### Answer

Yes. AWS cost optimization has been an important part of my role because cloud resources can become expensive if they are not monitored and managed properly. In my current project, we regularly review infrastructure utilization and implement several optimization strategies to reduce unnecessary cloud costs while maintaining application performance and availability.

One of the first improvements we implemented was enabling **Horizontal Pod Autoscaler (HPA)** and **Cluster Autoscaler** in Amazon EKS. Instead of running a fixed number of Pods and worker nodes throughout the day, Kubernetes now automatically scales applications based on CPU utilization and workload. During low-traffic periods, unused Pods and worker nodes are removed automatically, significantly reducing EC2 infrastructure costs.

We also reviewed our EC2 instances regularly using CloudWatch metrics. Several servers were consistently underutilized, with CPU utilization remaining below 15%. Based on this data, we downsized certain EC2 instance types to more appropriate configurations without affecting application performance. We also terminated unused development and testing instances that were no longer required.

For storage optimization, we implemented **Amazon S3 Lifecycle Policies**. Older log files, backups, and archived deployment artifacts were automatically moved from the Standard storage class to lower-cost storage classes such as S3 Standard-IA or Glacier. This reduced long-term storage costs while still meeting compliance and retention requirements.

Another area of optimization involved cleaning up unused resources. We periodically identified and removed unattached EBS volumes, obsolete EBS snapshots, unused Elastic IP addresses, outdated Amazon Machine Images (AMIs), and old Docker images stored in Amazon ECR. These resources often continue generating costs even though they are no longer actively used.

Database optimization was also part of our cost management efforts. We monitored Amazon RDS utilization and selected appropriate instance sizes based on workload patterns. Multi-AZ deployments were enabled only for production workloads that required high availability, while development environments used smaller and more cost-effective database instances.

From an infrastructure automation perspective, Terraform helped reduce costs by ensuring resources were provisioned consistently and preventing duplicate or unnecessary infrastructure. Infrastructure changes went through peer review, reducing the likelihood of accidentally creating expensive resources.

We also monitored AWS billing reports and CloudWatch metrics regularly to identify unusual spending trends. Whenever unexpected cost increases occurred, we investigated the affected services, identified the root cause, and implemented corrective actions before the costs continued to grow.

Overall, my AWS cost optimization experience includes rightsizing EC2 instances, implementing Kubernetes auto-scaling, optimizing S3 storage, cleaning unused cloud resources, managing RDS efficiently, automating infrastructure with Terraform, and continuously monitoring resource utilization to balance performance with operational costs.

---


# Monitoring & Ticketing

---

## 1. Which monitoring tools do you use?

### Answer

In my current project, we use a combination of **Prometheus, Grafana, Amazon CloudWatch, and the ELK Stack** to monitor applications, Kubernetes clusters, AWS infrastructure, and logs. Since our applications run on Amazon EKS, no single monitoring tool provides complete visibility, so we use different tools for different purposes and integrate them to achieve end-to-end monitoring.

For Kubernetes monitoring, **Prometheus** is responsible for collecting metrics from Pods, Nodes, Deployments, Services, kube-state-metrics, and Node Exporter. It continuously scrapes metrics from the Kubernetes cluster and stores them in its time-series database.

To visualize these metrics, we use **Grafana**. Grafana dashboards display important production metrics such as CPU utilization, memory consumption, Pod restarts, request rates, response times, error percentages, node health, and application availability. These dashboards help both the DevOps and development teams quickly understand the health of the production environment.

For AWS infrastructure monitoring, we rely on **Amazon CloudWatch**. It collects metrics from EC2 instances, EKS worker nodes, Application Load Balancers, Auto Scaling Groups, RDS databases, and EBS volumes. CloudWatch Alarms notify our operations team whenever predefined thresholds are exceeded, allowing us to respond before users are affected.

For centralized log management, we use the **ELK Stack (Elasticsearch, Logstash, and Kibana)**. Application logs, Kubernetes logs, and system logs are forwarded to Elasticsearch, while Kibana provides powerful search and visualization capabilities. During production incidents, Kibana allows us to quickly locate error messages, stack traces, failed API requests, and application exceptions without logging into individual servers.

Together, these monitoring tools provide complete visibility into infrastructure, applications, containers, Kubernetes clusters, and production logs, enabling proactive monitoring and faster incident resolution.

---

## 2. How do you monitor application and infrastructure health?

### Answer

Monitoring application and infrastructure health is a continuous process in our production environment. We use multiple monitoring layers to ensure that issues are detected before they impact end users. Rather than relying on a single tool, we combine infrastructure monitoring, Kubernetes monitoring, application monitoring, centralized logging, and automated alerting.

At the infrastructure level, **Amazon CloudWatch** continuously monitors EC2 instances, EBS volumes, Application Load Balancers, Auto Scaling Groups, Amazon RDS, and EKS worker nodes. Important metrics include CPU utilization, memory usage, disk utilization, network throughput, instance health, and database performance. CloudWatch Alarms automatically notify the operations team whenever any metric crosses predefined thresholds.

Within Kubernetes, **Prometheus** collects detailed metrics from Pods, Deployments, Nodes, Services, kube-state-metrics, and Node Exporter. These metrics are visualized using **Grafana**, where we monitor application response time, request throughput, container CPU and memory usage, Pod restart counts, error rates, and Kubernetes resource utilization. This helps us identify performance bottlenecks before they become production issues.

We also configure **liveness probes**, **readiness probes**, and **startup probes** for every critical application. Readiness probes ensure that traffic is sent only to healthy Pods, while liveness probes automatically restart unhealthy containers. Startup probes allow applications with longer initialization times to start successfully before Kubernetes begins health monitoring.

Centralized logging using the ELK Stack provides another important layer of monitoring. Instead of checking logs on individual servers, all application and system logs are collected in Elasticsearch and analyzed through Kibana. During production incidents, this significantly reduces troubleshooting time because logs from all services are available in a single location.

In addition to automated monitoring, we review dashboards regularly to identify resource utilization trends, unusual traffic patterns, or increasing error rates. Combining infrastructure metrics, application metrics, health checks, centralized logging, and alerting enables us to maintain high application availability while reducing Mean Time to Detect (MTTD) and Mean Time to Resolve (MTTR).

---

## 3. Experience with Prometheus, Grafana, CloudWatch, or ELK Stack?

### Answer

Yes. I have practical experience working with all four tools as part of our production monitoring solution.

For Kubernetes monitoring, I have worked extensively with **Prometheus**. It collects metrics from Kubernetes components, Node Exporter, kube-state-metrics, and application endpoints exposed through Prometheus metrics. These metrics include CPU usage, memory consumption, network traffic, Pod status, deployment health, container restarts, request latency, and application-specific business metrics. Prometheus serves as the primary monitoring backend for our Kubernetes clusters.

We use **Grafana** to visualize Prometheus metrics through interactive dashboards. I have configured dashboards for Kubernetes clusters, EC2 instances, application performance, JVM metrics, and infrastructure health. These dashboards display important production indicators such as response times, request rates, CPU utilization, memory usage, Pod health, and resource consumption. Grafana also supports alerting, allowing us to notify the operations team whenever important metrics exceed predefined thresholds.

For AWS infrastructure, we use **Amazon CloudWatch**. It monitors EC2 instances, Application Load Balancers, Amazon RDS, Auto Scaling Groups, EKS worker nodes, and other AWS resources. I have configured CloudWatch dashboards, alarms, log groups, and custom metrics. CloudWatch integrates with Amazon SNS to send email notifications whenever production infrastructure experiences high resource utilization or service degradation.

For centralized logging, we use the **ELK Stack**. Fluent Bit forwards Kubernetes and application logs to Elasticsearch, where they are indexed and stored. Kibana provides a centralized interface for searching logs, filtering by application, namespace, timestamp, or error message, and visualizing production events. During production incidents, Kibana helps identify application exceptions, failed API requests, authentication failures, and infrastructure errors much faster than manually checking server logs.

By integrating Prometheus, Grafana, CloudWatch, and the ELK Stack, we achieve complete visibility into infrastructure health, Kubernetes performance, application metrics, and production logs, enabling faster troubleshooting and proactive monitoring.

---

## 4. Which ticketing tool do you use?

### Answer

In my current project, we primarily use **Jira** as our ticketing and project management tool. Jira is used to track development tasks, production incidents, infrastructure changes, service requests, bug fixes, and enhancement requests throughout the software development lifecycle.

Whenever a production issue occurs, a Jira incident ticket is created containing information such as the affected application, severity level, business impact, error description, and supporting logs or screenshots. The ticket is assigned to the appropriate team based on the nature of the issue. As a DevOps Engineer, my responsibility is to investigate infrastructure-related incidents, Kubernetes issues, CI/CD failures, deployment problems, cloud resource issues, or monitoring alerts.

For infrastructure changes such as Terraform updates, Kubernetes configuration modifications, IAM policy updates, or production deployments, change request tickets are created and linked to the corresponding GitLab Merge Requests. This provides complete traceability from business requirements to infrastructure changes and production deployments.

During production incidents, Jira is updated continuously with investigation findings, root cause analysis, mitigation steps, deployment status, and final resolution details. Once the issue is resolved, we perform a Root Cause Analysis (RCA) and document preventive measures to reduce the likelihood of similar incidents occurring in the future.

Using Jira helps improve collaboration between development, DevOps, QA, and business teams while providing complete visibility into ongoing work, incident management, and deployment history.

---

## 5. How do you handle production incidents and escalations?

### Answer

Handling production incidents requires a structured and methodical approach because production systems directly impact business operations and end users. Whenever a critical production alert is received through CloudWatch, Grafana, or the monitoring system, my first priority is to assess the severity of the incident and understand its business impact.

The investigation begins by reviewing monitoring dashboards to determine whether the issue is related to infrastructure, Kubernetes, networking, databases, or the application itself. I correlate metrics from CloudWatch, Prometheus, and Grafana with application logs available in Kibana to identify the root cause as quickly as possible.

If the issue is infrastructure-related, I verify EC2 health, EKS node status, Auto Scaling Groups, Application Load Balancers, database connectivity, storage utilization, and network configuration. For Kubernetes-related issues, I examine Pod status, deployment health, events, logs, resource utilization, readiness probes, and service endpoints.

Throughout the incident, I maintain continuous communication with developers, QA engineers, project managers, and business stakeholders. Regular updates are provided through the incident bridge or communication channels so that everyone remains informed about the investigation progress, estimated resolution time, and current system status.

If the issue was introduced by a recent deployment, we immediately evaluate rollback options. Since our deployments use Kubernetes rolling updates and versioned Docker images, we can quickly roll back to the previous stable release if necessary, minimizing business impact.

After service restoration, we conduct a detailed Root Cause Analysis (RCA). The RCA documents the timeline of events, root cause, corrective actions, and preventive measures. Based on the findings, we may improve monitoring alerts, optimize resource configurations, strengthen CI/CD validation, or update operational runbooks to prevent similar incidents in the future.

By following a structured incident management process, maintaining clear communication, using centralized monitoring, and documenting lessons learned, we ensure rapid recovery while continuously improving the stability and reliability of our production environment.

---


# Shell Scripting & Linux

---

## 1. Which Linux commands do you use regularly?

### Answer

Linux is the primary operating system in our production environment, so I use Linux commands daily for server administration, application deployment, troubleshooting, log analysis, process management, and automation. Rather than memorizing commands, I use them as part of routine operational tasks while supporting CI/CD pipelines, Kubernetes clusters, and AWS infrastructure.

For file and directory management, I regularly use commands such as `ls`, `cd`, `pwd`, `cp`, `mv`, `rm`, `mkdir`, `find`, `locate`, and `du`. These help me navigate the file system, manage deployment artifacts, identify large files consuming disk space, and organize application directories.

For viewing and analyzing logs, I frequently use `cat`, `less`, `more`, `head`, `tail`, and especially `tail -f` to monitor application logs in real time during deployments or production incidents. I also use `grep`, `egrep`, `awk`, `sed`, `sort`, `uniq`, and `cut` to filter logs, extract useful information, and analyze application errors efficiently.

To monitor server performance, I regularly use commands such as `top`, `htop`, `ps`, `free -h`, `vmstat`, `iostat`, `sar`, `df -h`, and `du -sh`. These commands help identify high CPU usage, memory exhaustion, disk utilization issues, and abnormal resource consumption that may affect application performance.

For networking and connectivity troubleshooting, I commonly use `ping`, `curl`, `wget`, `netstat`, `ss`, `nslookup`, `dig`, `traceroute`, `telnet`, and `nc`. These commands help verify DNS resolution, API connectivity, open ports, firewall behavior, and communication between application components.

For process management, I use `ps`, `kill`, `kill -9`, `systemctl`, `service`, and `journalctl` to manage services, restart applications, review system logs, and terminate unresponsive processes.

I also use commands related to permissions and security, including `chmod`, `chown`, `id`, `whoami`, `sudo`, and `passwd` to manage file permissions and user access.

In my daily work as a DevOps Engineer, these Linux commands are essential for troubleshooting production issues, supporting deployments, monitoring servers, managing applications, and performing routine administrative tasks efficiently.

---

## 2. What automation tasks have you implemented using shell scripting?

### Answer

Shell scripting has helped automate many repetitive operational tasks in my current project, reducing manual effort and improving consistency across environments. Instead of performing routine administrative tasks manually, we use Bash scripts that can be executed independently or integrated into GitLab CI/CD pipelines.

One common automation script I developed performs **application health verification after deployment**. Once Kubernetes deployment completes, the script continuously checks the application's health endpoint until it returns a successful response or a configurable timeout is reached. If the health check fails, the script immediately reports the deployment failure and stops the pipeline, preventing unstable releases from progressing further.

I have also created scripts to automate **log collection during production incidents**. Instead of manually collecting logs from multiple servers or Kubernetes Pods, the script gathers application logs, system logs, Kubernetes events, resource utilization, and diagnostic information into a single compressed archive. This significantly reduces troubleshooting time during production outages.

Another useful automation involves **backup and cleanup activities**. We use shell scripts to archive old log files, remove obsolete temporary files, clean application caches, rotate logs, and monitor disk utilization. These scripts are scheduled through cron jobs, ensuring that routine maintenance occurs automatically without manual intervention.

For infrastructure operations, I have developed scripts that validate environment variables, verify AWS credentials, check Kubernetes cluster connectivity, and confirm that required resources exist before Terraform or deployment pipelines begin execution. These pre-validation checks reduce deployment failures caused by configuration issues.

I have also written scripts to automate Docker image cleanup on build servers by removing unused images, stopped containers, and dangling volumes. This helps prevent disk space exhaustion on Jenkins and GitLab runners while maintaining efficient CI/CD execution.

Overall, shell scripting has enabled us to automate repetitive administrative tasks, reduce operational errors, improve deployment reliability, and increase team productivity by minimizing manual intervention.

---

## 3. Are your scripts used by the team? Explain their impact.

### Answer

Yes. Several shell scripts that I developed are actively used by the entire DevOps team and have become part of our standard operational processes. Instead of individual engineers performing repetitive manual tasks, these scripts provide standardized automation that improves consistency, reduces human error, and saves significant operational time.

One example is our **post-deployment validation script**. After every GitLab CI/CD deployment, the script automatically verifies Kubernetes Pod status, application health endpoints, service availability, and deployment rollout status. If any validation fails, the deployment is immediately flagged, allowing the team to investigate before users experience issues. This automation has significantly improved deployment confidence and reduced production incidents caused by incomplete deployments.

Another widely used script automates **Kubernetes log collection** during incident investigations. Previously, engineers manually executed multiple kubectl commands to collect logs from different Pods. The automated script retrieves logs, Kubernetes events, Pod descriptions, resource utilization, and cluster diagnostics with a single command. This standardization has reduced troubleshooting time and simplified incident investigations, especially during critical production outages.

Our team also uses automated **server health check scripts** that verify CPU usage, memory consumption, disk utilization, running services, network connectivity, and critical application processes. These scripts are executed before maintenance activities and after deployments to ensure infrastructure stability.

Several maintenance scripts have also been integrated into scheduled cron jobs. These scripts automate log rotation, backup verification, cleanup of temporary files, and monitoring of available disk space. By automating these routine tasks, we have reduced the likelihood of operational issues caused by neglected server maintenance.

The biggest impact of these scripts has been improved operational efficiency, faster incident resolution, consistent execution of standard procedures, reduced manual effort, and lower risk of human error. Because the scripts are version-controlled in GitLab, improvements and updates are shared across the team, ensuring that everyone benefits from the latest automation enhancements.

---

## 4. How do you troubleshoot Linux server issues?

### Answer

When troubleshooting Linux servers, I always follow a structured approach instead of making assumptions. My objective is to identify the root cause as quickly as possible while minimizing the impact on production services. The first step is understanding the symptoms, such as application downtime, high response times, deployment failures, or monitoring alerts.

I begin by checking overall system health, including CPU utilization, memory usage, disk space, load average, and running processes. High CPU utilization may indicate runaway processes or application loops, while memory exhaustion can lead to Out Of Memory (OOM) events. Disk utilization is also important because full file systems can prevent applications from writing logs or temporary files.

Next, I examine system and application logs using tools such as `journalctl`, `/var/log/messages`, application-specific log files, and Kubernetes logs where applicable. Error messages often reveal issues related to configuration changes, failed services, permission problems, or network connectivity.

If the application cannot communicate with external systems, I verify network connectivity using tools such as `ping`, `curl`, `ss`, `netstat`, `dig`, and `nslookup`. These checks help identify DNS resolution failures, blocked ports, firewall issues, or routing problems.

I also verify whether essential services are running correctly using `systemctl` or `service`. If a service has stopped unexpectedly, I review recent configuration changes, restart the service if appropriate, and continue monitoring to ensure it remains stable.

For performance-related issues, I analyze CPU, memory, disk I/O, and network statistics using monitoring tools such as CloudWatch, Prometheus, and Grafana in addition to Linux utilities. This helps determine whether the problem originates from the operating system, infrastructure, or application layer.

Throughout the troubleshooting process, I document observations, correlate monitoring metrics with logs, communicate updates to stakeholders, and perform root cause analysis after resolving the issue. This systematic approach enables faster diagnosis while reducing the likelihood of recurring production problems.

---

## 5. Explain a shell script you developed for a real-time problem.

### Answer

One shell script that had a significant impact in our production environment was an automated **Kubernetes deployment validation script** integrated into our GitLab CI/CD pipeline.

Previously, after every deployment, engineers manually checked whether Pods were running successfully, verified rollout status, tested application health endpoints, and confirmed service availability. This manual validation was time-consuming, inconsistent, and occasionally resulted in deployments being marked successful even though some Pods had not started correctly.

To address this issue, I developed a Bash script that automatically performs several validation steps immediately after deployment. The script first checks whether the Kubernetes Deployment has completed successfully using rollout status verification. It then validates that all expected Pods are in the Running state and confirms that readiness probes have passed. After the infrastructure checks, the script sends HTTP requests to the application's health endpoint to ensure the service is responding correctly.

If any validation step fails, the script immediately exits with a non-zero status, causing the GitLab pipeline to fail automatically. This prevents faulty deployments from progressing further and alerts the DevOps team before end users are affected. When validation succeeds, the deployment proceeds to completion without requiring manual intervention.

I also included detailed logging within the script so that any failure clearly identifies which validation step failed. This greatly simplifies troubleshooting because engineers can immediately determine whether the issue involves Kubernetes scheduling, application startup, networking, or health checks.

After implementing this automation, deployment verification became faster, more reliable, and fully standardized across all environments. It reduced manual effort, improved deployment quality, minimized production incidents caused by incomplete deployments, and increased confidence in our CI/CD release process. The script is now used as a standard post-deployment validation step across multiple applications in our project.

---



# AWS & Kubernetes/EKS Interview Questions and Answers (4+ Years DevOps Engineer)

## 1. Difference between IAM Role and IAM Policy?

An IAM Policy is a JSON document that defines permissions, specifying what actions are allowed or denied on AWS resources. An IAM Role, on the other hand, is an AWS identity that can be assumed by users, applications, AWS services, or external accounts. Policies define permissions, while roles provide temporary credentials that use those permissions. In production environments, roles are preferred over access keys because they eliminate the need to manage long-term credentials and improve security. For example, an EC2 instance can assume an IAM Role to access S3 instead of storing AWS access keys on the server.

---

## 2. What are the different types of IAM Policies?

AWS supports several types of IAM policies. Identity-Based Policies are attached directly to users, groups, or roles. Resource-Based Policies are attached directly to AWS resources such as S3 buckets, KMS keys, or SNS topics. Permissions Boundaries define the maximum permissions a user or role can have. Service Control Policies (SCPs) are used within AWS Organizations to control permissions across accounts. Session Policies provide temporary restrictions during role assumption. Each policy type serves a different purpose and is often combined to implement secure access controls.

---

## 3. What is Service Control Policy (SCP)?

A Service Control Policy is an AWS Organizations feature used to define permission guardrails across AWS accounts. SCPs do not grant permissions directly; instead, they specify the maximum permissions available to accounts within an Organization. Even if a user has AdministratorAccess, actions blocked by an SCP cannot be performed. For example, an organization may create an SCP that denies the deletion of CloudTrail logs or prevents launching resources outside approved regions. SCPs are commonly used to enforce security and compliance requirements across multiple AWS accounts.

---

## 4. What is Permissions Boundary?

A Permissions Boundary is an advanced IAM feature that defines the maximum permissions a user or role can obtain, regardless of the policies attached to it. It acts as a permission ceiling. Even if a user attaches an Administrator policy, actions outside the boundary remain blocked. Permissions Boundaries are commonly used in large organizations where developers are allowed to create roles but should not gain unrestricted access.

---

## 5. What are the use cases of Permissions Boundary?

Permissions Boundaries are useful when delegating IAM administration to teams without granting excessive privileges. For example, developers may be allowed to create IAM roles for applications, but a boundary ensures they cannot grant access to critical services such as IAM, Organizations, or billing resources. Boundaries are also used in self-service environments where teams provision infrastructure but must remain within predefined security constraints.

---

## 6. Have you worked in a Multi-Account AWS environment?

Yes. In enterprise environments, workloads are typically distributed across multiple AWS accounts to improve security, governance, and cost management. Common account structures include Development, QA, UAT, Production, Shared Services, Security, and Logging accounts. AWS Organizations is used to centrally manage these accounts. Cross-account IAM roles enable secure access between accounts. This approach limits blast radius, improves compliance, and simplifies resource isolation.

---

## 7. What is AWS Organizations?

AWS Organizations is a service that allows centralized management of multiple AWS accounts. It enables account grouping using Organizational Units (OUs), centralized billing, Service Control Policies, and governance controls. Organizations help enterprises manage permissions, security policies, and compliance requirements consistently across all AWS accounts. It is commonly used in multi-account architectures.

---

## 8. What is AWS Control Tower?

AWS Control Tower is a service that automates the setup and governance of a secure multi-account AWS environment. It uses AWS Organizations, SCPs, CloudTrail, Config, and predefined guardrails to establish best practices. Control Tower simplifies account provisioning, compliance enforcement, and centralized governance. Organizations use it to accelerate landing zone creation while maintaining security standards.

---

## 9. How do you create Private DNS in AWS?

Private DNS is typically implemented using Route53 Private Hosted Zones. A Private Hosted Zone is associated with one or more VPCs and resolves DNS queries only within those VPCs. Internal services such as databases, internal APIs, and private load balancers can be accessed using friendly domain names without exposing them to the public internet. This improves security and simplifies service discovery.

---

## 10. What is Route53 Private Hosted Zone?

A Route53 Private Hosted Zone is a DNS zone accessible only within associated VPCs. Unlike public hosted zones, records are not resolvable from the internet. Private Hosted Zones are commonly used for internal applications, databases, microservices, and service discovery. For example, an internal application can access a database using db.internal.company.local instead of a private IP address.

---

## 11. Steps to create a fresh EKS cluster?

To create an EKS cluster, I first create a VPC with public and private subnets across multiple Availability Zones. Then I configure IAM roles for the EKS control plane and worker nodes. Next, I create the EKS cluster using Terraform, eksctl, or AWS Console. Managed Node Groups or Karpenter are configured to provide worker nodes. Networking components such as VPC CNI, CoreDNS, and kube-proxy are deployed automatically. After cluster creation, I configure kubectl access, install Ingress Controllers, Metrics Server, Cluster Autoscaler or Karpenter, monitoring tools such as Prometheus and Grafana, logging solutions such as Fluent Bit, and GitOps tools such as ArgoCD.

---

## 12. Have you created EKS using Terraform?

Yes. In my projects, EKS clusters are fully provisioned using Terraform modules. Terraform manages VPCs, subnets, IAM roles, security groups, EKS clusters, node groups, load balancers, and supporting infrastructure. Using Terraform provides consistency, version control, automation, and repeatability. It also allows environments such as Dev, QA, and Production to be deployed using the same codebase with environment-specific variables.

---

## 13. What issues have you faced while creating an EKS cluster?

Common issues include IAM permission errors, subnet tagging problems, insufficient IP addresses, worker nodes failing to join the cluster, VPC CNI misconfigurations, ECR access failures, security group restrictions, and DNS resolution issues. One common production issue occurs when private subnets lack NAT Gateway access, preventing nodes from pulling container images. Another issue is missing IAM permissions required by worker nodes. Troubleshooting typically involves checking CloudFormation events, node logs, IAM policies, subnet configurations, and cluster events.

---

## 14. What EKS version are you using?

The exact version depends on the organization's upgrade cycle. A good interview response is: "We generally stay within one or two supported versions of the latest EKS release. In my recent project, we were running EKS version 1.30 and regularly performed upgrades following AWS recommendations to maintain security and support."

---

## 15. Difference between Public and Private EKS Cluster?

In a Public EKS Cluster, the Kubernetes API Server endpoint is accessible through the internet, though access can be restricted using CIDR ranges and IAM authentication. In a Private EKS Cluster, the API endpoint is accessible only from within the VPC, making it more secure. Production environments often use private clusters to reduce exposure to the public internet. Administrators connect through VPNs, bastion hosts, or AWS Systems Manager Session Manager.

---

## 16. Difference between Gateway Endpoint and Interface Endpoint?

Gateway Endpoints are available only for S3 and DynamoDB and are configured through route tables. They provide direct access without using NAT Gateways or internet access. Interface Endpoints use AWS PrivateLink and create Elastic Network Interfaces (ENIs) within subnets. Interface Endpoints support many AWS services such as Secrets Manager, CloudWatch, and ECR. Gateway Endpoints are generally free, while Interface Endpoints incur hourly and data processing charges.

---

## 17. Types of VPC Endpoints?

AWS provides three types of VPC Endpoints:

1. Gateway Endpoint (S3 and DynamoDB)
2. Interface Endpoint (AWS PrivateLink)
3. Gateway Load Balancer Endpoint

Each type enables private communication between VPC resources and AWS services without traversing the public internet.

---

## 18. Which subnet is required for VPC Endpoint?

For Interface Endpoints, private subnets are typically used because the goal is to allow private access to AWS services. The endpoint creates ENIs within selected subnets. Gateway Endpoints do not require subnet selection because they operate through route table associations.

---

## 19. How can a private EC2 access S3 without internet?

A private EC2 instance can access S3 using a Gateway VPC Endpoint. The endpoint updates route tables so traffic to S3 remains within the AWS network without traversing the internet. This improves security, reduces NAT Gateway costs, and eliminates dependency on internet connectivity.

## 20. Difference between Multi-AZ and Read Replica?

Multi-AZ and Read Replica are both RDS features, but they serve different purposes. Multi-AZ is primarily designed for high availability and disaster recovery. AWS automatically creates a synchronous standby replica in another Availability Zone and automatically performs failover if the primary database becomes unavailable. Applications continue using the same endpoint, making failover transparent. Read Replicas, on the other hand, are designed for read scaling and reporting workloads. Replication is asynchronous, and replicas have separate endpoints. If the primary database fails, a Read Replica does not automatically take over unless it is manually promoted. In production, Multi-AZ is used to improve availability, while Read Replicas are used to handle heavy read traffic and analytics workloads.

---

## 21. How do you enforce mandatory tags in AWS?

Mandatory tags can be enforced using multiple approaches. At the organizational level, Service Control Policies (SCPs) can deny resource creation if required tags are missing. AWS Config Rules can continuously monitor resources and identify non-compliant resources. Infrastructure provisioning through Terraform can include validation rules that prevent deployment without mandatory tags such as Environment, Owner, Project, and CostCenter. In enterprise environments, a combination of SCPs, AWS Config, and Terraform policies ensures consistent tagging across all accounts and resources.

---

## 22. How do you identify unused IAM permissions?

Unused IAM permissions can be identified using IAM Access Advisor and IAM Last Accessed Information. Access Advisor shows which AWS services a user or role has accessed and when they were last used. IAM Access Analyzer can also help identify overly permissive permissions. In production, periodic reviews are performed to remove unused permissions and implement the principle of least privilege. This reduces security risks and minimizes the attack surface.

---

## 23. What is IAM Access Advisor?

IAM Access Advisor is an AWS feature that provides visibility into service usage for IAM users, groups, and roles. It shows which AWS services have been accessed and when they were last used. This information helps administrators identify unnecessary permissions and optimize IAM policies according to least privilege principles. It is commonly used during security audits and permission reviews.

---

## 24. How do you use CloudTrail for auditing?

CloudTrail records all API activity performed within an AWS account. It captures information such as who performed an action, what action was performed, when it occurred, and from which IP address. During audits and incident investigations, CloudTrail logs are analyzed to identify configuration changes, security incidents, unauthorized access attempts, or accidental deletions. In production environments, CloudTrail logs are stored in versioned S3 buckets with encryption enabled and integrated with CloudWatch for alerting.

---

## 25. What are S3 Storage Classes?

Amazon S3 provides multiple storage classes optimized for different access patterns and cost requirements. S3 Standard is used for frequently accessed data. S3 Intelligent-Tiering automatically moves objects between tiers based on access patterns. S3 Standard-IA and One Zone-IA are used for infrequently accessed data. Glacier Instant Retrieval, Glacier Flexible Retrieval, and Glacier Deep Archive are used for archival storage with varying retrieval times and costs. Organizations use lifecycle policies to automatically move data between storage classes and reduce storage costs.

---

## 26. What is the purpose of S3 Lifecycle Policy?

S3 Lifecycle Policies automate object transitions between storage classes and object expiration. For example, application logs may remain in S3 Standard for 30 days, move to Glacier after 90 days, and be deleted after one year. Lifecycle policies reduce operational effort and significantly optimize storage costs while maintaining compliance requirements.

---

## 27. How do you enforce HTTPS for S3?

HTTPS can be enforced using an S3 Bucket Policy that denies requests where the condition `aws:SecureTransport` is set to false. This ensures that all communication with the bucket occurs over encrypted HTTPS connections. In production environments, enforcing HTTPS prevents sensitive data from being transmitted in plain text and helps meet security compliance requirements.

---

## 28. What routing actions are available in ALB?

Application Load Balancer supports several routing actions. Forward actions route requests to one or more target groups. Redirect actions send users to another URL, protocol, host, or port. Fixed Response actions return predefined HTTP responses directly from the load balancer. ALB also supports host-based routing and path-based routing, allowing multiple applications to share a single load balancer while directing traffic based on request characteristics.

---

## 29. What is Sticky Session?

Sticky Sessions, also called Session Affinity, ensure that requests from a client are consistently routed to the same backend target for a specified duration. ALB achieves this using cookies. Sticky Sessions are useful for stateful applications that store session information locally. However, modern cloud-native applications typically store session data in distributed caches or databases, reducing the need for sticky sessions.

---

## 30. What are Route53 Routing Policies?

Route53 supports several routing policies. Simple Routing directs traffic to a single resource. Weighted Routing distributes traffic based on assigned weights. Latency-Based Routing directs users to the region with the lowest latency. Failover Routing supports disaster recovery by directing traffic to standby resources during failures. Geolocation Routing directs users based on geographic location. Geoproximity Routing routes traffic based on user location and resource location. Multi-Value Answer Routing provides multiple healthy endpoints to improve availability.

---

# Kubernetes / EKS

## 31. Difference between Job and Deployment?

A Deployment is used for long-running applications that should always remain available. Kubernetes continuously ensures the desired number of replicas are running. A Job is used for finite tasks that execute once and terminate successfully after completion. Examples include database migrations, backup operations, batch processing, and report generation. Deployments focus on service availability, while Jobs focus on task completion.

---

## 32. When would you use a Job instead of Deployment?

Jobs are used when a task must run to completion and then exit. Examples include database schema migrations, nightly batch processing, data imports, report generation, and backup tasks. Deployments would be inappropriate for these workloads because Deployments continuously restart terminated containers to maintain availability.

---

## 33. Difference between StatefulSet and Deployment?

Deployments are designed for stateless applications where pods are interchangeable. Pod names can change, and storage is typically ephemeral. StatefulSets are designed for stateful applications requiring stable network identities, predictable pod names, and persistent storage. Databases such as MySQL, PostgreSQL, MongoDB, and Kafka commonly use StatefulSets. StatefulSets ensure ordered deployment, scaling, and termination while preserving storage associations.

---

## 34. Difference between StatefulSet and ApplicationSet?

StatefulSet is a Kubernetes workload resource used for managing stateful applications. ApplicationSet is an ArgoCD resource used for managing and generating multiple ArgoCD applications automatically. StatefulSet focuses on application runtime behavior, while ApplicationSet focuses on GitOps automation and deployment management across clusters and environments.

---

## 35. Difference between ReplicaSet and Deployment?

A ReplicaSet ensures a specified number of pod replicas are running at all times. However, it does not provide deployment management features. A Deployment manages ReplicaSets and adds capabilities such as rolling updates, rollbacks, scaling, version control, and deployment history. In production environments, engineers typically create Deployments instead of directly managing ReplicaSets.

---

## 36. What is kube-proxy?

kube-proxy is a Kubernetes networking component running on every worker node. It maintains network rules that enable communication between Services and Pods. It monitors Kubernetes API changes and updates iptables or IPVS rules accordingly. When a Service receives traffic, kube-proxy forwards requests to healthy backend pods using load-balancing mechanisms.

---

## 37. How do you upgrade an EKS cluster?

An EKS upgrade begins by reviewing AWS compatibility documentation and validating application compatibility. The control plane is upgraded first through AWS APIs or Terraform. Managed node groups are then upgraded one by one while maintaining application availability. Critical add-ons such as CoreDNS, kube-proxy, and VPC CNI are upgraded afterward. Rolling upgrades ensure workloads remain available throughout the process. Monitoring and validation are performed after each phase before proceeding further.

---

## 38. How do you troubleshoot unhealthy Kubernetes nodes?

The first step is checking node status using `kubectl get nodes`. If a node is NotReady, I inspect node conditions using `kubectl describe node`. Common causes include kubelet failures, network issues, disk pressure, memory pressure, certificate problems, or container runtime failures. On EKS, I also examine EC2 instance health, CloudWatch metrics, system logs, and kubelet logs. Once the root cause is identified, the node is repaired or replaced while workloads are rescheduled onto healthy nodes.

---

## 39. What critical production issues have you faced in EKS?

Some common production incidents include pods stuck in Pending due to insufficient resources, CrashLoopBackOff caused by application misconfigurations, worker nodes becoming NotReady, ALB ingress misconfigurations leading to 503 errors, ECR image pull failures, exhausted IP addresses in subnets, memory leaks causing OOMKilled pods, and certificate expiration issues. Troubleshooting usually involves analyzing events, logs, monitoring dashboards, resource utilization, networking configurations, and recent deployment changes before applying corrective actions.

---

## 40. What additional components do you install after EKS provisioning?

After provisioning EKS, several components are typically installed to support production operations. These include Metrics Server for autoscaling, AWS Load Balancer Controller for ingress management, Cluster Autoscaler or Karpenter for node scaling, Prometheus and Grafana for monitoring, Fluent Bit for log aggregation, ArgoCD for GitOps deployments, ExternalDNS for DNS automation, Cert-Manager for certificate management, and security tools such as Falco or Kyverno for policy enforcement.

---

## 41. Explain CrashLoopBackOff.

CrashLoopBackOff occurs when a container repeatedly starts, crashes, and Kubernetes continuously attempts to restart it with increasing delays between retries. Common causes include application bugs, invalid configuration values, missing environment variables, database connectivity issues, incorrect startup commands, insufficient resources, or failed dependencies. Troubleshooting involves checking pod logs, events, container exit codes, resource limits, and application configuration.

---

## 42. Explain ImagePullBackOff.

ImagePullBackOff occurs when Kubernetes cannot pull the container image from the registry. Common causes include incorrect image names, invalid tags, authentication failures, missing imagePullSecrets, network connectivity issues, or registry access restrictions. Troubleshooting includes checking pod events, verifying image paths, testing registry access, validating credentials, and ensuring the image exists in the repository.

---

## 43. Explain Pod Pending.

A Pod remains in Pending state when Kubernetes cannot schedule it onto a node. Common reasons include insufficient CPU or memory resources, node affinity restrictions, taints without matching tolerations, unavailable persistent volumes, exhausted IP addresses, or scheduling constraints. Troubleshooting begins with `kubectl describe pod`, reviewing scheduling events, checking node capacity, and verifying resource requests and constraints.


# Jenkins / CI-CD

## 44. Jenkins Master is slow. How do you troubleshoot?

When Jenkins becomes slow, I first check CPU, memory, disk utilization, and thread dumps on the Jenkins controller. I verify whether there are too many builds running simultaneously, a large build queue, plugin issues, or insufficient resources allocated to Jenkins. I review Jenkins logs, GC logs, and monitor heap usage. I also check whether builds are executing on the controller instead of agents, as build execution should be offloaded to worker nodes. In production, I typically move heavy workloads to Jenkins agents, clean old build artifacts, archive logs, increase JVM memory, optimize plugins, and monitor Jenkins performance using Prometheus and Grafana.

---

## 45. How do you execute stages in parallel?

In Declarative Pipeline, parallel execution is achieved using the parallel block. Parallel stages allow multiple tasks such as unit tests, security scans, code quality checks, and integration tests to run simultaneously, reducing pipeline execution time. In my projects, I often run SonarQube analysis, Trivy scanning, and application testing in parallel to speed up deployments while maintaining quality gates.

---

## 46. How do you integrate GitHub with Jenkins?

GitHub integration is typically achieved using webhooks. Whenever developers push code to GitHub, a webhook sends an HTTP request to Jenkins, automatically triggering the pipeline. Jenkins authenticates with GitHub using Personal Access Tokens, GitHub Apps, or SSH keys. We configure webhook events such as push, pull request creation, or merge events so builds start automatically whenever code changes occur.

---

## 47. How do you manually trigger a Jenkins build?

A Jenkins build can be manually triggered through the Jenkins UI using the Build Now option. It can also be triggered using REST APIs, Jenkins CLI, scheduled cron jobs, or parameterized builds. During production support, manual triggering is commonly used for emergency deployments, rollback operations, or rerunning failed builds after fixing issues.

---

## 48. Difference between Build Now and Build with Parameters?

Build Now simply triggers the pipeline using default values configured in the Jenkins job. Build with Parameters allows users to provide input values before execution. Parameters can include environment names, application versions, Docker image tags, regions, deployment strategies, or rollback options. Parameterized builds are commonly used in production to deploy the same pipeline to multiple environments.

---

## 49. What plugin is used for Multi-Branch Pipeline?

The Multibranch Pipeline Plugin is used to automatically discover and build branches from Git repositories. Jenkins scans repositories and creates separate pipelines for each branch. This is useful for GitFlow, feature branches, pull requests, and environment-specific workflows.

---

## 50. Explain your complete CI/CD pipeline.

In my current project, developers commit code to GitHub. A webhook triggers Jenkins automatically. Jenkins checks out the source code, performs Maven builds, executes unit tests, runs SonarQube analysis, performs Trivy image scanning, and packages the application. A Docker image is then built and pushed to Amazon ECR. Terraform provisions infrastructure if required. ArgoCD continuously monitors Git repositories and deploys updated manifests to EKS clusters using GitOps principles. Prometheus, Grafana, and CloudWatch monitor deployments, while rollback procedures are available if health checks fail.

---

## 51. How do you ensure the correct Docker image tag gets deployed?

I avoid using the latest tag in production because it causes version ambiguity. Instead, each build generates a unique immutable tag using Git commit IDs, Jenkins build numbers, or release versions. The deployment manifest is automatically updated with the newly generated image tag during the pipeline. This ensures traceability, reproducibility, and rollback capability.

---

## 52. How do you dynamically update deployment.yaml from Jenkins?

The deployment manifest can be updated using sed commands, Helm values, Kustomize overlays, or GitOps workflows. In our project, Jenkins updates the image tag in deployment manifests and commits the change to a Git repository monitored by ArgoCD. ArgoCD then synchronizes the updated manifest to Kubernetes automatically.

---

## 53. What AWS services do you use in CI/CD?

In our CI/CD pipeline, we use GitHub for source control, Jenkins for automation, Amazon ECR for Docker image storage, EKS for Kubernetes workloads, S3 for artifact storage and Terraform backend, IAM for access control, CloudWatch for monitoring, Route53 for DNS management, ACM for SSL certificates, Secrets Manager for secrets management, and SNS for notifications.

---

# SonarQube & Security

## 54. What metrics do you monitor in SonarQube?

I monitor code coverage, bugs, vulnerabilities, code smells, duplication percentage, maintainability rating, reliability rating, security rating, technical debt, and quality gate status. These metrics help ensure code quality and prevent risky code from reaching production.

---

## 55. Difference between Quality Gate and Quality Profile?

A Quality Profile defines the coding rules that SonarQube uses during analysis. It specifies which rules are enabled and how violations are detected. A Quality Gate defines pass/fail criteria after analysis. For example, a quality gate may require at least 80% test coverage and zero critical vulnerabilities before allowing deployment.

---

## 56. How do you design a Quality Gate?

A production-quality gate usually includes conditions such as no blocker vulnerabilities, no critical bugs, code coverage above 80%, duplication below 5%, and maintainability ratings above defined thresholds. The exact thresholds depend on organizational standards and compliance requirements.

---

## 57. How do you publish code coverage to SonarQube?

Code coverage is generated by testing frameworks such as JaCoCo for Java applications. During the build process, coverage reports are created and passed to SonarQube using scanner configurations. SonarQube then incorporates coverage metrics into quality analysis and quality gate evaluation.

---

## 58. What happens when Quality Gate fails?

When a Quality Gate fails, the pipeline stops automatically, preventing deployment to higher environments. Developers review the issues, fix code quality problems, rerun the pipeline, and proceed only after the gate passes. This ensures defective code never reaches production.

---

## 59. Have you worked with image scanning tools?

Yes. I have worked with Trivy, Aqua Security, Amazon ECR scanning, and Docker image vulnerability scanners. These tools identify vulnerabilities in operating system packages, libraries, and application dependencies before deployment.

---

## 60. Have you used Trivy?

Yes. Trivy is integrated into our Jenkins pipeline immediately after Docker image creation. It scans container images for vulnerabilities and generates reports. The pipeline fails automatically if vulnerabilities exceed predefined severity thresholds such as Critical or High.

---

## 61. What vulnerabilities have you found in Docker images?

Common vulnerabilities include outdated OpenSSL libraries, vulnerable Java packages, insecure Linux packages, outdated Python dependencies, exposed credentials, unnecessary root privileges, and unsupported base image versions. Most findings originate from outdated operating system packages.

---

## 62. How do you fix Docker image vulnerabilities?

I update vulnerable packages, use newer base image versions, remove unnecessary software packages, implement multi-stage builds, run containers as non-root users, minimize image layers, and regularly scan images during CI/CD. Security patches are incorporated into image rebuilds before deployment.

---

## 63. How do you select a secure Docker base image?

I choose official vendor-supported images, prefer minimal distributions such as Alpine or Distroless, verify image signatures, avoid unsupported images, review vulnerability scan reports, and regularly update base image versions. Smaller images generally reduce attack surfaces and improve security.

---

# Terraform

## 64. How does Terraform work?

Terraform follows a declarative Infrastructure as Code model. Engineers define desired infrastructure in configuration files. Terraform compares the desired state against the current state using the state file, generates an execution plan, and applies changes through cloud provider APIs. This process ensures infrastructure remains consistent, repeatable, and version controlled.

---

## 65. Difference between Local State and Remote State?

Local state stores terraform.tfstate on the local machine. This approach is suitable only for learning or small projects. Remote state stores state files in centralized locations such as S3, Azure Storage, or Terraform Cloud. Remote state supports collaboration, state locking, versioning, backup, and disaster recovery.

---

## 66. Why use S3 + DynamoDB backend?

S3 stores the Terraform state file centrally and provides durability, encryption, versioning, and backup capabilities. DynamoDB provides state locking to prevent multiple engineers from modifying infrastructure simultaneously. This combination is considered a production best practice for AWS environments.

---

## 67. What is Terraform State Locking?

State locking prevents concurrent modifications to infrastructure. Before running terraform apply, Terraform creates a lock record in DynamoDB. If another user attempts deployment simultaneously, Terraform blocks the operation until the lock is released. This prevents state corruption and infrastructure inconsistencies.

---

## 68. Have you faced state lock conflicts?

Yes. State lock conflicts typically occur when another engineer is deploying or when a pipeline crashes unexpectedly, leaving a stale lock. Terraform displays a lock acquisition error and prevents further changes until the issue is resolved.

---

## 69. How did you resolve Terraform lock issues?

I first verify whether another deployment is actively running. If no deployment is in progress, I identify the lock ID and safely remove it using terraform force-unlock. Before unlocking, I always confirm with team members to avoid corrupting the state.

---

## 70. What modules have you used?

I have created and used reusable modules for VPCs, subnets, route tables, security groups, EKS clusters, node groups, IAM roles, ALBs, Route53 records, S3 buckets, RDS databases, CloudWatch alarms, and ECR repositories. Modules improve consistency, reduce duplication, and simplify maintenance.

## 71. Difference between count and for_each?

Both count and for_each are used to create multiple instances of resources, but they work differently. Count uses a numerical index and is ideal when resources are nearly identical. For example, creating three EC2 instances can be done using count = 3. However, if one instance is removed from the middle of the list, Terraform may recreate other resources because the indexes shift. for_each uses unique keys and is preferred when resources have unique names or configurations. Since resources are tracked by keys rather than indexes, modifications are safer and do not cause unnecessary recreation. In production environments, I generally prefer for_each because it provides better stability and maintainability.

---

## 72. What is for_each?

for_each is a Terraform meta-argument that creates multiple resource instances from a map or set of values. Each resource gets a unique key, allowing Terraform to track resources individually. This makes updates safer because changes to one resource do not affect others. It is commonly used when provisioning resources such as IAM users, security groups, Route53 records, or multiple EC2 instances with different configurations.

---

## 73. What arguments are passed to for_each?

for_each accepts a map or a set of strings. Terraform automatically provides two objects: each.key and each.value. each.key represents the unique identifier, while each.value contains the associated value. These variables allow dynamic resource creation based on user-defined input collections.

---

## 74. What is Terraform branching strategy?

In enterprise projects, Terraform code follows Git branching strategies such as GitFlow or Trunk-Based Development. Typically, developers create feature branches for changes, raise pull requests for peer review, merge into develop branches for testing, and eventually promote changes to main or production branches. CI/CD pipelines validate Terraform plans before applying changes. This process ensures code quality, approval workflows, and safe infrastructure deployments.

---

## 75. How do you isolate Dev and Prod environments?

Environment isolation can be achieved through separate AWS accounts, separate Terraform state files, different backend configurations, dedicated VPCs, and environment-specific variables. In my projects, Production and Non-Production environments are usually deployed into separate AWS accounts with separate state files. This minimizes blast radius and improves security while preventing accidental modifications to production resources.

---

## 76. What are Terraform Workspaces?

Terraform Workspaces allow multiple state files to be managed from the same Terraform configuration. Each workspace maintains its own state, enabling environments such as Dev, QA, and Test to use the same codebase. However, in large organizations, separate state files and separate accounts are generally preferred for production workloads because workspaces can become difficult to manage at scale.

---

# Linux & Monitoring

## 77. Difference between $ and # prompt?

In Linux, the "$" prompt represents a regular non-root user, while the "#" prompt represents the root user. Root users have unrestricted administrative privileges and can modify critical system files. Most production environments follow the principle of least privilege, so engineers operate as non-root users and elevate privileges only when necessary using sudo.

---

## 78. What are SELinux modes?

SELinux operates in three modes. Enforcing mode actively applies security policies and blocks unauthorized actions. Permissive mode logs violations but does not block them, making it useful for troubleshooting. Disabled mode completely disables SELinux. In production environments, Enforcing mode is recommended because it provides an additional layer of security beyond standard Linux permissions.

---

## 79. Which Linux version are you using?

In my projects, I have primarily worked with RHEL 8, Amazon Linux 2, Ubuntu 20.04/22.04, and CentOS-based systems depending on workload requirements. Production environments generally standardize on enterprise-supported distributions such as RHEL or Amazon Linux because of security updates and vendor support.

---

## 80. How do you manage application logs?

Application logs are centralized using logging solutions such as Fluent Bit, Fluentd, Logstash, Elasticsearch, OpenSearch, CloudWatch Logs, and Grafana Loki. Logs are collected from servers and containers, enriched with metadata, and forwarded to centralized storage. This enables troubleshooting, monitoring, alerting, and compliance auditing across environments.

---

## 81. What is logrotate?

logrotate is a Linux utility used to manage log files by rotating, compressing, archiving, and deleting old logs. It prevents log files from consuming excessive disk space and ensures long-running applications do not fill system partitions. Most Linux distributions include logrotate by default.

---

## 82. What is the default logrotate configuration path?

The primary configuration file is:

```bash
/etc/logrotate.conf
```

Additional application-specific configurations are typically stored in:

```bash
/etc/logrotate.d/
```

These files define rotation schedules, retention periods, compression settings, and cleanup policies.

---

## 83. How do you manually rotate logs?

Logs can be manually rotated using:

```bash
logrotate -f /etc/logrotate.conf
```

The -f flag forces immediate rotation regardless of schedule. This is useful during troubleshooting when large log files are consuming disk space.

---

## 84. Which monitoring tools have you used?

I have worked extensively with Prometheus, Grafana, CloudWatch, Alertmanager, Zabbix, ELK Stack, Loki, and Datadog. Prometheus and Grafana are primarily used for Kubernetes monitoring, CloudWatch for AWS infrastructure, and centralized logging platforms for troubleshooting and observability.

---

## 85. What cloud templates are available in Zabbix?

Zabbix provides templates for AWS services, Azure resources, VMware, Linux servers, Windows servers, Kubernetes clusters, databases, web servers, and network devices. Templates simplify monitoring setup by providing predefined metrics, dashboards, triggers, and alerts.

---

## 86. Difference between Active and Passive Agent?

A Passive Agent waits for the Zabbix Server to request metrics. The server initiates communication and collects data periodically. An Active Agent pushes metrics to the server proactively based on configured intervals. Active Agents reduce server load and scale better in large environments because they initiate communication themselves.

---

# Production Troubleshooting

## 87. Tell me about a critical issue you resolved.

One critical production issue involved a payment application returning 503 errors immediately after deployment. Investigation revealed an incorrect rolling update configuration with maxUnavailable set to 100%, causing all healthy pods to terminate simultaneously. New pods required over a minute to become ready, leaving the service without healthy endpoints. I immediately rolled back the deployment, restored service, reviewed readiness probes, updated deployment strategies, configured PodDisruptionBudgets, and implemented deployment validation checks. Service was restored within minutes and future deployments became significantly safer.

---

## 88. Production application is down. What will you do?

My first priority is assessing business impact and communicating with stakeholders. I immediately check monitoring dashboards, alerts, recent deployments, infrastructure changes, and application logs. I identify whether the issue originates from infrastructure, networking, database, application code, or external dependencies. If a recent deployment caused the outage, I initiate rollback procedures. After service restoration, I perform Root Cause Analysis, document findings, and implement preventive measures to avoid recurrence.

---

## 89. How do you troubleshoot 404 errors?

A 404 error indicates that the requested resource cannot be found. I verify DNS resolution, ALB or Ingress routing rules, application routes, reverse proxy configurations, and backend service mappings. In Kubernetes, I check Ingress resources, service selectors, endpoint availability, and application routing configurations. Access logs often reveal whether requests are reaching the application correctly.

---

## 90. How do you troubleshoot 502 errors?

A 502 Bad Gateway error typically indicates communication failure between a load balancer, reverse proxy, or ingress controller and backend services. I check ALB target group health, NGINX ingress logs, pod health, service endpoints, application logs, network connectivity, and resource utilization. Common causes include backend crashes, incorrect service ports, readiness probe failures, or application startup issues.

---

## 91. How do you troubleshoot high CPU utilization?

I start by identifying which processes are consuming CPU using tools such as top, htop, ps, and CloudWatch metrics. In Kubernetes, I review pod-level CPU metrics using Prometheus and Grafana. I investigate traffic spikes, inefficient queries, application bottlenecks, infinite loops, or insufficient resource allocations. Depending on findings, I scale resources, optimize code, tune configurations, or redistribute workloads.

---

## 92. How do you troubleshoot memory issues?

I examine memory usage patterns, container metrics, JVM heap usage, memory leaks, cache utilization, and OOMKilled events. In Kubernetes, I review pod memory requests, limits, and historical metrics in Grafana. If a memory leak exists, I collect heap dumps, profile the application, and involve developers to address the root cause. Short-term mitigation may involve scaling resources while permanent fixes are implemented.

---

## 93. How do you troubleshoot node failures in EKS?

I begin by checking node status using:

```bash
kubectl get nodes
```

If a node is NotReady, I inspect node conditions, kubelet logs, EC2 health checks, CloudWatch metrics, networking configuration, disk space, and resource pressure events. I verify that worker nodes can communicate with the EKS control plane and that IAM permissions remain intact. If necessary, I cordon and drain the affected node before replacing it with a healthy node.

---

## 94. How do you troubleshoot failed deployments?

I first identify whether the failure occurred during build, image creation, image pull, Kubernetes scheduling, application startup, or readiness validation. I review Jenkins logs, deployment events, pod logs, ingress configuration, resource limits, health probes, and monitoring dashboards. If the deployment introduced customer impact, I immediately roll back to the previous stable version. After stabilization, I perform Root Cause Analysis and implement safeguards such as automated validation, canary deployments, and stronger monitoring to prevent similar incidents.

