# DevSecOps for DevOps Engineers – Interview & Real-World Use-Case Handbook

**Target roles:** DevOps Engineer | Senior DevOps Engineer | Platform Engineer | SRE | DevSecOps Engineer  
**Focus:** Secure software delivery, CI/CD security, source-code protection, containers, Kubernetes, and production operations.

> **Core idea:** DevSecOps integrates security throughout the software delivery lifecycle instead of treating it as a final release-stage activity.

## Table of Contents

1. [DevSecOps Fundamentals](#1-devsecops-fundamentals)
2. [Shift-Left Security](#2-shift-left-security)
3. [Secure Git and GitHub Workflows](#3-secure-git-and-github-workflows)
4. [Secrets Management](#4-secrets-management)
5. [SAST – Static Application Security Testing](#5-sast--static-application-security-testing)
6. [DAST – Dynamic Application Security Testing](#6-dast--dynamic-application-security-testing)
7. [SCA – Software Composition Analysis](#7-sca--software-composition-analysis)
8. [IaC Security Scanning](#8-iac-security-scanning)
9. [Container Image Security](#9-container-image-security)
10. [Kubernetes Security](#10-kubernetes-security)
11. [CI/CD Pipeline Security](#11-cicd-pipeline-security)
12. [Artifact and Software Supply Chain Security](#12-artifact-and-software-supply-chain-security)
13. [SBOM – Software Bill of Materials](#13-sbom--software-bill-of-materials)
14. [Policy as Code](#14-policy-as-code)
15. [Dependency and Patch Management](#15-dependency-and-patch-management)
16. [Runtime Security](#16-runtime-security)
17. [Security Testing and Quality Gates](#17-security-testing-and-quality-gates)
18. [Security Monitoring and Incident Response](#18-security-monitoring-and-incident-response)
19. [Compliance as Code](#19-compliance-as-code)
20. [DevSecOps Metrics](#20-devsecops-metrics)
21. [End-to-End DevSecOps Project](#end-to-end-devsecops-project)
22. [Interview Priority](#interview-priority)
23. [Senior-Level Interview Questions](#senior-level-interview-questions)

---

## 1. DevSecOps Fundamentals

**Introduction:** DevSecOps embeds security practices into development, delivery, and operations so risks are identified continuously.  
**Real-world scenario:** A team building an online shopping application scans code, dependencies, container images, and deployments in its CI/CD pipeline before production release.  
**Advantages:** Finds issues earlier, reduces remediation cost, and makes security a shared engineering responsibility.  
**Use cases:** Secure CI/CD, application security, container security, infrastructure security, and continuous compliance.

## 2. Shift-Left Security

**Introduction:** Shift-left security moves security checks earlier in the development lifecycle, close to where code and configuration are created.  
**Real-world scenario:** A developer receives feedback about a hardcoded password and vulnerable dependency during a pull request instead of after production deployment.  
**Advantages:** Earlier feedback, lower remediation effort, and fewer vulnerabilities reaching production.  
**Use cases:** IDE scanning, pre-commit hooks, pull-request checks, and IaC validation.

## 3. Secure Git and GitHub Workflows

**Introduction:** Secure source control protects code, branches, identities, and the review process against unauthorized or unsafe changes.  
**Real-world scenario:** A team protects `main` with mandatory reviews, CODEOWNERS, signed commits where required, and status checks before merging infrastructure changes.  
**Advantages:** Prevents unauthorized changes, improves traceability, and reduces accidental exposure.  
**Use cases:** Branch protection, repository rulesets, least-privilege access, secret scanning, and audit logs.

## 4. Secrets Management

**Introduction:** Secrets management stores, distributes, rotates, and audits credentials without embedding them in source code or container images.  
**Real-world scenario:** A deployment pipeline retrieves a short-lived cloud credential through workload identity instead of storing a permanent cloud access key in GitHub.  
**Advantages:** Reduces credential leakage, supports rotation, and limits the impact of compromise.  
**Use cases:** AWS Secrets Manager, HashiCorp Vault, Kubernetes Secrets with encryption, GitHub Actions secrets, and OIDC.

## 5. SAST – Static Application Security Testing

**Introduction:** SAST analyzes source code or bytecode without running the application to identify insecure coding patterns.  
**Real-world scenario:** A pull request introduces unsafe input handling; a SAST tool flags a possible injection vulnerability before the code is merged.  
**Advantages:** Finds code-level weaknesses early and gives developers actionable feedback.  
**Use cases:** CodeQL, SonarQube security rules, Semgrep, and Checkmarx.

## 6. DAST – Dynamic Application Security Testing

**Introduction:** DAST tests a running application from the outside to identify vulnerabilities visible during execution.  
**Real-world scenario:** A staging version of an e-commerce application is scanned for authentication weaknesses, injection flaws, and security misconfiguration before release.  
**Advantages:** Tests the application in its running state and can find issues that static analysis misses.  
**Use cases:** OWASP ZAP, Burp Suite, and automated web application security testing.

## 7. SCA – Software Composition Analysis

**Introduction:** SCA identifies third-party libraries and packages, checks them for known vulnerabilities, and can evaluate license risk.  
**Real-world scenario:** A Node.js service uses a vulnerable package; the pipeline identifies the affected version and recommends a patched release.  
**Advantages:** Improves dependency visibility and reduces exposure from open-source components.  
**Use cases:** Dependabot, Snyk Open Source, Trivy, OWASP Dependency-Check, and GitHub dependency graph.

## 8. IaC Security Scanning

**Introduction:** IaC security scanning checks Terraform, CloudFormation, Kubernetes YAML, and other infrastructure definitions for insecure configurations before deployment.  
**Real-world scenario:** A Terraform pull request creates a publicly accessible storage bucket; a scanner flags the risky configuration before it reaches the cloud.  
**Advantages:** Prevents misconfiguration early and makes infrastructure security repeatable.  
**Use cases:** Checkov, tfsec, Trivy config, Terrascan, and policy checks in CI.

## 9. Container Image Security

**Introduction:** Container security checks base images, operating-system packages, application dependencies, image configuration, and provenance.  
**Real-world scenario:** Before publishing an application image, the pipeline scans it for critical vulnerabilities and blocks release according to the team's risk policy.  
**Advantages:** Reduces vulnerable images, improves image hygiene, and supports safer deployments.  
**Use cases:** Trivy, Grype, Docker Scout, minimal base images, image signing, and private registries.

## 10. Kubernetes Security

**Introduction:** Kubernetes security protects the cluster control plane, nodes, workloads, identities, network paths, and secrets.  
**Real-world scenario:** A production cluster enforces non-root containers, restricted pod security settings, RBAC, network policies, and image admission checks.  
**Advantages:** Limits lateral movement, reduces workload privileges, and protects cluster resources.  
**Use cases:** RBAC, Pod Security Standards, NetworkPolicies, admission policies, Kyverno, and OPA Gatekeeper.

## 11. CI/CD Pipeline Security

**Introduction:** Pipeline security protects build systems, runners, workflow definitions, credentials, artifacts, and deployment permissions.  
**Real-world scenario:** A GitHub Actions workflow uses pinned actions, minimal token permissions, isolated runners, and protected environments before production deployment.  
**Advantages:** Reduces pipeline compromise risk and protects the software delivery chain.  
**Use cases:** GitHub Actions hardening, Jenkins credentials management, runner isolation, OIDC, and protected deployment approvals.

## 12. Artifact and Software Supply Chain Security

**Introduction:** Supply chain security verifies that source code, build processes, dependencies, and released artifacts are trustworthy and traceable.  
**Real-world scenario:** A release pipeline signs a container image and verifies its signature before Kubernetes allows it to run.  
**Advantages:** Improves artifact integrity, provenance, and confidence in software origin.  
**Use cases:** Sigstore Cosign, SLSA practices, provenance attestations, trusted registries, and admission verification.

## 13. SBOM – Software Bill of Materials

**Introduction:** An SBOM is a machine-readable inventory of software components and dependencies included in an application or image.  
**Real-world scenario:** When a new critical library vulnerability is announced, the security team searches SBOM records to identify which deployed services contain the affected package.  
**Advantages:** Improves dependency transparency, vulnerability response, and compliance evidence.  
**Use cases:** SPDX, CycloneDX, Syft, container image inventories, and release pipelines.

## 14. Policy as Code

**Introduction:** Policy as Code expresses security and operational rules in machine-readable policies that can be tested and enforced automatically.  
**Real-world scenario:** A deployment policy rejects a Kubernetes workload that requests privileged mode or uses an image from an unapproved registry.  
**Advantages:** Consistent enforcement, auditable decisions, and fewer manual reviews.  
**Use cases:** OPA, Conftest, Kyverno, Sentinel, and admission control.

## 15. Dependency and Patch Management

**Introduction:** Dependency and patch management keeps application libraries, operating-system packages, base images, and platform components updated.  
**Real-world scenario:** A critical vulnerability is disclosed in a base image; the team identifies affected services, rebuilds images with a patched version, tests them, and rolls them out.  
**Advantages:** Reduces known vulnerability exposure and improves software hygiene.  
**Use cases:** Dependabot, Renovate, image rebuild automation, OS patching, and vulnerability remediation SLAs.

## 16. Runtime Security

**Introduction:** Runtime security detects or prevents suspicious behavior while applications and containers are running.  
**Real-world scenario:** A container unexpectedly launches a shell and accesses sensitive paths; runtime detection alerts the security team and can trigger a controlled response.  
**Advantages:** Detects behavior that build-time scans cannot see and helps contain active threats.  
**Use cases:** Falco, Tetragon, runtime threat detection, syscall monitoring, and workload protection.

## 17. Security Testing and Quality Gates

**Introduction:** Security quality gates define measurable conditions that must pass before code or artifacts can move to the next delivery stage.  
**Real-world scenario:** A release is blocked when a new critical vulnerability is detected, while accepted exceptions require documented approval and expiry.  
**Advantages:** Consistent release decisions, risk-based enforcement, and clear accountability.  
**Use cases:** CI pipeline gates, severity thresholds, vulnerability policies, and signed exception workflows.

## 18. Security Monitoring and Incident Response

**Introduction:** Security monitoring collects and correlates events to detect suspicious activity, while incident response defines how teams investigate and contain it.  
**Real-world scenario:** An alert indicates an unusual deployment identity; responders inspect audit logs, revoke credentials if needed, and verify affected workloads.  
**Advantages:** Faster detection, structured response, and better forensic evidence.  
**Use cases:** SIEM, cloud audit logs, Kubernetes audit logs, GuardDuty findings, and incident runbooks.

## 19. Compliance as Code

**Introduction:** Compliance as Code automates checks for technical controls required by standards, internal policies, or regulations.  
**Real-world scenario:** A pipeline checks whether cloud storage encryption, logging, and access controls meet the organization's baseline before infrastructure is applied.  
**Advantages:** Repeatable evidence, continuous control checks, and less manual audit work.  
**Use cases:** CIS benchmarks, AWS Config rules, OPA policies, and automated compliance reports.

## 20. DevSecOps Metrics

**Introduction:** DevSecOps metrics measure how effectively security is integrated into delivery and how quickly teams identify and remediate risk.  
**Real-world scenario:** A platform team tracks time to remediate critical vulnerabilities, percentage of builds scanned, exception age, and vulnerabilities escaping to production.  
**Advantages:** Makes security progress measurable and helps prioritize improvements.  
**Use cases:** MTTR for vulnerabilities, scan coverage, policy violations, false-positive rate, and remediation SLA compliance.

---

## End-to-End DevSecOps Pipeline

```text
Developer Commit
       |
       v
GitHub Pull Request
       |
       v
Secret Scanning + SAST + SCA
       |
       v
IaC / Kubernetes Manifest Scanning
       |
       v
Build Container Image
       |
       v
Container Vulnerability Scan
       |
       v
Generate SBOM + Sign Artifact
       |
       v
Deploy to Staging
       |
       v
DAST + Integration / Security Tests
       |
       v
Approval + Policy Validation
       |
       v
Production Deployment
       |
       v
Runtime Security + Monitoring
```

**Pipeline principle:** Fail builds on defined, actionable risk thresholds; provide a documented exception process rather than blindly blocking every finding.

## Hands-On DevSecOps Projects

| Project | What to build | Key learning |
|---|---|---|
| 1. Secure GitHub Workflow | Protect branches, scan secrets, require reviews, and restrict token permissions. | GitHub governance |
| 2. SAST + SCA Pipeline | Scan application code and dependencies on every pull request. | CodeQL, Semgrep, Dependabot |
| 3. Terraform Security Pipeline | Scan Terraform plans and source files for insecure cloud configuration. | Checkov, tfsec, policy checks |
| 4. Secure Docker Build | Use a minimal base image, scan it, generate an SBOM, and sign the image. | Trivy, Syft, Cosign |
| 5. Kubernetes Admission Security | Enforce non-root, resource limits, trusted registries, and restricted privileges. | Kyverno or OPA Gatekeeper |
| 6. DAST Staging Pipeline | Deploy a test application and scan it before release. | OWASP ZAP |
| 7. Secrets Rotation Workflow | Retrieve secrets securely and automate rotation with auditability. | Vault or AWS Secrets Manager |
| 8. Runtime Threat Detection | Detect suspicious container behavior and route alerts to responders. | Falco and alerting |
| 9. SBOM Vulnerability Response | Inventory deployed components and identify services affected by a new CVE. | CycloneDX, Syft, vulnerability feeds |
| 10. Compliance-as-Code | Enforce cloud and Kubernetes security baselines in CI and admission control. | OPA, Checkov, AWS Config |

## Interview Priority

| Priority | Topics | Why they matter |
|---|---|---|
| P1 | SAST, DAST, SCA, secrets management | Core application security |
| P2 | IaC scanning, container security, Kubernetes security | Cloud-native protection |
| P3 | CI/CD hardening, OIDC, least privilege | Protects delivery infrastructure |
| P4 | SBOM, signing, provenance, supply chain | Artifact trust |
| P5 | Policy as Code, compliance as Code | Consistent governance |
| P6 | Runtime security, monitoring, incident response | Production protection |
| P7 | Metrics, risk exceptions, remediation SLAs | Senior-level program ownership |

## Senior-Level Interview Questions

1. What is DevSecOps, and how is it different from traditional security testing?
2. Explain shift-left security with a CI/CD example.
3. What is the difference between SAST, DAST, and SCA?
4. How would you design a secure GitHub Actions pipeline?
5. How do you prevent secrets from leaking into Git repositories and build logs?
6. How would you scan Terraform before provisioning AWS resources?
7. How do you secure Docker images and Kubernetes workloads?
8. What is an SBOM, and how do you use it during a zero-day vulnerability response?
9. What are image signing and provenance, and why are they important?
10. How do you enforce security policies at Kubernetes admission time?
11. How would you integrate security gates without slowing every developer workflow?
12. How do you manage vulnerability exceptions and remediation SLAs?
13. How do you secure self-hosted CI runners?
14. What is runtime security, and how is it different from image scanning?
15. Which DevSecOps metrics would you present to engineering leadership?

## Final Interview Advice

For every DevSecOps control, explain:

- **Risk:** What threat or weakness does it address?
- **Stage:** Where does the check run in the delivery lifecycle?
- **Tool:** Which tool or platform implements it?
- **Gate:** Does it warn, block, or require approval?
- **Evidence:** Where are findings and audit records stored?
- **Remediation:** Who fixes the issue and within what target time?
- **Exception:** How is a justified exception approved, tracked, and expired?

**Senior DevSecOps mindset:** Secure the code, protect the pipeline, verify the artifact, enforce workload policies, and continuously monitor production.
