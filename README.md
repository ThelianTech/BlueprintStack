# BlueprintStack

**An AI-assisted software development framework by ThelianTech**

![Status](https://img.shields.io/badge/status-Public%20Preview-blue)
![Framework](https://img.shields.io/badge/framework-v1.0.0-informational)

BlueprintStack is a reusable development framework I created to improve how I organize, plan, develop and maintain my software projects while incorporating AI throughout the development lifecycle. It brings together development standards, project organization, reusable AI agent skills, documentation practices and supporting utilities into a common foundation that can be applied to different types of software projects.

> **Public preview:** This repository is intended to showcase BlueprintStack and gather feedback. The actual framework is currently maintained in a private repository and is not available for general adoption or download at this time.

## Why I developed BlueprintStack

As I started incorporating AI coding agents into more of my projects, I found myself repeatedly establishing many of the same instructions, development practices and documentation conventions. A lot of the work I was doing to organize one project could have been carried over into another, but there wasn't a consistent foundation behind it.

My interests in AI-assisted development goes beyond having an agent generate code. I want to utilize AI during technical research, conceptual planning, architecture, implementation, verification and maintenance, while still maintaining control over the direction and quality of the software I'm developing.

I also wanted to reduce how much a project depends on the context of an individual AI conversation. When a conversation ends or I change coding agents, I want the project itself to contain enough information for development to continue.

BlueprintStack grew out of those needs. Although it was originally developed for my own projects under ThelianTech, I believe the approach could also be useful to other developers who are working on integrating AI into their development practices.

## How the framework is organized

BlueprintStack is a central library of resources rather than an application or an agent execution platform. Each project draws upon the resources that are relevant to its development and maintains its own requirements, technology choices, architectural decisions and release lifecycle.

| Area | Purpose |
| --- | --- |
| Development standards | Establish common engineering, collaboration and documentation practices. |
| Procedures | Guide recurring development work, including initialization, implementation, verification and recovery. |
| AI agent skills | Provide reusable instructions for specific development responsibilities. |
| Ecosystems | Extend the universal standards to address the needs of different types of projects. |
| Templates and references | Provide reusable starting points and guidance for project organization and development. |
| Supporting utilities | Assist with development operations, including preserving existing work and preparing recovery snapshots. |

Projects do not need to adopt the entire library. Relevant resources can be selected as needed, and changes to the central framework do not automatically overwrite resources or customizations within existing projects.

## Supported development ecosystems

BlueprintStack v1.0.0 includes a universal development foundation and five ecosystem categories.

| Ecosystem | Areas of focus |
| --- | --- |
| Desktop Applications | Desktop software, user interfaces, persistence, application lifecycle and distribution. |
| Web Applications | Browser-based applications, services, interfaces, compatibility and data handling. |
| Standalone Game Development | Game systems, engine integration, gameplay verification, performance and saved state. |
| Game Modding | Existing game environments, mod dependencies, host compatibility, load order and runtime behavior. |
| Development Utilities | Developer tools, automation, supporting workflows and their input and output requirements. |

An independent project can select the categories applicable to its purpose. The framework does not prescribe a programming language, game engine or application stack; those decisions belong to the individual project.

## Project development lifecycle

The framework is intended to be useful before any implementation has taken place. A developer can begin with a product concept and an intended purpose, even if the technical architecture and technology choices have not yet been determined.

1. Establish the project's purpose, scope and initial requirements.
2. Organize the repository and select applicable development resources.
3. Research technical options and establish architectural decisions.
4. Plan and implement authorized development work.
5. Verify the resulting behavior against the project's requirements.
6. Maintain project documentation, decisions and current development state.
7. Continue development, investigate defects and prepare releases as the project evolves.

The same approach can also be applied to an existing software project without requiring it to discard its established architecture or reorganize its entire codebase.

## AI agent integration

BlueprintStack currently contains 35 reusable agent skills, covering both general software development and specialized game-modding activities.

Their responsibilities include:

- Technical research, existing-project assessment and dependency evaluation.
- Implementation, code review, verification and defect investigation.
- Documentation management, project resumption and recovery.
- Release preparation and explicitly authorized repository operations.
- Game and mod research, compatibility assessment and workflow design.

Skills are selected according to the work being performed rather than installed in every project by default.

One of my intentions with BlueprintStack is to maintain a clear distinction between the developer, the development framework and the agent's hosting environment. The developer determines the intended direction, approves consequential decisions and accepts the resulting work. BlueprintStack provides methods and instructions for carrying out development, while the coding agent's host determines its technical capabilities, permissions and access.

The framework is not a replacement for an agent's sandbox, security controls or authentication system. It is designed to be independent of a specific agent provider, although practical compatibility will depend on the capabilities of the environment being used.

## Development continuity and recovery

A project should remain understandable even when a different agent or a new conversation takes over its development. BlueprintStack encourages maintaining project-specific instructions, current development records and architectural decisions so that agents can reconstruct the relevant context from the project itself.

The framework also includes PowerShell-based recovery utilities for protecting affected files before substantial changes, inspecting recovery archives and preparing selective restoration. The current utility implementation has been exercised in a Windows PowerShell environment. Broader platform support has not yet been established.

## Current development status

The internal v1.0.0 baseline has been established. The framework includes automated regression checks covering library consistency, project initialization, resource selection and updates, recovery behavior and filesystem boundaries.

During development, I also conducted practical exercises to evaluate whether the framework could support ordinary development work rather than simply provide a collection of instructions.

| Exercise | Result |
| --- | --- |
| New desktop project | Initialized from a product concept, implemented and verified a small working application. |
| Independent agent continuation | A separate agent session continued development from the initialized project's instructions and records without the original conversation context. |
| Application maintenance | Investigated a reported behavior using the running application's controls and recorded the observed result. |
| Existing-project integration | Exercised integration using a synthetic established project while preserving existing instructions, records and customized resources. |
| Multi-project modding organization | Verified representative layouts for independent mod projects sharing repository-level resources. |

All five initial framework tests passed in the reported readiness exercise. These results establish the demonstrated workflows and scope of the framework in implementation of creating projects from those universal categories.

An area I am currently investigating is how the framework can better support multiple independently governed projects from different development ecosystems within the same repository. This could be useful for projects that combine a desktop application with development tools or other supporting products.

## Future direction

My initial goal is to continue using BlueprintStack throughout my own projects and refine it based on actual development needs. I am also interested in exploring whether the framework could be useful to other developers, independent studios and teams working with AI coding agents.

Some areas I would like to explore as the framework develops include:

- Additional ecosystem and skill contributions from other developers.
- Broader support for multi-project repositories and cross-project development.
- Practical compatibility across different AI development environments.
- A community-supported development model, including potential individual and corporate sponsorships.

I am currently in the process of writing a custom Visible Source License before a public release that would allow developers to use the framework for their own personal and commercial projects while establishing appropriate terms for redistribution, attribution and contributions.

Eventually I will delete this repo and rename the private repo where BlueprintStack source is currently stored and that one will be the public facing repository for distributing the framework and its source code for other developers to use.

## Feedback and discussion

At this stage, I'm particularly interested in hearing from other developers about how they are incorporating AI into their development process and where they are encountering difficulties.

- How do you organize project context and instructions for your coding agents?
- What challenges have you encountered when moving between agent sessions or development environments?
- Would a reusable development foundation be useful in your own projects or team?
- Are there particular aspects of AI-assisted development that you feel are currently missing from existing workflows?

If you are interested in BlueprintStack or would like to discuss its potential applications, feel free to reach out through my social links under my: [GitHub profile](https://github.com/ThelianTech).

## Availability and licensing

This repository is a public showcase of BlueprintStack. The complete framework, including its reusable skill instructions, standards, procedures, templates and utility source code, remains in private development pending licensing of the framework and any other additions I add before the public release.

BlueprintStack is currently maintained with all rights reserved. Public inspection of this overview is not a release of the framework or a grant of rights to adopt, modify or redistribute its private resources. Future availability and usage terms will be announced when the applicable licensing arrangements are ready.

---

Developed by [ThelianTech](https://github.com/ThelianTech).
