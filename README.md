# One Million Lines

**One Million Lines is an open, community-supported workshop for building useful software in public.** It started with [ActorDo](https://actordo.com/), a work assistant for busy professionals. Today we build tools for AI adoption, enterprise architecture and industrial computer vision, alongside apps and browser extensions for everyday work.

> Support builders → fund real work → ship useful things.

[Try the free AI, data and architecture tools](https://onemillionlines.com/ai-data-tools) · [Explore AI.DATA.VISION](https://ai-data-vision.fragrant-poetry-678a.workers.dev/) · [Browse all repositories](https://github.com/orgs/One-Million-Lines/repositories)

## AI strategy and enterprise architecture

Your team wants an AI assistant to handle customer requests. Which systems can it read? Which decisions need a person? Who owns the outcome when it gets something wrong?

Architects, engineers and business owners can use these tools together or start with a single question.

| Question | Where to start |
| --- | --- |
| Are we ready to use AI? | [AI Maturity](https://github.com/One-Million-Lines/ai-maturity) identifies strengths, blockers and next steps through a guided self-assessment. |
| What should we tackle first? | [AI Business Roadmap](https://github.com/One-Million-Lines/ai-business-roadmap) maps dependencies across business goals, technology, governance and team skills. |
| What changes across the enterprise? | [TOGAF Navigator](https://github.com/One-Million-Lines/togaf-navigator) walks through the Architecture Development Method and the business, data, application and technology domains. It includes an enterprise AI assistant case study and reusable templates. |
| Where can AI act on its own? | [AI Orchestration](https://github.com/One-Million-Lines/ai-orchestration) turns a workflow into an exportable blueprint with decision boundaries, owners, feedback and success measures. |
| How do we govern the data and the AI that uses it? | [Governance Studio](https://github.com/One-Million-Lines/ai-data-governance) connects data assets and AI use cases to risks, controls, evidence and incident records. |

## AI.DATA.VISION for manufacturing

Lowering an inspection threshold can catch more defects and still overwhelm the team reviewing flagged parts. The [AI.DATA.VISION repositories](https://github.com/orgs/One-Million-Lines/repositories?q=topic%3Aai-data-vision) let you explore trade-offs like this with sample data before a factory trial.

| Industrial task | Python project |
| --- | --- |
| Check the camera | [Camera Shift Check](https://github.com/One-Million-Lines/camera-shift-check) compares a fixed target with a reference image to detect movement, lighting changes, blur and clipping. |
| Verify an assembly | [Assembly Before Cover](https://github.com/One-Million-Lines/assembly-before-cover) checks for missing, unexpected or misoriented components before the enclosure hides them. |
| Verify a package | [Lot Code Check](https://github.com/One-Million-Lines/lot-code-check) compares printed lot numbers, expiry dates and product IDs with barcode readings and the work order. |
| Set inspection thresholds | [Inspection Gate](https://github.com/One-Million-Lines/inspection-gate) compares missed defects, false rejects, operator workload and inspection time. |
| Evaluate a model update | [Station Shadow](https://github.com/One-Million-Lines/station-shadow) compares two models’ predictions on the same inspections, flags regressions by station or product variant and rehearses rollback. |
| Trace a rejected part | [Part Trace Replay](https://github.com/One-Million-Lines/part-trace-replay) reconstructs a part’s history even when production and quality events arrive late, twice or out of order. |
| Test maintenance alerts | [Fault Window](https://github.com/One-Million-Lines/fault-window) measures how much warning operators get before incidents, which incidents go undetected and how often alerts go unconfirmed. |

[Manufacturing Learning Studio](https://github.com/One-Million-Lines/ai-manufacturing) connects these technical decisions to factory operations. Simulate a production line, calculate overall equipment effectiveness (OEE) and decide which workloads belong on a machine, at the plant or in the cloud.

## Building and evaluating AI systems

- [AI Coding Design](https://github.com/One-Million-Lines/ai-coding-design) follows a project from the first specification through architecture, AI-assisted implementation, testing, launch and operations.
- [Open Work Context Engine](https://github.com/One-Million-Lines/openworkcontext) gives assistants a read-only view of work across systems. [Intent Service](https://github.com/One-Million-Lines/intent-service) matches requests to intents you define in CSV files.
- [Prompt Workbench](https://github.com/One-Million-Lines/prompt-workbench) compares prompt and model versions on the same examples, tracks quality, cost and latency, and exports the versions you tested.
- [PII Redactor](https://github.com/One-Million-Lines/privacy-pii-redactor) helps remove personal data before it reaches a model. [genaidetect](https://github.com/One-Million-Lines/genaidetect) checks content credentials, watermarks and other evidence of origin.

## More from the workshop

<details>
<summary>Explore the business apps, browser extensions, developer tools and experiments</summary>

- **Business operations** · [GTM Automation](https://github.com/One-Million-Lines/gtm-automation) · [WhatsApp CRM](https://github.com/One-Million-Lines/wa-crm) · [Facebook Group CRM](https://github.com/One-Million-Lines/fbgroup-crm) · [Identity verification](https://github.com/One-Million-Lines/kyc) · [OpenSignature365](https://github.com/One-Million-Lines/opensignature365)
- **Marketing and feedback** · [OrganicLoop](https://github.com/One-Million-Lines/search-console) · [SignalRadar](https://github.com/One-Million-Lines/signal-radar) · [Was Helpful](https://github.com/One-Million-Lines/was-helpful) · [The Hustle Hub](https://github.com/One-Million-Lines/the-hustle-hub)
- **Editors and website components** · [Workflow Builder](https://github.com/One-Million-Lines/workflow-builder) · [Email Builder](https://github.com/One-Million-Lines/email-builder) · [The Last Menu](https://github.com/One-Million-Lines/the-last-menu) · [ReelViewer](https://github.com/One-Million-Lines/website-reels)
- **Documents and capture** · [AI Chat Exporter](https://github.com/One-Million-Lines/chat-ai-exporter) · [OCR Reader](https://github.com/One-Million-Lines/browser-ocr-reader) · [GetFullPage](https://github.com/One-Million-Lines/browser-getfullpage) · [UnlimitedPDF](https://github.com/One-Million-Lines/unlimited-pdf) · [FillLink](https://github.com/One-Million-Lines/pdf-input) · [BookScan](https://github.com/One-Million-Lines/book-scanner)
- **Browser utilities** · [SlashText](https://github.com/One-Million-Lines/chrome-slash-text) · [MiniScripts](https://github.com/One-Million-Lines/miniscripts-chrome) · [Auto Refresh](https://github.com/One-Million-Lines/browser-tab-refresh) · [Reddit Media Gallery](https://github.com/One-Million-Lines/reddit-media)
- **Media and learning** · [ClipNest](https://github.com/One-Million-Lines/clipnest-collections) · [SnapStyle](https://github.com/One-Million-Lines/style-snap) · [Kinderwelt](https://github.com/One-Million-Lines/kinder-tools)

</details>

## Build with us

Early feedback tells us which problems are worth solving. Funding gives builders time to fix rough edges and keep shipping. Some experiments become products. Others stop, and we share what happened.

Try a project, open an issue with a real use case, improve the docs or send a pull request. For the industrial tools, a small, anonymized example of a missed defect or a noisy alert makes a useful test case.

[Choose a project](https://onemillionlines.com/projects), back several or support the whole initiative. Each project sets its own one-time or ongoing support options. Depending on the project, you may get early access, a say in the roadmap, lifetime use, private updates, experimental features or a public thank-you if you want one.

Build useful things. Ship early. Stay honest. Let supporters help decide what deserves more time.
