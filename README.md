# Responsible AI Research Project  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Responsible AI research begins long before code is written—it starts with defining clear questions, ethical boundaries, and transparent processes.  
This tutorial guides you through planning, documenting, and publishing a small AI-focused research project using Microsoft-first tools. You’ll learn how to design ethically grounded studies, build reproducible workflows, and communicate findings openly.  
By the end, you’ll have a structured research plan, transparent documentation, and the foundation for publishing an open and responsible AI project.

## What You’ll Learn
- Define a responsible AI research question with clear goals and boundaries.  
- Use **Microsoft Foundry** to explore models ethically.  
- Document version-controlled progress using **GitHub**.  
- Present methods and findings using **PowerPoint Copilot** for clear, inclusive communication.  
- Reflect on ethical challenges and reproducibility in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).  

## Tools You’ll Use
- **Microsoft Foundry** (formerly Azure AI Studio) – to test AI models within responsible constraints.  
- **PowerPoint Copilot** – to summarize research findings and communicate results accessibly.  
- **GitHub** – to manage documentation, datasets, and reproducible workflows.  

## Prerequisites
- A Microsoft account with access to **Microsoft 365**.  
- An Azure subscription for **Microsoft Foundry**. Azure bills you for the models you use, so check the price before you start.  
- **If you don’t see Copilot in Word or PowerPoint:** it depends on your Microsoft 365 license. You can paste your text or table into [Copilot Chat](https://copilot.cloud.microsoft) and use the same prompts.  
- Basic understanding of research design and AI ethics principles.  
- A clear topic or area of interest suitable for small-scale experimentation.  

## Hands-On Build

### Step 1 – Define Your Research Question  
**What:** Open a new document in Word or OneNote and ask Copilot:  
> “Generate three potential AI research questions related to [your topic] that emphasize ethical impact and practical value.”  
**Why:** A clear, ethical question ensures your project aligns with responsible AI principles from the start.  
**Validate:** Each question focuses on measurable outcomes and includes an ethical or societal dimension.

### Step 2 – Draft an Ethics and Consent Plan  
**What:** Use Copilot to outline potential ethical concerns, including data privacy, bias, and consent.  
**Why:** Establishing safeguards early promotes trust, transparency, and compliance with institutional guidelines.  
**Validate:** The plan includes procedures for informed consent, risk mitigation, and fair data use.

### Step 3 – Create a Project Repository on GitHub  
**What:** Create a new GitHub repository for your project. Add folders for `/data`, `/notebooks`, `/outputs`, and `/deliverables`.  
**Why:** Structured repositories standardize documentation and make projects reproducible.  
**Validate:** The repo includes folders for `/data`, `/notebooks`, `/outputs`, and `/deliverables`.

### Step 4 – Set Up a Microsoft Foundry Project  
**What:** Sign in at [ai.azure.com](https://ai.azure.com) and create a project. Go to **Build → Catalog → Model Catalog**, choose a chat model, and select **Deploy → Default settings**. The playground opens when the model is ready.  
**Why:** Keeping your tests in one project makes them easier to track and repeat.  
**Validate:** The model answers a test question, and you have written down its name and version.

### Step 5 – Conduct a Pilot Experiment  
**What:** Choose 5–10 examples that contain no private data. Run each one through the model with the same prompt. Save the prompt, inputs, outputs, model name, and date in your `/data` and `/outputs` folders.  
**Why:** A pilot test helps you find technical or ethical problems before you scale up.  
**Validate:** Someone else could repeat your test from the saved files.

### Step 6 – Document Your Workflow  
**What:** Use GitHub’s version control to commit experimental notes, data files, and code regularly.  
**Why:** Continuous documentation builds transparency and supports replication by others.  
**Validate:** Each commit includes clear messages describing changes, rationale, and results.

### Step 7 – Create a Presentation with PowerPoint Copilot  
**What:** Paste your pilot results into PowerPoint.  
Then, prompt Copilot:  
> “Summarize this AI research project for an interdisciplinary audience, highlighting responsible AI principles.”  
**Why:** Presenting findings clearly ensures accessibility across technical and non-technical audiences.  
**Validate:** Slides use plain language, include data provenance, and emphasize ethical reflection.

### Step 8 – Publish and Share Your Repository  
**What:** Make your GitHub repository public (if appropriate) or share access with collaborators.  
**Why:** Open publication promotes accountability, community feedback, and knowledge reuse.  
**Validate:** The repository includes a README, license, and final reflection.

### Step 9 – Reflect on the Research Process  
**What:** In `/deliverables/REFLECTION.md`, summarize lessons learned about responsible AI research design.  
**Why:** Reflection reinforces ethical awareness and continuous improvement.  
**Validate:** Reflection includes insights on consent, reproducibility, and responsible communication.

## Responsible AI Checklist
| Principle | Research Question |
|------------|--------------------|
| **Bias** | Did you test for and document bias in data or model performance? |
| **Consent** | Were participants or data sources informed and respected? |
| **Provenance** | Can others trace your dataset and model origins? |
| **Accessibility** | Are your outputs and documentation usable for diverse audiences? |
| **Contextual Risk** | Could your findings be misused or misinterpreted outside their intended scope? |

## Validate & Troubleshoot
- **Unclear research scope?** Revisit learning goals and narrow the focus to measurable outcomes.  
- **Can’t create a Foundry project?** You need an Azure subscription and permission to create resources. Ask your IT team.  
- **Missing GitHub commits?** Use the desktop client to sync manually and verify your branch settings.  
- **PowerPoint Copilot summary too complex?** Ask Copilot to simplify language for a general audience.  

## Deliverable Checklist
- [ ] Defined research question and ethics plan.  
- [ ] Completed pilot analysis in Microsoft Foundry.  
- [ ] Version-controlled documentation in GitHub.  
- [ ] Presentation created in PowerPoint Copilot.  
- [ ] Reflection written in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
