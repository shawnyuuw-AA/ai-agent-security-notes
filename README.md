# Rethinking Authority in AI Agent Systems: Toward Authorityless Agents

A short technical note on securing AI agent execution through runtime authority computation and action-level adjudication.

AI agents can act — but they should not be trusted to hold authority.

## 1. Problem

Modern AI systems are evolving from passive assistants into **active agents** capable of executing actions, such as:

- calling APIs
- modifying databases
- orchestrating workflows

This introduces a fundamental security problem:

> The execution entity (agent) is no longer reliably trustworthy.

Unlike traditional software components, AI agents are:

- non-deterministic
- susceptible to prompt injection
- capable of producing unexpected or unintended action sequences

As a result, traditional assumptions about authorization and execution trust begin to fail.

## 2. Why Existing Models Break

Traditional security models generally assume that:

- authority is assigned to the executing subject
- permissions are statically defined, such as in RBAC, OAuth, or capability-based systems

These assumptions break down in AI-driven systems.

### Example Risks

- **Prompt Injection → Privilege Escalation**  
  An agent can be manipulated into executing actions beyond the user’s legitimate intent.

- **Over-Privileged Tool Access**  
  Agents are often granted broad API or database access for convenience, creating unnecessary risk.

- **Uncontrolled Delegation**  
  Agent-to-sub-agent chains may propagate authority without sufficient validation or accountability.

In short, the agent is acting, but the system incorrectly treats the agent as an authority-bearing subject.

## 3. Key Insight

> Authority should not be bound to the agent.

Instead:

> **Authority should be computed and adjudicated at execution time, rather than being pre-assigned and implicitly trusted.**

This means that every proposed action must be evaluated in context, rather than being allowed simply because an agent possesses a token, role, or previously granted permission.

## 4. Computed Authority Model

The core idea is to redefine authority not as a static permission set, but as a **constraint space** derived from legitimate intent, runtime context, and security policy.

### Core Principles

- Authority is not a static permission set.  
  It is a **constraint space derived from intent and context**.

- Execution must be validated **per action**, not merely per identity or session.

- Delegation should be treated as **constraint transformation**, not blind authority transfer.

### Dual-Subject Model

A key part of the model is the explicit separation of two subjects:

- **s_intent**: the human originator of intent  
  - trusted  
  - accountable  
  - the true source of legitimacy  

- **s_exec**: the execution entity (the agent)  
  - operationally useful  
  - not inherently trustworthy  
  - should not independently carry full authority  

This separation preserves accountability while allowing execution to remain controllable.

### Execution Flow

### Execution Flow

```text
Intent
  ↓
Authority Derivation
  ↓
(Delegation / Transformation)
  ↓
Action Proposal
  ↓
Adjudication
  ↓
Execution
```

This flow makes explicit that authority is:

- derived from intent  
- transformed through delegation  
- and applied during adjudication to determine action legitimacy
  
Each action must pass runtime evaluation, including:

- context validation  
- necessity evaluation  
- risk assessment  
- impact assessment  

### Authorityless Agent as a Security Outcome

This model systematically constructs an **authorityless agent**:

an execution entity that can act, plan, and invoke tools,  
but can never act as an independent bearer of authority.

Authority is instead:

- derived from accountable human intent  
- constrained by policy and context  
- validated through adjudication before execution  

## 5. System Architecture

A minimal implementation of this model includes the following components.

### Authority Engine

Responsible for:

- deriving authority from user intent  
- representing authority as constraints  
- supporting delegation through controlled constraint transformation  

### Adjudication Engine

Responsible for:

- evaluating whether a proposed action is legitimate  
- making the final allow / deny / escalate decision  

The decision process incorporates:

- risk  
- impact  
- necessity  
- contextual fit  

### Constraint Engine

Responsible for:

- defining policies and allowable boundaries  
- encoding environmental, organizational, and task-specific constraints  

### Context Manager

Responsible for:

- materializing runtime context  
- supplying the system with the situational data required for adjudication  

### Provenance Manager

Responsible for:

- tracking action lineage  
- preserving accountability  
- enabling post-hoc audit and explanation  

## 6. What This Enables

A central outcome of this approach is the construction of an **authorityless agent**:

an agent that remains operationally useful, but whose legitimacy is never assumed and whose authority is never intrinsic.

### Bounded Execution

Agents cannot exceed the constraints derived from legitimate human intent and runtime policy.

### Tool-Level Control

Access to tools such as APIs, databases, and external services can be validated for each invocation.

### Safe Delegation

Authority is not blindly passed from one agent to another.  
Instead, it is transformed and constrained across delegation steps.

### Auditability

Each action can be tied to a decision trace, allowing the system to explain:

- what was requested  
- why it was allowed or denied  
- what context influenced the decision  

## 7. Practical Relevance

This model directly addresses several major AI security concerns:

- prompt injection  
- tool misuse  
- agent overreach  
- uncontrolled multi-agent delegation  
- weak accountability in autonomous execution chains  

It is particularly relevant for enterprise AI systems where agents are allowed to interact with:

- sensitive tools  
- privileged APIs  
- internal data  
- operational workflows  

This model can be integrated into systems such as:

- API gateways  
- identity platforms  
- privileged access management (PAM) systems  

to enforce runtime control over AI-driven actions.

## 8. Implementation Status

A working prototype has been developed to validate the model.

The prototype includes:

- intent parsing  
- action proposal generation  
- pre-execution adjudication  
- tool invocation control  
- provenance tracking  

It supports:

- multi-agent workflows  
- constraint-based delegation  
- execution-time validation of actions  

This prototype demonstrates that the model is not only conceptually useful, but also implementable in practical AI-driven systems.

## 9. Closing Thought

AI systems force us to revisit one of the most basic assumptions in security:

> Execution no longer implies trust.

Security must therefore evolve from:

- identity-based permission  

to:

- **action-level legitimacy validation**

The goal is not merely to restrict agents, but to construct **authorityless agents**:

agents that can execute, but whose authority is never assumed, only derived and adjudicated.

This is particularly relevant for systems where AI agents are granted access to credentials, secrets, or sensitive operations — a core concern in identity security platforms.

## Author

**Xiang Yu**  
System Security Architect
