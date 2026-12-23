# Security self-assessment

## Self-assessment outline

### Table of contents

- [Metadata](#metadata)
  - [Security links](#security-links)
- [Overview](#overview)
  - [Actors](#actors)
  - [Actions](#actions)
  - [Background](#background)
  - [Goals](#goals)
  - [Non-goals](#non-goals)
- [Self-assessment use](#self-assessment-use)
- [Security functions and features](#security-functions-and-features)
- [Project compliance](#project-compliance)
- [Secure development practices](#secure-development-practices)
- [Security issue resolution](#security-issue-resolution)
- [Appendix](#appendix)

### Metadata

|                   |                                                                                                                                                                                                                   |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Assessment Stage  | Complete                                                                                                                                                                                                          |
| Software          | Many repositories under https://github.com/kubewarden. The four components live in [adm-controller](https://github.com/kubewarden/adm-controller), [network-enforcer](https://github.com/kubewarden/network-enforcer), [runtime-enforcer](https://github.com/kubewarden/runtime-enforcer) and [sbomscanner](https://github.com/kubewarden/sbomscanner). See the full breakdown [here](https://github.com/kubewarden/community?tab=readme-ov-file#repositories). |
| Security Provider | Yes                                                                                                                                                                                                               |
| Languages         | Rust, Go and C for the main components (C is for the Runtime Enforcer's eBPF programs). Rust, Go, Rego, CEL, or any language that compiles to WebAssembly, for Admission Controller policies.                   |
| SBOM              | All Kubewarden [deliverables](https://docs.kubewarden.io/reference/artifacts) are accompanied with SBOM artifacts, shipped in their GitHub release and included in their OCI artifacts as layers when applicable. |

#### Security links

| Doc                                      | URL                                                                                                                                           |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Security overview                         | [SECURITY.md](https://github.com/kubewarden/.github/blob/main/SECURITY.md)                                                                    |
| Security disclosure                       | [SECURITY.md](https://github.com/kubewarden/community/blob/main/SECURITY.md#reporting-a-vulnerability), https://docs.kubewarden.io/disclosure |
| Security file                              | [SECURITY.md](https://github.com/kubewarden/.github/blob/main/SECURITY.md)                                                                    |
| Admission Controller security hardening   | https://docs.kubewarden.io/admission-controller/latest/en/howtos/security-hardening/security-hardening.html |
| Admission Controller threat model          | https://docs.kubewarden.io/admission-controller/latest/en/reference/threat-model.html                                                        |
| Network Enforcer threat model              | https://docs.kubewarden.io/network-enforcer/0.6/en/reference/threat-model.html |
| Network Enforcer trust boundaries          | https://docs.kubewarden.io/network-enforcer/latest/en/explanations/architecture.html#_trust_boundaries |
| Network Enforcer known limitations         | https://docs.kubewarden.io/network-enforcer/latest/en/reference/known_limitations.html                                                        |
| Runtime Enforcer threat model              | https://docs.kubewarden.io/runtime-enforcer/0.13/en/reference/threat-model.html |
| Runtime Enforcer trust boundaries          | https://docs.kubewarden.io/runtime-enforcer/latest/en/explanations/architecture.html#_trust_boundaries |
| Runtime Enforcer known limitations         | https://docs.kubewarden.io/runtime-enforcer/latest/en/reference/known_limitations.html                                                        |
| SBOM Scanner threat model                  | https://docs.kubewarden.io/sbom-scanner/1.0/en/reference/threat-model.html |
| SBOM Scanner trust boundaries              | https://docs.kubewarden.io/sbom-scanner/latest/en/explanations/architecture.html#_trust_boundaries |
| Verification of signatures and provenance  | [Admission Controller](https://docs.kubewarden.io/admission-controller/latest/en/tutorials/verifying-kubewarden.html), [Network Enforcer](https://docs.kubewarden.io/network-enforcer/latest/en/tutorials/verifying-network-enforcer.html), [Runtime Enforcer](https://docs.kubewarden.io/runtime-enforcer/latest/en/tutorials/verifying-runtime-enforcer.html), [SBOM Scanner](https://docs.kubewarden.io/sbom-scanner/latest/en/tutorials/verifying-sbom-scanner.html) |

### Overview

Kubewarden is a Kubernetes security platform with four independent components.
The Admission Controller aims to be a universal policy engine for Kubernetes.
You can write its policies in any language that compiles to WebAssembly.
The Network Enforcer learns traffic patterns and turns them into network policies.
The Runtime Enforcer stops unwanted processes from starting inside containers.
The SBOM Scanner finds vulnerabilities in images, workloads and nodes.

#### Background

Kubewarden began as a universal policy engine for Kubernetes, to simplify the
adoption of policy-as-code in cloud-native environments. The **Admission
Controller** lets you write and enforce policies that govern the behavior and
security of Kubernetes clusters. Its differentiator is the use of WebAssembly
(Wasm) as the language of choice for policies.

Using WebAssembly lets policy authors write policies in their preferred
programming language, as long as it compiles to Wasm, and keep their own
tools and workflows. Kubewarden policies are shipped in OCI registries,
because WebAssembly modules have first-class support as OCI artifacts. In
addition, policies run inside a WebAssembly sandbox, which gives an extra
layer of isolation. This means that policy users do not need to learn a new
domain-specific language: they can reuse an existing one, such as Rego, or
write policies in a general-purpose language.

The platform has grown to cover more of the Kubernetes security lifecycle:

- The **Network Enforcer** discovers network traffic inside a cluster and
  turns the observed pattern into Kubernetes `NetworkPolicy` or Istio
  `AuthorizationPolicy` objects, enforced by Cilium, Calico or Istio ambient
  mode.
- The **Runtime Enforcer** uses eBPF to stop a process from starting inside a
  container when the process is not on the allow list for that workload. The
  check runs in the kernel, before the process starts.
- The **SBOM Scanner** scans container images in registries, running
  workloads and cluster nodes. It generates a Software Bill of Materials
  (SBOM) for each one, and scans the stored SBOM for vulnerabilities. When the
  vulnerability database changes, it rescans the stored SBOM without pulling
  the image again.

The Network Enforcer and the Runtime Enforcer share one pattern: Learn, then
Monitor, then Protect. A workload starts in Learn, where nothing is blocked.
You promote it to Monitor, where a violation is reported but not blocked.
Then you move it to Protect, where a violation is blocked. The SBOM Scanner
does not block anything. It reports vulnerabilities for you to act on.

The project aims to cater to various personas involved in Kubernetes
management, from policy authors and cluster operators to platform engineers
and integrators, by providing a comprehensive solution for admission control,
network policy, process allow-listing, vulnerability management and
compliance auditing in Kubernetes environments.

#### Actors

From a security perspective, the key technical actors are grouped below.
Shared actors interact with every component. The rest are specific to one
component, because that is where they are isolated: each one runs under its
own Service Account, with the smallest set of permissions that it needs, and
no component shares credentials with another.

**Shared actors**

1. **Kubernetes API Server**: every component extends it with Kubernetes
   Custom Resources. The Admission Controller and the SBOM Scanner also
   register webhooks against it. The Network Enforcer and the Runtime
   Enforcer register `ValidatingAdmissionPolicy` objects instead, which the
   API server evaluates on its own, with no webhook to keep available.
2. **cert-manager**: issues and renews the TLS certificates of the Network
   Enforcer, the Runtime Enforcer and the SBOM Scanner. It is a required
   prerequisite for these three components. The Admission Controller manages
   its own certificates and does not depend on cert-manager.
3. **OCI Registry**: stores and distributes Wasm policies for the Admission
   Controller. The SBOM Scanner also reads container images from an OCI
   registry to scan them, with credentials scoped to the namespace of each
   `Registry` resource.
4. **OpenTelemetry stack** (optional): every component can export metrics and
   traces to it.

**Admission Controller actors**

1. **Kubewarden Controller**: manages Kubewarden Custom Resources, sets up
   secure communication via TLS between components, and translates
   Kubewarden's configuration into Kubernetes resources.
2. **PolicyServer** (several): receives and validates Kubernetes admission
   requests by executing Kubewarden policies. It runs as a separate
   Deployment and communicates with the Kubernetes API server via webhooks.
   Each PolicyServer uses its own ServiceAccount.
3. **Policies** in WebAssembly: isolated Wasm modules containing validation
   or mutation logic, performing context-aware calls of the cluster, executed
   in a sandboxed environment within the PolicyServer. A context-aware policy
   must declare the resources it reads; the PolicyServer blocks access to any
   resource that is not declared.
4. **Audit Scanner**: a CronJob that independently inspects cluster resources
   to identify policy violations, operating separately from the admission
   control flow. It creates synthetic requests that are evaluated by the
   PolicyServers. The results are saved into PolicyReport resources.
5. **kwctl** CLI utility: a command-line tool to work with policies outside
   the cluster. It pulls and pushes policies from and to OCI registries,
   verifies policy signatures with Sigstore, inspects policy metadata, runs
   policies outside the cluster, and scaffolds YAML manifests for Kubewarden
   CRs.
6. **Certificate Authority and TLS certificates**: generated and managed by
   the Kubewarden Controller to secure communication between components,
   with an expiry of one year by default, renewed automatically.
7. **Policy Reporter and its UI** (optional): a separate interface for
   visualizing PolicyReports, giving insight into compliance status and
   policy violations.

**Network Enforcer actors**

1. **Controller**: a Deployment with leader election on by default. Only the
   leader writes resources. It reads observed network flows and writes
   `WorkloadNetworkPolicyProposal` and `WorkloadNetworkPolicy` custom
   resources. Once a proposal is promoted, it writes native `NetworkPolicy`
   or Istio `AuthorizationPolicy` objects, cluster-wide.
2. **Network provider**: Cilium, Calico or Istio ambient mode. It enforces
   the policies that the controller writes. If the controller stops, already
   written policies stay in effect, because enforcement does not depend on
   the controller.
3. **Flow sources**: Hubble Relay (Cilium), Goldmane (Calico), or the Network
   Enforcer's per-node ztunnel log reader (Istio). For Istio, the controller
   collects events from the log reader over gRPC with mutual TLS by default.
   For Cilium or Calico, the chart can grant the controller access to the
   specific Secret that holds the provider's TLS credentials.
4. **Two `ValidatingAdmissionPolicy` objects**: one restricts the promote
   label on a proposal to `monitor` or `protect`; the other blocks changes to
   a proposal's owner reference. Both fail closed.

**Runtime Enforcer actors**

1. **Controller**: a Deployment with leader election on by default. It owns
   `WorkloadPolicy` and `WorkloadPolicyProposal` custom resources. It does not
   load eBPF programs itself.
2. **Agent**: a DaemonSet, one Pod per node. It loads eBPF programs into the
   kernel and plugs into the container runtime (containerd or CRI-O) through
   the Node Resource Interface (NRI). It is the only actor that loads a
   policy into the kernel. It needs the `BPF`, `PERFMON`, `SYS_RESOURCE` and
   `SYS_PTRACE` capabilities and `hostPID`, but it is not a privileged
   container.
3. **`ValidatingAdmissionPolicy`**: protects the `runtimeenforcer.kubewarden.io/policy`
   label. This label names the `WorkloadPolicy` that applies to the Pod.
   Users cannot add, remove, or change the label after the Pod exists.
4. **kubectl plugin and `wpgen`**: CLI tools. The kubectl plugin manages the
   life cycle of a policy. `wpgen` drafts a `WorkloadPolicy` from container
   images, before the workload runs.

**SBOM Scanner actors**

1. **Controller**: manages the `Registry` and `WorkloadScanReport`
   resources, and the cluster-scoped configuration resources
   (`WorkloadScanConfiguration`, `NodeScanConfiguration`, `VEXHub`,
   `NodeScanJob`). It is the only Service Account that can write a
   `WorkloadScanReport` or a managed `Registry`; a webhook and a storage
   admission plugin enforce this. It cannot read Secrets.
2. **Storage component**: an aggregated API server, registered with an
   `APIService`. It stores SBOMs and vulnerability reports outside etcd, and
   delegates authentication and authorization to the Kubernetes API server.
3. **Worker**: pulls jobs from a queue and scans container images and SBOMs.
   For a private registry, a Kubernetes Secret stores the registry's credentials.
   The `Registry` resource refers to that Secret in its own namespace. The worker
   reads the credentials from the Secret to pull private images. Its Service
   Account is the only one in the scanner with permission to read Secrets.
   It needs cluster-wide `get` permission because it scans images for teams in
   different namespaces.
4. **Node worker**: a DaemonSet, deployed when node scanning is on. It runs
   as root with the `DAC_READ_SEARCH` capability and a read-only mount of the
   host root. It has no host network and no host PID namespace.
5. **NATS** (with JetStream): the message broker between the controller, the
   storage component and the workers. All components authenticate to it with
   mutual TLS.
6. **PostgreSQL**: stores SBOMs and vulnerability reports. The chart deploys
   it with the CloudNativePG operator by default; you can use an external
   instance instead.
7. **Vulnerability database and VEX hubs**: external dependencies. The
   project pulls Trivy databases from Aqua Security, and seeds two `VEXHub`
   resources (Rancher and Aqua Security) that suppress vulnerabilities marked
   as not exploitable.
8. **MCP server** (optional, off by default): uses Basic Auth and TLS.

Each in-cluster actor runs in its own Deployment, DaemonSet or StatefulSet, with a
degree of isolation that contributes to the security posture of the project.

#### Actions

Here are the key actions and interactions between Kubewarden actors, focusing
on security checks and sensitive data handling. The Admission Controller
actions are described step by step. The other three components are
summarized here; see the linked documentation and the [General Technical
Review](https://github.com/kubewarden/community/blob/main/general-technical-questions.md)
for the full detail.

**Admission Controller**

1. Deploying the stack:
   Installing the `admission-controller` Helm chart, which installs the CRDs,
   the controller, the audit scanner and a default PolicyServer. Configuration
   can be used for production deployments (the controller can create
   PodDisruptionBudgets, affinity, limits, set the recommended policies in
   enforce mode, mutual TLS with the API server and within components, etc).
2. Access Control:
   The Kubewarden controller and PolicyServers come with sane RBAC by
   default. PolicyServers by default have a ServiceAccount with read-only
   access for the context-aware feature. The Kubewarden operator controls
   what [a policy can
   access](https://docs.kubewarden.io/admission-controller/latest/en/explanations/context-aware-policies.html)
   via that ServiceAccount. The Audit Scanner feature can also be fine-tuned.
3. Handling of Certificate Authorities and certificates:
   - Upon first install, the `admission-controller` Helm chart creates the
     Certificate Authority that the controller uses to register webhooks
     against the API server.
   - The controller generates and manages the TLS certificates for secure
     communication between components, with an expiry of one year,
     configurable.
   - The Certificate Authority and certificates are renewed and propagated
     automatically by the controller.
   - The project supports custom CAs, configured via the PolicyServer spec
     and via `sources.yaml` for `kwctl` and the PolicyServers.
4. The controller reconciles the desired PolicyServers:
   1. Instantiate a PolicyServer Deployment.
   2. Create or update the ConfigMap that lists the policies bound to that
      PolicyServer.
   3. The policy-server binary downloads all policies from the OCI registry,
      optionally verifying their Sigstore signatures.
   4. The policy-server binary validates each policy's settings by invoking
      its `validate_setting` function.
   5. The policy-server binary spawns a pool of worker threads to evaluate
      requests.
   6. The policy-server binary starts an HTTPS server and reports readiness.
   7. Once ready, the controller updates the PolicyServer status and
      creates or updates the `ValidatingWebhookConfiguration` and
      `MutatingWebhookConfiguration` objects that point to it.

   Updates roll out via a Kubernetes rolling update: the webhooks keep
   pointing at the old Deployment until the new one is ready.
5. Generating a YAML manifest from a Wasm policy:
   `kwctl` pulls the Wasm module from the OCI registry, verifies its
   Sigstore signature, and scaffolds a YAML manifest. You apply it with
   `kubectl apply`.
6. Policy execution for admission control:
   1. The Kubernetes API Server sends an admission request to the
      policy-server binary via a webhook.
   2. The policy-server validates the request format and authenticity.
   3. The policy-server executes the relevant Wasm policies in a sandbox. A
      mutating policy returns a changed admission request.
   4. The policy-server returns the admission decision: accept or reject.
7. Policy execution for context-aware calls:
   Same as above, except the policy-server queries the API server to learn
   the state of the cluster, through the ServiceAccount of the PolicyServer
   (read-only by default). A query for a resource that the policy did not
   declare is blocked and reported to administrators.
8. Audit Scanning:
   1. The Audit Scanner CronJob triggers, creating a Pod that runs the
      audit-scanner binary.
   2. The audit-scanner queries the cluster and creates tuples of resources
      and the policies that apply to them.
   3. It queries the cluster via its own ServiceAccount, by default bound to
      the `view` ClusterRole and an `audit-scanner-cluster-role` with
      read-write access to Kubewarden resources and PolicyReports.
   4. It creates [synthetic
      requests](https://docs.kubewarden.io/admission-controller/latest/en/explanations/audit-scanner/index.html)
      and sends them to the PolicyServers.
   5. It saves the results into PolicyReports from the openreports.io
      project, deleting old PolicyReports first on each run.
9. Secure Communication:
   The controller generates and manages TLS certificates. Components use
   them for encrypted communication. You can enable mutual TLS, or use
   NetworkPolicies and a CNI, for authentication and encryption.
10. Monitoring and Reporting:
    The Policy Reporter UI collects data from PolicyReports and presents
    compliance status and policy violations in a read-only interface.

**Network Enforcer**

1. Learn: the controller reads the network flows that the provider reports
   and writes a `WorkloadNetworkPolicyProposal` per workload. Nothing is
   blocked.
2. Promote: a namespace owner reviews a proposal and sets a label to promote
   it to `monitor` or `protect`. Two `ValidatingAdmissionPolicy` objects
   guard this step: one restricts the label value, the other blocks changes
   to the proposal's owner reference.
3. Monitor: the controller writes the native policy objects, but violations
   are only reported, not blocked.
4. Protect: the controller writes the same objects in enforcing mode. The
   CNI or the mesh blocks traffic that does not match, and reports the
   violation. If the controller is down, already written policies stay
   enforced; only the Learn and Monitor phases pause.

See the [Network Enforcer
architecture](https://docs.kubewarden.io/network-enforcer/latest/en/explanations/architecture.html)
and [quickstart](https://docs.kubewarden.io/network-enforcer/latest/en/quickstart.html).

**Runtime Enforcer**

1. Learn: the agent records which binaries start inside a Pod, at the
   container level, and the controller writes a `WorkloadPolicyProposal`.
2. Promote: an application team reviews the proposal and sets a label to
   promote it. A `ValidatingAdmissionPolicy` makes the policy label on a
   running Pod immutable.
3. Monitor: any process is allowed to start, but a violation is reported.
4. Protect: the agent blocks a process that is not on the allow list, before
   it starts, and reports the violation. A Pod that references a missing
   policy does not start, unless `agent.nriFailopen=true` is set.

See the [Runtime Enforcer
architecture](https://docs.kubewarden.io/runtime-enforcer/latest/en/explanations/architecture.html)
and [quickstart](https://docs.kubewarden.io/runtime-enforcer/latest/en/quickstart.html).

**SBOM Scanner**

1. You create a `Registry` resource, with credentials read from a Secret in
   the same namespace. Cross-namespace Secret references are not permitted.
2. You create a `ScanJob`, or a scan runs on the interval set on a
   `WorkloadScanConfiguration` or `NodeScanConfiguration`.
3. A worker pulls the job, generates an SBOM for the image or node, and
   stores it through the storage component.
4. The worker scans the stored SBOM against the vulnerability database and
   VEX hubs, and writes a `WorkloadScanReport`.
5. When the vulnerability database changes, the stored SBOM is rescanned
   without pulling the image again, so results stay current.

See the [SBOM Scanner
architecture](https://docs.kubewarden.io/sbom-scanner/latest/en/explanations/architecture.html)
and [quickstart](https://docs.kubewarden.io/sbom-scanner/latest/en/quickstart.html).

#### Goals

Kubewarden intends to:

- Show administrators which network flows violate policy and which processes the
  Runtime Enforcer blocks. Report known vulnerabilities in images that workloads
  use. Report admission policy violations, including those in existing resources.
- Cover the Kubernetes security lifecycle with independent components:
  admission control (Admission Controller), network policy (Network
  Enforcer), process allow-listing (Runtime Enforcer) and vulnerability
  management (SBOM Scanner). You install only the components you need.
- Be the Universal Policy Engine for Kubernetes by simplifying adoption of
  Policy as Code in cloud-native environments. Provide security hardening,
  continuous compliance auditing, and resource optimization for Kubernetes
  clusters.
- Enable writing Admission Controller policies in any programming language
  that compiles to WebAssembly.
  - Allow reuse of policies from other policy engines without rewriting
    them. For example, reusing Rego policies from OPA & Gatekeeper, Kubernetes
    `ValidatingAdmissionPolicy` CEL expressions, or the experimental
    `kyverno-dsl-policy` policy.
  - Distribute policies using OCI-compliant registries.
  - Provide a stable API for policy development, and SDKs for popular
    languages.
- Enhance security by verifying policies using SLSA and Sigstore, as well as
  Kubernetes resources.
- Give the Network Enforcer and the Runtime Enforcer a Learn, Monitor, Protect
  path, so you observe a workload before you enforce anything against it.
- Enforce process allow-listing in the kernel with the Runtime Enforcer, so a
  disallowed process never starts, instead of being detected afterward.
- Give the SBOM Scanner a single source of truth per image and node, so a
  vulnerability database update rescans stored data instead of re-pulling
  every image.
- Cater to various personas in an organization, including Policy Users,
  Policy Developers, Policy Distributors, Cluster Operators, Platform
  Engineers and Kubewarden Integrators.
- Foster transparency, collaboration, and improvement through CNCF
  membership and an open-source community.
- Maintain a collection of useful policies, shipped via ArtifactHub.
- Be able to run policies and the policy-server binary outside the cluster
  (see ["raw policies"](https://docs.kubewarden.io/admission-controller/latest/en/howtos/raw-policies.html)).

#### Non-goals

Kubewarden does not intend to:

- Replace Kubernetes built-in security features, but complement them:
  - The Admission Controller provides migration from PSPs, and can reuse
    `ValidatingAdmissionPolicy` CEL policies with its `cel-policy`. Its
    policies can mutate requests, while Pod Security Admission cannot.
  - The Network Enforcer writes native `NetworkPolicy` and Istio
    `AuthorizationPolicy` objects; it does not replace the CNI or the mesh
    that enforces them.
  - The Runtime Enforcer blocks process execution with eBPF; it is not a
    general intrusion-detection system, and it does not replace container
    runtime isolation (namespaces, cgroups) provided by the kernel and the
    container runtime.
  - The SBOM Scanner reports vulnerabilities; it does not patch them or
    replace a registry's own scanning features.
- Provide host system protection of clusters, beyond the read-only host
  access that the Runtime Enforcer agent and the SBOM Scanner node worker use
  to do their job.
- Provide infinite policy execution flexibility. To prevent denial-of-service
  attacks, Admission Controller policy processing times are limited.

Each component also documents its own non-goals in detail:

- [Admission Controller non-goals](https://docs.kubewarden.io/admission-controller/latest/en/use-cases.html#_non_goals)
- [Network Enforcer non-goals](https://docs.kubewarden.io/network-enforcer/latest/en/use-cases.html#_non_goals)
- [Runtime Enforcer non-goals](https://docs.kubewarden.io/runtime-enforcer/latest/en/use-cases.html#_non_goals)
- [SBOM Scanner non-goals](https://docs.kubewarden.io/sbom-scanner/latest/en/use-cases.html#_non_goals)

### Self-assessment use

This self-assessment is created by the Kubewarden team to perform an internal
analysis of the project's security. It is not intended to provide a security
audit of Kubewarden, or function as an independent assessment or attestation
of Kubewarden's security health.

This document serves to provide Kubewarden users with an initial
understanding of Kubewarden's security, where to find existing security
documentation, Kubewarden's plans for security, and a general overview of
Kubewarden security practices, both for the development of Kubewarden and the
security of Kubewarden.

This document provides the CNCF TAG-Security with an initial understanding of
Kubewarden to assist in a joint assessment, necessary for projects under
incubation. Taken together, this document and the joint assessment serve as a
cornerstone for if and when Kubewarden seeks graduation and prepares for a
security audit.

### Security functions and features

Depending on the role, we differentiate our components between "core",
"infra", "policies", "SDKs", etc. See the
[README.md](https://github.com/kubewarden/community/blob/main/README.md#repositories)
on this repository.

We also define different
[statuses](https://github.com/kubewarden/community/blob/main/REPOSITORIES.md#status)
to signify maturity for our components and repositories in the
[README.md](./README.md) of this repository.

Critical ["core"
components](https://github.com/kubewarden/community/blob/main/README.md#core)
comprise the Kubewarden stack: the Admission Controller, the Network
Enforcer, the Runtime Enforcer and the SBOM Scanner. Each component has a
threat model. The Admission Controller uses the Kubernetes SIG Security
Admission Control Threat Model as its basis. See [Security links](#security-links)
for the four models.

#### Critical security features

- **Admission Controller**: the WebAssembly sandbox isolates a policy from
  the host and from other policies. A context-aware policy can read only the
  resources it declares.
- **Network Enforcer**: the controller never blocks traffic on its own; it
  only writes native policy objects, and the CNI or the mesh enforces them.
  Promotion from Learn to Protect needs an explicit label, guarded by a
  `ValidatingAdmissionPolicy`.
- **Runtime Enforcer**: the agent enforces in the kernel, before a process
  starts, so there is no window where a disallowed process runs. The agent
  fails closed by default: a Pod that references an unknown policy does not
  start.
- **SBOM Scanner**: only the worker Service Account can read Secrets, and
  only to fetch `Registry` credentials. Only the controller Service Account
  can write a `WorkloadScanReport` or a managed `Registry`. The storage
  component delegates authentication and authorization to the Kubernetes API
  server.

#### Security-relevant configuration

These configuration values loosen security defaults. None takes effect
unless you set it.

- **Admission Controller**: `insecureSources`, to pull policies from an
  untrusted or plain-text registry.
- **Network Enforcer**: `controller.provider.cilium.tls.mode=insecure`, to
  connect to Hubble Relay in plain text.
- **Runtime Enforcer**: `agent.nriFailopen=true`, to let a Pod start even
  when it references an unknown policy.
- **SBOM Scanner**: `spec.insecure: true` on a `Registry`, to skip TLS
  certificate verification; `mcp.disableTLS=true`, to serve the MCP server
  over plain HTTP.

The rest of the components listed in the README are security relevant, for
example policies maintained by the Kubewarden team. They are part of the
threat modeling with lowered expectations, because they run inside the
WebAssembly sandbox.

On "policies" components, one should make a special mention of those
implementing DSLs whose attack surface is greater. To date, these are the
`cel-policy` and the `kyverno-dsl-policy`.

Other components such as "policies SDKs", "policy templates" and "special"
helpers are not consumed when deploying Kubewarden.

Nevertheless, all components ("core", "policies", "policies SDKs", "policy
templates", "special", and others) receive maintenance according to their
status.

### Project compliance

To date, we have not formally certified Kubewarden against any security
standard (such as PCI-DSS, COBIT, ISO, GDPR, etc.).

However, policies from our catalog can help certify other workloads in
Kubernetes clusters. Some policies ship with metadata annotations in the
form `io.kubewarden.policy.standards.*` (for example, [`io.kubewarden.policy.
standards.soc2-type-i:
soc2-type-i.2.1.1`](https://github.com/kubewarden/rego-policies-library/blob/main/policies/ControllerAffinityNodeSelector/metadata.yml#L29)).
`kwctl` turns these annotations into Kubernetes annotations when it
scaffolds the custom resource.

### Secure development practices

#### Development Pipeline

For our "core" stable components, our "policy" stable components (see the
previous "Security functions and features" section), plus others on a
best-effort basis, we ensure the following.

Our development pipeline targets [SLSA Build Level 3](https://slsa.dev/spec/v1.2/build-requirements):

- Build platforms and pipelines run on dedicated infrastructure, where one
  run cannot influence another, and the pipeline is tamper-proof.
- Every container image of the four components, every Helm chart and every
  binary ships with a digitally signed, immutable artifact and a provenance
  attestation. The [policies release workflow](https://github.com/kubewarden/policies/blob/main/.github/workflows/release.yml)
  signs the Wasm policy in the registry and attaches a signed SBOM to each
  GitHub release. The workflow does not emit a build provenance attestation
  for the policy.

In addition, we provide a Software Bill of Materials for our deliverables.

The component repositories and `helm-charts` require signed commits. We also
require a Developer Certificate of Origin. At least one maintainer must review
and merge each pull request.
We strive for roughly 70% code [test
coverage](https://app.codecov.io/github/kubewarden/) on our main
repositories. CodeQL scans all four core component repositories.
`zizmor` lints the GitHub Actions workflows of all components. OpenSSF Scorecard
publishes a result for the [Admission Controller repository](https://scorecard.dev/viewer/?uri=github.com/kubewarden/adm-controller).
We adhere to OpenSSF best practices. We
create ["tech-debt"
issues](https://github.com/orgs/kubewarden/projects/6/views/9) and work on at
least one per sprint. We use Renovate and Updatecli, together with GitHub's
dependency scanning and language-specific tools (`cargo-audit` for Rust,
`govulncheck` for Go), to track and update dependencies and catch known
vulnerabilities automatically.

We use as few GitHub Actions as possible. We review the actions we add and
[audit the actions we use](https://github.com/kubewarden/adm-controller/issues/1057).

### Communication Channels.

Our channels are linked in docs.kubewarden.io, kubewarden.io, and in the
[./README.md] under this repository:

- Slack: [#kubewarden](https://kubernetes.slack.com/archives/kubewarden) and [#kubewarden-dev](https://kubernetes.slack.com/archives/kubewarden-dev).
- GitHub discussions in this repository.
- Maintainers mailing list: `cncf-kubewarden-maintainers`, followed by `@`, followed by `lists.cncf.io`

Communication:

- Internal. By default and when possible, team members strive to communicate
  in the open channels.
- Inbound. Users and prospective users get in contact with us via the Slack
  channels and our monthly Kubewarden Office calls.
- Outbound. We post announcements on the `#kubewarden` Slack channel, and we
  publish several blog posts per month under https://kubewarden.io/blog.

### Ecosystem

#### Kubernetes integration

The Admission Controller, Network Enforcer, Runtime Enforcer and SBOM
Scanner each install through their own Helm chart, which installs their CRDs
and workloads.

#### Network providers

The Network Enforcer runs on top of Cilium, Calico or Istio ambient mode. It
reports flows through Hubble Relay, Goldmane, or ztunnel access logs.

#### Container runtime integration

The Runtime Enforcer plugs into containerd or CRI-O through the Node
Resource Interface (NRI), and into the kernel through eBPF.

#### Certificates and storage

cert-manager issues and rotates certificates for the Network Enforcer, the
Runtime Enforcer and the SBOM Scanner. The SBOM Scanner needs PostgreSQL.
You can use CloudNativePG to deploy PostgreSQL or supply your own PostgreSQL
instance. The SBOM Scanner chart also includes NATS with JetStream.

#### Vulnerability data

The SBOM Scanner pulls Trivy vulnerability databases from Aqua Security, and
supports VEX (Vulnerability Exploitability eXchange), KEV and EPSS to reduce
false positives and prioritize vulnerabilities.

#### OpenTelemetry integration

Kubewarden components expose metrics and tracing via OpenTelemetry
endpoints.

#### GitOps

Each Kubewarden component supports GitOps. You can keep its Helm and Kubernetes
configuration in Git and use a GitOps tool to apply changes to the cluster.
Kubewarden documentation lists ArgoCD, Flux and Fleet how-tos.

### Security issue resolution

- Responsible Disclosures Process. This is specified both in the
  [SECURITY.md](https://github.com/kubewarden/.github/blob/main/SECURITY.md) file in this repository and in
  https://docs.kubewarden.io/disclosure.

- Vulnerability Response Process. Specified in the
  [SECURITY.md](https://github.com/kubewarden/.github/blob/main/SECURITY.md) file in this repository under "Reporting a vulnerability".

- Incident Response. Specified in the
  [SECURITY.md](https://github.com/kubewarden/.github/blob/main/SECURITY.md) file in this repository under "Security Patch
  Policy, Dependency Policy".

### Appendix

#### Known Issues Over Time

We use GitHub to manage security advisories. Each repository lists its public
advisories on GitHub:

- [Admission Controller](https://github.com/kubewarden/adm-controller/security/advisories)
- [Network Enforcer](https://github.com/kubewarden/network-enforcer/security/advisories)
- [Runtime Enforcer](https://github.com/kubewarden/runtime-enforcer/security/advisories)
- [SBOM Scanner](https://github.com/kubewarden/sbomscanner/security/advisories)
- [Helm charts](https://github.com/kubewarden/helm-charts/security/advisories)
- [Policy catalog](https://github.com/kubewarden/policies/security/advisories)

#### OpenSSF Best Practices

Kubewarden passes the [Open SSF Best Practices](https://www.bestpractices.dev/en):
https://www.bestpractices.dev/en/users/23101

Kubewarden is also in
[CLOMonitor](https://clomonitor.io/projects/cncf/kubewarden), and we strive
for 100% coverage.

#### Adopters and personas

See [ADOPTERS.md](./ADOPTERS.md) for a list of Kubewarden adopters.
The personas pages explain who uses each component and what they do:

- [Admission Controller](https://docs.kubewarden.io/admission-controller/latest/en/personas.html)
- [Network Enforcer](https://docs.kubewarden.io/network-enforcer/latest/en/personas.html)
- [Runtime Enforcer](https://docs.kubewarden.io/runtime-enforcer/latest/en/personas.html)
- [SBOM Scanner](https://docs.kubewarden.io/sbom-scanner/latest/en/personas.html)

#### Related Projects / Vendors

We maintain a comparison documentation page. Currently, it compares
[Kubewarden and OPA
Gatekeeper](https://docs.kubewarden.io/explanations/comparisons/opa-comparison).

For Vendors, see the [enterprise](https://docs.kubewarden.io/enterprise) page.
