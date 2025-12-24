# Kubernetes

## DevOps Engineer

#### Q: What problem does Kubernetes solve?

**Answer:**
- Schedules containers onto nodes, keeps desired state (replicas), supports service discovery, scaling, and rolling updates.
- Adds primitives for config/secrets, health checks, and workload identity.

**Follow-ups:**
- What problems are *not* solved by Kubernetes (by default)?

#### Q: Pod vs Deployment vs StatefulSet — when do you use each?

**Answer:**
- Pod: smallest unit; usually not managed directly.
- Deployment: stateless apps; rolling updates; ReplicaSets.
- StatefulSet: stable identity + stable storage; ordered rollout; for stateful workloads.

**Follow-ups:**
- When would you still avoid running databases on Kubernetes?

#### Q: Liveness vs readiness vs startup probes.

**Answer:**
- Readiness: “can receive traffic?” (removes from Service endpoints).
- Liveness: “should be restarted?” (kills container if failing).
- Startup: “give it time to boot” (delays liveness until startup succeeds).

**Follow-ups:**
- What’s a common misconfiguration that causes crash loops?

#### Q: ConfigMap vs Secret — what’s the difference?

**Answer:**
- ConfigMap: non-sensitive config; plain text.
- Secret: intended for sensitive values; still must be protected (RBAC, encryption at rest, external secret stores).
- Both can be mounted as files or injected as env vars.

**Follow-ups:**
- Why are env var secrets riskier than file mounts in some cases?

#### Q: What is a Service, and what types exist?

**Answer:**
- Service is a stable virtual IP/DNS name over changing pods.
- Types: ClusterIP (internal), NodePort, LoadBalancer, ExternalName.
- Ingress typically fronts Services for HTTP routing.

**Follow-ups:**
- How do you preserve client IP?

#### Q: How do you troubleshoot a Pod that can’t start?

**Answer:**
- `kubectl describe pod ...` to see events (image pull, scheduling, mount errors).
- `kubectl logs ...` and `kubectl logs --previous` for crash loops.
- Check resource requests/limits, node capacity, and permissions (RBAC, service account).

**Follow-ups:**
- What does `ImagePullBackOff` usually mean?

#### Q: What are requests and limits, and why do they matter?

**Answer:**
- Requests: scheduler uses them to place pods; guarantees (best-effort depending on QoS class).
- Limits: max allowed usage; CPU throttling; memory OOM kill.
- Right-sizing improves bin packing and reduces noisy neighbor issues.

**Follow-ups:**
- What happens when a container exceeds its memory limit?

## Senior DevOps Engineer

#### Q: How do you design multi-tenant Kubernetes safely?

**Answer:**
- Strong isolation: namespaces + RBAC + admission policy + quotas/limits + network policy.
- Restrict risky features: privileged pods, hostPath, hostNetwork, broad capabilities.
- Separate node pools by trust level; consider per-tenant clusters for strict compliance.

**Follow-ups:**
- What are your “hard no” policies for shared clusters?

#### Q: How do you handle cluster upgrades with minimal disruption?

**Answer:**
- Separate control plane and node upgrades; test in staging.
- Use PDBs, readiness gates, surge capacity; drain nodes safely.
- Validate API deprecations, CRD compatibility, and add-on versions (CNI/CSI/Ingress).

**Follow-ups:**
- What’s your rollback plan if an upgrade breaks networking?

#### Q: Explain the control plane components at a high level.

**Answer:**
- API server: front door; authn/z; stores objects in etcd.
- Controller manager: reconciles desired state (deployments, nodes, endpoints).
- Scheduler: assigns pods to nodes.
- etcd: consistent state store (critical to back up).

**Follow-ups:**
- What should you monitor for etcd health?

#### Q: What’s your approach to policy-as-code in Kubernetes?

**Answer:**
- Use admission control (OPA Gatekeeper/Kyverno) to enforce security and standards.
- Validate manifests in CI (schema, kubeconform), and enforce drift detection (GitOps).
- Provide escape hatches with approval workflows to avoid blocking delivery.

**Follow-ups:**
- How do you keep policies from becoming “too rigid”?


