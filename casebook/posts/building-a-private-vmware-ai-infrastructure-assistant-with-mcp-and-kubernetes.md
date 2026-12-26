---
kind: lab
title: Building a Private VMware AI Infrastructure Assistant with MCP and Kubernetes
date: 2026-12-26
problem: Traditional VMware infrastructure management requires navigating multiple interfaces and manually collecting information across ESXi hosts and vCenter environments.
solution: Developed a privately hosted AI infrastructure assistant using the Model Context Protocol, Qwen 3.5, pyVmomi, Kubernetes and Longhorn, with secure connectivity, persistent conversations and execution metrics.
tags:
  - VMware
  - Kubernetes
  - MCP
  - Qwen
  - Longhorn
  - AI Agents
video: ''
draft: true
---

I wanted to find out whether I could use a locally hosted LLM to interact with my VMware infrastructure instead of manually navigating the vSphere Client or writing a new script for every inventory question.

The goal was not to build an autonomous infrastructure administrator. I wanted a read-only assistant that could answer questions using actual infrastructure data, with enough visibility to understand how an answer was generated. More importantly, I wanted to run the complete stack inside my own homelab.

I started with the existing VMware ESXi MCP project and extended the integration into \*\*NUCLAB AI Agent v0.5\*\*, with a FastAPI web interface, a locally hosted Qwen model, two VMware API endpoints and a Kubernetes-based deployment.

This article records the build and validation completed on 26 December 2026. One inventory orchestration issue remains open; I have included it rather than presenting a fully successful production rollout.

\## 1. The architecture

My Kubernetes cluster, called \`master45-gpu\`, combines VMware-hosted Kubernetes nodes and an Apple Silicon worker running inside Lima. I separated the inference service, the infrastructure tools and the AI application so that each component could be deployed and tested independently.

![Architecture of NUCLAB AI with Qwen inference, VMware MCP and Longhorn storage\](assets/01-nuclab-architecture.png)

\*Figure 1 — The target deployment architecture reached in the lab. Storage replica placement is a configured design; the successful portability test is described below.\*

| Component | Implementation |

|---|---|

| Control plane | master-45, AMD64 |

| Application worker | worker-46, AMD64 |

| Inference worker | lima-worker6-mac, ARM64 |

| Kubernetes | v1.30.14, containerd 2.4.3, Calico |

| LLM | Qwen 3.5 4B, Q4_K_M GGUF, llama.cpp |

| Infrastructure tools | VMware Live MCP v2.0.0, pyVmomi |

| AI application | Python, FastAPI, Uvicorn, NUCLAB AI v0.5 |

| Persistent memory | SQLite |

| Kubernetes storage | Longhorn v1.10.5 |

| Trust and authentication | Internal CA, NGINX TLS proxy, bearer token, service accounts |

The Model Context Protocol (MCP) provides the interface between the AI application and the VMware tools. The model can propose a tool call; the application decides whether the call is permitted, executes it, and returns the tool result to the model. VMware credentials remain on the MCP side rather than being given to the model.

\## 2. Developing and validating the VMware MCP integration

I initially cloned [uldyssian-sh/vmware-esxi-mcp\](https://github.com/uldyssian-sh/vmware-esxi-mcp) as the starting project. The first challenge was not VMware at all — it was Python package management.

The system Python was externally managed (PEP 668), so I created a virtual environment. The initial requirements also included \`pyVim>=8.0.0\`, which could not be resolved by pip. The VMware \`pyVim.connect\` module is supplied by \`pyvmomi\`; a separate \`pyVim\` package with that version constraint was unnecessary.

Another issue surfaced after installing MCP SDK 2.4.1. The older \`FastMCP\` import no longer worked in that SDK, so the live MCP implementation used \`MCPServer\` from \`mcp.server.mcpserver\` instead. I checked the installed API signatures rather than assuming that examples for a different SDK version would work.

The direct pyVmomi test was an important foundation. I first fixed a certificate chain trust error, then an IP address mismatch: the ESXi certificate was issued for its DNS name, not the IP address. I used the endpoint FQDN, the appropriate CA bundle and dedicated service accounts for the final configuration. TLS verification remained enabled.

The multi-endpoint connection test then returned the following inventory:

| Endpoint | VMware product | Hosts | VMs | Datastores | Networks |

|---|---|---:|---:|---:|---:|

| esxi211 | ESXi 8.0.3 | 1 | 12 | 3 | 5 |

| vcenter210 | vCenter Server 8.0.3 | 3 | 45 | 7 | 10 |

![Successful VMware ESXi and vCenter connection tests\](assets/02-vmware-connections.png)

\*Figure 2 — Successful direct API tests during integration development. These are inventory visibility counts, not necessarily powered-on VM counts; the host inventory may overlap with vCenter.\*

\## 3. Building a live and secure MCP server

I moved beyond the original single-host example and developed a live MCP service capable of querying both the standalone ESXi host and vCenter. The service exposed ten read-only tools covering endpoints, health, hosts, VM inventory, datastores, networks, datacenters and clusters.

![MCP tool discovery showing ten available tools\](assets/03-mcp-tool-discovery.png)

\*Figure 3 — Tool discovery and a successful vCenter health check through MCP.\*

The MCP Inspector was useful during initial validation. I moved from stdio to Streamable HTTP so that the infrastructure tools could be consumed by a separate AI application. The MCP backend listens on loopback inside its Kubernetes pod.

NGINX provides the TLS termination layer. I issued a certificate through my internal Smallstep CA, configured bearer-token authentication and tested both authorized and unauthorized requests. Invalid or missing tokens returned HTTP 401; an authenticated MCP initialization returned HTTP 200 with a valid server response.

The Kubernetes deployment uses an MCP process on loopback inside its pod, an NGINX sidecar as the HTTPS entry point, and a ClusterIP service. The certificate used the Kubernetes service FQDN. Endpoint credentials and proxy tokens were held in Secrets, and CA certificates were mounted from ConfigMaps. A NetworkPolicy allowed MCP proxy ingress from pods carrying the AI Agent label.

The MCP tool surface stayed read-only throughout this phase. That was an intentional design choice: it reduced the impact of incorrect model decisions while I was still learning how to evaluate tool orchestration.

\## 4. Connecting a local LLM and evolving the Agent

My inference service was already hosted in the \`gpu-workloads\` namespace on the ARM64 Lima worker. The llama.cpp server was healthy and advertised the model \`qwen-3.5-4b\` through an OpenAI-compatible API. The GPU-related logs also contained an Asahi native-context warning; the model API worked, but I did not treat that as proof of the exact GPU offload path.

The Python application discovers MCP tools and passes permitted tool schemas to the local LLM. It maintains the selected VMware endpoint, executes tool calls and generates a natural-language response from the returned data.

I developed the application incrementally:

| Version | Main focus |

|---|---|

| v0.1 | Command-line assistant and live MCP tool calling |

| v0.2 | Improved endpoint selection and conversation context |

| v0.3 | Request metrics, tool timings and JSONL audit logging |

| v0.4 | SQLite-backed conversations, sessions and historical metrics |

| v0.5 | FastAPI web application and containerized deployment |

\### Observability before more features

One of the most useful improvements was adding execution metrics before expanding the toolset. The following is a real recorded v0.3 request: “List all ESXi hosts managed by vCenter.”

![Execution metrics for a recorded vCenter request\](assets/04-agent-observability.png)

\*Figure 4 — Measurements from one request, not a general performance benchmark.\*

The response took 11.049 seconds, including 10.772 seconds of LLM inference and 0.271 seconds of MCP execution. The application made three inference calls and two MCP calls, using 4,368 total tokens. Recorded generation speed was 33.54 tokens per second; effective API throughput was 22.65 completion tokens per second.

In this sample, the LLM consumed nearly 98% of elapsed time. That was useful evidence that optimizing the connection to VMware alone would not materially improve this particular request. Tool-response size, model context and the number of inference rounds deserve equal attention.

\### Making the assistant retain conversations

The v0.4 SQLite layer introduced separate tables for sessions, messages and request metrics. I added tests for session creation, renaming, endpoint selection, persistence, isolation and recovery, as well as database integrity.

![SQLite memory and session-management tests\](assets/05-persistent-memory-tests.png)

\*Figure 5 — Memory tests and session recovery tests passed during application development.\*

The next step was to wrap the existing functionality in FastAPI and add a web interface instead of relying entirely on the terminal.

![API health endpoint from the v0.5 application during development\](assets/09-web-health.png)

\*Figure 6 — The v0.5 API reported the Qwen model, two configured endpoints, ten tools, persistent memory and read-only operation during application validation.\*

\## 5. Deploying the complete stack in Kubernetes

I built and pushed separate public Docker images:

\- \`karamkohli/vmware-mcp:2.0.0\`

\- \`karamkohli/nuclab-ai-agent:0.5.0\`

The Docker build machine was ARM64, while the application worker was AMD64. My first attempted AMD64 build failed with \`exec format error\`. After enabling cross-platform execution, the builds succeeded. I explicitly checked the Agent's Docker Hub manifest and confirmed that it contained a Linux/AMD64 image; the deployment was therefore restricted to the AMD64 application worker.

The model continued running on the ARM64 worker. The AI Agent used the Kubernetes DNS name of the Qwen service and contacted the VMware MCP service over verified HTTPS.

![VMware MCP and Qwen Kubernetes deployment and service records\](assets/06-kubernetes-services.png)

\*Figure 7 — The two independent services were running inside the cluster before the Agent's final integration.\*

The deployment exposed two useful infrastructure issues. A Calico CNI authorization failure initially prevented pods on worker-46 from creating their network sandbox. After resolving that, the VMware MCP pod started but could not resolve the internal VMware FQDNs. I addressed the lab DNS issue and then confirmed TCP 443 connectivity, certificate and hostname verification, and successful live health and inventory tool calls from inside the MCP pod.

These checks helped separate pod networking and certificate problems from actual application failures.

\## 6. Introducing Longhorn for persistent storage

Initially, I planned to use a local PersistentVolume. Instead, I decided to introduce a distributed storage layer that could be reused by other Kubernetes workloads in the homelab.

I expanded the existing VMware virtual disks from 25 GiB to 45 GiB, then extended the Ubuntu GPT partition, LVM physical volume, logical volume and ext4 filesystem. Expanding the virtual disk alone had not made the additional capacity available to LVM.

The storage configuration used the two worker nodes, not the control plane, and a two-replica policy. The existing root filesystems were used for this small lab workload; dedicated disks would be preferable for a larger deployment. I pinned Helm 3.18.6 and Longhorn 1.10.5 because the cluster was still on Kubernetes 1.30.14. That version of Kubernetes is end-of-life, so this is a lab-specific choice, not a recommended production baseline.

![Longhorn nodes, storage classes and permanent PVC\](assets/07-longhorn-nodes.png)

\*Figure 8 — Both Longhorn storage workers were ready and schedulable. The permanent 5 GiB Agent PVC was bound with a Retain reclaim policy.\*

The Agent's intended persistent data layout is simple:

\`\`\`text

Longhorn PVC (5 GiB)

├── data/

│   └── nuclab.db

└── logs/

    ├── agent.log

    ├── audit.jsonl

    └── web.log

\`\`\`

A single application replica and a Recreate deployment strategy avoid running multiple application instances against the same SQLite database.

\### Testing storage across AMD64 and ARM64

The storage validation was one of the most interesting parts of the deployment.

I created a disposable 1 GiB Longhorn PVC, mounted it in a BusyBox pod on the AMD64 worker, wrote a text file and generated its SHA-256 checksum. I deleted the pod (not the PVC), then recreated a replacement pod on the ARM64 Lima worker using the same claim.

![The same file and checksum verified in the replacement ARM64 pod\](assets/08-cross-architecture-persistence.png)

\*Figure 9 — The current pod reports aarch64, but the file records x86_64 as the original writer. The checksum still matches.\*

The test demonstrates planned, cross-architecture volume portability and data integrity after pod recreation. It does not prove recovery from an unexpected physical host outage or confirm application-level database migration. Those require separate tests. Replication is also not a substitute for independent backups.

\## 7. What is validated — and what remains open

By the end of this session, the live MCP service, local inference endpoint, Longhorn deployment, cross-architecture storage test and permanent PVC had all been validated. The v0.5 Agent also returned successful health information for both configured VMware endpoints.

However, one end-to-end inventory request reported that it could not retrieve a list of running VMs. The reported failure is not proof that the inventory is empty: direct VMware and MCP inventory retrieval had already succeeded earlier. Nor does it establish whether the problem was a tool argument, timeout, model-context limit or another orchestration error.

My next diagnostic step is to invoke \`list_vms\` directly from the AI Agent pod using its existing certificate and bearer token. I will compare the tool schema, response size, elapsed time and actual error against the Agent's audit and inference logs.

Another distinction is important: allocated vCPU and RAM are inventory properties, not real-time utilization. CPU, memory and guest-disk usage would need additional verified performance data. I have deliberately kept that feature expansion outside the v0.5 scope.

Remaining work:

\- Resolve the end-to-end VM inventory failure.

\- Validate application database persistence across an Agent pod restart.

\- Import existing conversation history from a consistent SQLite backup if needed.

\- Configure authenticated HTTPS browser access and independent storage backups.

\- Upgrade the old Kubernetes baseline before treating this as a long-lived service.

\## 8. What I learned

The most valuable outcome of this project was the separation of responsibilities. The model generates and interprets tool calls, MCP owns the infrastructure connection, the application handles authorization and conversation state, and Kubernetes manages the workloads and persistent storage.

Starting with direct API tests, using read-only accounts and adding observability early made troubleshooting much more manageable. The heterogeneous cluster also turned out to be an effective environment for combining local inference with conventional application hosting and demonstrating portable persistent storage.

For me, this is what makes a homelab useful: I can combine several technologies into a realistic system, test each layer, document the results honestly and improve the design based on evidence rather than assumptions.

\## References

\- [VMware ESXi MCP — starting project\](https://github.com/uldyssian-sh/vmware-esxi-mcp)

\- [Model Context Protocol Python SDK\](https://github.com/modelcontextprotocol/python-sdk)

\- [VMware pyVmomi\](https://github.com/vmware/pyvmomi)

\- [llama.cpp\](https://github.com/ggml-org/llama.cpp)

\- [Qwen\](https://github.com/QwenLM)

\- [Lima\](https://lima-vm.io/) and [Smallstep\](https://smallstep.com/docs/)

\- [Kubernetes 1.30 release lifecycle\](https://kubernetes.io/releases/1.30/)

\- [Helm version compatibility\](https://helm.sh/docs/v3/topics/version_skew/)

\- [Longhorn documentation\](https://longhorn.io/docs/)

\*Evidence note: The architecture figure is a diagram; the other eight figures are reconstructed terminal-style graphics from recorded lab output, not original screen captures. Some lines are abridged or reformatted for readability. Credentials, private IP addresses, session identifiers and volume IDs are omitted; the measured values and observed test outcomes are preserved.\*
