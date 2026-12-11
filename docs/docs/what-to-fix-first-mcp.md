# "What Should I Fix First?" with Kubescape and an MCP Client

This guide walks you through setting up a local `kind` cluster with the Kubescape Operator, starting the Kubescape MCP server, connecting an MCP client, and asking an AI assistant *"What should I fix first?"* using the `what_to_fix_first` tool.

## 1. Create a `kind` Cluster

If you do not already have a test cluster running, create one with `kind`:

```bash
kind create cluster --name kubescape-demo
kubectl cluster-info --context kind-kubescape-demo
```

## 2. Install the Kubescape Operator

Install the Kubescape Operator via Helm with **vulnerability scanning** and **relevancy (runtime profiling)** enabled so that Kubescape can determine which vulnerable packages are actually loaded in memory:

```bash
helm repo add kubescape https://kubescape.github.io/helm-charts/
helm repo update
helm upgrade --install kubescape kubescape/kubescape-operator \
  -n kubescape --create-namespace \
  --set capabilities.vulnerabilityScan=enable \
  --set capabilities.relevancy=enable
```

Wait for the operator pods to become ready and for initial scans to complete:

```bash
kubectl -n kubescape get pods
kubectl get vulnerabilitymanifests -A
```

## 3. Start `kubescape mcpserver`

Ensure you have a `kubescape` CLI release that includes `mcpserver` (beyond `v3.0.44`):

```bash
kubescape version
kubescape mcpserver --help
```

`kubescape mcpserver` communicates over `stdio`, so your MCP client will launch it directly.

## 4. Connect an MCP Client

### VS Code / Cursor (`.vscode/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "kubescape": {
      "command": "/absolute/path/to/kubescape",
      "args": ["mcpserver"]
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "kubescape": {
      "command": "/absolute/path/to/kubescape",
      "args": ["mcpserver"]
    }
  }
}
```

## 5. Ask "What Should I Fix First?"

In your AI assistant chat, ask:

> What should I fix first in my cluster, and why?

The assistant will invoke the read-only `what_to_fix_first` MCP tool, which ranks workloads by their most urgent vulnerability using five signals:

- **Score**: Total priority points across Severity, Loaded, Exposure, Blast Radius, and Fix Available.
- **Exposure**: Whether the workload is reachable via `external` (Service/Ingress/Gateway), `open`, `isolated`, or `unknown`.
- **Blast Radius**: Potential impact if compromised (e.g., privileged containers, host namespaces, or broad RBAC roles).
- **`unknown`**: Indicates a signal could not be determined.

## 6. Why Is a Signal `unknown`?

If you see `unknown` for **Loaded**, **Exposure**, or **Blast Radius**, common causes include:

1. **Relevancy is off**: `capabilities.relevancy=enable` was not set when installing the Kubescape Operator, so `Loaded` cannot be determined.
2. **Profiling has not finished**: The operator needs time after pod startup to complete runtime profiling and write `ContainerProfile` / filtered `VulnerabilityManifest` resources.
3. **Missing RBAC permissions**: Your `KUBECONFIG` context lacks read access to `Services`, `Ingresses`, `NetworkPolicies`, or `Roles`/`ClusterRoles`, preventing Exposure or Blast Radius evaluation.
