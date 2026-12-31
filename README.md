# MCP-Project-ALL-services


```
#!/bin/bash

ACCOUNT=517452323623
REGION=ap-southeast-2

for svc in mcp-api-gateway auth-service mcp-control-plane model-service ai-assistant recommendation-engine product-service user-service payment-service frontend; do
    aws ecr create-repository \
      --repository-name mcp-platform/$svc \
      --region $REGION \
      --image-scanning-configuration scanOnPush=true
    echo "Created: mcp-platform/$svc"
  done

```