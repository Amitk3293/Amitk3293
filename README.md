<h1 align="center">Hey, I'm Amit 👋</h1>

<p align="center">
  <b>Staff AI Platform Engineer &nbsp;·&nbsp; DevOps Tech Lead &nbsp;·&nbsp; Terragrunt Ambassador</b><br>
  A decade running production infrastructure at scale. Now building the infrastructure AI agents run on.<br>
  <sub>Barcelona 🇪🇸 · still <code>kubectl get pods</code>-ing at midnight, now with an agent that gets there first</sub>
</p>

---

### 🤖 What I'm building now

Giving AI agents access to production is easy. Making them trustworthy enough to use is the real engineering.

- **A company brain agents can trust.** An LLM wiki on the [Open Knowledge Format](https://medium.com/israeli-tech-radar/your-ai-agent-doesnt-need-more-context-it-needs-a-company-brain-it-can-trust-a7c461a12c53) standard: agents read it and maintain it, every fact carries its source, owner, and expiry date, and stale knowledge gets flagged instead of served. ~60 tokens always on, everything else loaded on demand.
- **Autonomous agents on live infrastructure.** One of them [replaced me as the first escalation path](https://medium.com/@amitkarni3293/i-was-the-escalation-path-now-an-agent-is-and-its-stricter-than-i-ever-was-0a0b9140ff2a) for "ask DevOps" questions. Read-only investigation by default, human-in-the-loop actions, guardrails that scale with blast radius, and an explicit "I don't know" when the evidence isn't there.
- **AI cost architecture.** A [3-layer model](https://medium.com/israeli-tech-radar/how-i-cut-my-ai-agents-token-bill-a-3-layers-model-f56bca4cb237) (token compression proxies, output steering, design-level minimalism) behind a central model gateway, rolled out across 150 engineers. Token spend down 20-80%.
- **Agentic SDLC.** Spec-driven development with Claude Code, Cursor Cloud Agents, and GitHub Spec Kit, with review gates and security scans keeping AI-generated code production-ready.
- **[Promtect](https://github.com/Amitk3293/promtect).** My OSS: a local-first proxy in Rust that masks secrets in AI-tool requests before they leave the machine, then restores them in the reply. No root certificate, no telemetry.
- **[AK Solutions](https://aksolutions.io).** My AI-automation studio, where the platform thinking meets real AI delivery for engineering teams.

---

### 🧭 The foundation underneath

- **DevOps Tech Lead at [Tikal](https://www.tikalk.com/).** I own cloud architecture, engineering standards, reliability, and DevEx across multiple products, mentor the teams, and lead Tikal's DevOps Tech Radar (tech strategy with leaders at CyberArk, Redis, Bluevine).
- **Platform engineering at scale.** Internal developer platforms (Port.io, Crossplane, GitOps), golden paths, ephemeral environments in under 5 minutes. Dozens of production Kubernetes clusters across EKS, AKS, and GKE, with the SLOs and on-call to keep them honest.
- **AI/ML infrastructure.** AWS Bedrock and Bedrock Agents, GPU scheduling on Kubernetes (NVIDIA Run:ai, Karpenter), vector databases (Pinecone, Neo4j), all as Terraform/Terragrunt IaC.
- **Roots in the trenches.** Years of sysadmin and SRE work before "platform engineering" was a job title. I've carried the pager, not just drawn the diagram.

---

### ✍️ Writing & speaking

I write about agentic systems, AI infrastructure, and platform engineering on [Medium](https://medium.com/@amitkarni3293), and speak on AI cost architecture and agent-trustworthy knowledge. A few recent ones:

- [I Was the Escalation Path. Now an Agent Is, and It's Stricter Than I Ever Was](https://medium.com/@amitkarni3293/i-was-the-escalation-path-now-an-agent-is-and-its-stricter-than-i-ever-was-0a0b9140ff2a)
- [Your Agent's Knowledge Should Cost Sixty Tokens, Not Sixty Thousand](https://medium.com/israeli-tech-radar/your-agents-knowledge-should-cost-sixty-tokens-not-sixty-thousand-e1d6a70c0159)
- [Agents Wrote Your Docs. Now Answer These Five Questions](https://medium.com/israeli-tech-radar/agents-wrote-your-docs-now-answer-these-five-questions-27a4e357e4f9)
- [How I Cut My AI Agents Token Bill: A 3 Layers Model](https://medium.com/israeli-tech-radar/how-i-cut-my-ai-agents-token-bill-a-3-layers-model-f56bca4cb237)
- [Ending Shared Dev Envs Chaos: Ephemeral Environments on Demand](https://medium.com/israeli-tech-radar/ending-shared-dev-envs-chaos-ephemeral-environments-on-demand-a56abcb62387)

---

### 🧰 Stuff I reach for

**GenAI & agents** &nbsp;
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor_Cloud_Agents-000000?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-4B32C3?style=flat-square)
![LiteLLM](https://img.shields.io/badge/LiteLLM-1C64F2?style=flat-square)
![AWS Bedrock](https://img.shields.io/badge/Bedrock_Agents-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![OKF](https://img.shields.io/badge/Open_Knowledge_Format-0F9D58?style=flat-square)

**AI infrastructure** &nbsp;
![Run:ai](https://img.shields.io/badge/NVIDIA_Run:ai-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Karpenter](https://img.shields.io/badge/Karpenter-FF9900?style=flat-square)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)

**Platform & cloud** &nbsp;
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Crossplane](https://img.shields.io/badge/Crossplane-172E3F?style=flat-square&logo=crossplane&logoColor=white)
![Port.io](https://img.shields.io/badge/Port.io-1E2A5A?style=flat-square)

**IaC & ops** &nbsp;
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Terragrunt](https://img.shields.io/badge/Terragrunt-1A6CE7?style=flat-square)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Zero_Trust-F38020?style=flat-square&logo=cloudflare&logoColor=white)

**Languages** &nbsp;
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Amitk3293&show_icons=true&hide_border=true&count_private=true&include_all_commits=true&theme=transparent" alt="Amit's GitHub stats" height="165" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/amit-karni"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://medium.com/@amitkarni3293"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" /></a>
  <a href="https://aksolutions.io"><img src="https://img.shields.io/badge/aksolutions.io-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
</p>
