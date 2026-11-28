# Vahid Rahmani — Founder & Technology Builder

> Building KONTORIT, developing practical IT infrastructure capabilities, and turning systems, cloud and automation ideas into working products.

<p align="center">
  <a href="https://vahid-portfolio-three.vercel.app/">Live portfolio</a> ·
  <a href="https://kontorit.de">KONTORIT</a> ·
  <a href="https://www.linkedin.com/in/vahid-rahmani-699944417/">LinkedIn</a> ·
  <a href="https://github.com/Vahid-Rahmani">GitHub</a>
</p>

## Founder profile

I am the founder of KONTORIT, a founder-led technology venture in development in Hamburg. The current focus is practical IT infrastructure for small and medium-sized businesses: IT support, server and network administration, cloud infrastructure, backup and recovery, security and automation.

I lead the venture direction and build its digital platform and technical foundations hands-on. A separate long-term exploration under **KONTORIT Labs** focuses on robotics and automation technology; it is not presented as part of the current SME IT service offering.

This portfolio documents both venture building and technical implementation. It distinguishes deployed capabilities from prototypes, private engineering case studies and planned work.

## Focus areas

| Area | Evidence |
| --- | --- |
| Venture building | KONTORIT positioning, service portfolio, product direction and technical roadmap |
| IT infrastructure | Public website, Docker/Nginx deployment, HTTPS, service architecture and documentation |
| Systems & networking | Windows Server, Active Directory, Hyper-V, Cisco, VLANs, routing and hybrid connectivity |
| Cloud & DevOps | Azure learning projects, infrastructure as code, CI/CD and monitoring |
| Automation & AI systems | Python, PowerShell, workflow automation and multi-agent orchestration |
| Product development | KlyBit, Zova learning tools, cloud and infrastructure dashboards |

## Selected projects

### Venture building

- [KONTORIT](https://kontorit.de) — founder-led IT infrastructure venture in development, focused on SME support, server and network administration, cloud, backup, security and automation in Hamburg. The public website and its Docker/Nginx deployment foundation are live.
- **KONTORIT Labs** — a separate future direction for robotics and automation technology; currently an exploration and partnership focus, not a claim of an established product line.

### Infrastructure and networking

- [Windows Server, Hyper-V, EVE-NG and SoftEther Lab](https://github.com/Vahid-Rahmani/windows-hyperv-eve-softether-network-lab) — two-site lab with VLANs, Active Directory, shared storage and clustering.
- [Automated Hybrid Network Monitoring Dashboard](https://github.com/Vahid-Rahmani/Automated-Hybrid-Network-Monitoring-Dashboard) — Active Directory discovery, Kerberos-authenticated PowerShell Remoting, Windows telemetry and a FastAPI dashboard.
- [Hybrid Identity Sync — Local AD to Azure Entra ID](https://github.com/Vahid-Rahmani/Hybrid-Identity-Sync-Local-AD-to-Azure-Entra-ID) — hybrid identity learning and implementation.
- [Network-to-Cloud Sheets](https://github.com/Vahid-Rahmani/network-to-cloud-sheets) — network and cloud learning reference project.

### Cloud, DevOps and automation

- [Cloud & DevOps Hub](https://github.com/Vahid-Rahmani/cloud-devops-hub) — index of cloud and infrastructure projects.
- [Global High Availability Web Hosting with IaC](https://github.com/Vahid-Rahmani/Global-High-Availability-Web-Hosting-with-IaC) — infrastructure-as-code hosting project.
- [Cloud-connected Hardware & IoT Monitor](https://github.com/Vahid-Rahmani/Cloud-Connected-Hardware-IoT-Monitor) — Raspberry Pi hardware and sensor integration.
- [CI/CD Pipeline Training](https://github.com/Vahid-Rahmani/CICD-TRAINING) — GitHub Actions workflow that runs Python 3.12 unit tests on pushes and pull requests.
- [Serverless Network Sentinel Bot](https://github.com/Vahid-Rahmani/Serverless-Network-Sentinel-Bot) — network monitoring and automation project.

### Applied AI and learning products

- [KlyBit](https://github.com/Vahid-Rahmani/KlyBit) — IT learning and Cisco simulator project.
- [Zova](https://github.com/Vahid-Rahmani/zofa) — AI-supported learning and classroom assistance.
- [Zova product website](https://github.com/Vahid-Rahmani/zovasite) — product website source.
- [Azure AI Specialist Project Plan](https://github.com/Vahid-Rahmani/Azure-AI-Specialist-Project-Plan) — separate Azure-focused AI research and evaluation project.

### Multi-agent systems

- **Autonomous Multi-Agent Control Plane (private case study)** — three independent agent roles: ATLAS coordinates, NEXUS executes and SENTINEL reviews. The documented implementation includes a supervised continuous task loop, durable task state, approval gates, collaboration and regression evidence. Its completion report records 70 of 70 tracked tasks complete. External n8n delivery and a deployed LangGraph engine are not claimed as completed.
- [MultiAgentCoding](https://github.com/Vahid-Rahmani/mullti_agent_coding) — visual multi-agent coding workflow project.

The private FCC workspace is kept separate from the public KONTORIT website and the Azure AI Specialist project. Private source code and infrastructure details are not exposed through this portfolio.

## Site architecture

The portfolio is a Vite-powered React and TypeScript application. Project content is maintained in a dedicated data layer, with English and German translations, localized project detail pages and Vercel deployment.

## Local development

Requirements: Node.js and pnpm.

```bash
pnpm install
pnpm dev
pnpm build
pnpm exec tsc -p tsconfig.app.json --noEmit
```

The production build is emitted to `dist/`. German pages retain their existing URLs; English pages use `/en` and `/en/project/:slug`. SEO metadata, canonical URLs, hreflang, social cards and JSON-LD are managed in `src/lib/seo.ts`.

## Professional principles

- Describe actual implementation status; do not present planned capabilities as deployed products.
- Do not publish private infrastructure details, credentials or internal source code.
- Do not claim academic degrees or professional certifications that have not been earned.
- Keep KONTORIT's current SME IT infrastructure focus distinct from the future KONTORIT Labs direction.

## Links

- [Live portfolio](https://vahid-portfolio-three.vercel.app/)
- [KONTORIT](https://kontorit.de)
- [LinkedIn](https://www.linkedin.com/in/vahid-rahmani-699944417/)
- [GitHub](https://github.com/Vahid-Rahmani)
