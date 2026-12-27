# TradePrep  /  Docker and Kubernetes

Subject 30  •  10 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [30.01–06  What a container isolates](#ch-30-01)

- [30.07–10  Dockerfiles, layers and registry provenance](#ch-30-07)

- [30.11–16  Volumes, connectivity and runtime configuration](#ch-30-11)

- [30.17–19  Resource limits and Compose troubleshooting](#ch-30-17)

- [30.20–25  Kubernetes reconciliation from API to Pod](#ch-30-20)

- [30.26–30  Services, Ingress, configuration and access](#ch-30-26)

- [30.31–34  Picking a controller and a persistence model](#ch-30-31)

- [30.35–39  Scheduling, probes and autoscaling](#ch-30-35)

- [30.40–44  Rolling releases and read-only investigation](#ch-30-40)

- [30.45–50  Case study · A Running Pod that cannot serve orders](#ch-30-45)

---

<a id="ch-30-01"></a>

## 30.01–06  What a container isolates

A containerized gateway still runs processes that need CPU, memory, file descriptors and network access. Identify the isolation boundary before diagnosing a failure.

### How do containers and virtual machines differ?

**Syllabus**  30.01  Virtual machines versus containers · 30.02  Container architecture

A typical virtual machine runs a guest kernel on virtual hardware supplied by a hypervisor. Linux containers normally share the host kernel but run isolated processes with their own filesystem view. This often reduces startup and packaging overhead. Kernel compatibility and isolation requirements can favor a VM. A Linux container on a desktop may itself run inside a Linux VM.

The Docker client sends requests to an engine that coordinates images, networking, storage and a runtime. The runtime constructs the execution environment and starts the configured process. When that main process exits the container stops unless restarted by policy.

**Interview follow-up**  Why might the same image behave differently on another machine?

CPU architecture, kernel capabilities, resource limits, mounts, network and runtime configuration all sit outside the image.

### What do namespaces and control groups do?

**Syllabus**  30.03  Linux namespaces · 30.04  Control groups

Linux namespaces scope visibility and identity. PID isolates process views, mount scopes filesystem mounts, network provides separate interfaces and routing, and user namespaces can map identities. Control groups account for and constrain resource use across processes, including CPU and memory. A PID namespace does not provide a CPU quota.

Use unprivileged users, reduced capabilities, minimal writable paths and appropriate isolation policy. Sharing a kernel means the security boundary differs from a separate guest kernel.

**Interview follow-up**  Why can a low system CPU graph coexist with slow container work?

A specific cgroup can hit its quota and be throttled while other host capacity stays idle. Check throttling and per-container usage.

### What is the relationship between an image and a container?

**Syllabus**  30.05  Docker images · 30.06  Containers

An image packages immutable content layers and execution configuration. Each container adds a writable layer and runtime settings. Two replicas can share image content and still have independent transient files, identities and limits. Removing the container removes its writable layer. Restarting the same container generally preserves that layer.

**Interview follow-up**  What belongs outside the image?

Runtime secrets, environment-specific endpoints and durable trading state. Inject configuration through controlled mechanisms and persist state separately.

### Quick revision

Differentiate packaged content, kernel isolation, resource enforcement and durable data.

### Solved practice

**Two instances share an image. Only one loses recent orders on replacement. What do you check?**

Hint — Locate the actual persistence path.

**Solution**  Compare mount destinations, volume identity and effective journal path. It may have written inside a disposable layer. Recover from authoritative records before enabling new traffic.

### Further reading

- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)
- [Linux kernel / Control groups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Docker — Dockerfile reference](https://docs.docker.com/reference/dockerfile/)

---

<a id="ch-30-07"></a>

## 30.07–10  Dockerfiles, layers and registry provenance

A deployable image should contain the minimum runtime dependencies and a reproducible connection to reviewed source.

### How would you build a small training image?

**Syllabus**  30.07  Dockerfile · 30.08  Image layers

A Dockerfile describes a base, build operations, copied files and runtime defaults. Filesystem-changing instructions usually contribute layers. Later changes do not remove sensitive bytes from earlier layers. Put stable dependency steps before frequently changed application copies to improve cache reuse.

~~~dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY rollout.py /app/rollout.py
USER 10001:10001
ENTRYPOINT ["python", "-B", "/app/rollout.py"]
~~~

Save beside the Subject 29 lab. The fixture runs its checks and exits. It is a batch process. Use an approved digest-pinned base for a controlled release. Multi-stage builds can leave compilers and temporary assets behind in the build stage.

**Interview follow-up**  Why prefer the JSON exec form?

The intended process receives signals directly without an extra shell interpreting the command. It still needs correct shutdown behaviour.

### What reaches the builder and registry?

**Syllabus**  30.09  Build context · 30.10  Registries

The build context defines which local files are available to the builder. Use a dedicated folder and .dockerignore to exclude credentials, data exports and unnecessary history. COPY sources refer to the context. Build secrets need an appropriate temporary mount instead of build arguments or copied files.

~~~bash
docker build -t tradeprep-gate:demo .
docker run --rm --network none tradeprep-gate:demo
~~~

A registry stores and distributes manifests and layers. A tag can move. A digest identifies specific content. For multi-platform releases verify the referenced platform and runtime image identity. Restrict push privileges and retain tested rollback versions.

**Registries and image identity**  A tag such as release can move to a new image. Resolve the deployed digest and compare it with the tested build and target platform. Two nodes can run different content under the same mutable tag. Preserve the previous compatible digest and the associated runtime configuration for recovery.

**Interview follow-up**  Why might a cached build hide a dependency change?

The cache key may not reflect remote repository updates. Pin inputs and deliberately rebuild and retest when updating them.

### Quick revision

Minimize the build context, isolate build secrets and promote an identified artifact.

### Solved practice

**The sample exits with status 0 and disappears. Is that a crash?**

Hint — Read the command and container lifecycle.

**Solution**  No. The assertions completed and --rm removes the finished container. A long-running service controller would restart this finite task. Use a Job model for such work.

### Further reading

- [Docker — Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)
- [GitHub — Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use)

---

<a id="ch-30-11"></a>

## 30.11–16  Volumes, connectivity and runtime configuration

Map the path a byte takes, whether it is a journal entry written to disk or a request crossing a published port.

### When do you use a volume or a bind mount?

**Syllabus**  30.11  Volumes · 30.12  Bind mounts

A Docker volume is managed independently of an individual container and can persist through replacement. A bind mount exposes a particular host path, which suits a controlled development fixture or read-only configuration. Bind mounts couple the service to host layout and permissions and may allow host writes. Prefer the least writable scope.

A mount hides underlying image files at its destination. A fresh named volume may be initialized from existing image content under default Docker behaviour. Neither mechanism guarantees a consistent backup or protects against an application deleting data.

**Interview follow-up**  Why might a previously visible configuration vanish?

A mount over the directory masks the image content. Compare source, destination, file ownership and actual loaded configuration.

### How do you trace a port mapping?

**Syllabus**  30.13  Container networking · 30.14  Port mapping

On a user-defined bridge, containers can reach peers by network name and container port. Each normally has its own loopback. Publishing 127.0.0.1:8080:8000 maps a host-local port to container port 8000. The service must bind an address reachable through that path. EXPOSE documents a port and does not publish it.

**Host request**  127.0.0.1 port 8080 → Published forwarding → Container interface port 8000 → Application listener

**Interview follow-up**  Why avoid publishing every database port?

Peers on a private network can use internal addressing. Publishing enlarges exposure and may violate access policy.

### How do environment variables and logs affect support?

**Syllabus**  30.15  Environment variables · 30.16  Container logs

Runtime variables can override image defaults at process creation. Updating a host file or shell does not retroactively change an existing process environment. Check effective nonsecret settings and configuration precedence. Applications normally emit operational records to stdout and stderr. Docker’s logging driver determines collection, retention and local availability.

~~~bash
docker logs --since 10m --tail 100 demo-api
docker port demo-api
~~~

**Interview follow-up**  Why might docker logs miss the error?

The app may write to a private file, use a remote driver without local reads or have rotated records. Inspect the configured sink and event time.

### Quick revision

Check persistence, effective configuration, listener binding and logging destination independently.

### Solved practice

**The API container calls localhost:5432 but PostgreSQL runs in another Compose service called db. What changes?**

Hint — Loopback belongs to the calling network namespace.

**Solution**  Use db and the database’s internal port on the shared network. Verify DNS, listener, access policy and readiness. External host publication is unnecessary for this path.

### Further reading

- [Docker — Storage](https://docs.docker.com/engine/storage/)
- [Docker — Publishing ports](https://docs.docker.com/engine/network/port-publishing/)
- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)

---

<a id="ch-30-17"></a>

## 30.17–19  Resource limits and Compose troubleshooting

A repeatable local stack helps distinguish image problems from resource and dependency failures.

### How would you model a bounded batch service?

**Syllabus**  30.17  Resource limits · 30.18  Docker Compose

CPU quotas cap scheduled compute time and can add latency. Memory limits can cause reclaim or termination under pressure. Include interpreter or native overhead, buffers and burst allocations in the budget. Observe usage and throttling during representative load before selecting limits.

~~~yaml
services:
  gate:
    build: .
    network_mode: none
    read_only: true
    mem_limit: 128m
    cpus: 0.50
    restart: "no"
~~~

Save as compose.yaml alongside the prior Dockerfile and rollout.py in a private directory. Compose describes services, networks and volumes as a project. Validate resolved configuration locally, build and run this finite job. In a multi-service stack, dependency startup order alone does not guarantee readiness. Use bounded retries and appropriate health conditions.

~~~bash
docker compose config --quiet
docker compose build gate
docker compose run --rm gate
~~~

**Container capacity**  A service may be CPU-throttled while its node still has idle time. Compare the container’s quota, throttled periods, request latency and queue age under fixed load. A memory-limit termination follows a different path. Check termination reason, recent usage and prior logs before raising a limit or increasing replicas.

**Interview follow-up**  Why choose no restart here?

The demonstration is supposed to finish. Restarting after successful completion would repeat the work and hide its lifecycle.

### Where do you begin on an unexpected exit?

**Syllabus**  30.19  Container troubleshooting

Preserve container identity, exit reason, restart count and a bounded log interval. Compare actual image, entrypoint, user, filesystem and environment to the working instance. Inspect memory events and dependency failures. Avoid dumping all configuration into a ticket because it may expose secrets.

~~~bash
docker ps -a
docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}' demo-api
docker stats --no-stream demo-api
~~~

Stats are most useful while the container is running. Historical metrics and host events are needed after exit.

**Interview follow-up**  Why might a read-only image fail at startup?

The program may write a PID, cache or temporary file. Identify the required path and provision restricted temporary storage rather than granting broad write access.

### Quick revision

Declare lifecycle and resource intent, then compare actual state against it.

### Solved practice

**The container exits 137, OOMKilled is false and the deployment system terminated it after 30 seconds. What next?**

Hint — Check termination timing and signal handling.

**Solution**  Investigate grace-period expiry, shutdown handlers and stuck drains. Verify host evidence too. Raising the memory limit without evidence may miss the actual forced stop.

### Further reading

- [Docker — Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker — Compose overview](https://docs.docker.com/compose/)
- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)

---

<a id="ch-30-20"></a>

## 30.20–25  Kubernetes reconciliation from API to Pod

Kubernetes controllers continually compare desired state with observations. A successful API write means the request was accepted, while scheduling and readiness still have to happen.

### How do the control plane and worker nodes interact?

**Syllabus**  30.20  Kubernetes architecture · 30.21  Control plane · 30.22  Worker nodes

The API server authenticates, authorizes and admits operations. Cluster state is persisted in etcd. Controllers reconcile resources and the scheduler selects a suitable node for an unscheduled Pod. The kubelet on that node works with the container runtime and networking and storage integrations to realize the Pod and report status.

**Desired state**  API server → Deployment controller → ReplicaSet controller → Unscheduled Pod → Scheduler → Kubelet and runtime

A control-plane outage may leave existing workloads running, yet impede scheduling, repair or updates. Check current serving health independently from management access.

**Controller reconciliation**  A Deployment describes a desired revision. A ReplicaSet maintains the requested Pods, the scheduler assigns an eligible node and the kubelet drives local container state. If the Pod never receives a node, inspect scheduling events. If assigned but unavailable, investigate image pull, startup, mounts and readiness at that node.

**Interview follow-up**  Which component starts the container?

The node kubelet requests it through the configured runtime. The scheduler chooses placement.

### Why do Deployments create ReplicaSets?

**Syllabus**  30.23  Pods · 30.24  Deployments · 30.25  ReplicaSets

A Pod groups containers sharing networking and optionally volumes. Its IP and UID can change on replacement. A ReplicaSet maintains the desired number of matching Pods. A Deployment manages ReplicaSets and revision transitions when the Pod template changes.

A container restart within one Pod differs from a replacement Pod with a new UID. Both can lose process state. Editing a managed Pod directly is temporary. Change the owning template through the reviewed deployment path and observe rollout conditions.

**Interview follow-up**  Why can three desired replicas coexist with only one ready endpoint?

Other Pods may be pending, unable to start or failing readiness. Check desired, current, updated, available and ready counts plus endpoint selection.

### Quick revision

Follow resource ownership and compare desired, scheduled, running, ready and serving state.

### Solved practice

**You see two ReplicaSets after an upgrade. Is that unexpected?**

Hint — Inspect template revisions and counts.

**Solution**  A rollout may run old and new replicas concurrently and retain a zero-scale prior revision afterward. Verify the Deployment owner, readiness and progression before intervening.

### Further reading

- [Kubernetes — Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes — Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

<a id="ch-30-26"></a>

## 30.26–30  Services, Ingress, configuration and access

Trace a client request through discovery, routing and the application listener. A reachable cluster address does not guarantee a usable backend.

### How does a Service find a Pod?

**Syllabus**  30.26  Services · 30.27  Ingress

A typical selector-based Service provides stable discovery and a virtual address. A controller maintains EndpointSlices for matching backends. A network data plane directs traffic to eligible endpoints. The Service port is what clients target. The targetPort identifies the Pod listener. Readiness normally controls eligibility.

Ingress describes external HTTP or HTTPS routing by host and path and requires a controller implementation. Check class, host, path, TLS and backend Service. A raw persistent FIX connection needs a suitable transport-level design. HTTP Ingress rules alone do not provide that.

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: adapter
  namespace: training
spec:
  selector:
    app: adapter
  ports:
    - name: http
      port: 80
      targetPort: 8080
~~~

This internal Service assumes an HTTP listener for a training adapter. A Pod labeled app=router would not match. A correctly labeled Pod listening only on loopback would still be unreachable through its Pod IP. Confirm both selection and application binding before modifying the Service.

**Interview follow-up**  The Service has no ready addresses. Where do you look?

Compare namespace, label selector, Pod labels, readiness and EndpointSlice conditions before diagnosing external routing.

### How do you deliver configuration without exposing credentials?

**Syllabus**  30.28  ConfigMaps · 30.29  Secrets · 30.30  Namespaces

ConfigMaps carry nonconfidential settings. Secrets hold sensitive material. Base64 representation provides no confidentiality. Restrict API and workload access, use appropriate encryption at rest, mount only into required containers and avoid logging complete objects. Keep versioned nonsecret identifiers for comparison.

Namespaces scope names and many policy objects. They do not automatically isolate network traffic or guarantee tenant security. Combine access rules, network controls and quotas. Environment-based configuration usually requires replacement to pick up changes. Projected volumes can update after propagation, but the application must reload them and subPath mounts do not receive those updates.

**Interview follow-up**  Why can two Pods in one rollout load different settings?

They may start on different sides of a mutable configuration update. Pin configuration versions or trigger a deliberate rollout and compare effective fingerprints.

### Quick revision

Check selectors and actual listeners, then verify configuration delivery and the boundary enforcing access.

### Solved practice

**A Service exposes 443 with targetPort 8443. The application listens on 9443. What should change?**

Hint — Identify the endpoint that actually serves traffic.

**Solution**  Correct the reviewed targetPort or restore the intended listener. Check TLS termination, health probes and policy for the same port, then verify the client path.

### Further reading

- [Kubernetes — Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes — Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)

---

<a id="ch-30-31"></a>

## 30.31–34  Picking a controller and a persistence model

Choose a controller by identity and completion semantics. Adding persistent storage does not automatically make a service safe to fail over.

### When do StatefulSets and DaemonSets fit?

**Syllabus**  30.31  StatefulSets · 30.32  DaemonSets

A StatefulSet provides stable ordinal identities, network names with appropriate service configuration and per-Pod storage claims when configured. It is useful when replicas have distinct state or membership. The application still owns replication, data correctness and leader election.

A DaemonSet maintains a Pod on each eligible node, such as a log collector or network agent. Eligibility depends on node selection and scheduling constraints. It scales with eligible nodes rather than a desired service replica count.

**Interview follow-up**  Does StatefulSet identity guarantee a single broker session?

No. Storage and stable names cannot rule out a partitioned old process. Enforce exclusive ownership and reconcile before takeover.

### How do Jobs and CronJobs differ from Deployments?

**Syllabus**  30.33  Jobs and CronJobs

A Job manages work to completion and can retry failures subject to policy. A CronJob creates Jobs on a schedule. Specify time zone, late-start policy and concurrency behaviour. Duplicate or missed scheduling is possible, so give a settlement job an idempotent business-date key and durable publication record. Preventing overlap alone does not eliminate duplicate effects.

**Interview follow-up**  Which controller suits the release simulation?

A Job. It should finish after evaluating the sample. A Deployment would try to keep the main process running.

### How does a workload acquire persistent storage?

**Syllabus**  30.34  Persistent volumes

A PersistentVolume represents cluster storage. A PersistentVolumeClaim requests capacity, access mode and class. A StorageClass can enable dynamic provisioning. Binding and topology can constrain scheduling. Check access mode, reclaim policy, storage location and tested backups before replacing workloads.

**Interview follow-up**  Why might a claim be Pending?

No matching volume, an unavailable provisioner, quota limits or a policy waiting for a consumer’s scheduling decision. Inspect claim and Pod events together.

### Quick revision

Use stable identity, node coverage or completion controllers according to workload semantics. Test persistence separately.

### Solved practice

**A nightly export times out after publishing. CronJob starts a retry. How do you prevent duplicate distribution?**

Hint — Make business publication idempotent.

**Solution**  Check the business date, source version, recipient and output digest in the publication ledger. Confirm prior delivery or recover status instead of issuing another file automatically.

### Further reading

- [Kubernetes — Workload controllers](https://kubernetes.io/docs/concepts/workloads/controllers/)
- [Kubernetes — Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes — CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

---

<a id="ch-30-35"></a>

## 30.35–39  Scheduling, probes and autoscaling

A Pod can be scheduled, running, unready and throttled at the same time. Interpret each state independently.

### How do requests and limits change behaviour?

**Syllabus**  30.35  Resource requests and limits

The scheduler considers resource requests against allocatable capacity and other constraints. CPU 500m means half a CPU unit. Memory 256Mi uses binary mebibytes. CPU limits can cause throttling. Memory limits are enforced reactively and can result in an OOM kill. Requests influence placement and resource allocation under contention.

Two 600Mi requests do not fit on a node with only 1Gi of remaining schedulable memory even if observed use is low. Account for other containers, effective initialization requirements and overhead.

**Interview follow-up**  Why not reduce requests just to clear Pending?

Understating real demand can concentrate workloads and induce contention or eviction. Measure demand and provide capacity or change placement safely.

### What should readiness, liveness and startup probes test?

**Syllabus**  30.36  Readiness probes · 30.37  Liveness probes · 30.38  Startup probes

Readiness asks whether the Pod can serve intended traffic. Failure normally removes it from regular Service endpoint selection. Liveness detects local failure requiring restart. A startup probe protects slow initialization by delaying the other probes until it succeeds. Persistent startup failure can restart the container.

~~~yaml
startupProbe:
  httpGet: {path: /started, port: 8080}
  periodSeconds: 5
  failureThreshold: 24
readinessProbe:
  httpGet: {path: /ready, port: 8080}
  periodSeconds: 5
livenessProbe:
  httpGet: {path: /live, port: 8080}
  periodSeconds: 10
~~~

This container-spec fragment gives roughly two minutes of startup tolerance. Include timeout and scheduling effects in testing. Keep liveness independent of a shared broker outage to avoid synchronized restarts.

**Interview follow-up**  Does readiness failure terminate existing TCP sessions?

No automatic application-level drain is guaranteed. Handle persistent sessions explicitly and validate proxy and client behaviour.

### How does horizontal autoscaling choose a target?

**Syllabus**  30.39  Autoscaling

A simplified Horizontal Pod Autoscaler calculation is ceiling(current replicas × observed metric ÷ target). With four replicas at 90% CPU utilization relative to requests and a 60% target, the raw recommendation is six. The controller also accounts for missing samples, readiness, tolerance, stabilization and configured limits.

**Interview follow-up**  Why can CPU autoscaling miss a growing backlog?

I/O-bound workers may wait with low CPU. Consider a suitable queue metric, processing parallelism, downstream limits and pre-scaling for predictable opens.

### Quick revision

Requests guide placement, limits constrain use, probes control eligibility or restarts and autoscaling changes desired replicas.

### Solved practice

**Four replicas request 500m each and consume 300m each. At a target of 60%, what is the raw recommendation?**

Hint — Utilization is relative to the request.

**Solution**  300 divided by 500 is 60%. The simplified recommendation is four. Changing requests changes that ratio even if actual usage stays fixed.

### Further reading

- [Kubernetes — Container resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes — Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Kubernetes — Horizontal autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)

---

<a id="ch-30-40"></a>

## 30.40–44  Rolling releases and read-only investigation

Capture the revision and timeline before a failing Pod disappears. The previous container log is useful only while retained.

### How do you decide whether to undo a rollout?

**Syllabus**  30.40  Rolling updates · 30.41  Rollback

A rolling Deployment scales new and old ReplicaSets under maxSurge and maxUnavailable limits. Four desired replicas, maxSurge 1 and maxUnavailable 0 allow one additional active candidate while targeting four available. If it cannot schedule or become ready, progress can stall. Terminating Pods may consume resources beyond that simple count.

Check progress conditions, updated replicas, actual ready endpoints and business outcomes. A progress deadline failure does not itself guarantee automatic rollback. Under authorized change control restore the chosen compatible template revision. A Deployment rollback does not reverse external schema changes, mutable configuration or business effects.

**Interview follow-up**  Why can rollback to a prior template reproduce the fault?

The old template may reference the same changed ConfigMap or mutable image tag. Compare effective runtime inputs.

### Which kubectl evidence would you collect?

**Syllabus**  30.42  kubectl · 30.43  Pod logs · 30.44  Kubernetes events

Confirm approved context and namespace. Identify owner and image, inspect status and events, then capture current and previous logs from the correct container. Commands below are read-only examples for a fictional namespace. Limit access and redact outputs.

~~~bash
kubectl config current-context
kubectl -n training get deploy,rs,pods -o wide
kubectl -n training rollout history deployment/adapter
kubectl -n training describe pod adapter-new
kubectl -n training logs adapter-new -c api --since=10m --tail=100 --timestamps
kubectl -n training logs adapter-new -c api --previous --tail=100
kubectl -n training get events --sort-by=.metadata.creationTimestamp
kubectl -n training get endpointslices -l kubernetes.io/service-name=adapter
~~~

Events are retained for a limited time and may aggregate repeated occurrences. Creation order is not a complete incident timeline. Preserve central logs and Deployment and Pod UIDs.

**Interview follow-up**  Why might previous logs be absent?

That container may never have started, the Pod may have been replaced or logs may have rotated. Check waiting reasons, events and centralized storage.

### Quick revision

Relate actual revisions, capacity, readiness and service outcomes before choosing a recovery action.

### Solved practice

**Desired four, available four, updated one, new readiness failing. Is the update complete?**

Hint — Old replicas can keep availability green.

**Solution**  No. Check ReplicaSet composition, candidate events and readiness details. Hold expansion while verifying old capacity and investigating the candidate.

**A four-replica service permits one unavailable Pod. Each handles 400 requests/s. Can it safely carry 1,300 requests/s during the rollout?**

Hint — Compare peak demand with minimum ready capacity.

**Solution**  Three remaining Pods sustain only 1,200/s in this simplified model. Backlog grows by 100/s. Increase tested headroom or delay the rollout, including time for warmup and connection migration.

### Five-stage interview · A Kubernetes rollout stalls at three replicas

Try each question aloud before checking the reasoning. Related practice is in Project 19.

#### 1. Three replicas are desired and all existing Pods are Running. Why is a deployment stuck?

Check desired, updated, ready and available counts by revision. Running is a lifecycle phase. Readiness, minimum ready time and scheduling determine whether the controller can progress. A Service can still depend entirely on the previous revision.

#### 2. With maxUnavailable zero and maxSurge one, how many slots are needed?

The rollout can attempt a fourth Pod before retiring a healthy old one. With capacity for three and no scheduling headroom, the surge may stay Pending. Check requests, quotas, node selectors and placement constraints before changing strategy.

#### 3. Which read-only commands distinguish resource pressure from a probe failure?

In the authorized namespace inspect kubectl get deploy,rs,pods, then kubectl describe pod NAME. For a started container inspect bounded recent logs and the previous instance where available. Compare scheduling events with probe failures and ready endpoint membership.

#### 4. The readiness probe fails because a downstream database is unavailable. Should liveness use the same test?

A common dependency failure could trigger a restart storm without restoring service. Use readiness to control suitable traffic, startup checks for initialization and liveness for local faults a restart can actually repair. Check how existing long-lived connections drain.

#### 5. Should you relax maxUnavailable to finish?

Estimate capacity after one old Pod leaves, including peak load, session ownership and recovery deadlines. Add authorized headroom or postpone if the remaining capacity is unsafe. A rollback also needs compatible configuration, schema and order-state recovery.

### Further reading

- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes — kubectl reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [Kubernetes — Debugging applications](https://kubernetes.io/docs/tasks/debug/debug-application/)

---

<a id="ch-30-45"></a>

## 30.45–50  Case study · A Running Pod that cannot serve orders

The control plane reports a Running adapter Pod. Only one old instance is eligible for traffic. Inspect current and previous container states independently.

### How do CrashLoopBackOff and ImagePullBackOff differ?

**Syllabus**  30.45  CrashLoopBackOff · 30.46  ImagePullBackOff

CrashLoopBackOff describes delayed restart attempts after repeated container failures. Examine the last termination reason, exit code, times, prior logs, signal, startup checks and configuration. The current waiting state does not explain the original exit.

ImagePullBackOff indicates image acquisition failed and retries are delayed. Check pull events, repository and digest, platform support, authorized registry credentials and reachability from the node. There may be no application log because no process started.

**Interview follow-up**  Why avoid deleting the Pod first?

It can discard local evidence and reproduce the same template failure under a new identity.

### How do you investigate OOMKilled and Pending?

**Syllabus**  30.47  OOMKilled · 30.48  Pending pods

For OOMKilled compare cgroup and host evidence, limits, peak usage, buffer growth, worker count and changes in workload. Distinguish transient bursts, a leak and node pressure. An exit code alone is weaker than the recorded reason. Increasing limits needs actual node headroom and a tested budget.

Pending includes unscheduled Pods and some waiting setup states. Check PodScheduled and events for insufficient requested resources, affinity, taints, volume binding or image pull. A scheduled container waiting for an image needs different action from a Pod with no eligible node.

**Interview follow-up**  What if metrics never reached the memory limit?

A short spike may fall between scrapes. Compare termination events, higher-resolution samples and allocation evidence.

### How would you restore a Service with one usable backend?

**Syllabus**  30.49  Service connectivity failures · 30.50  Containerized application support case study

Trace DNS, Service port, selector, EndpointSlices, Pod readiness, target port, listener binding and applicable network policies from the authorized client path. Check Ingress routing separately. Compare candidate and stable traffic, protect cancellation capacity and freeze expansion while accounting for unconfirmed orders.

**Practice file**  pod-review.py

~~~python
"""Inspect fictional Kubernetes status fragments offline. No cluster access."""
pods = [
    {"metadata":{"name":"adapter-old","labels":{"app":"adapter"}},
     "status":{"phase":"Running","containerStatuses":[
         {"ready":True,"state":{"running":{}},"restartCount":0}]}},
    {"metadata":{"name":"adapter-new","labels":{"app":"adapter"}},
     "status":{"phase":"Running","containerStatuses":[
         {"ready":False,"state":{"waiting":{"reason":"CrashLoopBackOff"}},
          "lastState":{"terminated":{"reason":"OOMKilled","exitCode":137}},
          "restartCount":6}]}},
    {"metadata":{"name":"adapter-extra","labels":{"app":"adapter"}},
     "status":{"phase":"Pending","conditions":[
         {"type":"PodScheduled","status":"False","reason":"Unschedulable",
          "message":"Insufficient memory"}]}},
    {"metadata":{"name":"report","labels":{"app":"report"}},
     "status":{"phase":"Pending","containerStatuses":[
         {"ready":False,"state":{"waiting":{"reason":"ImagePullBackOff"}}}]}}
]

def inspect(pod):
    status = pod["status"]
    # This fixture has one regular container per Pod.
    item = status.get("containerStatuses", [{}])[0]
    current = item.get("state", {}).get("waiting", {}).get("reason")
    previous = item.get("lastState", {}).get("terminated", {}).get("reason")
    blocked = next((c.get("message") for c in status.get("conditions", [])
                    if c["type"] == "PodScheduled" and c["status"] == "False"), None)
    return (pod["metadata"]["name"], current or blocked or status["phase"],
            previous, item.get("ready", False))

for pod in pods:
    print(inspect(pod))
ready = [p["metadata"]["name"] for p in pods
         if p["metadata"]["labels"]["app"] == "adapter" and inspect(p)[3]]
assert ready == ["adapter-old"]
assert inspect(pods[1])[1:3] == ("CrashLoopBackOff", "OOMKilled")
print("Ready adapter candidates in this simplified fixture", ready)
~~~

This offline fixture recognizes four distinct states. The new adapter is backing off after OOM termination. An extra Pod cannot schedule for memory. A separate report image cannot be pulled. Only adapter-old is a ready candidate by this simplified check. Real routing also depends on Pod conditions, readiness gates, termination and EndpointSlices.

**Interview follow-up**  Why is adding replicas an incomplete response?

An unschedulable replica contributes no capacity. More candidates with the same memory profile can worsen pressure. Restore tested capacity and identify the cause before expanding.

### Quick revision

Read Pod conditions, current wait, prior termination, placement and endpoint eligibility as separate evidence.

### Solved practice

**The old adapter sustains 800/s, current arrivals are 950/s and a queue holds 9,000 remaining slots. How long before saturation?**

Hint — Assume constant rates and no other departures.

**Solution**  Backlog grows by 150/s. Remaining space lasts 60 seconds. Activate the approved capacity or admission response immediately. Prioritize cancels and reconcile outstanding orders.

**The report image now pulls successfully but adapter traffic still fails. What has been resolved?**

Hint — Separate unrelated resources.

**Solution**  Only the report workload’s image issue. Recheck the adapter’s memory termination, scheduling and actual ready endpoints. Verify business responses and backlog before closing its incident.

### Further reading

- [Kubernetes — Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes — Debugging applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
- [Kubernetes — Container resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes — Services](https://kubernetes.io/docs/concepts/services-networking/service/)

### Mock interview • The opening release

A later corrected build passes the application tests. In rehearsal a new Pod is Running but not ready. Its current wait is CrashLoopBackOff and the previous termination says OOMKilled. Another replica is Pending with insufficient memory. Old replicas still answer.

#### Scenario • What is your final readiness recommendation?

Hold the rollout. Preserve current and previous logs, events, image, limits, memory high-water marks and the scheduling constraints. Compare replay buffer growth and concurrency against the stable build. Check actual ready EndpointSlices and remaining capacity. Correct measured demand or capacity in rehearsal, then repeat the opening burst with a node unavailable. Require a stable observation window, reconciled outstanding orders, a working cancel path, desk acceptance and a tested rollback before expansion.

**Follow-up**  Does this prove the original C++ abort was an out-of-memory event?

No. These are separate builds and observed failure modes. Keep the original assertion investigation distinct from the later memory-pressure evidence and link them only if a reproducible mechanism establishes causation.
