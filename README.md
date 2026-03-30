# AWS MCP Servers — Config équipe

Configuration des serveurs MCP AWS pour les outils IA (GitHub Copilot et Amazon Q) dans VS Code.

Ces MCP permettent à l'IA d'accéder en temps réel à la documentation AWS et aux bonnes pratiques, particulièrement utile pour nos sujets : **Bedrock, AgentCore, Strands**.

---

## Prérequis

- [VS Code](https://code.visualstudio.com/) installé
- [uv](https://docs.astral.sh/uv/) installé :
  ```bash
  pip install uv
  ```
- AWS CLI configuré :
  ```bash
  aws configure
  ```
- GitHub Copilot et/ou Amazon Q installés dans VS Code

---

## MCP disponibles

| MCP | Description | Statut Windows |
|-----|-------------|----------------|
| `aws-documentation` | Doc AWS complète en temps réel | ✅ |
| `aws-iac` | CDK, CloudFormation, best practices IaC | ✅ |
| `bedrock-agentcore` | Documentation AgentCore, APIs, best practices | ⚠️ Bug Windows (voir note) |

> **Note Windows** : Le MCP `bedrock-agentcore` utilise `add_signal_handler` qui n'est pas supporté sur Windows. Bug en attente de correction par AWS ([awslabs/mcp](https://github.com/awslabs/mcp/issues)). Sur Mac/Linux il fonctionne normalement.

---

## Installation — GitHub Copilot (VS Code)

Copie le fichier `.vscode/mcp.json` à la racine de ton projet. Les MCP se lancent automatiquement quand tu ouvres Copilot Chat (`Ctrl+Alt+I`).

---

## Installation — Amazon Q (VS Code)

1. Installe l'extension **Amazon Q** dans VS Code
2. Connecte-toi avec un **AWS Builder ID** (gratuit) ou IAM Identity Center
3. Ouvre la palette : `Ctrl+Shift+P` → **"Amazon Q: Add MCP Server"**
4. Ajoute chaque serveur manuellement avec les configs du fichier `amazon-q-mcp.json`

### Serveur `aws-documentation`
- **Command** : `uvx`
- **Arguments** : `awslabs.aws-documentation-mcp-server@latest`
- **Env** : `FASTMCP_LOG_LEVEL=ERROR`, `AWS_DOCUMENTATION_PARTITION=aws`

### Serveur `aws-iac`
- **Command** : `uvx`
- **Arguments** : `awslabs.aws-iac-mcp-server@latest`
- **Env** : `FASTMCP_LOG_LEVEL=ERROR`, `AWS_PROFILE=default`, `AWS_REGION=eu-west-1`

---

## Utilisation

Une fois configurés, utilise les MCP dans le chat de ton IA :

```
Comment déployer un agent AgentCore avec mémoire activée ?
Comment créer une Knowledge Base sur Bedrock ?
Génère un stack CDK pour déployer un agent Strands sur AgentCore.
```

L'IA consultera automatiquement la documentation AWS à jour pour répondre.

---

## Ressources

- [AWS MCP Servers — repo officiel](https://github.com/awslabs/mcp)
- [Amazon Bedrock AgentCore — doc](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Strands Agents — doc](https://strandsagents.com/)
- [Amazon Bedrock — console](https://console.aws.amazon.com/bedrock)
