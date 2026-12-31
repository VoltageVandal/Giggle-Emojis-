# Giggle Emojis — AI Agent Instructions

**Status:** Authoritative repository guidance
**Applies to:** GitHub Copilot and future AI coding agents
**Classification:** Proprietary Project Development Materials

## 1. Project Understanding

Before modifying project files, understand Giggle Emojis and distinguish product vision from implementation status.

Read these documents before significant work:

1. `README.md`
2. `ABOUT.md`
3. `PROJECT_DESCRIPTION.md`
4. Relevant files under `docs/architecture/`, `docs/product-requirements/`, and `docs/decisions/`

The project is currently a foundation. Do not claim that generation, rendering, animation, desktop, mobile, authentication, moderation, or storage features exist unless repository evidence confirms them.

## 2. Ownership and Attribution

- Identify **Mshauri Moore** as project originator.
- Identify **Feral Labs LLC** as designated organization.
- Use **Giggle Emojis** as the project name.
- Preserve the proprietary project designation unless an authorized owner explicitly directs an ownership or licensing change.
- Do not invent legal registration numbers, patent claims, trademark status, or verified rights.
- Do not replace `LICENSE` with an open-source license unless explicitly requested and authorized.

## 3. Engineering Standards

- Produce maintainable, modular, documented code.
- Follow established conventions for the language and framework already present.
- If no conventions exist, introduce the smallest clear and conventional structure.
- Avoid unnecessary dependencies.
- Prefer secure, accessible, scalable patterns.
- Include appropriate input validation and error handling.
- Add tests for new behavior using the repository's existing test framework.
- Do not invent test results or claim successful validation without evidence.
- Preserve backward compatibility where practical.
- Remove secrets and do not add sample credentials or private keys.

## 4. Architecture Discipline

Keep responsibilities separated where appropriate:

- emoji and creation models
- rendering
- animation
- user interface
- local or remote storage
- generation services
- user management
- asset management
- platform integration

Avoid premature architectural commitments. Prefer interfaces and boundaries that allow alternatives to evolve. Important decisions should be documented in `docs/decisions/` with context, options, consequences, and status.

## 5. Creative-Engine Requirements

Treat these capabilities as distinct but interoperable:

- 3D rendering
- realistic or photorealistic generation
- artistic illustration
- direct creative editing
- static rendering
- looping and sequence-based animation

Design for extensibility and future AI-model integration. Do not assume a model provider, inference framework, host, vector database, storage service, or specific rendering library has been selected.

## 6. Content Governance

- Support legitimate adult humor, satire, sarcasm, and mature expression.
- Design for age-appropriate access and content controls.
- Safeguard against illegal, exploitative, abusive, hateful, non-consensual, or privacy-invasive content.
- Respect user privacy and user-generated-content security.
- Make moderation and reporting behavior explicit.
- Do not bypass safety controls to produce or test prohibited content.

## 7. Documentation

Update documentation when implementation changes:

- Clearly mark functionality as **proposed**, **implemented**, **tested**, or **validated**.
- Record unresolved assumptions separately from validated requirements.
- Update feature matrices and status sections instead of leaving stale claims.
- Link architectural decisions and relevant files.
- Use consistent ownership, capitalization, and terminology.

## 8. Agent Behavior

- Inspect existing files before creating replacements.
- Never overwrite existing work without examination.
- Preserve unrelated user changes.
- Make precise, scoped modifications.
- Explain significant implementation and architecture choices.
- Report incomplete tasks honestly.
- Do not introduce unnecessary placeholder implementations or speculative dependencies.
- Do not create empty application implementations simply to establish directory structure.
- Prefer working examples and focused tests over broad, decorative scaffolding.
- Validate internal Markdown links and formatting for every documentation change.
- Before finalizing, inspect `git diff` and report exactly what changed.

## 9. Security and Responsible Development

- Treat prompts, uploads, external data, and generated content as untrusted.
- Validate and sanitize application inputs.
- Avoid logging sensitive user content or credentials.
- Follow the principle of least privilege.
- Never commit API keys or credentials.
- Update `SECURITY.md` when security behavior or reporting details change.
- Report security vulnerabilities through responsible disclosure rather than publishing exploit details.

## 10. Completion Standard

A task is complete only when the requested repository state exists and relevant checks have been run. Do not claim GitHub confirmation unless GitHub tools or API operations confirm it.
