# GitHub Actions Workflow Documentation: `push.yml`

This document details the CI/CD workflow defined in `.github/workflows/push.yml` for the `BITS-hugo` repository.

---

## 1. Workflow Trigger Overview

The workflow is triggered on every **`push`** event or via **`workflow_dispatch`** (manual execution). However, execution logic is split into three main jobs based on the git reference (branch or tag):

```mermaid
graph TD
    Start([Push Event / Manual Dispatch]) --> CheckRef{Git Reference / Trigger}

    CheckRef -->|main or develop| Job1[Job: build]
    CheckRef -->|main or develop| Job2[Job: deploy_pre]
    CheckRef -->|refs/tags/*| Job1
    CheckRef -->|refs/tags/*| Job3[Job: deploy_release]
    CheckRef -->|Other Feature Branches| Skip[Skipped / No Job Execution]

```

---

## 2. Job 1: `build`

### Conditions

* **Runs on:** `ubuntu-latest`
* **Trigger condition:** `refs/heads/main`, `refs/heads/develop`, or `refs/tags/*`

### Flow Diagram

```mermaid
graph TD
    subgraph Job_Build ["Job: build"]
        A1[Checkout Repository & Submodules] --> A2[Read .env & Export Variables]
        A2 --> A3[Setup Hugo Extended]
        A3 --> A4[Build Webroot<br/><code>HUGO_ENVIRONMENT=production</code>]
        A4 --> A5[Compress Webroot to ZIP<br/><code>BITS-webroot.zip</code>]
        A5 --> A6[Build HTML Fileshare<br/><code>HUGO_ENVIRONMENT=html</code>]
        A6 --> A7[Compress Fileshare to ZIP<br/><code>BITS-fileshare.zip</code>]
        A7 --> A8[Generate MD5 Checksum File]
        A8 --> CheckReleaseType{Is Tag or Branch?}

        CheckReleaseType -->|Branch: main/develop| Rel1[Publish Prerelease<br/>Tag: 'latest']
        CheckReleaseType -->|Git Tag| Rel2[Publish Release<br/>Tag: Tag Name]
    end

```

---

## 3. Job 2: `deploy_pre`

### Conditions

* **Runs on:** `ubuntu-latest`
* **Trigger condition:** `refs/heads/main` or `refs/heads/develop`

### Flow Diagram

```mermaid
graph TD
    subgraph Job_Deploy_Pre ["Job: deploy_pre"]
        B1[Checkout BITS-Hugo Source] --> B2[Checkout Pages Repo<br/><code>BITS-Training.github.io</code><br/>Branch: test]
        B2 --> B3[Read .env & Setup Hugo]
        B3 --> B4[Build Hugo Test Site<br/><code>HUGO_ENVIRONMENT=dev</code>]
        B4 --> B5[Configure Git User]
        B5 --> B6[Commit & Push Generated Pages<br/>to 'test' Branch]
    end

```

---

## 4. Job 3: `deploy_release`

### Conditions

* **Runs on:** `ubuntu-latest`
* **Trigger condition:** `refs/tags/*`

### Flow Diagram

```mermaid
graph TD
    subgraph Job_Deploy_Release ["Job: deploy_release"]
        C1[Checkout BITS-Hugo Source] --> C2[Checkout <code>bits-training.de</code><br/>Branch: main]
        C2 --> C3[Checkout <code>BITS-Training.github.io</code><br/>Branch: main]
        C3 --> C4[Read .env & Setup Hugo]
        C4 --> C5[Configure Git User]
        C5 --> C6[Build Demo Site<br/><code>HUGO_ENVIRONMENT=demo</code>]
        C6 --> C7[Commit & Push to <code>bits-training.de</code>]
        C7 --> C8[Build Release Site]
        C8 --> C9[Commit & Push to <code>BITS-Training.github.io</code> main]
    end

```