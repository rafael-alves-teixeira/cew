# CEW Workspace Structure

## Purpose

The CEW workspace should be organized around knowledge and reusable engineering assets, not around a single project or technology.

## Suggested root layout

- `Project Charter.md` — project vision, mission, principles
- `CEW_CONTEXT.md` — current context and status summary
- `README.md` — workspace overview and usage guide
- `ROADMAP.md` — project roadmap and version milestones
- `PRODUCT-BACKLOG.md` — backlog and priorities
- `WORKSPACE-STRUCTURE.md` — workspace layout guide
- `ADR-0001.md` — architecture decision record
- `.gitignore` — repository ignore rules

## Strategic directories

- `knowledge/` — reference materials, lessons learned, patterns
- `templates/` — reusable templates, checklists, documentation scaffolds
- `projects/` — reference project artifacts and case studies
- `automation/` — scripts, workflows, CI/CD utilities
- `ai/` — prompts, integration notes, AI strategy
- `governance/` — policies, naming conventions, ADRs

## Directory goals

- Keep root directory focused on high-level project documentation.
- Use subfolders for structured knowledge and assets.
- Maintain clear naming and searchable metadata.
- Ensure every new asset is reusable and linked back to CEW principles.

## Example artifact placement

- `knowledge/architecture.md`
- `templates/project-plan-template.md`
- `projects/reference-cloud-solution/README.md`
- `automation/deploy-workspace.ps1`
- `ai/prompt-library.md`
- `governance/naming-conventions.md`

## Notes

- Every project added to CEW should contribute knowledge back into the workspace.
- Avoid customer-specific details; focus on generic, reusable engineering assets.
- Treat documentation as first-class deliverables.
