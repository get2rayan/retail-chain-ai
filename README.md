---
title: retail-chain-ai
app_file: src/store-product-chat.py
sdk: gradio
sdk_version: 5.16.0
---
<h1 align="center"># AI chat for Retail chain </h1>
This is a baseline for an AI project / product for retail industry

The AI looks up store inventory and responds to customer questions.

Gradio provides the chat interface. Chat inference and image generation use separate configurable API endpoints, credentials, and models.

The store product data is fed from a csv file and can be replaced by a DB or some service feed

<p align="center">
    <img src="resources/store_product_file.png">
</p>

## Simple Chat
The `chat` function takes the user's message prompts and processes the LLM invocation to respond to the user's message
The `tool_call` is handled by `handle_tool_call` method which calls the custom method to get the product details for the inquired product 

```python
    def chat(self, message, history):
        """
        method with signature appropriate to be used for Gradio chat interface
        """
        messages = [{"role": "system", "content": self.system_message}] + history + [{"role": "user", "content": message}]
        response = self.openai.chat.completions.create(model=self.MODEL, messages=messages, tools=self.tools, tool_choice="auto")
        
        if response.choices[0].finish_reason=="tool_calls":
            message = response.choices[0].message
            response = self.handle_tool_call(message)
            messages.append(message)
            messages.append(response)
            response = self.openai.chat.completions.create(model = self.MODEL, messages=messages)
                            
        return response.choices[0].message.content

```

Above chat method is configured to capture the interaction through the simple Gradio's ChatInterface method.

```python
    gr.ChatInterface(fn=StoreProductChat().chat, type="messages").launch()
```

<p align="center">
    <img src="resources/gradio.png">
</p>

The chat inventory lookup can filter results to products currently on promotion using the optional `promotion_only` argument. Promotion status is read from the `isinpromotion` column in the product data.

## Chat with Image Agent
This `chat` extends simple chat with an optional image agent. When product information is returned, the image agent generates a clean, realistic grocery-store-style collage of the requested products.
The Gradio interface lets you enable the image agent and displays its generated image alongside the chat, as shown below.
<p align="center">
    <img src="resources/chat-select-agent-optional.png">
</p>

## Setup
Copy `.env.template` to `.env` and configure the provider settings:

- `INFERENCE_BASE_URL`, `INFERENCE_API_KEY`, and `INFERENCE_MODEL` configure chat completions.
- `IMAGE_BASE_URL`, `IMAGE_API_KEY`, and `IMAGE_MODEL` configure image generation.
- `MCP_SERVER_URL` selects the Streamable HTTP MCP server used by `store-product-chat-mcp.py`.
- `MCP_SERVER_API_KEY`, `MCP_SERVER_AUTH_HEADER`, and `MCP_SERVER_AUTH_SCHEME` configure gateway authentication for `spc-mcp-agent-aigw.py`. The defaults send `Authorization: Bearer <key>`; for a raw `api-key` header, set the header to `api-key` and the scheme to an empty value.
- `STORE_PRODUCTS_FILE` selects the CSV file under `data/`.

Keep real credentials in your local `.env`; do not commit it. The Dockerfile currently copies `.env` into the image at build time, so do not publish or share an image built with real credentials.

## Usage

Install the base dependencies and start the Gradio chat:
```
uv sync
uv run src/store-product-chat.py
```

Alternatively, install from `requirements.txt` and run with Python:
```
pip install -r requirements.txt
python src/store-product-chat.py
```
Navigate to the local `url` displayed and start chatting

To run the Gradio chat that discovers and invokes tools from the configured MCP server, start that server first, then run:

```text
uv run src/store-product-chat-mcp.py
```

For an agent that discovers and selects tools automatically with the OpenAI Agents SDK, start the MCP server and run:

```text
uv run src/spc-mcp-agent.py
```

This standard agent uses `MCP_SERVER_URL` and the existing `INFERENCE_API_KEY`,
`INFERENCE_MODEL`, and optional `INFERENCE_BASE_URL` settings. It connects to
the MCP server over Streamable HTTP and uses the configured chat-completions
provider. Select **Image** in the agent options to generate a product collage
from products returned by the MCP tools; this uses `IMAGE_API_KEY`,
`IMAGE_BASE_URL`, and `IMAGE_MODEL`.

For an MCP server protected by an API gateway, use the gateway-specific variant:

```text
uv run src/spc-mcp-agent-aigw.py
```

It uses `MCP_SERVER_API_KEY` and the optional `MCP_SERVER_AUTH_HEADER` and
`MCP_SERVER_AUTH_SCHEME` settings to add authentication to MCP HTTP requests.

<img src="resources/run.png">

## MCP Server in Docker

The MCP image defaults to Streamable HTTP on port 8000. Build and run it from the repository root:

```text
docker build -f mcp.Dockerfile -t retail-chain-mcp .
docker run --rm -p 8000:8000 retail-chain-mcp
```

Connect an MCP client to `http://localhost:8000/mcp`. The server code defaults to stdio when run directly; set `MCP_TRANSPORT=http` to use HTTP outside Docker.

## Deploy the MCP Server to AKS

The Kubernetes resources in `k8s/` are managed with Kustomize. Configure the
container registry and image tag in `k8s/kustomization.yaml`:

```yaml
images:
  - name: rayans.azurecr.io/samples/retail-chain-mcp
    newName: rayans.azurecr.io/samples/retail-chain-mcp
    newTag: v1
```

The image must be available in a registry that AKS can access. To build and
push the image with ACR:

```powershell
az acr build `
  --registry <acr-name> `
  --image samples/retail-chain-mcp:<tag> `
  --file mcp.Dockerfile `
  .
```

Update `newName` and `newTag` in `k8s/kustomization.yaml`, and preview the
rendered configuration:

```powershell
kubectl kustomize .\k8s
```

Connect `kubectl` to the AKS cluster, attach ACR for authenticated image pulls,
and apply all Kubernetes resources:

```powershell
az aks get-credentials `
  --resource-group <aks-resource-group> `
  --name <aks-cluster-name> `
  --overwrite-existing

az aks update `
  --resource-group <aks-resource-group> `
  --name <aks-cluster-name> `
  --attach-acr <acr-name>

kubectl apply -k .\k8s
kubectl rollout status deployment/retail-chain-mcp -n mcp
```

Deploy with `kubectl apply -k`, rather than applying the Deployment file
directly, so the image configured in `k8s/kustomization.yaml` is applied.

Verify the Deployment and Service:

```powershell
kubectl get pods,service -n mcp
kubectl logs -n mcp -l app=retail-chain-mcp
```

The Service is configured as a `LoadBalancer`. After Azure assigns an external
IP, obtain it and connect an MCP Streamable HTTP client to the `/mcp` endpoint:

```powershell
$externalIp = kubectl get service retail-chain-mcp -n mcp `
  -o jsonpath="{.status.loadBalancer.ingress[0].ip}"

Write-Output "http://${externalIp}:8000/mcp"
```

MCP clients must complete the initialization handshake and retain the MCP
session identifier for subsequent requests. The external endpoint is
unencrypted and publicly reachable with the current Service configuration. For
production, use HTTPS through an ingress or API gateway and restrict access with
authentication and network rules.

## Input Guardrails

The MCP and Gradio paths validate user-controlled search values before they
reach the data layer or the LLM. Built-in checks detect common prompt-injection
phrases and mask email addresses, phone numbers, card numbers, SSNs, and
API-key-like values. Optional Presidio, DeBERTa, and Detoxify checks can add
entity recognition, prompt-injection detection, and toxicity detection.

The `.env.template` enables the optional detectors. For a lightweight setup,
disable them with `GUARDRAIL_ENABLE_PRESIDIO=false`,
`GUARDRAIL_ENABLE_DEBERTA=false`, and `GUARDRAIL_ENABLE_DETOXIFY=false`; built-in
checks remain available. To install the optional dependencies, run:

```text
uv sync --extra guardrails
```

The model checks may use substantial memory and download model files on first
use. Their thresholds are configured by `GUARDRAIL_INJECTION_THRESHOLD` and
`GUARDRAIL_TOXICITY_THRESHOLD` in `.env`.
