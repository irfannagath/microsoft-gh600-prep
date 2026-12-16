# GH-600 • Developing in Agentic AI Systems

**181 practice questions** · Six exam domains

Q001–Q168 retain the community sources’ wording and option order. Q169–Q181 are original scenarios that target gaps in study-guide coverage. None are verified live or past exam items. See the [answer key](#answer-key) for explanations and [sources and licences](#sources-and-licences) for attribution.

Choose one answer unless the question specifies more. The percentages come from the [Microsoft Learn study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600).

Use the [study guide coverage map](#study-guide-coverage) to find questions for any exam objective.

| Domain | Exam weight | Community questions | Targeted practice | Total |
|---|---:|---|---|---:|
| 1. Prepare agent architecture and SDLC processes | 15–20% | [Q001](#q001)–Q043 | [Q169](#q169) | 44 |
| 2. Implement tool use and environment interaction | 20–25% | [Q044](#q044)–Q080 | [Q170](#q170)–Q173 | 41 |
| 3. Manage memory, state, and execution | 10–15% | [Q081](#q081)–Q096 | [Q174](#q174)–Q175 | 18 |
| 4. Perform evaluation, error analysis, and tuning | 15–20% | [Q097](#q097)–Q123 | [Q176](#q176)–Q177 | 29 |
| 5. Orchestrate multi-agent coordination | 15–20% | [Q124](#q124)–Q147 | [Q178](#q178)–Q180 | 27 |
| 6. Implement guardrails and accountability | 10–15% | [Q148](#q148)–Q168 | [Q181](#q181) | 22 |

## 1. Prepare agent architecture and SDLC processes

### Q001

What is the fundamental difference between an AI assistant and an AI agent within a software development workflow?

- **A.** An agent has a larger context window than an assistant
- **B.** An agent can plan, take actions, and evaluate outcomes autonomously, while an assistant only responds when prompted
- **C.** An assistant uses more advanced language models than an agent
- **D.** An agent requires human approval for every action, while an assistant does not

### Q002

Which of the following correctly describes the plan-act-evaluate lifecycle of an AI agent?

- **A.** The agent receives a prompt, generates a single response, and terminates
- **B.** The agent creates a plan to achieve a goal, executes actions from that plan, evaluates the results, and iterates as needed
- **C.** The agent evaluates all possible solutions before taking any action, then executes the optimal path in a single pass
- **D.** The agent acts first based on heuristics, then creates a plan based on the outcomes

### Q003

Which TWO of the following are recognized anti-patterns in agentic AI development?

- **A.** Implementing human-in-the-loop checkpoints at critical decision points
- **B.** Context pollution, where irrelevant information accumulates in the agent's working memory
- **C.** Over-autonomy, where the agent is given more decision-making authority than is appropriate for the risk level
- **D.** Using structured output formats for agent communication

### Q004

When defining success criteria for an agentic workflow, which element is MOST important to specify upfront?

- **A.** The specific language model to be used
- **B.** Expected outcomes, operational constraints, and measurable completion criteria
- **C.** The maximum number of API calls the agent can make
- **D.** The formatting style for the agent's output

### Q005

A development team is debating whether their new automated code review system should plan first and then execute, or interleave planning with execution. In which scenario is a plan-first approach MOST appropriate?

- **A.** When the task involves simple, repetitive file transformations
- **B.** When the task involves multiple dependent steps where early mistakes compound and are costly to reverse
- **C.** When the agent needs to respond to real-time events as they occur
- **D.** When the task scope is unclear and must be discovered during execution

### Q006

What does 'goal drift' refer to in the context of agentic AI systems?

- **A.** The agent gradually shifting its objective away from the original goal as it processes more context and makes intermediate decisions
- **B.** The agent completing its goal faster than expected
- **C.** The agent switching from one language model to another during execution
- **D.** The agent losing network connectivity during a long-running task

### Q007

How does the GitHub contributor model apply to AI agents participating in a development workflow?

- **A.** Agents are given admin access to repositories to maximize their productivity
- **B.** Agents operate as contributors who submit changes through pull requests, subject to the same review processes and branch protections as human contributors
- **C.** Agents bypass branch protections because they are automated systems
- **D.** Agents are restricted to read-only access and can only suggest changes through comments

### Q008

Why is observability important in agentic AI systems?

- **A.** It allows the agent to run faster by caching intermediate results
- **B.** It provides transparency into the agent's reasoning, actions, and decision points, enabling debugging, auditing, and trust-building
- **C.** It reduces the cost of API calls by batching requests
- **D.** It automatically fixes errors in the agent's output

### Q009

What distinguishes Agent mode from Ask mode in GitHub Copilot?

- **A.** Agent mode only works with Python files, while Ask mode works with all languages
- **B.** Agent mode can autonomously plan multi-step tasks, invoke tools, edit files, and run terminal commands, while Ask mode is read-only and provides answers without making changes
- **C.** Ask mode is faster because it skips the planning phase, but both can modify files
- **D.** Agent mode requires a paid enterprise license, while Ask mode is available on all tiers

### Q010

Your team is building an agent to automate the triage of incoming GitHub issues for a large open-source project. The agent should read the issue title and body, apply appropriate labels, assign it to the correct team, and add a comment acknowledging receipt. The project receives 50-100 new issues daily.

Which architectural approach is MOST appropriate for this agent?

- **A.** A fully autonomous agent that triages and closes issues without any human review
- **B.** An event-driven agent triggered by the 'issues opened' event that applies labels and assignments, with a human review queue for ambiguous issues
- **C.** A scheduled agent that runs once daily to batch-process all new issues
- **D.** A purely reactive assistant that waits for a maintainer to ask it about each issue individually

### Q011

A team is designing an agent that generates migration scripts for database schema changes. Which anti-pattern is MOST dangerous to allow in this context?

- **A.** Scope creep — the agent expanding beyond schema migration to also modify application code
- **B.** Missing traceability — the agent producing migration scripts without logging which changes were made and why
- **C.** Both scope creep and missing traceability are equally dangerous in this context
- **D.** Neither is a significant concern for database migrations

### Q012

Which of the following is a well-defined planning artifact for an agentic workflow?

- **A.** A vague instruction like 'fix all the bugs'
- **B.** A structured task breakdown specifying: the goal, ordered sub-tasks, expected outputs for each sub-task, success criteria, and escalation triggers
- **C.** A simple one-line description of the desired end state
- **D.** A list of all available tools the agent could potentially use

### Q013

When should an agent's autonomy level be REDUCED from its default setting?

- **A.** When the agent has been performing well for an extended period
- **B.** When the agent is operating on unfamiliar codebases, performing irreversible actions, or working in regulated environments
- **C.** When the development team is understaffed and needs the agent to take on more responsibility
- **D.** When the agent's response time needs to be faster

### Q014

Select TWO characteristics that distinguish a plan-and-execute workflow from a purely reactive workflow.

- **A.** The agent creates an explicit plan before taking any actions
- **B.** The agent can only respond to direct user prompts
- **C.** The agent evaluates intermediate results against the plan and adjusts its approach
- **D.** The agent completes its task in a single API call

### Q015

An agent is configured to automatically refactor functions that exceed 50 lines. During execution, it also starts renaming variables throughout the codebase to match a style guide. This is an example of which anti-pattern?

- **A.** Context pollution
- **B.** Goal drift
- **C.** Scope creep
- **D.** Over-autonomy

### Q016

A startup wants their agent to handle everything from writing code to deploying to production to responding to customer support tickets. What is the PRIMARY risk of this approach?

- **A.** The agent will be too slow
- **B.** Over-autonomy combined with scope creep — the agent has too much authority across too many domains, making failures harder to diagnose and contain
- **C.** The agent will use too many API tokens
- **D.** There is no significant risk; modern LLMs can handle diverse tasks effectively

### Q017

How should inputs and outputs be defined for an agent that automates release note generation?

- **A.** Inputs: everything in the repository. Outputs: whatever the agent thinks is relevant.
- **B.** Inputs: commit messages, PR descriptions, and linked issues since the last release tag. Outputs: a structured release note document with categorized changes (features, fixes, breaking changes) and contributor attributions.
- **C.** Inputs: the repository README. Outputs: a summary of the README.
- **D.** Inputs: the agent's previous outputs. Outputs: an improved version of its previous output.

### Q018

A platform team is designing an agent-assisted incident response system. When a production alert fires, an agent should: (1) Gather diagnostic data from logs, metrics, and recent deployments, (2) Correlate the data to identify probable root causes, (3) Suggest remediation steps, (4) If approved by the on-call engineer, execute the remediation. The system handles critical infrastructure serving 10M users.

Which architectural decision is MOST critical for this system?

- **A.** Using the fastest language model to minimize response time
- **B.** Implementing progressive autonomy where the agent has full autonomy for data gathering (steps 1-2) but requires human approval before executing remediation (step 4), with clear fallback to full manual control
- **C.** Making the agent fully autonomous to minimize incident response time
- **D.** Restricting the agent to only suggesting remediation without any automated data gathering

### Q019

Select THREE anti-patterns that are MOST likely to cause cascading failures in production agentic systems.

- **A.** Missing traceability — no audit trail of what the agent did and why
- **B.** Over-autonomy — the agent can take irreversible actions without approval
- **C.** Goal drift — the agent subtly shifts from its intended objective
- **D.** Using structured JSON output for inter-agent communication
- **E.** Implementing health checks for agent processes

### Q020

A team is debating the tradeoff between agent reliability and agent speed. Their agent can either produce thorough, well-tested PRs in 15 minutes, or quick draft PRs in 2 minutes that often need follow-up fixes. For a regulated healthcare application, which approach is correct?

- **A.** Quick drafts, since development velocity is always the top priority
- **B.** Thorough PRs, because in regulated environments the cost of defects (patient safety, compliance violations) far exceeds the time savings from faster drafts
- **C.** It depends on the developer's personal preference
- **D.** Neither — agents should not be used in healthcare applications

### Q021

What is the relationship between planning artifacts and observability in agentic systems?

- **A.** Planning artifacts and observability are completely independent concerns
- **B.** Planning artifacts provide the expected execution plan, while observability provides the actual execution trace, and comparing the two enables detection of deviations, failures, and unexpected behaviors
- **C.** Observability replaces the need for planning artifacts
- **D.** Planning artifacts are only useful before execution; observability is only useful after

### Q022

What distinguishes a 'scope creep' anti-pattern from a 'goal drift' anti-pattern in practice?

- **A.** They are identical concepts with different names
- **B.** Scope creep means the agent takes on additional tasks beyond its mandate while pursuing the original goal; goal drift means the agent's fundamental objective gradually shifts away from what was originally intended
- **C.** Scope creep only happens in multi-agent systems; goal drift only happens in single-agent systems
- **D.** Goal drift is always more dangerous than scope creep

### Q023

How should an agentic system handle the situation where its plan becomes invalid due to external changes during execution?

- **A.** Continue executing the original plan since it was validated at the start
- **B.** Detect the invalidation through observability signals, pause execution, re-evaluate the current state, re-plan from the current position, and resume with an updated plan
- **C.** Abort the entire task and start over from scratch
- **D.** Ignore external changes until the current plan completes

### Q024

A team is designing an agent that manages dependency updates across a monorepo with 8 services. Some services share common libraries, and updating a shared library requires coordinated changes across multiple services. The team wants the agent to handle both independent and coordinated updates.

Which architectural approach handles this complexity correctly?

- **A.** Have the agent update each service independently, ignoring cross-service dependencies
- **B.** Implement dependency graph analysis in the agent's planning phase so it can detect shared dependencies, plan coordinated multi-service updates when needed, and validate cross-service compatibility before creating PRs
- **C.** Restrict the agent to only updating dependencies that don't cross service boundaries
- **D.** Run a separate agent instance for each service with no coordination between them

### Q025

A team is onboarding a new developer who will use GitHub Copilot extensively. The developer asks about the safety model for Agent mode: 'If Copilot's agent wants to run rm -rf on a directory or execute a destructive database migration, does it just do it?'

What is the correct explanation of how Agent mode handles risky operations?

- **A.** Agent mode runs all terminal commands automatically without any user interaction
- **B.** Agent mode analyzes terminal commands for risk and surfaces potentially destructive operations for explicit user approval before execution, while safe read-only commands may proceed automatically based on the configured approval policy
- **C.** Agent mode is blocked from running any terminal commands — it can only edit files
- **D.** Agent mode requires the user to manually copy and paste every command into a separate terminal

### Q026

A workflow exposes only the final diff, with no plan, assumptions, or decision trail. Which named anti-pattern is this?

- **A.** Planless execution
- **B.** Over-permissioned agents
- **C.** Hidden reasoning
- **D.** Blind trust in automation

### Q027

You need the strictest separation for a high-risk auth change: no code should exist until intent is approved. Which approach and enforcement?

- **A.** Plan + execution in one PR, relying on instructions telling the agent not to edit
- **B.** Plan-first PR with the planning agent limited to read-only tools and an explicit handoff to an implementation agent after approval
- **C.** Give the agent automerge on the auth paths
- **D.** Skip the plan and rely on CODEOWNERS only

### Q028

Per the risk-based autonomy model, changes under .github/workflows/ and infra/ are High risk. What autonomy design fits?

- **A.** Automerge after required checks
- **B.** PR + checks + at least one review
- **C.** CODEOWNERS + multiple reviews + stricter rulesets
- **D.** No review needed

### Q029

A team wants Copilot's coding agent to follow repo-wide conventions (test framework, naming, build commands) on every task, with no need to repeat them in each issue. Where should they put this guidance?

- **A.** .github/copilot-instructions.md
- **B.** .github/prompts/conventions.prompt.md
- **C.** A pinned issue labelled "copilot"
- **D.** .github/workflows/copilot-setup-steps.yml

### Q030

A developer wants TypeScript rules that apply only to files under src/frontend/\*\*. Which approach is correct?

- **A.** Add a section headed "## Frontend" to copilot-instructions.md
- **B.** Create src/frontend/.copilotignore
- **C.** Create a prompt file with "mode: frontend"
- **D.** Create .github/instructions/frontend.instructions.md with applyTo: "src/frontend/\*\*" frontmatter

### Q031

The coding agent keeps failing because it can't install a private package before running tests. What is the most appropriate fix?

- **A.** Add install steps to the issue description
- **B.** Add the package name to copilot-instructions.md
- **C.** Define a copilot-setup-steps job in .github/workflows/copilot-setup-steps.yml
- **D.** Increase the agent's model temperature

### Q032

In copilot-setup-steps.yml, what must be true for Copilot to pick up the setup?

- **A.** The job must be named copilot-setup-steps
- **B.** The workflow must trigger on pull\_request
- **C.** The file must sit in .github/agents/
- **D.** It must use a self-hosted runner

### Q033

A developer needs fast, synchronous, interactive multi-file changes in the IDE and wants to watch each step and approve terminal commands. Which option fits best?

- **A.** Copilot agent mode in the IDE
- **B.** The Copilot coding agent, assigned via an issue
- **C.** Copilot code review
- **D.** A scheduled GitHub Actions workflow

### Q034

A team wants to hand off a well-scoped backlog issue and get a pull request back asynchronously, without keeping a local session open. Which option fits best?

- **A.** Copilot Chat ask mode
- **B.** Copilot edit mode
- **C.** The Copilot coding agent
- **D.** Inline code completions

### Q035

Which issue is best suited for delegation to the coding agent?

- **A.** Redesign our authentication architecture
- **B.** Add unit tests for parseInvoice() covering null totals and negative quantities; tests must pass with npm test
- **C.** Improve performance
- **D.** Fix the production incident happening now in the payments service

### Q036

What is the main SDLC benefit of spec-driven development with agents?

- **A.** A clear specification and plan become durable artifacts that guide, constrain, and verify the agent's implementation
- **B.** It removes the need for code review
- **C.** It lets agents skip writing tests
- **D.** It guarantees deterministic model output

### Q037

A developer assigns an issue to Copilot, and Copilot opens a PR. The branch needs one approving review. Can that developer supply it?

- **A.** No, because the person who asked Copilot to create the PR cannot provide the required approval
- **B.** Yes, because they are a maintainer
- **C.** Yes, provided they comment /approve
- **D.** Only if they are an organization owner

### Q038

A team wants a reusable "security reviewer" persona with its own instructions and a restricted set of tools, selectable by developers. What should they create?

- **A.** A new GitHub App
- **B.** A custom agent profile, for example .github/agents/security-reviewer.agent.md
- **C.** A branch protection rule
- **D.** A .gitattributes entry

### Q039

What is the purpose of a prompt file (\*.prompt.md)?

- **A.** To store secrets for the agent
- **B.** To configure the agent's firewall
- **C.** To replace copilot-instructions.md
- **D.** To define a reusable, on-demand task prompt that developers can invoke

### Q040

Which choice most directly raises an agent's chance of success on a repository?

- **A.** Longer issue titles
- **B.** Disabling linting
- **C.** A reliable build and test setup the agent can run to validate its own changes
- **D.** Removing the README

### Q041

A team notices that the agent's output quality drops as they add ever more rules to copilot-instructions.md. What is the most likely cause, and what should they do?

- **A.** There are too few rules, so they should add more
- **B.** The model is out of date, so they should switch repositories
- **C.** Instructions only work when written as Markdown tables
- **D.** The instructions are long, conflicting, or irrelevant to most tasks, so keep them concise and move scoped rules into path-specific instruction files

### Q042

How can a developer ask the coding agent to revise its open PR?

- **A.** Close the PR and open a new issue
- **B.** Leave PR review comments mentioning @copilot, which the agent picks up and iterates on
- **C.** Edit the agent's session logs
- **D.** Force-push to the branch

### Q043

Where can a reviewer see the reasoning and steps the coding agent took?

- **A.** Nowhere, because it is a black box
- **B.** Only in the organization audit log
- **C.** Only in the commit messages
- **D.** In the agent session logs linked from the PR

## 2. Implement tool use and environment interaction

### Q044

What is the Model Context Protocol (MCP)?

- **A.** A proprietary GitHub API for managing Copilot extensions
- **B.** An open protocol that standardizes how AI models connect to external tools and data sources
- **C.** A database protocol for storing agent memory across sessions
- **D.** A security protocol for encrypting agent-to-agent communication

### Q045

What is the URL for the GitHub MCP server used with GitHub Copilot?

- **A.** https://github.com/mcp/server
- **B.** https://api.github.com/v3/mcp
- **C.** https://api.githubcopilot.com/mcp/
- **D.** https://mcp.github.io/server

### Q046

In the MCP architecture, what is the difference between a local MCP server and a remote MCP server?

- **A.** Local servers handle read operations; remote servers handle write operations
- **B.** Local servers run as child processes on the developer's machine using stdio transport; remote servers are accessed over HTTPS
- **C.** Local servers are faster because they skip authentication; remote servers always require OAuth
- **D.** There is no functional difference; the terms are interchangeable

### Q047

When configuring the GitHub MCP server in VS Code, which type must be specified in the settings?

- **A.** stdio
- **B.** websocket
- **C.** http
- **D.** grpc

### Q048

What is the purpose of an MCP registry?

- **A.** To store the conversation history of all agents in an organization
- **B.** To provide a discoverable directory of MCP servers and their capabilities, allowing organizations to curate which tools are available
- **C.** To compress MCP requests for faster transmission
- **D.** To translate MCP requests between different programming languages

### Q049

Select TWO requirements specified in the MCP registry v0.1 specification.

- **A.** Registries must use GraphQL endpoints
- **B.** Registry endpoints must be served over HTTPS
- **C.** Registries must implement CORS headers for cross-origin access
- **D.** Registries must support WebSocket connections for real-time updates

### Q050

An organization wants to restrict GitHub Copilot to only use MCP tools from their approved internal registry. Which MCP allow list policy should they configure?

- **A.** Allow all — permits any MCP server to be used
- **B.** Registry only — restricts tool usage to servers listed in configured registries
- **C.** Deny all — blocks all MCP server connections
- **D.** Custom — allows individual per-user MCP server configurations

### Q051

At what levels can MCP allow list policies be enforced?

- **A.** Only at the individual user level
- **B.** Only at the repository level
- **C.** At the organization and enterprise levels
- **D.** At the branch level only

### Q052

How can repository-level tool permissions scope an agent's access within a GitHub workflow?

- **A.** By granting the agent full organization-wide access
- **B.** By restricting the agent to specific repositories, limiting which codebases it can read from or write to
- **C.** By automatically granting admin permissions to any repository the agent interacts with
- **D.** Repository-level permissions have no effect on agent access

### Q053

What is the purpose of the Copilot cloud agent firewall?

- **A.** To block all network traffic from Copilot agent sessions
- **B.** To restrict the network domains that a Copilot cloud agent can access during execution, limiting its external reach
- **C.** To encrypt all data transmitted between Copilot and GitHub servers
- **D.** To prevent users from installing unauthorized VS Code extensions

### Q054

Where can a team define reusable Agent Skills that are automatically available to GitHub Copilot in their repository?

- **A.** Only in the repository's package.json under a 'copilot-skills' key
- **B.** In skill definition folders such as .github/skills/, .claude/skills/, or .agents/skills/ within the project, or in \~/.copilot/skills/ for personal skills
- **C.** In a YAML file uploaded to the GitHub Marketplace
- **D.** Agent Skills must be defined as separate npm packages published to a registry

### Q055

You are writing a copilot-instructions.md file for a Python web application repository. The team uses pytest for testing, follows PEP 8 style guidelines, uses type hints on all public functions, and requires docstrings in Google style format.

Which copilot-instructions.md content BEST captures these requirements?

- **A.** Please write good Python code.
- **B.** Use pytest. Follow PEP 8. Add type hints. Write docstrings.
- **C.** When generating or modifying Python code: run tests with pytest before submitting PRs; follow PEP 8 style conventions; add type hints to all public function signatures; write docstrings in Google style format for all public modules, classes, and functions.
- **D.** This is a Python project. The agent should know what to do.

### Q056

Which GitHub Actions workflow trigger is appropriate for an agent that should run when a pull request is opened or updated?

- **A.** on: push
- **B.** on: pull\_request: types: \[opened, synchronize\]
- **C.** on: issues: types: \[opened\]
- **D.** on: schedule: cron: '0 \* \* \* \*'

### Q057

An agent running in a GitHub Actions workflow fails with the error: 'MCP tool call to github/create\_pull\_request failed: 403 Forbidden — Resource not accessible by integration.' The workflow uses the default GITHUB\_TOKEN.

What is the MOST likely cause and fix?

- **A.** The repository doesn't exist. Create the repository first.
- **B.** The GITHUB\_TOKEN lacks the required permissions. Add 'permissions: pull-requests: write' to the workflow YAML.
- **C.** The MCP server is down. Wait and retry later.
- **D.** The agent exceeded its rate limit. Add a sleep delay between API calls.

### Q058

How does branch-based scoping work for agent permissions?

- **A.** Agents can only access branches that start with 'agent/'
- **B.** Agent permissions can be configured to only allow operations on specific branches, such as restricting an agent to only create branches with a defined prefix
- **C.** Branch-based scoping automatically blocks all agents from the main branch
- **D.** Branch-based scoping is not a supported feature

### Q059

An agent needs to read files from a private repository to generate documentation. Which permission configuration follows least privilege?

- **A.** Grant admin access to the repository
- **B.** Grant read-only access (contents: read) scoped to only that specific repository
- **C.** Grant write access to all repositories in the organization
- **D.** Grant read access to all repositories in the organization

### Q060

In a CI/CD pipeline, how should an agent's GitHub Actions workflow handle secrets needed for MCP tool calls?

- **A.** Hard-code the secrets directly in the workflow YAML file
- **B.** Store secrets in GitHub repository or environment secrets and reference them using the ${{ secrets.SECRET\_NAME }} syntax
- **C.** Pass secrets as command-line arguments to the workflow
- **D.** Store secrets in a .env file committed to the repository

### Q061

The Copilot agent SDK allows developers to embed agentic capabilities into any application. Which capability does the SDK provide?

- **A.** It only provides code completion suggestions, similar to Copilot's inline completions
- **B.** It embeds an agentic core that can plan multi-step tasks, invoke tools, edit files, and run commands within the host application
- **C.** It provides a REST API for managing GitHub repositories but has no agent functionality
- **D.** It generates static documentation from source code

### Q062

Your organization uses a custom MCP registry backed by Azure API Center. The registry currently lists 20 approved MCP servers. A new team wants to add a third-party MCP server that provides Jira integration. The organization policy is 'Registry only' for the MCP allow list.

What is the correct process to make the Jira MCP server available?

- **A.** Have the team add it directly to their VS Code settings, bypassing the registry
- **B.** Submit the Jira MCP server for review, add it to the Azure API Center registry after approval, and it will automatically become available to users under the 'Registry only' policy
- **C.** Change the organization policy from 'Registry only' to 'Allow all' so the team can use any server
- **D.** The team must build their own Jira integration from scratch instead of using an MCP server

### Q063

Select THREE security considerations when configuring remote MCP servers for use with GitHub Copilot.

- **A.** Verify the server uses HTTPS with valid TLS certificates
- **B.** Validate that the server is listed in an approved registry and authorized by organizational policy
- **C.** Ensure authentication credentials are stored securely and not embedded in configuration files
- **D.** Configure the server to use plain HTTP for faster response times
- **E.** Disable CORS validation to allow unrestricted access

### Q064

An agent running in a GitHub Actions workflow needs to interact with both the GitHub API and an external Jira MCP server. The Copilot cloud agent firewall is enabled. What configuration is needed?

- **A.** No configuration needed; the firewall allows all traffic by default
- **B.** Add both github.com and the Jira MCP server's domain to the firewall's allowed list so the agent can reach both services
- **C.** Disable the firewall entirely to allow external connections
- **D.** Route all traffic through a VPN tunnel instead of using the firewall

### Q065

A team discovers that their MCP tool calls occasionally return stale data because the external service caches responses. How should the agent handle this?

- **A.** Ignore the caching issue since it only affects some calls
- **B.** Implement cache-busting strategies where supported (unique request parameters), add freshness validation by cross-referencing data from multiple sources, and document the known staleness window in the agent's instructions
- **C.** Always retry every MCP call three times
- **D.** Replace the MCP tool with direct API calls

### Q066

You are troubleshooting an agent that fails when trying to create a branch in a GitHub repository. The error log shows:  
  
MCP tool: github/create\_branch  
Status: 422 Unprocessable Entity  
Response: {"message":"Reference already exists"}

What is the cause and the correct fix?

- **A.** The repository is corrupted. Delete and recreate it.
- **B.** The agent is trying to create a branch with a name that already exists. The agent should check for existing branches before creating, and either use the existing branch or generate a unique branch name.
- **C.** The GitHub API is down. Wait and retry.
- **D.** The agent's authentication token has expired. Refresh the token.

### Q067

What is the significance of CORS requirements in the MCP registry specification?

- **A.** CORS is only required for aesthetic reasons in the registry UI
- **B.** CORS headers allow web-based MCP clients (like VS Code's web version or GitHub's web UI) to discover and connect to registry endpoints across different origins, which is necessary for browser-based environments
- **C.** CORS prevents MCP servers from communicating with each other
- **D.** CORS is not related to MCP registries

### Q068

An agent is configured with access to 15 MCP tools but consistently only uses 3 of them. The other 12 tools consume space in the agent's context. What optimization should be considered?

- **A.** Remove all unused tools immediately
- **B.** Implement lazy tool loading where the agent starts with a minimal tool set and additional tools are loaded on demand when the agent's task requires them
- **C.** Increase the context window size to accommodate all 15 tools
- **D.** Disable MCP entirely and hard-code the 3 tools

### Q069

Which factor should MOST influence the decision between using a local MCP server (stdio) versus a remote MCP server (HTTP)?

- **A.** Local servers are always faster
- **B.** Whether the tool requires access to local filesystem resources (favoring stdio) or provides a shared service that multiple users access (favoring HTTP)
- **C.** Remote servers are always more reliable
- **D.** The programming language the server is written in

### Q070

Select TWO scenarios where an agent should escalate to a human rather than attempting automated recovery.

- **A.** A transient network timeout that resolves on retry
- **B.** The agent's proposed fix would require modifying a file it doesn't have write permission to, and the modification involves changing security-critical authentication logic
- **C.** A unit test fails because the agent made a typo in a variable name
- **D.** The agent detects that its task requires deleting a production database table that is referenced by 15 other services

### Q071

An organization wants to track which MCP tools are being used most frequently by their agents. Which approach provides this visibility?

- **A.** Ask developers to manually log their tool usage
- **B.** Implement observability at the MCP client level that logs tool invocations, parameters, response times, and success/failure rates, then aggregate these metrics in a monitoring dashboard
- **C.** Count the number of MCP servers in the registry
- **D.** Check the MCP server's README files for usage statistics

### Q072

A developer creates a .github/skills/deploy-checker/ folder in their repository containing a skill definition that validates deployment readiness. They also have a personal skill in \~/.copilot/skills/code-review-style/ that enforces their preferred review conventions. A colleague clones the same repository.

Which skills will the colleague's Copilot agent have access to?

- **A.** Both the deploy-checker and code-review-style skills, since they share the repository
- **B.** Only the deploy-checker skill — project skills in .github/skills/ travel with the repository, while personal skills in \~/.copilot/skills/ are local to the original developer's machine
- **C.** Neither skill — Agent Skills require explicit installation via a package manager
- **D.** Only the code-review-style skill, since personal skills take precedence

### Q073

You want an agent to reach an external system via MCP while restricting which MCP servers are allowed. Which TWO apply?

- **A.** Add the MCP server as a tool to the agent
- **B.** Configure an MCP allow list
- **C.** Disable branch protection
- **D.** Grant the agent org-owner permissions
- **E.** Store the model weights locally

### Q074

An agent needs only to read issues and open PRs in one repository. Applying least privilege, how do you scope it?

- **A.** An org-wide admin token
- **B.** Repository-scoped permissions limited to issues:read and pull\_requests:write on that repo
- **C.** A PAT with full repo and workflow scopes across all repositories
- **D.** No permissions

### Q075

An agent's tool call fails from a transient network error. Best-practice sequence?

- **A.** Roll back, then delete the repo
- **B.** Retry with backoff; if failures persist, escalate to a human
- **C.** Escalate immediately and abandon the task
- **D.** Reset memory and increase autonomy

### Q076

Per GitHub's format, how do you define a custom agent for a repository?

- **A.** A \[name\].agent.md file with YAML frontmatter (name, description, tools) in .github/agents
- **B.** A JSON file named agent.json in the repo root
- **C.** A workflow file in .github/workflows only
- **D.** A toggle in the repository Settings UI only

### Q077

Which prevents a 'PR-only' workflow from misfiring on a push or schedule trigger?

- **A.** continue-on-error: false
- **B.** A job-level condition: if github.event\_name == 'pull\_request'
- **C.** Setting permissions: contents: read
- **D.** Adding a CODEOWNERS entry

### Q078

How do you pass a value from one job to a dependent job in GitHub Actions?

- **A.** A step output
- **B.** A job output referenced via needs
- **C.** An environment variable
- **D.** A repository secret

### Q079

Under a safe iteration policy, a required check fails. What is correct?

- **A.** Loop retries forever until it passes
- **B.** The agent may revise and rerun; if the same check fails twice, escalate to a human with what failed, what was attempted, evidence, and the suggested next step
- **C.** Immediately merge anyway
- **D.** Delete the branch

### Q080

Why does GitHub treat GITHUB\_TOKEN-triggered actions differently from PAT or App-token actions?

- **A.** PATs are faster
- **B.** Actions performed with GITHUB\_TOKEN mostly do not trigger further workflow runs (loop prevention); PAT or App tokens can
- **C.** GITHUB\_TOKEN has more permissions
- **D.** There is no difference

## 3. Manage memory, state, and execution

### Q081

Which of the following correctly categorizes the three types of memory in agentic AI systems?

- **A.** Cache memory, persistent memory, and volatile memory
- **B.** Short-term memory (current session context), long-term memory (persisted across sessions), and external memory (tools and data sources)
- **C.** Input memory, processing memory, and output memory
- **D.** Static memory, dynamic memory, and shared memory

### Q082

Why should agent memory be scoped to task-relevant information?

- **A.** To reduce API costs by minimizing token usage
- **B.** To prevent context pollution, which degrades the agent's reasoning quality and can cause goal drift
- **C.** To speed up the agent's response time
- **D.** Scoping memory has no significant impact on agent performance

### Q083

How can an agent resume work on a partially completed task using GitHub artifacts?

- **A.** By reading its previous API call history from GitHub's audit log
- **B.** By examining the state of pull requests, issues, commits, and branch history to reconstruct the task context and determine what has been completed
- **C.** By loading a saved checkpoint file from a special .agent directory
- **D.** By replaying its previous conversation from a stored transcript

### Q084

What is context drift in agentic systems?

- **A.** When the agent's model is updated to a newer version mid-session
- **B.** When the agent's working context gradually diverges from the current state of the task, often due to stale information or accumulated irrelevant context
- **C.** When multiple agents share a context window
- **D.** When the agent reaches its maximum context window size

### Q085

Which memory management strategy is MOST appropriate for an agent performing a multi-hour code refactoring task?

- **A.** Load the entire codebase into the agent's context at the start
- **B.** Implement memory expiration, keeping only the most recently relevant files and summaries in context while archiving completed sub-tasks to durable storage
- **C.** Disable memory management to avoid overhead
- **D.** Reset the agent's context every 10 minutes

### Q086

You are building a copilot-instructions.md file for a microservices project with 12 services. Each service has its own conventions. The monorepo has service-specific directories under /services/.

How should you structure memory instructions for this agent?

- **A.** Put all conventions for all 12 services in a single copilot-instructions.md at the repo root
- **B.** Place a copilot-instructions.md at the repo root with shared conventions, and service-specific copilot-instructions.md files in each /services/\<name\>/ directory with local overrides
- **C.** Don't use copilot-instructions.md; rely on the agent learning conventions from code context
- **D.** Create a single massive instruction file and duplicate it in every service directory

### Q087

Which GitHub artifact provides the RICHEST context for an agent resuming work on an incomplete feature?

- **A.** The branch name
- **B.** The pull request, which contains the description, commit history, review comments, CI results, and linked issues
- **C.** The most recent commit message
- **D.** The repository's README file

### Q088

What is the risk of storing all intermediate agent state in the agent's context window rather than in external durable storage?

- **A.** There is no risk; the context window is the most reliable storage
- **B.** The context window has finite capacity, and accumulating state can cause the agent to lose important earlier context, degrade reasoning quality, or exceed token limits
- **C.** External storage is always slower than context window storage
- **D.** Context window state is automatically backed up by the language model provider

### Q089

How should an agent handle memory pruning for a task that involves modifying 50 files?

- **A.** Load all 50 files into context simultaneously
- **B.** Process files in batches, keeping only the current batch and a summary of completed batches in context, writing results to durable storage as each batch completes
- **C.** Process one file at a time with no memory of previous files
- **D.** Stop after 10 files and ask the user to manually complete the rest

### Q090

Which approach BEST prevents context pollution when an agent handles multiple unrelated sub-tasks?

- **A.** Complete all sub-tasks simultaneously with shared context
- **B.** Isolate each sub-task with its own scoped context, carrying forward only relevant summaries between tasks
- **C.** Use a single global context for all tasks to maximize information sharing
- **D.** Randomly select which context to retain after each sub-task

### Q091

An agent has been working on a complex refactoring task for 2 hours. Its context now contains: the original task description, 30 file reads, 15 edit operations, several error/retry cycles, and conversation messages from 3 different review feedback rounds. The agent is noticeably slower and its responses are becoming less accurate.

What is happening and what is the correct intervention?

- **A.** The model's API is rate-limiting the requests. Wait for the limit to reset.
- **B.** The agent is experiencing context window degradation: accumulated state is consuming most of its context, pushing out important information and degrading reasoning. Intervention: compact the context by summarizing completed work, removing error/retry artifacts, and persisting state to external storage (PR description, comments).
- **C.** The agent needs a larger model with a bigger context window.
- **D.** Restart the agent with a clean context and have it start the refactoring from scratch.

### Q092

How can an agent detect its own context drift?

- **A.** Context drift is undetectable by the agent itself
- **B.** The agent can periodically re-read key state sources (current file contents, issue status, branch state) and compare against its internal assumptions, flagging discrepancies
- **C.** Context drift only occurs when the model is updated
- **D.** The agent detects context drift by monitoring its own token count

### Q093

A team stores agent task state in GitHub issues using a structured format in the issue body. When an agent resumes a task, it reads the issue to reconstruct its state. What is the PRIMARY advantage of this approach over storing state in the agent's own memory?

- **A.** Issue bodies have unlimited storage capacity
- **B.** The state persists independently of the agent's session, is visible to humans, can be audited, and survives agent restarts or context window resets
- **C.** Issues are faster to read than the agent's own memory
- **D.** GitHub issues have built-in encryption for sensitive state

### Q094

What role do commit messages play as a form of agent memory?

- **A.** Commit messages have no value as agent memory
- **B.** They serve as a durable, sequential record of what changes were made and why, enabling any future agent (or human) to reconstruct the history and rationale of a task from the Git log
- **C.** Commit messages are only useful for human developers
- **D.** Commit messages are too short to contain meaningful information

### Q095

An agent is configured with copilot-instructions.md that says 'Always check the CHANGELOG before modifying version numbers.' During a long session, the agent stops checking the CHANGELOG and begins incrementing versions based on its own assumptions. What happened?

- **A.** The copilot-instructions.md was deleted mid-session
- **B.** The persistent instruction was pushed out of the agent's effective context window by accumulated session state, causing the agent to 'forget' the behavioral rule — a form of context window capacity issue
- **C.** The agent intentionally decided the instruction was unnecessary
- **D.** This scenario is impossible if copilot-instructions.md is configured correctly

### Q096

In GitHub Copilot's agent memory, what happens to a stored fact or preference that goes unused?

- **A.** It is kept indefinitely
- **B.** It is auto-deleted after 28 days, and the timer resets whenever Copilot validates and uses it
- **C.** It is deleted after 24 hours
- **D.** An admin must manually prune it

## 4. Perform evaluation, error analysis, and tuning

### Q097

When defining success criteria for an agent's output, what is the difference between qualitative and quantitative evaluation signals?

- **A.** Qualitative signals are based on automated metrics; quantitative signals require human judgment
- **B.** Quantitative signals are measurable metrics (test pass rate, code coverage); qualitative signals involve subjective assessment (code readability, solution elegance)
- **C.** Qualitative signals apply to code; quantitative signals apply to documentation
- **D.** There is no meaningful difference; the terms are used interchangeably

### Q098

Which GitHub tool automatically scans code for security vulnerabilities and produces SARIF-formatted results?

- **A.** Dependabot
- **B.** GitHub Actions
- **C.** CodeQL
- **D.** Secret scanning

### Q099

Select THREE automated scanning tools available natively in GitHub that can evaluate agent-generated code.

- **A.** CodeQL for semantic vulnerability analysis
- **B.** Dependabot for dependency vulnerability detection
- **C.** Secret scanning for detecting exposed credentials and tokens
- **D.** SonarQube for code smell detection

### Q100

An agent produced a pull request that passes all automated tests but the implementation uses an inefficient algorithm. This is an example of what evaluation gap?

- **A.** A gap between quantitative metrics and qualitative assessment — automated tests check correctness but not solution quality
- **B.** A false positive from the testing framework
- **C.** A context window limitation that prevented the agent from seeing better alternatives
- **D.** A configuration error in the CI pipeline

### Q101

When analyzing a failed agent task, which root cause category describes a situation where the agent used the correct tool but provided wrong parameters?

- **A.** Reasoning error — the agent's logic for understanding the task was flawed
- **B.** Tool misuse — the agent selected the right tool but invoked it incorrectly
- **C.** Context issue — the agent lacked necessary information to proceed
- **D.** Environmental failure — the external service was unavailable

### Q102

A team notices their code review agent consistently flags stylistic issues that the team considers acceptable. What is the BEST tuning approach?

- **A.** Retrain the underlying language model on the team's codebase
- **B.** Update the copilot-instructions.md to specify the team's style preferences and acceptable patterns
- **C.** Disable the agent's code review capability entirely
- **D.** Increase the agent's temperature setting to make it less opinionated

### Q103

A development team deploys an agent to automatically fix Dependabot alerts. After two weeks, they notice: (1) 80% of the agent's PRs pass CI, (2) the remaining 20% fail due to breaking changes in major version updates, and (3) two PRs introduced subtle behavioral changes that weren't caught by tests.

Which combination of actions would BEST improve this agent's evaluation and tuning?

- **A.** Increase test coverage and restrict the agent to minor/patch version updates only
- **B.** Add a rule to copilot-instructions.md that the agent must not update major versions without human approval, and add integration tests for behavioral changes
- **C.** Disable the agent and perform all Dependabot fixes manually
- **D.** Increase the agent's context window to include all project documentation

### Q104

When reviewing an agent's execution trace, which information is MOST valuable for identifying why the agent produced an incorrect result?

- **A.** The total execution time
- **B.** The sequence of tool calls, their inputs, their outputs, and the reasoning the agent applied between steps
- **C.** The number of tokens consumed
- **D.** The model version and temperature settings

### Q105

Your team deploys an agent that generates unit tests for new Python functions. After one month, you collect the following data: 90% of generated tests pass, 70% achieve adequate code coverage, but developers report that 40% of the tests are 'trivial' — they test obvious cases and miss edge cases.

What evaluation signals indicate the agent needs tuning, and what tuning approach would you take?

- **A.** The 90% pass rate is good enough; no tuning needed
- **B.** The 40% trivial test rate is a qualitative signal. Tune by updating copilot-instructions.md with specific edge case categories and examples of non-trivial tests, then re-evaluate the trivial rate
- **C.** Increase the model temperature to generate more creative tests
- **D.** Replace the agent with a rule-based test generator

### Q106

What is the relationship between SARIF and CodeQL in the GitHub ecosystem?

- **A.** SARIF is a competitor to CodeQL
- **B.** SARIF (Static Analysis Results Interchange Format) is the output format used by CodeQL to report security analysis findings in a standardized, machine-readable way
- **C.** SARIF is a configuration format for CodeQL queries
- **D.** CodeQL converts SARIF files into human-readable reports

### Q107

An agent's execution log shows: Step 1: Read file A. Step 2: Identified function to modify. Step 3: Called edit tool with line range 45-52. Step 4: Edit tool returned error 'line range out of bounds.' Step 5: Agent retried with line range 45-52. Step 6: Same error. What root cause category does this indicate?

- **A.** Context issue — the agent may be working with stale file information where line numbers have shifted
- **B.** Environmental failure — the edit tool is broken
- **C.** Reasoning error — the agent fundamentally misunderstood the task
- **D.** The agent correctly identified the issue and is awaiting human assistance

### Q108

A team evaluates their documentation agent using: (1) Spell check accuracy, (2) Link validation, (3) Developer comprehension survey scores, (4) Time to find information. Which signals are quantitative and which are qualitative?

- **A.** All four are quantitative
- **B.** (1) and (2) are quantitative; (3) and (4) are qualitative
- **C.** (1), (2), and (4) are quantitative; (3) is qualitative
- **D.** (3) is qualitative; all others are quantitative

### Q109

Select TWO effective strategies for tuning an agent that produces overly verbose code comments.

- **A.** Add specific instructions in copilot-instructions.md: 'Write comments only to explain WHY, not WHAT. Omit comments when the code is self-explanatory.'
- **B.** Reduce the model's context window size
- **C.** Include examples of acceptable and unacceptable comment styles in the agent's instructions
- **D.** Increase the model's temperature setting

### Q110

Why should failure analysis of agent tasks categorize root causes rather than just logging error messages?

- **A.** Error messages are sufficient for debugging; categorization adds unnecessary complexity
- **B.** Categorizing root causes (reasoning errors, tool misuse, context issues, environmental failures) enables systematic identification of patterns, targeted tuning, and prevention of recurring issues across similar tasks
- **C.** Categorization is required by GitHub's terms of service
- **D.** Categorization slows down the debugging process

### Q111

An agent passes all unit tests but the code it generates consistently uses deprecated API methods. Which evaluation layer is missing?

- **A.** Unit test coverage — more tests would catch the deprecated APIs
- **B.** Static analysis — a linter or CodeQL rule checking for deprecated API usage is not included in the evaluation pipeline
- **C.** Performance testing — deprecated APIs are slow
- **D.** User acceptance testing — users should check for deprecated APIs

### Q112

What does 'tuning through instruction revision' mean in the context of agentic AI systems?

- **A.** Fine-tuning the underlying language model with new training data
- **B.** Iteratively updating the agent's textual instructions (copilot-instructions.md) based on observed performance, failure analysis, and feedback to improve behavior without modifying the model
- **C.** Changing the model version to a more capable one
- **D.** Adjusting the model's API parameters like temperature and top-p

### Q113

A team deploys an agent that reviews pull requests for a security-sensitive application. After 3 months of operation, they collect this data:  
- 500 PRs reviewed  
- 45 true security issues identified and flagged (true positives)  
- 120 non-issues flagged as security concerns (false positives)  
- 8 actual security issues that the agent missed (false negatives)  
- Average review time: 3 minutes per PR (vs. 45 minutes for human review)

How should the team evaluate this agent's effectiveness?

- **A.** The agent is excellent — it reviews 15x faster than humans
- **B.** The agent is terrible — it has 120 false positives
- **C.** Evaluate holistically: precision is 45/(45+120) = 27% (too many false positives), recall is 45/(45+8) = 85% (catching most real issues). The speed is valuable but the low precision erodes developer trust. Tune to improve precision while maintaining high recall.
- **D.** The 8 missed issues make the agent unacceptable. Remove it immediately.

### Q114

What is the difference between evaluating an agent's individual output quality versus evaluating its end-to-end workflow effectiveness?

- **A.** There is no difference; if individual outputs are good, the workflow must be effective
- **B.** Individual output quality measures whether each step's result is correct and useful; workflow effectiveness measures whether the entire chain of steps achieves the intended goal within time, cost, and quality constraints
- **C.** Individual output is evaluated by automated tools; workflow effectiveness is evaluated only by humans
- **D.** Workflow effectiveness only matters for multi-agent systems

### Q115

Select THREE valid root cause categories for agent task failures.

- **A.** Reasoning error — the agent's logical analysis of the problem was flawed
- **B.** Tool misuse — the agent selected or invoked tools incorrectly
- **C.** Context issue — the agent lacked, had stale, or had excessive information
- **D.** Hardware failure — the server running the model crashed
- **E.** User preference — the user didn't like the agent's coding style

### Q116

A team notices that their agent's code generation quality drops significantly when the input prompt exceeds 2000 tokens. What evaluation insight does this provide?

- **A.** The model needs to be fine-tuned with longer prompts
- **B.** This reveals a prompt sensitivity issue — the agent's performance degrades with prompt length, suggesting that tuning efforts should focus on prompt structure (breaking long prompts into structured sections) and context management (prioritizing the most important information early in the prompt)
- **C.** The model's maximum context window is 2000 tokens
- **D.** This is expected behavior and no action is needed

### Q117

An agent generates database migration scripts. The evaluation pipeline includes: (1) SQL syntax validation, (2) Schema compatibility check against the current database, (3) Automated rollback verification — ensuring every migration has a corresponding down migration. Recently, a migration passed all three checks but caused a production outage because it locked a critical table for 15 minutes during a high-traffic period.

What evaluation gap does this reveal, and how should it be addressed?

- **A.** The SQL syntax validation is broken. Replace the validator.
- **B.** The evaluation pipeline lacks a performance impact assessment. Add a check that estimates query execution time and lock duration on representative data volumes, and flag migrations that could cause extended table locks during peak hours.
- **C.** The automated rollback verification should have caught this. Make it stricter.
- **D.** This is an operational concern, not an evaluation concern. Handle it with monitoring only.

### Q118

How should evaluation criteria evolve as an agent matures and handles more complex tasks?

- **A.** Evaluation criteria should remain fixed to ensure consistent measurement over time
- **B.** Evaluation criteria should expand progressively: starting with correctness baselines, adding quality metrics as correctness stabilizes, then adding efficiency and style metrics as quality improves
- **C.** Evaluation criteria should become simpler over time as the agent improves
- **D.** Evaluation criteria are only needed during the initial deployment phase

### Q119

What is the value of comparing an agent's execution trace against its planning artifact?

- **A.** It has no value; traces and plans serve different purposes
- **B.** It enables detection of plan adherence (did the agent follow its plan?), adaptive deviation (did it productively adjust?), and drift/failure (did it deviate harmfully?), providing critical insight for both current task evaluation and future tuning
- **C.** It is only useful for billing purposes
- **D.** It is only relevant for multi-agent systems

### Q120

An organization tracks these metrics for their fleet of agents: tasks completed per day, average task duration, failure rate, human escalation rate, and user satisfaction score. Which metric combination BEST indicates the need for tuning?

- **A.** Low failure rate with high user satisfaction — the agent is working well
- **B.** High task completion with low user satisfaction — the agent completes tasks but the quality is insufficient for users
- **C.** Low task completion with low failure rate — the agent is cautious but not productive
- **D.** High failure rate with high escalation rate — the agent correctly recognizes its limitations

### Q121

Logs show the agent repeatedly passed invalid arguments to an MCP tool, ignoring that tool's documented schema. Classify the root cause.

- **A.** Tool misuse
- **B.** Environment/infrastructure outage
- **C.** Network transient error
- **D.** Memory expiration

### Q122

What should agent evaluation be grounded in?

- **A.** The agent's own confidence that the task is done
- **B.** System signals such as status checks, scans, and review outcomes, generated partly by automated scanning tools
- **C.** The number of files changed
- **D.** How quickly the agent finished

### Q123

An agent wrote code that calls a long-removed API because it 'recalled' the old signature. Which root-cause class is this?

- **A.** Tool misuse
- **B.** A context/reasoning error (acting on stale or incorrect knowledge)
- **C.** An environment/infrastructure outage
- **D.** A network transient error

## 5. Orchestrate multi-agent coordination

### Q124

In a multi-agent orchestration pattern, what characterizes a 'fan-out/fan-in' approach?

- **A.** Agents are arranged in a strict hierarchy where each level reports to the level above
- **B.** A coordinator dispatches sub-tasks to multiple agents in parallel (fan-out), then aggregates their results (fan-in)
- **C.** Agents take turns executing one at a time in a round-robin fashion
- **D.** All agents share a single context window and collaborate in real-time

### Q125

Which orchestration pattern would be MOST appropriate for a workflow where an agent writes code, then a different agent reviews it, then a third agent writes tests?

- **A.** Parallel orchestration
- **B.** Fan-out/fan-in orchestration
- **C.** Sequential orchestration
- **D.** Hierarchical orchestration

### Q126

What is agent isolation in a multi-agent system?

- **A.** Running each agent on a separate physical server
- **B.** Ensuring each agent has its own scoped context, permissions, and resources, preventing unintended interference between agents
- **C.** Preventing agents from accessing the internet
- **D.** Running agents at different times of day to avoid resource contention

### Q127

Select TWO types of conflicts that can occur in multi-agent systems.

- **A.** Merge conflicts when multiple agents modify the same files concurrently
- **B.** License conflicts when agents use different open-source libraries
- **C.** Duplicated effort when multiple agents unknowingly work on the same sub-task
- **D.** Time zone conflicts when agents are deployed in different regions

### Q128

When a multi-agent workflow fails partway through, what is the MOST robust recovery strategy?

- **A.** Restart the entire workflow from the beginning
- **B.** Implement rollback capabilities for completed steps and human-in-the-loop escalation for ambiguous failure states
- **C.** Ignore the failure and continue with the remaining steps
- **D.** Delete all artifacts produced by the failed workflow

### Q129

What does agent lifecycle management encompass?

- **A.** Only the initial deployment of agents
- **B.** The full process of adding, configuring, updating, monitoring, and retiring agents within a system
- **C.** Only monitoring agent performance metrics
- **D.** Only removing agents that are no longer needed

### Q130

A team has a multi-agent system where Agent A generates code and Agent B reviews it. Agent B consistently flags false positives. What is the MOST effective improvement?

- **A.** Remove Agent B and rely on human review only
- **B.** Tune Agent B's instructions to include examples of acceptable patterns, and add a feedback loop where Agent A's successful PRs calibrate Agent B's thresholds
- **C.** Give Agent B access to Agent A's internal reasoning to reduce misunderstandings
- **D.** Merge Agent A and Agent B into a single agent that writes and reviews its own code

### Q131

A team has set up three agents: Agent A writes frontend code, Agent B writes backend API endpoints, and Agent C writes integration tests. They work on the same feature simultaneously. Agent A defines API request shapes based on its frontend needs. Agent B designs the API independently based on the spec document. Agent C writes integration tests that reference the endpoint signatures from Agent B's initial code.

What coordination problem is MOST likely to occur?

- **A.** All three agents will produce identical code
- **B.** Agent A's expected API shape and Agent B's actual API shape will diverge, and Agent C's tests will break when Agent B modifies its endpoints after Agent C has already written tests against the initial version
- **C.** The agents will enter an infinite loop
- **D.** Agent C will complete before Agents A and B

### Q132

How should a hierarchical multi-agent system handle a situation where a subordinate agent fails repeatedly?

- **A.** The supervisor agent should indefinitely retry the failed task
- **B.** The supervisor should detect the repeated failure, attempt reassignment to a different agent or strategy, and escalate to human review if recovery is not possible
- **C.** The entire hierarchy should shut down immediately
- **D.** The failed agent should be allowed to continue indefinitely since it might eventually succeed

### Q133

When designing a multi-agent workflow, what is the PRIMARY benefit of defining clear agent boundaries?

- **A.** It reduces the total number of API calls
- **B.** It makes each agent independently testable, debuggable, and replaceable, and prevents unintended interactions between agents
- **C.** It forces all agents to use the same programming language
- **D.** It automatically synchronizes agent state

### Q134

Select TWO valid strategies for preventing duplicated effort in a multi-agent system.

- **A.** Use a shared task queue or work-tracking system that agents check before starting work
- **B.** Give all agents identical instructions and hope they naturally avoid overlap
- **C.** Implement a locking mechanism where an agent claims a task before beginning, preventing others from taking the same task
- **D.** Run all agents on the same physical server

### Q135

You are designing a multi-agent system for a CI/CD pipeline. The pipeline has these stages: (1) Code linting, (2) Unit tests, (3) Integration tests, (4) Security scanning, (5) Deployment to staging. Stages 1-2 can run independently. Stage 3 depends on stage 2. Stage 4 can run independently. Stage 5 depends on stages 3 and 4.

Which orchestration pattern BEST fits this workflow?

- **A.** Strictly sequential: 1 then 2 then 3 then 4 then 5
- **B.** Fully parallel: all 5 stages run simultaneously
- **C.** Hybrid: fan-out stages 1, 2, and 4 in parallel; stage 3 after 2 completes; stage 5 after 3 and 4 complete (fan-in at 5)
- **D.** Hierarchical: a supervisor agent decides the order at runtime

### Q136

What is the role of a 'coordinator' agent in a multi-agent orchestration?

- **A.** The coordinator performs all the actual work while other agents observe
- **B.** The coordinator distributes tasks, monitors progress, handles inter-agent communication, aggregates results, and manages failure recovery
- **C.** The coordinator only handles logging and monitoring
- **D.** The coordinator is optional and has no impact on system reliability

### Q137

In a multi-agent system, what is a 'contradictory output' conflict?

- **A.** Two agents produce code that fails to compile
- **B.** Two agents produce valid but mutually incompatible results for related sub-tasks, such as different API endpoint designs that serve the same client
- **C.** Two agents run at the same time
- **D.** Two agents use different programming languages

### Q138

A company runs a multi-agent system with: Agent A (code generation), Agent B (code review), Agent C (test generation), and Agent D (deployment). During a production incident, the investigation reveals:  
- Agent A generated code with a subtle race condition  
- Agent B reviewed the code but did not catch the race condition  
- Agent C generated tests that didn't cover the concurrent execution path  
- Agent D deployed the code to production after all checks passed

What systemic improvement would BEST prevent this class of failure?

- **A.** Replace all agents with a single more capable agent
- **B.** Replace Agent B with a human reviewer
- **C.** Add concurrency-specific evaluation: instruct Agent B to check for race conditions explicitly, add concurrent test scenarios to Agent C's mandate, and create an Agent E (concurrency analyzer) that runs specialized static analysis for concurrency issues before Agent D deploys
- **D.** Add more unit tests

### Q139

When should an organization consider retiring an agent from a multi-agent system?

- **A.** Only when the agent starts producing errors
- **B.** When the agent's role has been made redundant by other system changes, when its maintenance cost exceeds its value, when its capabilities no longer match the system's evolved requirements, or when it introduces more coordination overhead than it resolves
- **C.** Agents should never be retired once deployed
- **D.** Only when a direct replacement agent is available

### Q140

Select TWO critical steps when retiring an agent from a multi-agent system.

- **A.** Immediately delete all of the agent's configuration and logs
- **B.** Verify that no other agents or workflows depend on the retiring agent's outputs before removing it
- **C.** Preserve the agent's execution history and audit trail for compliance and future reference
- **D.** Transfer the agent's permissions to a random remaining agent

### Q141

In a hierarchical multi-agent system, what happens when the supervisor agent fails?

- **A.** All subordinate agents continue operating normally since they are independent
- **B.** The system loses coordination: subordinate agents may continue their current tasks but cannot receive new tasks, cannot be re-directed, and have no failure recovery oversight — requiring a fallback mechanism such as a backup supervisor or human escalation
- **C.** Subordinate agents automatically elect a new supervisor
- **D.** The system is completely unaffected since the supervisor only monitors metrics

### Q142

What is an 'emergent behavior' in a multi-agent system?

- **A.** A behavior that was explicitly programmed into each agent
- **B.** A system-level behavior that arises from the interaction of multiple agents but was not explicitly designed into any individual agent, which can be either beneficial or harmful
- **C.** A behavior that only appears during testing but not in production
- **D.** A behavior caused by a bug in the orchestration framework

### Q143

How should observability be structured in a multi-agent system to enable effective debugging?

- **A.** Each agent logs to its own isolated log file with no common identifiers
- **B.** Implement distributed tracing with correlation IDs that follow a task across all agents, enabling reconstruction of the complete task lifecycle from initiation through all agent interactions to completion
- **C.** Only the supervisor agent needs logging; subordinates don't generate useful logs
- **D.** Observability is not needed if the agents have good instructions

### Q144

A multi-agent system uses a coordinator that distributes tasks to worker agents. The coordinator becomes a bottleneck as the number of concurrent tasks increases. What architectural improvement addresses this?

- **A.** Add more worker agents to handle the load
- **B.** Implement a decentralized coordination pattern using a shared task queue (e.g., backed by a message broker) where workers pull tasks independently, reducing reliance on a single coordinator and enabling horizontal scaling
- **C.** Increase the coordinator's context window to handle more tasks simultaneously
- **D.** Reduce the number of tasks to match the coordinator's capacity

### Q145

Two agents run in parallel and both edit the same file, producing conflicting changes. Which TWO best prevent and resolve this?

- **A.** Configure agent isolation for parallel execution (separate branches/worktrees)
- **B.** Detect and resolve overlapping-change conflicts before merge
- **C.** Let both push to main and let git sort it out
- **D.** Give both agents the identical task
- **E.** Disable pull requests

### Q146

A multi-agent workflow shows a stalled execution and degraded coordination between agents. Which recovery approach fits the GH-600 guidance?

- **A.** Increase every agent's autonomy so they self-resolve
- **B.** Implement recovery patterns including rollback and human-in-the-loop
- **C.** Delete the stalled agent's branch and continue silently
- **D.** Disable logging to reduce overhead

### Q147

In the Copilot SDK, how is a sub-agent selected to handle an incoming prompt when intent matching is enabled?

- **A.** Randomly from the customAgents array
- **B.** By matching the prompt's intent against each agent's name and description (infer is true by default)
- **C.** Always the first agent listed
- **D.** Only the agent with the most tools

## 6. Implement guardrails and accountability

### Q148

Which risk classification category describes the danger of an agent accidentally exposing API keys in a public repository?

- **A.** Operational risk
- **B.** Security risk
- **C.** Compliance risk
- **D.** Reputational risk

### Q149

How does the principle of least privilege apply to AI agents in GitHub?

- **A.** Agents should be given the minimum permissions necessary to complete their assigned tasks, nothing more
- **B.** Agents should have broad permissions to be maximally effective
- **C.** Least privilege only applies to human users, not automated agents
- **D.** Agents should have read-only access to all repositories by default

### Q150

A team configures a branch protection rule requiring at least 2 approving reviews before merging to main. How does this serve as an agent guardrail?

- **A.** It prevents the agent from pushing code to any branch
- **B.** It ensures that even if an agent creates a PR, at least two humans (or authorized reviewers) must approve the changes before they reach the production branch
- **C.** It automatically reverts any agent-generated code
- **D.** It restricts agents to read-only access

### Q151

When should a human-in-the-loop checkpoint be triggered in an agentic workflow?

- **A.** Only when the agent encounters a runtime error
- **B.** When the agent is about to perform a high-risk action, when it encounters ambiguity it cannot resolve, or when it reaches a predefined decision boundary
- **C.** At every single step to ensure maximum safety
- **D.** Only at the end of the workflow before final delivery

### Q152

A fintech company wants to deploy an AI agent that automatically fixes security vulnerabilities detected by Dependabot in their payment processing service. The service handles PCI-DSS regulated credit card data. The team wants the agent to work quickly to minimize exposure windows.

Which guardrail configuration BEST balances velocity with compliance requirements?

- **A.** Give the agent full autonomy (Level 4) to fix and merge patches immediately, since speed is the priority
- **B.** Configure the agent at Level 2: it can create PRs with fixes automatically, but require CODEOWNERS approval from the security team plus passing CodeQL and integration tests before merge
- **C.** Restrict the agent to Level 0 and have humans fix all vulnerabilities manually
- **D.** Allow the agent to merge directly to main but require a post-deployment audit review within 48 hours

### Q153

Your organization is implementing AI agents across 15 development teams. Some teams work on public-facing consumer applications, some on internal tools, and some on regulated financial services. The CISO wants a unified guardrail policy.

What approach BEST balances uniform governance with team-specific needs?

- **A.** Apply the strictest guardrails from the financial services team to all 15 teams
- **B.** Define a baseline policy with organization-wide required checks (secret scanning, branch protection), then allow team-specific overlays that can add stricter controls (additional CODEOWNERS, required reviews) based on their risk profile
- **C.** Let each team define its own policies independently
- **D.** Apply no guardrails since they slow down development

### Q154

A CODEOWNERS file contains: '\*.sql @database-team'. What guardrail does this create for an AI agent?

- **A.** The agent cannot read SQL files
- **B.** Any PR the agent creates that modifies SQL files will automatically require review from the database-team before it can be merged
- **C.** The agent must be a member of the database-team to modify SQL files
- **D.** SQL files are automatically excluded from the agent's context

### Q155

What is a 'required check' in the context of GitHub branch protection, and how does it serve as an agent guardrail?

- **A.** A required check is a CI job that must pass before a PR can merge; for agents, it ensures their changes meet quality gates regardless of who created the PR
- **B.** A required check is a manual review step that only applies to human contributors
- **C.** A required check automatically fixes failing code before merge
- **D.** A required check is a GitHub feature that counts the number of commits in a PR

### Q156

An AI agent accidentally commits a file containing a database connection string. Which native GitHub feature would detect this?

- **A.** Dependabot
- **B.** CodeQL
- **C.** Secret scanning
- **D.** GitHub Actions

### Q157

How does the principle of 'defense in depth' apply to agent guardrails?

- **A.** Use a single, very strict guardrail to prevent all possible issues
- **B.** Layer multiple independent guardrails (permissions, branch protection, required checks, CODEOWNERS, secret scanning) so that if one fails, others still provide protection
- **C.** Only apply guardrails at the point of deployment, not during development
- **D.** Defense in depth is a network security concept that doesn't apply to agent guardrails

### Q158

A financial services company is deploying agents that can read production database queries for debugging purposes. Compliance requires: (1) All data access must be logged, (2) PII must not be displayed in agent outputs, (3) Access must be revocable within 1 hour, (4) A quarterly audit trail must be available.

Which guardrail architecture satisfies all four compliance requirements?

- **A.** Give agents direct database credentials with verbose logging enabled
- **B.** Implement a database proxy layer that: logs all queries to an audit store (req 1), redacts PII fields in query results before returning to the agent (req 2), uses short-lived tokens revocable via a central control plane (req 3), and exports the audit log for quarterly review (req 4)
- **C.** Restrict agents to read-only access and rely on the database's built-in audit logging
- **D.** Manually review each agent query before execution

### Q159

Select THREE guardrails that should be applied when an agent has the ability to create GitHub releases.

- **A.** Require signed commits on the release branch to verify the integrity of all included changes
- **B.** Require approval from designated release managers (via CODEOWNERS or required reviewers) before the release is published
- **C.** Allow the agent to release directly to production without any checks, since release frequency improves development velocity
- **D.** Require all CI checks (tests, security scans, build verification) to pass before the release is created
- **E.** Disable branch protection on the release branch for faster releases

### Q160

How do GitHub rulesets differ from traditional branch protection rules, and why does this matter for agent guardrails?

- **A.** There is no meaningful difference between rulesets and branch protection
- **B.** Rulesets provide more granular, composable, and targetable protection policies that can be applied across multiple branches and repositories, with bypass permissions and conditions — giving organizations finer-grained control over agent behavior than traditional branch protection
- **C.** Rulesets replace branch protection entirely and cannot be used alongside it
- **D.** Rulesets only apply to enterprise-tier GitHub accounts

### Q161

A team runs an agent that automatically closes stale issues (no activity for 90 days). A user complains that the agent closed their issue, which was blocked waiting for an upstream dependency and had intentionally been left open. The issue had a 'blocked' label.

What guardrail should be added to prevent this from happening again?

- **A.** Increase the staleness threshold from 90 to 180 days
- **B.** Add an exclusion rule to the agent's instructions: do not close issues with 'blocked,' 'on-hold,' or 'waiting-upstream' labels, regardless of inactivity duration. Additionally, the agent should comment on candidate issues before closing them, giving a grace period for objections.
- **C.** Remove the agent entirely and let humans manage issue cleanup
- **D.** Make the agent require approval for every issue closure

### Q162

What is the relationship between the principle of least privilege and blast radius in agent security?

- **A.** They are unrelated concepts
- **B.** Least privilege directly controls blast radius: by limiting an agent's permissions to only what it needs, the maximum damage it can cause (intentionally or accidentally) is bounded to those permissions, containing the blast radius of any failure or compromise
- **C.** Least privilege increases blast radius by restricting the agent's recovery options
- **D.** Blast radius only applies to multi-agent systems, while least privilege applies to all agents

### Q163

A security audit reveals that an agent has been using a personal access token (PAT) with admin scope that was created 18 months ago. What security guardrail failures does this represent?

- **A.** No failure — long-lived PATs are standard practice for agents
- **B.** Two failures: violation of least privilege (admin scope is excessive for most agent tasks) and lack of credential rotation (18 months without rotation significantly increases the risk of compromise)
- **C.** One failure: the token should have been a GitHub App token instead
- **D.** Three failures: wrong scope, no rotation, and the token should be stored in a database

### Q164

Why should guardrails be tested and verified, not just configured?

- **A.** Testing guardrails is unnecessary if they are configured correctly
- **B.** Configuration alone doesn't guarantee enforcement: guardrails can be misconfigured, circumvented by edge cases, or rendered ineffective by system changes. Regular testing verifies that guardrails actually prevent the behaviors they were designed to block.
- **C.** Guardrails are self-testing once enabled
- **D.** Testing guardrails wastes engineering time that could be spent on features

### Q165

By default, where can the GitHub Copilot cloud (coding) agent push commits?

- **A.** Directly to the default branch (main)
- **B.** To the pull request branch, or a new branch prefixed copilot/
- **C.** To any branch, including protected ones
- **D.** Only to release tags

### Q166

Which TWO are TRUE about the Copilot cloud agent's default guardrails?

- **A.** It is restricted from pushing to the default branch and from merging pull requests
- **B.** Workflows it triggers are blocked until someone with write access approves them
- **C.** It can approve its own draft PRs and mark them ready for review
- **D.** It can run arbitrary direct git commands
- **E.** It bypasses branch rulesets that apply to humans

### Q167

Where should secrets NOT live for an agent? Select TWO.

- **A.** Instruction files
- **B.** Plain-text workflow YAML
- **C.** GitHub Actions secrets/variables
- **D.** A protected runtime secret boundary

### Q168

Which gives the strongest enforcement that a forbidden tool never runs, independent of the model's reasoning?

- **A.** A line in the instructions saying 'don't use delete'
- **B.** A pre-tool-use hook that blocks the command
- **C.** A comment in the PR template
- **D.** A higher autonomy level

## Targeted practice

### Q169

A planning agent proposes changes for a repository migration. The plan follows the required schema, but one step targets a different repository and the base commit has changed since planning. The workflow requires maintainer approval before edits. What should the coordinator do?

- **A.** Let the executor run the in-scope steps now and send the rest for review.
- **B.** Reject the proposed plan, refresh the repository state, and require approval of the corrected plan before enabling writes.
- **C.** Ask the maintainer to approve the current plan, then let the executor silently drop any out-of-scope steps.
- **D.** Accept the plan because it validates against the schema and rely on tests after the edits.

### Q170

A VS Code custom agent should read GitHub issues and pull requests but should not be able to change them. Your organization already approves GitHub's remote MCP server. Which setup connects the server and limits what the agent can do?

- **A.** Register the server in VS Code and give the agent all its tools; tell the agent in its prompt not to write.
- **B.** List the server in the organization's registry; the registry alone connects it to the custom agent.
- **C.** Register the GitHub MCP endpoint as an HTTP server in VS Code, expose only the needed read tools to the custom agent, and authenticate with minimal access.
- **D.** List issue and pull-request tools in the agent profile without a server connection, since the profile handles transport and authentication.

### Q171

A scheduled agent should prepare documentation updates without a human initiating each run. It must open reviewable pull requests in one repository but must not push directly to the default branch or merge. Which design fits?

- **A.** Allow the dedicated agent identity to create a topic branch, push its commits there, and open a PR in that repository. Enforce default-branch review and deny the agent a bypass.
- **B.** Give the agent a read-only repository identity and rely on its ability to write to the runner's local checkout to publish a PR.
- **C.** Let the agent push directly to the default branch once local tests pass, then open a PR documenting the change.
- **D.** Use an organization-admin identity so branch protections cannot prevent it from opening a PR.

### Q172

A maintainer asks who authorized an agent to change a release checklist and which exact run made the edit. Which evidence should the workflow record?

- **A.** The agent's final summary and the total number of edited lines.
- **B.** The user who owns the repository and a list of every available agent tool.
- **C.** A copy of the full prompt and unredacted responses from all tools.
- **D.** The run ID, acting identity, affected item, action outcome, and authorization reference, linked from the resulting PR or workflow artifact.

### Q173

A release-notes agent updated two checklist entries through an API before a third update failed permanently. Another user edited one of the two entries after the agent's update. How should the workflow roll back?

- **A.** Retry the entire job without checking which updates already succeeded.
- **B.** Use the recorded before/after versions to reverse only changes still attributable to the failed run, verify the result, and escalate the independently edited entry.
- **C.** Restore both entries from the initial snapshot regardless of intervening edits.
- **D.** Mark the run as complete and let the next scheduled job reconcile the state.

### Q174

An agent uses memory across weekly documentation jobs. Which policy keeps memory useful without treating old scratch notes as permanent instructions?

- **A.** Expire all memory, including approved decisions, whenever the context window fills.
- **B.** Keep every intermediate tool response for a year and reset only after a failure.
- **C.** Separate scratch notes from verified decisions, expire transient facts, prune superseded entries, and reset task-local memory at task completion or a scope change.
- **D.** Preserve the most recently used notes indefinitely and purge anything the agent has not referenced today.

### Q175

A CI agent is resuming a task started in an IDE. Its local summary still says to use API v1, but the linked issue records an approved switch to v2 and the branch has advanced. What should it do?

- **A.** Load the shared checkpoint, reconcile it with the latest approved decision and current branch revision, refresh stale items, and resume from the last verified step.
- **B.** Trust the local summary because it is already part of the agent's context.
- **C.** Merge both versions into the prompt and let the model choose whichever version best fits the patch.
- **D.** Discard all completed work and restart from the original task description.

### Q176

Evaluation shows that a documentation agent fails on tasks where retrieval supplies policies from retired services. It succeeds when given the same current-service inputs without that extra memory. What should the team change first?

- **A.** Raise the retrieval limit so current-service documents have more chances to appear.
- **B.** Add a generic reminder to be accurate but leave the retrieval scope unchanged.
- **C.** Disable all memory permanently and judge the result on the next production run.
- **D.** Filter retrieval by service and policy version, invalidate retired policies, and rerun the same evaluation cases and a regression set.

### Q177

A PR summarizer routinely calls a broad repository search, adding latency and irrelevant context. On the benchmark, reading the PR title and diff yields equally accurate summaries. The agent currently has write tools it never needs. Which tuning change best fits the evidence?

- **A.** Keep all tools enabled and add more search retries to improve results.
- **B.** Make PR metadata and diff tools the default, remove unneeded write access, and compare accuracy and latency against the baseline.
- **C.** Remove the diff tool and use only the PR title to minimize tool calls.
- **D.** Require manual approval for every repository read while keeping write access for flexibility.

### Q178

A generator handed off a patch to a reviewer, the reviewer recorded a pass, and the shipped change later failed. Which artifact would best let the team determine whether the reviewer checked the same revision that shipped?

- **A.** An aggregate count of review passes and failures for the week.
- **B.** The final PR diff and a list of agent names.
- **C.** A correlated run record with agent versions, input and output revisions, handoff timestamps, decision summaries, and links to check results and the shipped commit.
- **D.** A chronological transcript with no task identifiers, revision references, or links to workflow runs.

### Q179

Three agents in a coordinated run have different symptoms. Worker 1 exited with a terminal error before producing its required artifact. Worker 2 is still marked running but has not sent a heartbeat or made progress for longer than its timeout. Worker 3 produced two of three required outputs and exited. How should the coordinator classify them?

- **A.** Worker 1 failed, Worker 2 stalled, and Worker 3 completed only partially. Verify any usable outputs before resuming dependent work.
- **B.** All three stalled because the overall workflow has not finished.
- **C.** Worker 1 failed, Worker 2 is healthy because it is marked running, and Worker 3 succeeded because it produced usable outputs.
- **D.** Worker 1 is partial, Worker 2 failed, and Worker 3 stalled.

### Q180

A coordinator must add a new test agent and gradually replace its existing reviewer. Several runs are already in flight. Which rollout protects those runs and preserves the audit trail?

- **A.** Replace the reviewer profile in place and send the new test agent work immediately so all runs use the same configuration.
- **B.** Cancel all active runs before testing the changes, then restart them against the newest versions.
- **C.** Give both new agents production write access and accept whichever output arrives first.
- **D.** Define the new agent's input/output contract and permissions, shadow-test the changes, pin in-flight runs to their existing versions, and route new runs to the validated versions gradually.

### Q181

A support agent can draft issue replies. Company policy forbids publishing private customer details and requires human judgment for disputed account actions. Which design balances delivery speed and Responsible AI requirements?

- **A.** Publish replies automatically and run a privacy audit at the end of each month.
- **B.** Allow routine drafts and permitted low-risk actions to proceed, block prohibited disclosures at the publishing boundary, and route disputed or irreversible account actions to an authorized reviewer.
- **C.** Let a maintainer approve exceptions for all disclosures through the same queue as routine drafts.
- **D.** Require approval for every read and draft but let the agent execute disputed account actions directly.

## Answer key

### 1. Prepare agent architecture and SDLC processes

**[Q001](#q001) · B** &nbsp; [P1-1](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L578)  
The defining characteristic of an agent is its ability to operate through a plan-act-evaluate lifecycle, taking autonomous actions toward a goal. An assistant is reactive and responds only to direct prompts without independently pursuing multi-step objectives.

**[Q002](#q002) · B** &nbsp; [P1-2](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L588)  
The agent lifecycle follows plan-act-evaluate in an iterative loop. The agent formulates a plan, takes actions to execute it, evaluates whether the results meet the goal, and refines its approach. This cycle continues until the goal is achieved or the agent determines it cannot proceed.

**[Q003](#q003) · B, C** &nbsp; [P1-3](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L598)  
Context pollution degrades agent performance by flooding its context with irrelevant data, leading to poor decisions. Over-autonomy is dangerous because agents operating beyond appropriate authority levels can cause unintended consequences. Human-in-the-loop and structured outputs are best practices, not anti-patterns.

**[Q004](#q004) · B** &nbsp; [P1-4](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L608)  
Success criteria must define what the agent should achieve (expected outcomes), what boundaries it must respect (operational constraints), and how to determine when the task is complete (measurable completion criteria). These guide both the agent's behavior and the evaluation of its performance.

**[Q005](#q005) · B** &nbsp; [P1-5](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L618)  
A plan-first approach is best when tasks have dependent steps and high reversal costs. Planning upfront allows the agent to identify dependencies, allocate resources, and anticipate failure modes before committing to irreversible actions. Interleaved planning suits exploratory or real-time scenarios better.

**[Q006](#q006) · A** &nbsp; [P1-6](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L628)  
Goal drift occurs when an agent gradually moves away from its original objective, often due to accumulated context, ambiguous instructions, or intermediate results that shift the agent's focus. It is a recognized anti-pattern that can be mitigated through clear success criteria and periodic goal re-evaluation.

**[Q007](#q007) · B** &nbsp; [P1-8](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L648)  
In the GitHub contributor model, AI agents are treated as contributors. They submit changes through pull requests, must respect branch protection rules, and have their work reviewed by humans (or other agents) before merging. This ensures accountability and maintains code quality guardrails.

**[Q008](#q008) · B** &nbsp; [P1-9](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L658)  
Observability gives developers and operators visibility into what the agent did, why it made certain decisions, and where things went wrong. This is critical for debugging failures, auditing agent behavior for compliance, and building trust with stakeholders who need to understand how automated decisions were made.

**[Q009](#q009) · B** &nbsp; [P1-53](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L668)  
Agent mode enables autonomous multi-step workflows: the model plans a sequence of actions, invokes tools (file edits, terminal commands, MCP tools), and iterates until the task is complete. It surfaces risky terminal commands for user approval. Ask mode is read-only — it can read code and answer questions but does not make changes. This distinction maps to the autonomy spectrum: Agent mode operates at Level 2-3, while Ask mode operates at Level 0.

**[Q010](#q010) · B** &nbsp; [P2-1](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1163)  
An event-driven agent with human escalation for ambiguous cases is the best fit. It processes issues as they arrive (reducing response time), handles clear-cut cases autonomously (labels, assignments), and escalates ambiguous issues to humans. A daily batch creates delays, full autonomy risks misclassification, and a reactive assistant doesn't scale to 50-100 issues/day.

**[Q011](#q011) · C** &nbsp; [P2-2](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1174)  
Both anti-patterns are critically dangerous for database migrations. Scope creep could lead the agent to make unintended application changes. Missing traceability makes it impossible to audit what schema changes were applied and why, which is essential for rollback capability and compliance. In database migrations, both anti-patterns create serious operational and compliance risks.

**[Q012](#q012) · B** &nbsp; [P2-3](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1184)  
A well-defined planning artifact provides the agent with clear structure: a specific goal, ordered sub-tasks with expected outputs, measurable success criteria, and defined escalation triggers. This gives the agent a roadmap and enables evaluation of its progress. Vague instructions lead to goal drift and ambiguous execution.

**[Q013](#q013) · B** &nbsp; [P2-4](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1194)  
Autonomy should be reduced when risk increases: unfamiliar codebases increase the chance of incorrect assumptions, irreversible actions raise the cost of mistakes, and regulated environments demand documented human oversight. Good past performance on familiar tasks doesn't guarantee safety in new contexts.

**[Q014](#q014) · A, C** &nbsp; [P2-5](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1204)  
Plan-and-execute workflows are characterized by upfront planning (creating an explicit plan before acting) and iterative evaluation (checking intermediate results against the plan and adjusting). Reactive workflows respond to prompts without planning, and neither workflow type is limited to a single API call.

**[Q015](#q015) · C** &nbsp; [P2-6](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1214)  
Scope creep occurs when an agent expands its actions beyond its defined task. The agent was assigned to refactor long functions but expanded into variable renaming, which was not part of its mandate. This is distinct from goal drift (shifting objectives) because the original goal hasn't changed — the agent is simply doing more than it should.

**[Q016](#q016) · B** &nbsp; [P2-8](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1234)  
Giving a single agent authority over code, deployment, and customer support combines over-autonomy (too much decision-making power) with scope creep (too broad a mandate). Failures become harder to diagnose because the blast radius spans multiple domains. Best practice is to scope agents to specific domains with appropriate autonomy levels for each.

**[Q017](#q017) · B** &nbsp; [P2-9](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1244)  
Well-defined inputs and outputs are essential for reliable agent behavior. Specific inputs (commits, PRs, issues since last tag) bound the agent's data scope. Structured outputs (categorized changes, attributions) provide clear success criteria. Vague inputs/outputs lead to inconsistent results and make evaluation impossible.

**[Q018](#q018) · B** &nbsp; [P3-1](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1757)  
For critical infrastructure, progressive autonomy is key. Steps 1-2 (data gathering, correlation) are read-only and low-risk — the agent can do these autonomously to speed up diagnosis. Step 4 (remediation execution) is high-risk and irreversible — it requires human approval. This architecture minimizes response time while maintaining safety for production-affecting actions.

**[Q019](#q019) · A, B, C** &nbsp; [P3-2](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1768)  
Missing traceability prevents post-incident diagnosis. Over-autonomy allows irreversible damage before anyone notices. Goal drift causes the agent to pursue increasingly wrong objectives. Together, these create a scenario where the agent does damage (over-autonomy), for the wrong reasons (goal drift), and no one can determine what happened (missing traceability). Structured output and health checks are best practices.

**[Q020](#q020) · B** &nbsp; [P3-3](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1779)  
In regulated healthcare, defect costs include patient safety risks, FDA compliance violations, and HIPAA exposure. A 13-minute time savings per PR is insignificant compared to the cost of a compliance violation or safety incident caused by a hastily generated PR that slipped through review. Regulated environments should optimize for reliability over speed.

**[Q021](#q021) · B** &nbsp; [P3-4](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1789)  
Planning artifacts (the intended plan) and observability data (the actual execution) form a pair. By comparing what the agent planned to do against what it actually did, teams can detect deviations, identify where and why the agent diverged from its plan, and determine if the deviation was beneficial (adaptive) or harmful (drift/failure).

**[Q022](#q022) · B** &nbsp; [P3-6](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1809)  
Scope creep and goal drift are related but distinct. Scope creep: the agent's goal stays the same, but it does more than authorized (e.g., tasked with refactoring but also renames variables). Goal drift: the agent's actual objective gradually shifts (e.g., tasked with improving performance but gradually optimizes for code readability instead). Both need different detection and prevention strategies.

**[Q023](#q023) · B** &nbsp; [P3-7](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1819)  
Adaptive re-planning is the correct approach. The agent should detect that external changes have invalidated its plan (through observability), pause to avoid acting on stale assumptions, re-evaluate the current actual state, create an updated plan from the current position, and resume. This preserves completed work while adapting to new reality.

**[Q024](#q024) · B** &nbsp; [P3-9](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1839)  
The agent needs dependency graph awareness to handle coordinated updates correctly. During planning, it should analyze the dependency graph to detect shared libraries, plan multi-service updates as atomic units, and validate cross-service compatibility. Independent updates ignore the problem, and restricting scope means shared dependencies never get updated.

**[Q025](#q025) · B** &nbsp; [P3-53](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1850)  
Agent mode includes a safety mechanism for terminal commands: it classifies commands by risk level and presents potentially destructive operations (like rm -rf, database mutations, or force pushes) for explicit user approval. This balances autonomy with safety — routine commands like running tests or listing files can proceed without interruption, while high-risk commands get a human-in-the-loop check. The exact approval policy is configurable.

**[Q026](#q026) · C** &nbsp; [S12](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L181)  
Hidden reasoning exposes only outputs without intermediate artifacts. Planless execution is changing code with no plan at all; this is about no intermediate artifacts.

**[Q027](#q027) · B** &nbsp; [S13](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L194)  
Plan-first with read-only planning tools and an explicit handoff. Tool allowlists and gates are enforcement; 'instructions not to edit' are only guidance.

**[Q028](#q028) · C** &nbsp; [S14](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L207)  
High-risk paths get CODEOWNERS plus multiple reviews plus stricter rulesets. Automerge is for low risk; single review is medium.

**[Q029](#q029) · A** &nbsp; [C1](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L38)  
copilot-instructions.md is the repo-wide instructions file that Copilot applies automatically. A prompt file only runs when someone invokes it. Issues are not loaded as standing context. The setup-steps workflow prepares the environment, it does not hold guidance. Spark: Copilot also reads AGENTS.md files, a cross-tool convention shared with other coding agents.

**[Q030](#q030) · D** &nbsp; [C2](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L53)  
Path-specific instruction files use applyTo glob frontmatter to target certain files. A heading inside copilot-instructions.md gives no scoping, so the rules still apply everywhere. .copilotignore is not the mechanism for scoped rules. Prompt files are for on-demand tasks, not scoped rules. Spark: scoped rules keep the context window lean, so the model only sees what matters for the file in hand.

**[Q031](#q031) · C** &nbsp; [C3](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L68)  
The setup-steps workflow preinstalls dependencies in the agent's ephemeral GitHub Actions environment before it starts work. Text in an issue or instructions file cannot give the agent credentials or preinstalled packages. Temperature affects output randomness, not dependency installation. Spark: the agent's environment is built fresh for each task, so anything it needs must be reproducible.

**[Q032](#q032) · A** &nbsp; [C4](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L83)  
Copilot looks for a job with exactly the name copilot-setup-steps in .github/workflows/copilot-setup-steps.yml. The trigger event is not what Copilot checks for. .github/agents/ holds custom agent profiles, not workflows. Self-hosted runners are optional. Spark: adding a workflow\_dispatch trigger lets you run the setup by hand and test it before the agent ever uses it.

**[Q033](#q033) · A** &nbsp; [C6](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L113)  
Agent mode runs locally and synchronously, with the developer approving each step. The coding agent works asynchronously, so it does not suit hands-on work. Code review gives feedback, it does not write changes. A scheduled workflow is not interactive. Spark: many teams use agent mode to explore and the coding agent to deliver well-scoped backlog items.

**[Q034](#q034) · C** &nbsp; [C7](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L128)  
The coding agent is built for asynchronous work: assign an issue, get a PR back. Ask mode and edit mode are interactive IDE experiences that need an open session. Inline completions suggest code as you type and cannot complete a whole task. Spark: the coding agent runs inside GitHub Actions, which is why its environment is configured with a workflow file.

**[Q035](#q035) · B** &nbsp; [C8](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L143)  
The parseInvoice() issue is well scoped, testable, and has clear acceptance criteria. An architecture redesign is too broad, and 'Improve performance' is too vague to finish well. A live incident needs immediate human judgement. Spark: write a good agent issue the way you would brief a new teammate: context, scope, and how to verify the result.

**[Q036](#q036) · A** &nbsp; [C9](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L158)  
The spec and plan become reviewable artifacts the implementation is checked against. Spec-driven work does not remove review or tests, and nothing makes LLM output fully deterministic. Spark: GitHub's open-source Spec Kit puts this workflow into practice.

**[Q037](#q037) · A** &nbsp; [C12](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L203)  
This enforces a genuine two-person rule for agent work. Role does not change it, and there is no /approve override. Spark: without this rule, one person could effectively author and approve their own change through the agent.

**[Q038](#q038) · B** &nbsp; [C13](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L218)  
A custom agent profile sets a persona, its instructions, and the tools it may use. A GitHub App is far heavier than needed. Branch protection and .gitattributes have nothing to do with agent personas. Spark: limiting tools per agent applies least privilege to AI.

**[Q039](#q039) · D** &nbsp; [C14](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L233)  
Prompt files are reusable task prompts run on demand. Never store secrets in them. Firewall settings live elsewhere. They complement the instructions file rather than replacing it. Spark: prompt files live in version control, so your best prompts get reviewed and improved like code.

**[Q040](#q040) · C** &nbsp; [C15](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L248)  
Build and test feedback is how the agent loop detects and fixes its own mistakes. Longer titles add nothing. Disabling linting removes a useful signal. Removing the README removes context. Spark: a fast, trustworthy test suite is one of the best investments you can make before adopting agents.

**[Q041](#q041) · D** &nbsp; [C17](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L278)  
Bloated or conflicting instructions dilute the model's context. Adding more rules makes it worse. Switching repositories and Markdown tables are not the cause. Spark: treat instructions like code, and refactor them when they grow.

**[Q042](#q042) · B** &nbsp; [C19](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L308)  
Mentioning @copilot in review comments triggers another iteration. Closing the PR loses its context. Session logs are read-only. Force-pushing can clash with the agent's own pushes. Spark: batching several comments into one review gives the agent a clearer, single round of feedback.

**[Q043](#q043) · D** &nbsp; [C20](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js#L323)  
Session logs show the agent's reasoning and tool calls, which gives traceability. It is not a black box. The audit log and commit messages each show only part of the picture. Spark: this transparency links directly to Domain 6, Guardrails and Accountability.

### 2. Implement tool use and environment interaction

**[Q044](#q044) · B** &nbsp; [P1-10](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L679)  
MCP (Model Context Protocol) is an open protocol that provides a standardized way for AI models and agents to discover and use external tools, APIs, and data sources. It defines how tools advertise their capabilities and how models invoke them.

**[Q045](#q045) · C** &nbsp; [P1-11](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L689)  
The GitHub MCP server is accessed at https://api.githubcopilot.com/mcp/ and is configured as an HTTP-type (streamable HTTP) MCP server in VS Code or other compatible clients.

**[Q046](#q046) · B** &nbsp; [P1-12](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L699)  
Local MCP servers run as child processes on the same machine as the client and communicate via stdio. Remote MCP servers are hosted externally and accessed via HTTPS (streamable HTTP). The transport mechanism and hosting location are the primary differences.

**[Q047](#q047) · C** &nbsp; [P1-13](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L709)  
The GitHub MCP server uses streamable HTTP transport and must be configured with type 'http' in VS Code settings. This differs from local MCP servers that use stdio transport.

**[Q048](#q048) · B** &nbsp; [P1-14](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L719)  
An MCP registry serves as a curated directory of MCP servers. Organizations can use registries to manage which tools are available to agents, enabling tool discovery while maintaining governance over the tool ecosystem. The v0.1 registry spec requires HTTPS endpoints with CORS support.

**[Q049](#q049) · B, C** &nbsp; [P1-15](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L729)  
The MCP registry v0.1 spec requires HTTPS endpoints for security and CORS support for cross-origin access from web-based clients. GraphQL and WebSocket are not requirements of the registry specification.

**[Q050](#q050) · B** &nbsp; [P1-16](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L739)  
The 'Registry only' policy restricts MCP tool usage to servers that are listed in configured registries. This gives organizations centralized control over which tools agents can use, enforced at the organization or enterprise level.

**[Q051](#q051) · C** &nbsp; [P1-17](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L749)  
MCP allow list policies are enforced at the organization and enterprise levels, providing centralized governance over which MCP tools are available across the organization. Individual users cannot override organizational policy restrictions.

**[Q052](#q052) · B** &nbsp; [P1-18](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L759)  
Repository-level permissions scope an agent's access to specific repositories. This follows the principle of least privilege — an agent only gets access to the repositories it needs, preventing accidental or unauthorized changes to other codebases.

**[Q053](#q053) · B** &nbsp; [P1-20](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L779)  
The Copilot cloud agent firewall restricts which network domains a cloud agent can reach. This limits the blast radius of agent actions, preventing it from accessing unauthorized external services and reducing the risk of data exfiltration or unintended network interactions.

**[Q054](#q054) · B** &nbsp; [P1-57](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L829)  
Agent Skills are defined as folders in well-known paths within a project (.github/skills/, .claude/skills/, .agents/skills/) or in the user's home directory (\~/.copilot/skills/) for personal skills. This convention-over-configuration approach makes skills discoverable by the agent without requiring registry publication or package manager integration.

**[Q055](#q055) · C** &nbsp; [P2-12](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1287)  
The third option provides clear, specific, actionable instructions that cover all four requirements with enough detail for the agent to follow them consistently. It specifies when to apply each rule and the scope of each requirement. Vague instructions lead to inconsistent agent behavior.

**[Q056](#q056) · B** &nbsp; [P2-13](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1298)  
The pull\_request event with types \[opened, synchronize\] triggers when a PR is first created and when new commits are pushed to the PR branch. This ensures the agent runs on initial submission and on updates. The 'push' event fires on all pushes regardless of PR context, and the others are unrelated to PR activity.

**[Q057](#q057) · B** &nbsp; [P2-14](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1308)  
A 403 'Resource not accessible by integration' error typically means the GITHUB\_TOKEN doesn't have the required permissions for the action. GitHub Actions workflows need explicit permission grants. Adding 'permissions: pull-requests: write' to the workflow YAML grants the token the ability to create pull requests.

**[Q058](#q058) · B** &nbsp; [P2-15](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1319)  
Branch-based scoping restricts which branches an agent can interact with. For example, an agent might be limited to creating branches with a prefix like 'agent/' or 'copilot/', preventing it from pushing directly to main or other protected branches. This adds a layer of isolation to agent operations.

**[Q059](#q059) · B** &nbsp; [P2-16](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1329)  
Least privilege means granting the minimum required access: read-only content access to the specific repository needed. Admin access is excessive, write access is unnecessary for reading files, and organization-wide access violates repository-level scoping principles.

**[Q060](#q060) · B** &nbsp; [P2-19](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1359)  
GitHub Actions secrets should be stored in the repository or environment secrets settings and referenced using the ${{ secrets.SECRET\_NAME }} expression. Secrets are masked in logs and never exposed in the workflow file. Hard-coding secrets, committing .env files, or passing them as arguments all risk exposing credentials.

**[Q061](#q061) · B** &nbsp; [P2-57](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1411)  
The Copilot agent SDK embeds the agentic core into any application. This includes the ability to plan and execute multi-step tasks, invoke registered tools, edit files, and run terminal commands — the same capabilities available in Agent mode within the IDE, but now available to custom applications. This enables building custom agentic workflows outside of the standard Copilot Chat interface.

**[Q062](#q062) · B** &nbsp; [P3-10](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1862)  
Under a 'Registry only' policy, the correct process is to submit the new MCP server for organizational review, and if approved, add it to the Azure API Center registry. Once registered, it becomes available to all users automatically. Bypassing the registry violates organizational policy, and changing to 'Allow all' undermines governance for all teams.

**[Q063](#q063) · A, B, C** &nbsp; [P3-11](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1873)  
Remote MCP servers must use HTTPS for encrypted communication, be authorized by organizational policy through approved registries, and have credentials managed securely (not embedded in config files). Plain HTTP exposes data in transit, and disabling CORS removes an important cross-origin security boundary.

**[Q064](#q064) · B** &nbsp; [P3-12](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1884)  
The Copilot cloud agent firewall restricts outbound network access by default. To allow the agent to reach specific external services, their domains must be explicitly added to the firewall's allowed list. This maintains the principle of least privilege for network access — the agent can only reach the services it needs, nothing more.

**[Q065](#q065) · B** &nbsp; [P3-13](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1894)  
A comprehensive approach addresses the caching issue at multiple levels: cache-busting prevents stale responses where possible, cross-referencing validates freshness through independent sources, and documenting the staleness window in instructions helps the agent reason about data reliability. Blind retries don't bypass caches, and direct API calls don't solve the upstream caching issue.

**[Q066](#q066) · B** &nbsp; [P3-14](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1904)  
A 422 'Reference already exists' error means the branch name the agent is trying to create already exists. The fix is to add a pre-check: verify if the branch exists, and if so, either use the existing branch or generate a unique name (e.g., append a timestamp or counter). This is a common error in agents that run repeatedly on the same repository.

**[Q067](#q067) · B** &nbsp; [P3-15](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1915)  
CORS (Cross-Origin Resource Sharing) headers are required so that browser-based clients can make requests to MCP registry endpoints from a different origin. Without CORS support, web-based development environments would be unable to discover available MCP servers from the registry, breaking tool discovery in browser-based workflows.

**[Q068](#q068) · B** &nbsp; [P3-16](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1925)  
Lazy tool loading reduces context consumption by starting with only the tools most likely to be needed. Additional tools are loaded on demand when the agent's task analysis identifies a need. This optimizes context window usage while maintaining access to the full tool set. Removing tools may be premature, and increasing the context window is wasteful.

**[Q069](#q069) · B** &nbsp; [P3-17](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1935)  
The primary decision factor is the tool's resource requirements. Local stdio servers are appropriate when the tool needs access to local files, development environment state, or user-specific resources. Remote HTTP servers are appropriate for shared services (CI/CD, issue trackers, shared databases) that multiple users or agents access from different environments.

**[Q070](#q070) · B, D** &nbsp; [P3-18](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1945)  
Both scenarios involve high-risk situations that exceed the agent's authorized scope. Modifying security-critical authentication logic without permission requires human authorization. Deleting a production database table with 15 downstream dependencies is an irreversible high-impact action that demands human review. Typos and transient timeouts are routine issues the agent can handle.

**[Q071](#q071) · B** &nbsp; [P3-20](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1965)  
Client-level observability that logs all MCP tool invocations provides real usage data: which tools are called, how often, with what parameters, how long they take, and how often they fail. This data informs decisions about tool investment, deprecation, performance optimization, and capacity planning.

**[Q072](#q072) · B** &nbsp; [P3-56](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1996)  
Agent Skills in project directories (.github/skills/, .claude/skills/, .agents/skills/) are part of the repository and available to anyone who clones it. Personal skills in \~/.copilot/skills/ are local to the individual developer's machine and do not travel with the repository. This separation allows teams to share project-specific skills through version control while letting individuals maintain personal workflow customizations.

**[Q073](#q073) · A, B** &nbsp; [S3](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L62)  
Add the server as a tool, then restrict which servers are permitted with an allow list (org/enterprise level, tied to the Copilot seat).

**[Q074](#q074) · B** &nbsp; [S4](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L76)  
Least privilege: repo-scoped, minimum permissions for exactly what the task needs.

**[Q075](#q075) · B** &nbsp; [S5](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L89)  
Transient failures get a bounded retry with backoff first; escalate only if it keeps failing. Rollback is for undoing bad changes, not network blips.

**[Q076](#q076) · A** &nbsp; [S8](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L128)  
Custom agents are .github/agents/\<name\>.agent.md files; fields include applyTo and tools. They do not control branch/PR behavior; the execution context does.

**[Q077](#q077) · B** &nbsp; [S16](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L234)  
Defensive event gating ensures PR-only steps run only in a PR context, even when the workflow has other triggers.

**[Q078](#q078) · B** &nbsp; [S17](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L247)  
Job outputs cross jobs via needs. Step outputs only pass values between steps in the same job.

**[Q079](#q079) · B** &nbsp; [S19](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L273)  
Revise and rerun once; on a second identical failure, escalate with context. This prevents infinite loops and makes failures actionable.

**[Q080](#q080) · B** &nbsp; [S22](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L312)  
GITHUB\_TOKEN actions mostly do not cascade into new workflow runs, preventing loops. PAT and App tokens can trigger further runs, so design carefully.

### 3. Manage memory, state, and execution

**[Q081](#q081) · B** &nbsp; [P1-22](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L840)  
Agentic AI memory is categorized as: short-term (the current conversation/session context window), long-term (information persisted across sessions, such as files or databases), and external (tools, APIs, and data sources the agent can query). This framework helps design appropriate state management strategies.

**[Q082](#q082) · B** &nbsp; [P1-24](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L860)  
Task-relevant memory scoping prevents context pollution — the accumulation of irrelevant information that degrades the agent's ability to reason clearly about its current objective. Excess context can cause confusion, goal drift, and hallucination. While cost and speed may also benefit, the primary concern is reasoning quality.

**[Q083](#q083) · B** &nbsp; [P1-25](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L870)  
GitHub artifacts like pull requests, issues, and commits serve as durable state. An agent can examine a PR's description, review comments, commit history, and linked issues to reconstruct what has been done, what remains, and what feedback needs to be addressed. This makes GitHub itself a form of persistent external memory.

**[Q084](#q084) · B** &nbsp; [P1-26](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L880)  
Context drift occurs when the agent's internal representation of the task state becomes misaligned with reality. This can happen when the agent works from stale data, accumulates irrelevant context, or fails to refresh its understanding after external changes. Detection and correction of context drift is important for long-running agent tasks.

**[Q085](#q085) · B** &nbsp; [P1-27](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L890)  
For long-running tasks, memory expiration and selective loading are essential. The agent should keep its active context focused on the current sub-task, summarize and archive completed work to durable storage (like PR descriptions or commit messages), and load additional context on demand. This prevents context pollution and window exhaustion.

**[Q086](#q086) · B** &nbsp; [P2-21](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1422)  
Hierarchical instruction files follow the principle of memory scoping. The root file provides shared conventions (language, testing framework, PR process), while service-specific files add local context (service-specific API patterns, database conventions). This prevents context pollution — the agent loads only the relevant instructions for the service it's currently working on.

**[Q087](#q087) · B** &nbsp; [P2-23](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1443)  
A pull request is the richest contextual artifact because it aggregates multiple information sources: the PR description (intent), commit history (what was done), review comments (feedback), CI results (quality signals), and linked issues (requirements). An agent can reconstruct extensive task context from a well-maintained PR.

**[Q088](#q088) · B** &nbsp; [P2-24](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1453)  
Context windows have finite capacity. Storing all intermediate state there risks: pushing out important earlier context (earlier information is lost as the window fills), degrading reasoning quality (too much information overwhelms the model), and exceeding token limits (which truncates or fails). Critical state should be persisted to durable external storage.

**[Q089](#q089) · B** &nbsp; [P2-25](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1463)  
Batch processing with summarization is the optimal memory strategy for large-scale tasks. Keeping only the current batch in context prevents window exhaustion, summaries of completed work maintain coherence across batches, and durable storage (commits, PRs) ensures no work is lost if the agent fails mid-task.

**[Q090](#q090) · B** &nbsp; [P2-27](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1483)  
Context isolation between unrelated sub-tasks prevents cross-contamination. Each sub-task gets its own clean context with only relevant information. When moving to the next sub-task, only pertinent summaries carry forward, not the full detailed context. This keeps each sub-task's reasoning focused and prevents irrelevant information from degrading performance.

**[Q091](#q091) · B** &nbsp; [P3-21](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2018)  
This is context window degradation — the accumulation of operational artifacts (reads, edits, errors, retries) has consumed the available context space, crowding out the information the agent needs for accurate reasoning. The correct intervention is context compaction: summarize completed work, remove transient artifacts, and persist state externally. Restarting from scratch wastes 2 hours of work.

**[Q092](#q092) · B** &nbsp; [P3-22](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2029)  
An agent can detect context drift by implementing periodic state validation: re-reading the actual state of key resources (files, issues, branches) and comparing against what it believes the state to be. When discrepancies are found, the agent knows its context has drifted and can refresh its understanding before continuing.

**[Q093](#q093) · B** &nbsp; [P3-23](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2039)  
Storing state in GitHub issues provides durable persistence (survives agent restarts), transparency (humans can inspect the state), auditability (issue edit history shows state changes over time), and session independence (a different agent instance or model can resume the task by reading the issue). These properties make it superior to in-memory state for resumable tasks.

**[Q094](#q094) · B** &nbsp; [P3-25](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2059)  
Well-written commit messages are a powerful form of durable memory. They capture what changed and why in a sequential, immutable log. Future agents can read the commit history to understand the evolution of a feature, the reasoning behind design decisions, and the context that informed past changes. This makes Git itself a knowledge base.

**[Q095](#q095) · B** &nbsp; [P3-26](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2069)  
As session state accumulates, earlier content (including copilot-instructions.md) can be pushed out of the model's effective attention, causing behavioral rules to be 'forgotten.' This is a context capacity issue, not intentional defiance. Mitigations include periodic re-injection of critical instructions, context compaction, and monitoring for behavioral drift.

**[Q096](#q096) · B** &nbsp; [S7](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L115)  
Unused entries auto-expire after 28 days; the timer resets on validated use, preventing stale accumulation without manual pruning.

### 4. Perform evaluation, error analysis, and tuning

**[Q097](#q097) · B** &nbsp; [P1-29](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L911)  
Quantitative signals are objectively measurable: test pass rates, code coverage percentages, build times, error counts. Qualitative signals involve human judgment: is the code readable? Does the architecture make sense? Is the solution appropriate for the problem? Both types are needed for comprehensive evaluation of agent output.

**[Q098](#q098) · C** &nbsp; [P1-30](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L921)  
CodeQL is GitHub's semantic code analysis engine that scans code for security vulnerabilities, bugs, and quality issues. It produces results in SARIF (Static Analysis Results Interchange Format), which can be displayed in the Security tab. Dependabot focuses on dependency vulnerabilities, while secret scanning detects exposed credentials.

**[Q099](#q099) · A, B, C** &nbsp; [P1-31](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L931)  
CodeQL, Dependabot, and secret scanning are all native GitHub security features. CodeQL analyzes code for vulnerabilities, Dependabot checks dependencies for known CVEs, and secret scanning detects accidentally committed credentials. SonarQube is a third-party tool, not native to GitHub.

**[Q100](#q100) · A** &nbsp; [P1-32](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L941)  
This illustrates the gap between quantitative metrics (tests pass = correct behavior) and qualitative assessment (algorithm efficiency, code quality). Automated tests verify correctness but often cannot evaluate whether a solution is well-designed. This is why human review remains important even when automated checks pass.

**[Q101](#q101) · B** &nbsp; [P1-33](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L951)  
Tool misuse occurs when the agent correctly identifies which tool to use but invokes it with incorrect parameters, wrong ordering of arguments, or missing required fields. This differs from a reasoning error (wrong understanding of the task) or a context issue (missing information needed to proceed).

**[Q102](#q102) · B** &nbsp; [P1-34](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L961)  
Tuning through instruction revision is the recommended approach. By updating copilot-instructions.md with specific style preferences and acceptable patterns, the team calibrates the agent's behavior without retraining the model. This is lightweight, version-controlled, and can be refined over time based on observed results.

**[Q103](#q103) · B** &nbsp; [P1-36](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L981)  
The best approach combines instruction tuning (restricting major version updates to human approval via copilot-instructions.md) with evaluation improvement (adding integration tests that catch behavioral changes). This addresses both root causes: the agent overstepping on major updates, and the test suite failing to catch subtle regressions.

**[Q104](#q104) · B** &nbsp; [P1-37](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L992)  
The execution trace — showing which tools were called, with what inputs, what outputs were received, and how the agent reasoned between steps — provides the full causal chain that led to the result. This allows precise identification of where the agent's reasoning or actions went wrong.

**[Q105](#q105) · B** &nbsp; [P2-28](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1494)  
The 40% trivial rate is a qualitative evaluation signal that automated metrics (pass rate, coverage) miss. The tuning approach is to revise the agent's instructions with specific guidance on what constitutes a valuable test, including examples of edge case categories (boundary values, error conditions, null inputs). Then re-evaluate the trivial rate to measure improvement.

**[Q106](#q106) · B** &nbsp; [P2-29](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1505)  
SARIF is a standardized JSON format for representing static analysis results. CodeQL produces SARIF output, which GitHub's Security tab can parse and display. This standardization means other static analysis tools can also produce SARIF, and GitHub can uniformly display results from multiple scanners.

**[Q107](#q107) · A** &nbsp; [P2-30](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1515)  
The agent identified the correct function and line range, but the actual file has changed since it was read (or the agent's line count was wrong). This is a context issue — the agent's internal representation of the file doesn't match reality. The fix is for the agent to re-read the file before retrying. The repeated identical retry without re-reading also shows a lack of adaptive error handling.

**[Q108](#q108) · C** &nbsp; [P2-31](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1525)  
Spell check accuracy (pass/fail counts), link validation (working/broken counts), and time-to-find-information (measurable in seconds) are all objectively measurable — quantitative. Developer comprehension survey scores involve subjective human judgment about whether the documentation is understandable — qualitative. Time is a measurement, even though it's user-facing.

**[Q109](#q109) · A, C** &nbsp; [P2-32](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1535)  
Specific instructions with clear rules ('explain why, not what') and concrete examples of good vs. bad comments are the most effective tuning strategies. They give the agent unambiguous guidance it can follow. Context window size and temperature settings don't address the behavioral issue of comment verbosity.

**[Q110](#q110) · B** &nbsp; [P2-33](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1545)  
Root cause categorization enables systematic improvement. If most failures are context issues, the fix is better memory management. If most are tool misuse, the fix is better instructions or tool documentation. Without categorization, teams can't identify systemic patterns and end up fixing symptoms instead of root causes.

**[Q111](#q111) · B** &nbsp; [P2-34](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1555)  
Static analysis tools (linters, CodeQL custom rules) can detect deprecated API usage automatically. Unit tests verify behavior, not implementation quality. The missing evaluation layer is a static analysis check that flags deprecated method calls, which should be added to the CI pipeline as a required check.

**[Q112](#q112) · B** &nbsp; [P2-35](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1565)  
Tuning through instruction revision is the practice of iteratively improving the agent's behavior by updating its instructions based on evidence. When the agent produces suboptimal results, you analyze why, update copilot-instructions.md with clarified rules or examples, and verify the improvement. This is the primary tuning mechanism available to most teams.

**[Q113](#q113) · C** &nbsp; [P3-27](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2080)  
Comprehensive evaluation considers multiple signals. High recall (85%) means the agent catches most real issues — good for security. Low precision (27%) means too many false positives — this erodes developer trust and wastes review time. The tuning target is clear: reduce false positives (improve precision) while maintaining high recall. Speed is a valuable secondary benefit. Neither pure speed nor a single metric tells the full story.

**[Q114](#q114) · B** &nbsp; [P3-28](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2091)  
An agent might produce high-quality individual outputs (each PR is well-written) but have poor workflow effectiveness (it takes 20 PRs to implement a feature that should take 3, or it creates PRs in the wrong order, or it misses the overall architecture). End-to-end evaluation assesses whether the complete workflow achieves its goal efficiently and correctly.

**[Q115](#q115) · A, B, C** &nbsp; [P3-29](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2101)  
The three core root cause categories for agent failures are: reasoning errors (flawed logic or understanding), tool misuse (incorrect tool selection or invocation), and context issues (missing, stale, or excessive information). Hardware failure is an infrastructure issue (not agent-specific), and style preference is a tuning concern, not a failure.

**[Q116](#q116) · B** &nbsp; [P3-30](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2112)  
Identifying performance degradation at specific prompt lengths is a valuable evaluation insight. It indicates prompt sensitivity that can be addressed through structural improvements: organizing prompts with the most critical information first, using structured sections (context, task, constraints), and implementing prompt engineering best practices. This is a tuning opportunity, not a model limitation.

**[Q117](#q117) · B** &nbsp; [P3-31](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2122)  
The evaluation pipeline validated correctness (syntax, compatibility, rollback) but not operational impact (performance, locking, timing). The gap is performance impact assessment — evaluating whether a correct migration can be safely executed in a production context with real data volumes and traffic patterns. Adding this check prevents correct-but-dangerous migrations from reaching production.

**[Q118](#q118) · B** &nbsp; [P3-32](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2133)  
Evaluation maturity should match agent maturity. Early on, the priority is correctness — does the agent produce working results? Once correctness is stable, add quality metrics — are the results well-designed? Then add efficiency and style metrics — are the results elegant, performant, and idiomatic? This progressive approach avoids overwhelming early evaluation with premature optimization.

**[Q119](#q119) · B** &nbsp; [P3-33](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2143)  
Plan-vs-trace comparison is a powerful evaluation technique. It reveals: plan adherence (the agent followed its plan — good), adaptive deviation (the agent improved on its plan based on new information — potentially good), and harmful drift (the agent deviated for no good reason — needs tuning). This analysis informs both immediate task evaluation and long-term agent improvement.

**[Q120](#q120) · B** &nbsp; [P3-34](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2153)  
High completion with low satisfaction is the most concerning combination because it suggests the agent is producing outputs that meet automated checks but fail qualitative assessment. Users are unhappy with the results despite the agent 'succeeding' by automated metrics. This indicates a gap between what's being measured and what users actually value — the core tuning signal.

**[Q121](#q121) · A** &nbsp; [S18](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L260)  
Using a tool incorrectly (ignoring its schema) is tool misuse. Acting on stale knowledge would be a context/reasoning error; an outage is an environment issue.

**[Q122](#q122) · B** &nbsp; [S29](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L404)  
Evaluation must be grounded in objective system signals (checks, code/secret scanning, reviews), not the agent's confidence. Automated scanning tools generate evaluation signals.

**[Q123](#q123) · B** &nbsp; [S30](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L417)  
Acting on stale or incorrect internal knowledge is a context/reasoning error. Tool misuse is passing bad arguments to a tool; outages and network blips are environment issues.

### 5. Orchestrate multi-agent coordination

**[Q124](#q124) · B** &nbsp; [P1-38](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1003)  
Fan-out/fan-in is an orchestration pattern where a coordinator agent breaks a task into independent sub-tasks, dispatches them to multiple agents for parallel execution (fan-out), and then collects and synthesizes their results into a unified output (fan-in). This pattern is efficient for tasks that can be decomposed into independent units.

**[Q125](#q125) · C** &nbsp; [P1-39](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1013)  
Sequential orchestration is appropriate when each step depends on the output of the previous step. The reviewer needs the code to review, and the test writer needs both the code and the review feedback. Each agent's output feeds into the next agent's input in a defined order.

**[Q126](#q126) · B** &nbsp; [P1-40](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1023)  
Agent isolation means each agent operates with its own scoped context, permissions, and resource boundaries. This prevents one agent from accidentally modifying another agent's state, accessing unauthorized resources, or creating unintended side effects. It is a key principle for reliable multi-agent systems.

**[Q127](#q127) · A, C** &nbsp; [P1-41](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1033)  
Merge conflicts occur when multiple agents edit the same files and their changes are incompatible. Duplicated effort happens when coordination is insufficient and multiple agents perform the same work independently. Both waste resources and can create inconsistencies. License and time zone conflicts are not specific multi-agent coordination concerns.

**[Q128](#q128) · B** &nbsp; [P1-43](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1053)  
Robust recovery combines rollback (undoing completed steps that depend on the failed step) with human escalation for ambiguous cases. Restarting everything is wasteful, ignoring failures creates inconsistent state, and deleting all artifacts loses completed work. Targeted rollback with human judgment for edge cases is the recommended pattern.

**[Q129](#q129) · B** &nbsp; [P1-44](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1063)  
Agent lifecycle management covers the complete span: adding new agents to a system, configuring their roles and permissions, updating their behavior as requirements evolve, monitoring their ongoing performance, and retiring agents when they are no longer needed — including preserving audit trails from retired agents.

**[Q130](#q130) · B** &nbsp; [P1-45](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1073)  
Tuning Agent B's instructions with specific examples addresses the false positives directly. Adding a feedback loop where successful outcomes calibrate future behavior creates continuous improvement. Merging agents removes the benefit of independent review, and sharing internal reasoning creates tight coupling between agents.

**[Q131](#q131) · B** &nbsp; [P2-36](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1576)  
This is a classic multi-agent coordination problem. Without a shared contract (API specification that all agents read and none unilaterally modify), Agent A and B can diverge in their API assumptions, and Agent C's tests become stale when Agent B iterates. The solution is to establish the API contract first and have all agents reference it.

**[Q132](#q132) · B** &nbsp; [P2-38](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1597)  
In hierarchical orchestration, supervisors are responsible for monitoring subordinates, detecting failures, and implementing recovery strategies. This includes reassigning tasks to different agents, trying alternative approaches, and escalating to humans when automated recovery fails. Indefinite retries waste resources, full shutdowns are disproportionate, and hoping for success is not a strategy.

**[Q133](#q133) · B** &nbsp; [P2-39](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1607)  
Clear boundaries enable independent testing (each agent can be verified in isolation), debugging (failures can be attributed to specific agents), and replaceability (an agent can be swapped without affecting others). They also prevent interference where one agent's actions accidentally disrupt another's work. This is the key benefit of agent isolation.

**[Q134](#q134) · A, C** &nbsp; [P2-40](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1617)  
A shared task queue provides visibility into what work is in progress, and a locking mechanism ensures exclusive ownership of tasks. Both prevent the scenario where multiple agents unknowingly perform the same work. Identical instructions without coordination actually increase the chance of duplication, and server placement has no bearing on task coordination.

**[Q135](#q135) · C** &nbsp; [P2-41](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1627)  
The dependency graph requires a hybrid approach. Stages 1, 2, and 4 have no dependencies on each other (fan-out parallel). Stage 3 must wait for stage 2 (sequential dependency). Stage 5 requires both 3 and 4 to complete (fan-in synchronization point). This maximizes parallelism while respecting dependencies.

**[Q136](#q136) · B** &nbsp; [P2-42](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1638)  
The coordinator is the orchestration brain: it breaks down tasks, assigns them to appropriate agents, monitors execution progress, facilitates communication between agents, aggregates results from completed sub-tasks, and handles recovery when agents fail. Without a coordinator, multi-agent systems lack the oversight needed for reliable operation.

**[Q137](#q137) · B** &nbsp; [P2-44](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1658)  
Contradictory outputs occur when agents produce individually valid results that are incompatible with each other. For example, one agent designs a REST API while another designs a GraphQL API for the same data — both are valid, but the system can't use both simultaneously. Detection requires comparing agent outputs for mutual consistency.

**[Q138](#q138) · C** &nbsp; [P3-36](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2174)  
The failure was systemic — each agent's gap compounded. The fix is systemic too: update Agent B's instructions to explicitly check for concurrency, expand Agent C's test generation to include concurrent scenarios, and add a specialized Agent E for concurrency analysis. This defense-in-depth approach means the race condition would need to evade multiple specialized checks to reach production.

**[Q139](#q139) · B** &nbsp; [P3-38](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2195)  
Agent retirement should be considered when the agent no longer provides net value: its role may be redundant (another tool or agent covers it), its maintenance cost may exceed its contribution, the system may have evolved beyond its capabilities, or it may create more coordination overhead than it resolves. These are all valid triggers independent of whether errors occur.

**[Q140](#q140) · B, C** &nbsp; [P3-39](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2205)  
Before retiring an agent: verify no dependencies exist (other agents or workflows that consume its outputs would break), and preserve the audit trail (compliance requirements often mandate retention of automated decision records). Deleting logs destroys accountability, and randomly transferring permissions violates least privilege.

**[Q141](#q141) · B** &nbsp; [P3-40](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2215)  
The supervisor is the coordination nexus. Without it, subordinates lose direction: no new task assignment, no inter-agent coordination, no failure recovery, no result aggregation. The system should have a fallback plan: a backup supervisor, automatic human escalation when the supervisor is unresponsive, or subordinate agents entering a safe mode where they complete current work but accept no new tasks.

**[Q142](#q142) · B** &nbsp; [P3-42](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2236)  
Emergent behaviors arise from agent interactions and cannot be predicted from examining any single agent in isolation. They can be positive (agents developing efficient division of labor) or negative (agents entering deadlock, creating feedback loops, or systematically avoiding certain tasks). Detecting emergent behaviors requires system-level observability and monitoring.

**[Q143](#q143) · B** &nbsp; [P3-43](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2246)  
Distributed tracing with correlation IDs is essential. A unique task ID follows the work as it flows from agent to agent, enabling operators to query for that ID and see the complete lifecycle: which agents touched it, in what order, with what inputs/outputs, and where issues arose. Without correlation IDs, debugging multi-agent failures requires manually stitching together isolated logs — a labor-intensive and error-prone process.

**[Q144](#q144) · B** &nbsp; [P3-44](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2256)  
Replacing a centralized coordinator bottleneck with a decentralized task queue allows horizontal scaling. Workers independently pull tasks from the queue, eliminating the single point of bottleneck. The coordinator can still exist for high-level orchestration, but task distribution becomes a scalable infrastructure concern rather than an agent-level limitation.

**[Q145](#q145) · A, B** &nbsp; [S23](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L325)  
Isolate parallel agents so they do not collide, and detect/resolve overlapping changes before merge. Sharing main or duplicating tasks makes conflicts worse.

**[Q146](#q146) · B** &nbsp; [S24](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L339)  
Recovery patterns for multi-agent failures include rollback and human-in-the-loop, with identification of failed/partial/stalled executions.

**[Q147](#q147) · B** &nbsp; [S26](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L365)  
With infer true (default), the runtime matches intent against each agent's name and description and delegates to the best fit, emitting subagent lifecycle events.

### 6. Implement guardrails and accountability

**[Q148](#q148) · B** &nbsp; [P1-46](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1084)  
Exposing API keys is a security risk — it creates a vulnerability that could be exploited by unauthorized parties. While it may also have operational and compliance implications, the primary classification is security because the direct danger is unauthorized access to protected resources.

**[Q149](#q149) · A** &nbsp; [P1-49](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1115)  
Least privilege means granting only the permissions required for the specific task. An agent that only needs to read code and create PRs should not have admin access. This limits the blast radius if the agent malfunctions or is compromised, reducing security, operational, and compliance risks.

**[Q150](#q150) · B** &nbsp; [P1-50](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1125)  
Branch protection rules requiring multiple reviews create a human-in-the-loop guardrail. The agent can still create PRs and contribute code, but the changes cannot reach the protected branch without the required approvals. This balances agent productivity with human oversight on critical code paths.

**[Q151](#q151) · B** &nbsp; [P1-51](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1135)  
Human-in-the-loop triggers should be placed at risk-appropriate points: before high-impact actions (deploying to production, deleting resources), when the agent faces unresolvable ambiguity, or at predefined boundaries (cost thresholds, scope limits). Triggering at every step destroys productivity; triggering only at the end provides no protection during execution.

**[Q152](#q152) · B** &nbsp; [P1-52](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1145)  
For PCI-DSS regulated services, Level 2 autonomy balances speed with compliance. The agent acts quickly to create fix PRs (reducing exposure window), but CODEOWNERS review from the security team and automated checks (CodeQL, integration tests) ensure compliance requirements are met before changes reach production. Full autonomy violates PCI-DSS change management requirements, while Level 0 is unnecessarily slow.

**[Q153](#q153) · B** &nbsp; [P2-46](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1679)  
A tiered approach with a mandatory baseline plus team-specific overlays balances governance with flexibility. All teams get the essential guardrails (secret scanning, branch protection), while regulated teams can add stricter controls. This avoids over-constraining low-risk teams while ensuring high-risk teams meet compliance requirements.

**[Q154](#q154) · B** &nbsp; [P2-48](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1700)  
CODEOWNERS creates a review requirement: PRs that modify matching file patterns automatically add the specified team as required reviewers. The agent can still modify SQL files and create PRs, but those PRs cannot merge without database-team approval. This ensures domain experts review changes in their area of ownership.

**[Q155](#q155) · A** &nbsp; [P2-49](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1710)  
Required checks are CI/CD jobs (linting, tests, security scans) that must pass before a PR can merge. They apply uniformly to all PRs — whether created by humans or agents. This ensures agent-generated code meets the same automated quality gates as human-written code, preventing regressions from reaching the protected branch.

**[Q156](#q156) · C** &nbsp; [P2-50](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1720)  
Secret scanning detects credentials, tokens, API keys, and connection strings that are accidentally committed to repositories. It scans pushes and repository history for patterns matching known secret formats. Dependabot handles dependency vulnerabilities, CodeQL handles code vulnerabilities, and GitHub Actions is a CI/CD platform.

**[Q157](#q157) · B** &nbsp; [P2-52](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L1740)  
Defense in depth means no single guardrail is solely responsible for safety. Permissions limit what agents can do, branch protection controls what reaches production, required checks enforce quality gates, CODEOWNERS routes reviews to experts, and secret scanning catches leaked credentials. If one layer is bypassed or fails, the others still provide protection.

**[Q158](#q158) · B** &nbsp; [P3-45](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2267)  
The database proxy architecture satisfies all four requirements with automation. It interposes between the agent and the database, providing: centralized query logging, PII redaction at the proxy level (preventing PII from ever reaching the agent), token-based access control with rapid revocation, and structured audit export. Direct credentials bypass redaction and fine-grained control, read-only access doesn't address PII or audit needs, and manual review doesn't scale.

**[Q159](#q159) · A, B, D** &nbsp; [P3-46](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2278)  
Releases are high-impact events that need layered guardrails. Signed commits verify code integrity and provenance. Required approvals from release managers ensure human oversight of what ships. Passing CI checks verify quality gates. Removing protections or checks for speed undermines safety at the most critical point — what reaches users.

**[Q160](#q160) · B** &nbsp; [P3-48](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2299)  
Rulesets are more flexible than traditional branch protection: they can target multiple branches via patterns, be applied across repositories, include bypass permissions for specific roles, and compose multiple rules. For agent guardrails, this means organizations can create nuanced policies like 'agents can push to feature branches but not release branches, and senior agents can bypass code review for documentation changes.'

**[Q161](#q161) · B** &nbsp; [P3-49](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2309)  
The guardrail should be label-aware exclusion (respecting semantic signals that indicate intentional inactivity) plus a grace period (commenting before closing, giving stakeholders time to object). Simply increasing the threshold doesn't fix the fundamental issue — some issues are legitimately inactive for long periods. Requiring approval for every closure defeats the automation's purpose.

**[Q162](#q162) · B** &nbsp; [P3-50](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2320)  
Least privilege is the primary mechanism for controlling blast radius. An agent with only contents:read permission for one repository can, at worst, read files from that repository — that's the blast radius. An agent with admin:org permission could potentially modify any repository, manage teams, and change organization settings — a massive blast radius. Restricting permissions directly bounds the maximum possible damage.

**[Q163](#q163) · B** &nbsp; [P3-51](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2330)  
This represents two clear guardrail failures. Least privilege violation: admin scope grants far more access than any single agent task should require. Credential hygiene failure: 18-month-old tokens have had extensive exposure time and should have been rotated according to a regular schedule. The fix is to replace the PAT with a minimally-scoped token and implement automated rotation.

**[Q164](#q164) · B** &nbsp; [P3-52](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html#L2340)  
Configuration is intent; testing is verification. A branch protection rule might be configured but not applied to the correct branch pattern. A CODEOWNERS file might have a typo that causes it to not match the intended paths. System changes might create new code paths that bypass existing guardrails. Regular testing (including adversarial testing) verifies that guardrails actually work in practice, not just in theory.

**[Q165](#q165) · B** &nbsp; [S6](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L102)  
The cloud agent pushes only to the PR branch or a new copilot/ branch; it is restricted from the default branch by default.

**[Q166](#q166) · A, B** &nbsp; [S9](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L141)  
It cannot push to default or merge, and triggered workflows need write-access approval. It cannot approve its own PRs, cannot run direct git, and is subject to rulesets like humans.

**[Q167](#q167) · A, B** &nbsp; [S20](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L286)  
Never put secrets in instruction files or plain-text YAML. Actions secrets/variables and protected runtime boundaries are the correct places.

**[Q168](#q168) · B** &nbsp; [S21](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js#L299)  
Hooks enforce rules independent of the model. Instructions are only guidance the model may ignore.

### Targeted practice answers

**[Q169](#q169) · B** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#define-boundaries-between-planning-reasoning-and-action)

Schema validation checks the plan's shape, not whether its steps are authorized or its assumptions are current. Check targets, dependencies, and preconditions before handing the plan off. Approval applies to the corrected plan, not to a version that the executor later changes.

**[Q170](#q170) · C** &nbsp; [Study reference](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/set-up-the-github-mcp-server)

Server registration establishes the connection. The agent's tool selection controls what it sees, while read-only server configuration and narrowly scoped credentials enforce access at separate layers. Registry approval does not establish a connection or authorize individual operations.

**[Q171](#q171) · A** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#integrate-agents-within-development-environments)

Creating branches and PRs requires write authority for those operations, not authority to land the change. Scope the identity to the repository and enforce branch and merge restrictions outside the model. The agent can prepare the PR autonomously while maintainers retain control over merging.

**[Q172](#q172) · D** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#operate-agents-with-safe-execution-paths-and-robust-error-handling)

A correlation ID and the acting identity connect the resulting change to the actual run. The authorization reference connects it to a policy decision or approval. Record relevant before/after identifiers and results without logging credentials or unrelated private data.

**[Q173](#q173) · B** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#operate-agents-with-safe-execution-paths-and-robust-error-handling)

An external write may need a compensating action rather than a Git revert. Check the current version before applying the inverse change so rollback cannot erase a concurrent edit. Verify what was restored and preserve the remaining conflict for human resolution.

**[Q174](#q174) · C** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#implement-agent-memory-strategies)

Expiration limits how long volatile information is trusted; pruning removes duplicates or superseded entries; resetting clears task-local state at a defined boundary. Keep approved decisions in versioned, durable artifacts with their own retention rules.

**[Q175](#q175) · A** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#ensure-continuity-of-agent-memory-and-state-across-tools-and-environments)

A shared checkpoint can record the task ID, completed steps, decision links, and source revision. Revalidate that information against its authoritative sources before resuming. Resolve inconsistencies explicitly rather than combining competing instructions or repeating work unnecessarily.

**[Q176](#q176) · D** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#tune-agent-behavior-based-on-evaluation-results)

The comparison implicates memory retrieval rather than the model's basic writing ability. Narrow retrieval and invalidate obsolete records while preserving useful current context. Re-running the same cases with a regression set shows whether the change fixes the failure without harming other tasks.

**[Q177](#q177) · B** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#tune-agent-behavior-based-on-evaluation-results)

The benchmark supports a narrower tool set, not removing information that contributed to accuracy. Match tools to the task, revoke unnecessary write access, and rerun representative cases to confirm latency improves without reducing quality.

**[Q178](#q178) · C** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#configure-observability-for-multi-agent-behavior-by-using-logs-artifacts-and-operational-signals)

Link each handoff to the exact input and output revisions and record who made the decision and what evidence they used. Post-run, compare the reviewed revision with the shipped commit and trace any change back through the handoffs. A pass result or final diff alone cannot establish what was reviewed.

**[Q179](#q179) · A** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#detect-and-respond-to-multi-agent-failures-and-degraded-behavior)

A terminal error is a failure; a running status without progress past the deadline indicates a stall; missing required outputs indicate partial completion. Preserve verified outputs and choose recovery per worker. Do not advance dependencies until their required inputs are complete and validated.

**[Q180](#q180) · D** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#manage-the-lifecycle-of-agents-within-multi-agent-workflows)

A defined contract lets the new agent join without breaking consumers. Version pinning keeps running tasks consistent, and a gradual rollout can be reversed for new work. Drain existing runs before decommissioning old versions, revoke retired access, and retain versioned records and decisions.

**[Q181](#q181) · B** &nbsp; [Study reference](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#implement-guardrails-and-human-in-the-loop-workflows)

Use risk-based autonomy: draft and act automatically where the risk is low and policy permits it. Enforce hard prohibitions at the action boundary rather than treating approval as a policy bypass. Reserve human judgment and explicit authorization for consequential or irreversible actions.

## Study guide coverage

The map follows all 65 objectives in the [Microsoft Learn skills outline](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#skills-measured), last updated May 13, 2026. Each row links to practice for that objective. The outline is not an exhaustive list of possible exam questions.

### 1. Prepare agent architecture and SDLC processes (15–20%)

| Study guide objective | Practice |
|---|---|
| **[SDLC integration](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#integrate-agents-into-the-software-development-lifecycle-sdlc)** | |
| Choose which SDLC steps to delegate | [Q010](#q010), [Q035](#q035) |
| Recognize and address agent anti-patterns | [Q003](#q003), [Q023](#q023), [Q041](#q041) |
| Specify inputs, outputs, and criteria for completion | [Q004](#q004), [Q017](#q017) |
| **[Planning and execution boundaries](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#define-boundaries-between-planning-reasoning-and-action)** | |
| Separate planning from execution | [Q005](#q005), [Q027](#q027) |
| Produce a structured plan | [Q012](#q012) |
| Check the plan against scope, policy, and current state | [Q169](#q169) |
| Block execution until checks and approval are complete | [Q027](#q027), [Q169](#q169) |
| **[Observability and control](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#configure-observability-and-control-for-autonomous-agents)** | |
| Set the degree of autonomy and enforce guardrails | [Q013](#q013), [Q028](#q028) |
| Produce artifacts reviewers can inspect in development tools | [Q021](#q021), [Q043](#q043), [Q172](#q172) |
| Target human intervention to decisions that need it | [Q010](#q010), [Q018](#q018) |

### 2. Implement tool use and environment interaction (20–25%)

| Study guide objective | Practice |
|---|---|
| **[Tool selection and configuration](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#select-and-configure-agent-tools)** | |
| Choose tools based on what the task needs | [Q059](#q059), [Q074](#q074), [Q170](#q170) |
| Configure the tools an agent can call | [Q038](#q038), [Q170](#q170) |
| Enforce tool permissions | [Q052](#q052), [Q059](#q059), [Q074](#q074) |
| **[MCP setup](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#configure-mcp-servers)** | |
| Connect a server and expose specific tools to the agent | [Q170](#q170) |
| Set up the remote GitHub MCP server | [Q045](#q045), [Q047](#q047), [Q170](#q170) |
| Set up and populate a registry | [Q049](#q049), [Q062](#q062) |
| Apply an MCP server allowlist | [Q050](#q050), [Q051](#q051), [Q062](#q062), [Q073](#q073) |
| **[Development environments](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#integrate-agents-within-development-environments)** | |
| Choose an appropriate execution context | [Q033](#q033), [Q034](#q034), [Q069](#q069) |
| Limit access to a specific repository | [Q052](#q052), [Q074](#q074), [Q171](#q171) |
| Invoke the agent from CI | [Q056](#q056), [Q077](#q077) |
| Restrict the branches an agent can act on | [Q058](#q058), [Q171](#q171) |
| Let the agent create a branch and open a PR autonomously | [Q171](#q171) |
| Handle environment constraints such as network access and private dependencies | [Q031](#q031), [Q032](#q032), [Q053](#q053) |
| **[Errors and safe execution](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#operate-agents-with-safe-execution-paths-and-robust-error-handling)** | |
| Diagnose and handle specific errors | [Q057](#q057), [Q066](#q066) |
| Retry temporary failures with a limit and backoff | [Q075](#q075) |
| Undo changes safely after a partial failure | [Q173](#q173) |
| Escalate unrecoverable or out-of-scope work | [Q070](#q070), [Q079](#q079), [Q173](#q173) |
| Attribute actions to runs, identities, and approvals | [Q071](#q071), [Q172](#q172) |

### 3. Manage memory, state, and execution (10–15%)

| Study guide objective | Practice |
|---|---|
| **[Memory strategies](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#implement-agent-memory-strategies)** | |
| Choose short-term, long-term, or external memory | [Q081](#q081), [Q088](#q088) |
| Keep memory relevant to the task | [Q082](#q082), [Q090](#q090) |
| Define expiration, pruning, and reset rules | [Q089](#q089), [Q174](#q174) |
| **[Persistence and drift](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#persist-agent-state-and-manage-context-drift)** | |
| Record progress and decisions in durable artifacts | [Q083](#q083), [Q087](#q087), [Q094](#q094) |
| Resume from verified progress and honor prior decisions | [Q083](#q083), [Q175](#q175) |
| Detect and correct drift during a long run | [Q091](#q091), [Q092](#q092) |
| **[Continuity across environments](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#ensure-continuity-of-agent-memory-and-state-across-tools-and-environments)** | |
| Share state between tools or environments | [Q093](#q093), [Q175](#q175) |
| Resolve conflicting copies of task context | [Q175](#q175) |
| Detect and refresh stale state | [Q065](#q065), [Q092](#q092), [Q175](#q175) |

### 4. Perform evaluation, error analysis, and tuning (15–20%)

| Study guide objective | Practice |
|---|---|
| **[Evaluation signals](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#define-success-criteria-and-evaluation-signals-for-agent-tasks)** | |
| Specify outcomes and operating constraints | [Q004](#q004), [Q117](#q117), [Q122](#q122) |
| Select qualitative and quantitative signals | [Q097](#q097), [Q105](#q105) |
| Evaluate against the actual development intent | [Q105](#q105), [Q117](#q117), [Q122](#q122) |
| Use automated scans to produce evaluation evidence | [Q098](#q098), [Q099](#q099), [Q106](#q106) |
| **[Failure and root-cause analysis](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#analyze-agent-failures-and-identify-root-causes)** | |
| Use logs, plans, traces, outputs, and workflow artifacts to find failures | [Q104](#q104), [Q119](#q119), [Q178](#q178) |
| Distinguish reasoning, tool, context, and environment failures | [Q101](#q101), [Q115](#q115), [Q123](#q123) |
| **[Tuning from evidence](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#tune-agent-behavior-based-on-evaluation-results)** | |
| Revise instructions, workflows, or constraints | [Q102](#q102), [Q103](#q103), [Q112](#q112) |
| Adjust what the agent remembers or retrieves | [Q176](#q176) |
| Adjust tool selection and permissions | [Q068](#q068), [Q177](#q177) |

### 5. Orchestrate multi-agent coordination (15–20%)

| Study guide objective | Practice |
|---|---|
| **[Coordination and conflict handling](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#operate-and-manage-multi-agent-workflows)** | |
| Choose an orchestration pattern | [Q124](#q124), [Q125](#q125), [Q135](#q135) |
| Isolate work that runs in parallel | [Q126](#q126), [Q145](#q145) |
| Resolve overlapping changes, duplicate work, and contradictory outputs | [Q131](#q131), [Q134](#q134), [Q137](#q137), [Q145](#q145) |
| **[Multi-agent observability](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#configure-observability-for-multi-agent-behavior-by-using-logs-artifacts-and-operational-signals)** | |
| Capture artifacts usable for review and audit | [Q143](#q143), [Q178](#q178) |
| Record decisions, handoffs, and outcomes by agent | [Q143](#q143), [Q178](#q178) |
| Reconstruct what happened after a run | [Q138](#q138), [Q178](#q178) |
| **[Multi-agent failure and recovery](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#detect-and-respond-to-multi-agent-failures-and-degraded-behavior)** | |
| Distinguish failed, partial, and stalled runs | [Q179](#q179) |
| Respond to degraded execution or coordination | [Q132](#q132), [Q146](#q146), [Q179](#q179) |
| Recover with targeted rollback and human intervention | [Q128](#q128), [Q146](#q146) |
| **[Agent lifecycle](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#manage-the-lifecycle-of-agents-within-multi-agent-workflows)** | |
| Introduce a new agent into an existing workflow | [Q180](#q180) |
| Change or replace an agent without disrupting active runs | [Q180](#q180) |
| Retire an agent without losing continuity or audit evidence | [Q139](#q139), [Q140](#q140), [Q180](#q180) |

### 6. Implement guardrails and accountability (10–15%)

| Study guide objective | Practice |
|---|---|
| **[Risk-based autonomy](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#define-autonomy-levels)** | |
| Classify operational, security, and compliance risk | [Q148](#q148), [Q151](#q151), [Q158](#q158), [Q181](#q181) |
| Assign autonomy that meets security and Responsible AI requirements | [Q152](#q152), [Q153](#q153), [Q181](#q181) |
| **[Guardrails and human review](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600#implement-guardrails-and-human-in-the-loop-workflows)** | |
| Identify actions that require human judgment | [Q151](#q151), [Q152](#q152), [Q181](#q181) |
| Block actions that violate policy | [Q155](#q155), [Q168](#q168), [Q181](#q181) |
| Enforce least privilege for tools and execution contexts | [Q149](#q149), [Q158](#q158), [Q162](#q162) |
| Authorize irreversible or compliance-sensitive actions through controlled paths | [Q152](#q152), [Q159](#q159), [Q181](#q181) |
| Avoid approvals that do not reduce risk | [Q018](#q018), [Q152](#q152), [Q181](#q181) |

## Sources and licences

The source links in the key use the original item identifiers. C numbers omit the common gh600-d1 prefix and leading zeros. The compilation selects, groups and renumbers questions, adds letter labels where needed, and moves explanations to the key.

### P · [GH-600 Exam Prep](https://github.com/Peterc3-dev/gh600-exam-prep/blob/70c337c745fb17b5cd34910ced769e07183e9874/exam.html) · 131 questions

~~~text
MIT License

Copyright (c) 2026 Peter Clemente III

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

### S · [GH-600 Study Kit](https://github.com/cesalas13/gh-600-study-kit/blob/main/questions.js) · 22 questions

© 2026 Cesar Salas. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### C · [GH600 Practice Exam](https://github.com/codess-aus/GH600-PracticeExam/blob/5d95c765389a554311f33a9007a4108f6bb17ea5/assets/questions.js) · 15 questions

~~~text
MIT License

Copyright (c) 2026 Michelle Mei-Ling Sandford

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~
