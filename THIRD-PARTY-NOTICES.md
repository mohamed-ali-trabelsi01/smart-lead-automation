# Third-Party Notices

## Smart Lead Automation — Portfolio Prototype

This repository contains workflow definitions and project documentation. The third-party components listed below are independently licensed and are installed or accessed separately. Their respective licenses and terms are not replaced by any license for the original project materials.

| Component | Purpose | License or terms |
| --- | --- | --- |
| n8n Community Edition | Workflow orchestration | [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) |
| Qwen3 1.7B (`qwen3:1.7b`) | Local lead classification | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| Ollama | Local model runtime | [MIT License](https://github.com/ollama/ollama/blob/main/LICENSE) |
| Google Sheets and Gmail | Lead storage, dashboard and notifications | Applicable Google service and API terms |
| Docker | Local container runtime | Applicable Docker component licenses and, where used, Docker Desktop subscription terms |

## n8n

n8n is a separately installed dependency. This repository does not distribute the n8n application or grant rights to host or resell it. Review the [official licensing FAQ](https://support.n8n.io/article/can-i-use-your-license-for-my-use-case) for the applicable deployment and commercial-use conditions. In particular, access to workflow-building or configuration features for external customers may require a commercial license.

## Qwen3 1.7B

The project uses the standard Qwen model through Ollama. The model was not trained or fine-tuned as part of this project. Prompt engineering and JavaScript validation are used to guide and check its outputs.

- Upstream model: https://huggingface.co/Qwen/Qwen3-1.7B
- Ollama model distribution: https://ollama.com/library/qwen3:1.7b
- License: https://www.apache.org/licenses/LICENSE-2.0

The model weights are not bundled in this repository. If model weights are redistributed separately in the future, the distributor must comply with the applicable license, including relevant copyright, license, attribution and modification notices.

## Ollama

Ollama is installed separately. Its upstream source and license are available at https://github.com/ollama/ollama and https://github.com/ollama/ollama/blob/main/LICENSE.

## Google services and Docker

Google services require separately configured accounts and credentials and are subject to applicable terms, including https://developers.google.com/terms and https://policies.google.com/terms. Local AI inference does not make the entire workflow offline or establish data protection compliance.

Docker Engine and Docker Desktop have distinct licensing arrangements. See https://docs.docker.com/subscription/desktop-license/ for Docker Desktop terms where applicable.

## Project rights

These notices do not grant an additional license to the original project workflow definitions or documentation. Third-party names and marks belong to their respective owners. This independent portfolio project does not imply affiliation with or endorsement by any third-party vendor.
