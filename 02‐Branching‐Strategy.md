# 02-Branching-Strategy

This page defines **what each branch is for**, **when it’s used**, and **what can merge into it**. It also clarifies what counts as a `feature`, `bugfix`, `chore`, and `hotfix`.

<p align="center"><b> main -> QA -> dev -> feature/chore/bug/hotfix </b></p>

Version Control Diagram
<img width="1326" height="450" alt="image" src="https://github.com/user-attachments/assets/984fe119-1304-4937-bf2a-45d05359864e" />


## Branches (Purpose & Rules)

### **main**
- **Purpose:** Production-ready code.
- **Release cadence:** **Only merged once per sprint** (end-of-sprint release).
- **Merge source:** PR **from `QA`**.
- **Tagging:** Every merge is tagged `vMAJOR.MINOR.PATCH`.
- **Protections:**
  - Require PR, status checks, and **entire team's approval**.
  - No direct pushes, no force-push, no deletion.

> **Version guide**
> - **MAJOR**: breaking change
> - **MINOR**: new features
> - **PATCH**: bug fixes or small improvements.

```
# How to tag example
git tag v1.3.0
git push origin v1.3.0
```
---

### **QA**
- **Purpose:** Staging branch (Pre-release testing)
- **Merge sources:** PRs **from `dev`**.
- **Protections:**
  - Require PR, and **relevant member's approvals**.
  - No direct pushes/force-push.

---

### **dev**
- **Purpose:** Team integration branch for day-to-day development.
- **Merge sources:** PRs **from `feature/*`, `bugfix/*`, `chore/*`**.
- **Protections:**
  - Require PR, and **1+ approval**.
  - No direct pushes/force-push.
---

### **feature/***
- **Purpose:** New functionality.
- **Cut from:** `dev`
- **Merge to:** `dev` (via PR).
- **Naming:** `feature/feature-name-kebab-case`
  - Example: `feature/add-cats`
- **Lifecycle:** Short-lived; **delete after merge**.


### **bugfix/***
- **Purpose:** Fix a defect in existing behavior.
- **Cut from:** `dev`.
- **Merge to:** `dev`, via PR.
- **Naming:** `bugfix/<short-kebab-case-summary>`
  - Example: `bugfix/cat-count-error`
- **Lifecycle:** Short-lived; **delete after merge**.

### **chore/***
- **Purpose:** Repo maintenance & non-feature work that affects codebase quality or tooling such as refactoring or formatting.
- **Cut from:** `dev`
- **Merge to:** `dev`, via PR.
- **Naming:** `chore/<short-kebab-summary>`
  - Example: `chore/restructure-files`
- **Lifecycle:** Short-lived; **delete after merge**.

> **Note:** If a “chore” changes behavior for users, it’s a **feature**; if it fixes incorrect behavior, it’s a **bugfix**.

### **hotfix/***
- **Purpose:** Emergency production fix.
- **Cut from:** `main`
- **Merge to:** `main` (via PR) -> back-merge to `QA` and `dev`.
- **Naming:** `hotfix/<short-kebab-summary>`
  - Example: `hotfix/crash-on-export`
- **Tagging:** Don't forget to update patch (e.g., `v1.2.1`).
- **Lifecycle:** Urgent and short-lived; delete branch after merge into `main` and after back-merging into `QA` and `dev`.

---
## Naming Conventions Summary

```
feature/short-description
bugfix/short-description
chore/short-description
hotfix/short-description
```
