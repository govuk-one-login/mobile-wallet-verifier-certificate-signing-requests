# CA ITHC Runbook for Penetration Testers


## Contents
<!-- TOC -->
  * [1. Overview](#1-overview)
    * [1.1 Objectives](#11-objectives)
    * [1.2 The statement of work](#12-the-statement-of-work)
    * [1.3 The nine areas of concern](#13-the-nine-areas-of-concern)
  * [2. The system](#2-the-system)
      * [Private Keys](#private-keys)
      * [Certificate lifecycle](#certificate-lifecycle)
    * [2.1 Short lived CA certificates](#21-short-lived-ca-certificates)
    * [2.2 How CA certificates are delivered](#22-how-ca-certificates-are-delivered)
    * [2.3 What is deployed](#23-what-is-deployed)
  * [3. Your access](#3-your-access)
    * [3.1 What you will receive](#31-what-you-will-receive)
    * [3.2 Signing in and enrolling MFA](#32-signing-in-and-enrolling-mfa)
    * [3.5 Regions](#35-regions)
    * [3.6 Repository access](#36-repository-access)
      * [Engagement materials](#engagement-materials)
    * [3.7 Contacts and escalation](#37-contacts-and-escalation)
  * [4. Scope](#4-scope)
      * [Environment](#environment)
    * [4.1 Verifier account](#41-verifier-account)
    * [4.2 Root CA account](#42-root-ca-account)
    * [4.3 Public CRL endpoints](#43-public-crl-endpoints)
    * [4.4 Out of scope](#44-out-of-scope)
      * [4.4.1 Organisation-owned infrastructure (both accounts)](#441-organisation-owned-infrastructure-both-accounts)
      * [4.4.2 Verifier account stacks](#442-verifier-account-stacks)
      * [4.4.3 Activities, in both accounts](#443-activities-in-both-accounts)
      * [4.4.4 Read only inventory (both accounts)](#444-read-only-inventory-both-accounts)
    * [4.5 Repositories and code](#45-repositories-and-code)
  * [5. Rules of engagement](#5-rules-of-engagement)
  * [6. Scenarios and expected outcomes](#6-scenarios-and-expected-outcomes)
    * [6.0 Coverage](#60-coverage)
    * [6.1 Issuance, activation and ceremony controls](#61-issuance-activation-and-ceremony-controls)
    * [6.2 Revocation and CA state changes](#62-revocation-and-ca-state-changes)
    * [6.3 Compromising the CAs](#63-compromising-the-cas)
    * [6.4 Malformed and malicious CSRs](#64-malformed-and-malicious-csrs)
    * [6.5 Detection and alerting (the one scenario expected to succeed)](#65-detection-and-alerting-the-one-scenario-expected-to-succeed)
    * [6.6 Lambda Code Review](#66-lambda-code-review)
    * [6.7 Infrastructure as Code Review](#67-infrastructure-as-code-review)
    * [6.8 GitHub Repository](#68-github-repository)
  * [7. Known and accepted positions](#7-known-and-accepted-positions)
    * [7.1 CRLs are served over plain HTTP](#71-crls-are-served-over-plain-http)
    * [7.2 ca-back is out of scope](#72-ca-back-is-out-of-scope)
    * [7.3 L3 issuance is single-operator](#73-l3-issuance-is-single-operator)
    * [7.4 Build is not production](#74-build-is-not-production)
    * [7.5 Slack notification](#75-slack-notification)
    * [7.6 A superseded copy of the validation rules exists](#76-a-superseded-copy-of-the-validation-rules-exists)
    * [7.7 Terraform is applied by operators, not by CI](#77-terraform-is-applied-by-operators-not-by-ci)
    * [7.8 How we manage vulnerabilities](#78-how-we-manage-vulnerabilities)
  * [##](#)
  * [8. Reporting](#8-reporting)
<!-- TOC -->

## 1. Overview

Our objective here is to give you, the NCC Group team, everything you need to deliver the Statement of Work efficiently, including what the Mobile Wallet Verifier Certificate Authority is, which parts of it you are authorised to assess, where the evidence for each phase is stored, and what we expect to happen when you test the controls we care about most. This runbook explains how to carry out the assessment against the deployed system.

### 1.1 Objectives

The Statement of Work sets out six objectives (the last two are combined):

1. Confirm the effectiveness of GDS's vulnerability assessment and management processes for the service (section 7.8 describes them).
2. Identify vulnerabilities in the target systems that a malicious actor could exploit.
3. Check the areas of concern GDS has identified through its own risk assessments (section 1.3).
4. Validate the security controls in place and their effectiveness.
5. Confirm that applicable technical standards for cyber security are being met, and provide actionable recommendations to mitigate risk.

### 1.2 The statement of work

The Statement of Work divides the engagement into five phases over nineteen days. The table shows where this runbook supports each one.

| Phase | Days | What it covers | Where to look in this runbook |
| --- | --- | --- | --- |
| **AWS Configuration Review** | 4 | The resources in the Root CA and Verifier ("Intermediate DVS CA") accounts that contribute to the issuance, management, revocation and auditing of certificates, and the access controls around them | Sections 2, 3 and 4 |
| **Lambda Code Review** | 4 | The three Lambda codebases: the CA expiry monitor, the CSR validator and the TxMA audit-event transformer | Section 6.6; the code-level questions in 6.4 |
| **Infrastructure as Code Review** | 3 | Terraform and CloudFormation in the three infrastructure repositories | Section 6.7 |
| **GitHub Repository and Actions Review** | 3 | Repository access controls and GitHub Actions workflows in five repositories | Section 6.8; the AWS side of the same pipeline path in 6.3, items 4 to 11 |
| **Scenario-Driven Assessment** | 5 | Active testing of the highest-risk areas of concern, building on the observations of the four review phases | Scenarios 6.1 to 6.5 |

The phases build on one another by design. The scenario-driven assessment is the point at which observations from the configuration, code and repository reviews are combined into attack paths, so we recommend recording candidate paths against the scenarios in section 6 as you find them, rather than waiting for the final phase.

**What may run in which phase.**

- The three code and repository review phases can start with GitHub access alone. The items that compare source with what is deployed (6.6, 6.7 and 6.8) need AWS access and are carried to the first phase that has it.
- The configuration review needs AWS access but not GitHub.
- Phase order may be swapped by agreement with the engagement lead if one kind of access is ready before the other (section 3.1).
- The deny checks in sections 9.7 and 9.8 may run from the configuration review onwards.
- CSR submission on your behalf (scenario 6.4) is available from the Lambda Code Review.
- Every supported active test under section 5.3 runs only in the scenario-driven assessment, unless we agree otherwise in writing.

### 1.3 The nine areas of concern

The Statement of Work names nine areas of concern. They cut across the five phases, and the coverage table in section 6.0 shows where each is addressed:

1. Root CA isolation, state changes and ceremony mechanics.
2. IAM permission boundaries and privilege escalation.
3. Certificate issuance and authorisation controls.
4. CSR validation and processing security.
5. Trust artefact publication, integrity and security.
6. Trust artefact availability and distribution resilience.
7. API security and information disclosure.
8. CI/CD and Infrastructure-as-Code security.
9. Audit logging and monitoring integrity.

---

## 2. The system

The Verifier CA is a four-level X.509 PKI built on AWS Private CA (ACM PCA). It establishes the digital root of trust for ISO/IEC 18013-5 mobile driving licences (mDLs) in the GOV.UK Wallet ecosystem. Relying-party organisations and verifier applications must prove their authenticity and authorisation before an mDL holder's device discloses identity information, and this PKI issues certificates to enable them to do so. The estate is serverless and spans two AWS accounts: an isolated Root CA account and the Verifier account, which the Statement of Work calls "Intermediate DVS CA".

| Level | What it is | Key and algorithm | Path length | Where the key lives |
| --- | --- | --- | --- | --- |
| **L1** | Root CA, the trust anchor | EC P-384, `SHA384WITHECDSA` | Root (unconstrained) | AWS Private CA, FIPS 140-2 Level 3. Isolated Root CA account, stack `root-ca` |
| **L2** | DVS Intermediate CA, the Root's only long-lived direct subordinate | EC P-384, `SHA384WITHECDSA` | `pathLen 1` | AWS Private CA, FIPS 140-2 Level 3. Verifier account, stack `dvs-ca` |
| **L3** | Test DVS Verifier CA | EC P-256, CRL disabled | `pathLen 0` | AWS Private CA. Verifier account, stack `govchk-ca` (out of scope) |
| **L3** | Organisation CAs | EC P-256 | `pathLen 0` | **Held by the partner organisation**, not by us. Only the CSR and the signed certificate pass through the `verifier-csr` stack |
| **L4** | Reader certificates, 90-day validity | EC P-256 or P-384 | End entity | Issued on demand, not a stack |

The Root's only long lived direct subordinate is the DVS Intermediate CA, so a reader certificate chain is four certs deep. Path length is set by the issuer at the time of signing, not requested by the subordinate. A pathLen of 1 at L2 will allow exactly one further CA level below it, and a pathLen of 0 at L3 will allow none. If you can obtain a certificate whose path length is greater than what its issuer is entitled to allow, then that is a finding.

#### Private Keys

Private keys for the CAs we operate never leave AWS Private CA. That includes L1, L2, and the Test DVS Verifier CA, all created with KeyStorageSecurityStandard: FIPS\_140\_2\_LEVEL\_3\_OR\_HIGHER. AWS Private CA exposes no key-export API, and no code in any of our repositories imports or exports CA key material. The defensible claim is "no key-export path exists in the service API or in our code". Therefore, if you can demonstrate otherwise, that is the single highest-value finding available in this engagement. Organisation CA keys are generated and held by the partners and are outside this engagement.

#### Certificate lifecycle

- Organisation CA (L3) issuance is a two operator ceremony. A CSR is uploaded to an intake S3 bucket, a Lambda (csr-validator) validates it against eleven rules, and an operator signed in to a specific IAM Identity Centre (SSO) and assuming a role with a permission set runs a CLI (npm run issue-revoke-ca) that signs it through ACM PCA. Organisation CA issuance is never automatic; the pipelines do issue short-lived test CA certificates automatically (section 2.1).
- Issuance at L1 and L2 is a two operator ceremony, each run with its own CLI (npm script). At L1, the two operator split is enforced technically for activation. At L2, the pipeline principals in the Verifier account cannot sign the DVS certificate, which is signed by the Root, but we believe they may be able to issue, replace, disable or delete the DVS CA without an operator. Scenario 6.1 sets out both limits and asks you to confirm them.
- Revocation publishes a CRL at L1 and L2 only. Those two CAs are the issuers with CrlConfiguration enabled, and each writes to its own S3 bucket served through CloudFront. A certificate revoked by the Root (L2) appears on the Root's CRL, and a certificate revoked by the DVS Intermediate CA (L3) appears on the L2's CRL. The Test DVS Verifier CA has CRLsdisabled by design, so revoking an individual L4 reader certificate publishes nothing anywhere. How partner Organisation CAs publish revocation is outside this engagement.

### 2.1 Short lived CA certificates

Three routine activities issue short-lived, one-day `PathLen0` subordinate CA certificates using the standard `SubordinateCACertificate_PathLen0/V1` template. That template adds noNameConstraints.

| Activity | Issued by | Key generated | Revoked? |
| --- | --- | --- | --- |
| `dvs-ca` pipeline integration tests, every run | The DVS CA, by the pipeline's test role | In the CodeBuild container, as an extractable P-384 key | The `issue-subordinate` test does not revoke its certificate; the TxMA tests do |
| `root-ca` pipeline TxMA integration tests, every run | The Root CA, by the pipeline's test role, which the SCP's issuance exemption does not name (see 6.1) | In the CodeBuild container | Yes, by the same tests |
| CRL distribution-point probes by Wallet Backend team operators | The Root CA | With `openssl` on the operator's workstation | Yes, immediately |

Section 3.6 tells you how to recognise each of them.

### 2.2 How CA certificates are delivered

The areas of concern cover CA certificates and CRLs, so it is worth explaining how relying parties obtain and validate the certificates. Each CA stack publishes its issued certificates to an issued-certificates bucket. The relying parties' certificates are delivered by updating the SNOW ticket with the zipped certificate and certificate chain retrieved from the S3 bucket. The mobile-wallet-verifier-csr repository holds the Root CA certificate PEM files (section 6.8) that the Wallet app pins.

### 2.3 What is deployed

The table below summarises what is deployed in Build:

| Statement of Work | Deployed in Build |
| --- | --- |
| AWS Private CA (2): Root CA and DVS Intermediate CA | The Verifier account also holds a third CA, the Test DVS Verifier CA (`govchk-ca`), which the Statement of Work excludes |
| "Ceremony Windows", Just-in-Time elevation and M-of-N quorum at the Root CA | It uses a two-operator split built from IAM Identity Centre permission sets, a just-in-time approval workflow for those sets, the organisation SCP, and two ceremony CLIs. There is no technical M-of-N quorum. Section 6.1 explains how the ceremonies run and where the split is enforced. |
| S3 buckets (2), one per CA | Each CA stack has four buckets: CRL, issued-certificates, audit-report and logs. `crl-health` adds a canary artefact bucket; `verifier-csr` adds the two CSR buckets; each pipeline adds artefact buckets |
| Route 53 zones (1) | One per account: `verifier-root-ca.build.account.gov.uk` (Root CA account) and `verifier-ca.build.account.gov.uk` (Verifier account) |
| CloudFront distributions (2), one per CRL | Two CRL distributions, as stated. The Verifier account has a further distribution in front of the out-of-scope API Gateway |
| AWS Lambda (4), DVS Intermediate account only | All three in scope are in the Verifier account, and they are the three named for the Lambda Code Review: `ca-expiry-monitoring-ca-expiry-monitor`, `verifier-csr-csr-validator` and `dvs-ca-txma-audit-events-transformer`. `lambda list-functions` will show more. The out-of-scope `ca-back` functions (4.4.2), the functions that back the two `crl-health` Synthetics canaries, and organisation-owned functions (4.4.1). CloudTrail events reach the transformer through EventBridge and SQS |
| No Lambda functions in the Root CA account | Several of the DevPlatform-template stacks the Wallet Backend team deploys in that account do carry functions, and those are in scope (section 4.2) |
| IAM: no per-account users; approximately five roles and five policies | No other IAM users (apart from the ones you've created for you in section 3). Operator’s access is through IAM Identity Centre. There are considerably more than five roles once pipeline and platform roles are counted; `iam:GetAccountAuthorizationDetails` gives the full picture (6.3) |
| Administrative access is governed by "phishing-resistant MFA, role separation and approval processes" | The entitlement map states the MFA types enforced for the elevated permission sets, and the walkthrough covers the approval process (section 3.6). Your own IAM users use virtual MFA devices, which is not the operators' arrangement |
| Security groups (fewer than ten); VPC in the DVS account only | Only `verifier-csr-csr-validator` runs in the VPC's private subnets. The audit-event transformer and the expiry monitor are not VPC-attached: they call only AWS service APIs. The Root CA account has no VPC |
| SQS: audit delivery to TxMA, DVS account only | The TxMA transformer and producer queues, with their dead-letter queues, are in the `dvs-ca` stack; the `ca-expiry-monitoring` stack has a dead-letter queue of its own |
| CloudTrail "enabled to support auditing and monitoring" | Neither CA stack deploys a trail. Detection relies on an organisation level trail we do not own (scenario 6.5) |
| EventBridge: Root CA sends event details to the DVS account's SQS queue | As stated: the `root-ca` stack's TxMA rule routes cross-account into the Verifier account's transformer queue (6.3, items 15, 16 and 18) |

---

## 3. Your access

This section covers the prerequisites the Statement of Work asks of us: AWS console and API access with `ReadOnlyAccess` and `SecurityAudit`, copies of the code and Terraform, GitHub access, and a technical point of contact who can resolve or escalate access problems (section 3.7).

### 3.1 What you will receive

In the Build environment, each named consultant will receive:

- An IAM user in both the Root CA account and the Verifier account. Both accounts are in scope (section 4).
- A sign-in URL per account, in the form \<https://\<account-id\>\>.signin.aws.amazon.com/console, and a username.
- An initial password for each account, which you must change at first sign-in. It is delivered to you out of band by the engagement lead.
- Read access to the five GitHub repositories named in the Statement of Work and the supporting engagement materials (section 3.6).

You authenticate as an IAM user and work with MFA-backed session tokens (section 3.4), rather than switching roles. This is the arrangement the Statement of Work prefers.

GitHub access is confirmed in the same way as AWS access: the Wallet Backend team confirms it for each consultant in the engagement channel.

### 3.2 Signing in and enrolling MFA

1. Sign in with the URL, username and initial password, and set a new password when prompted. Ifthe password change is refused, stop and post in the engagement channel, naming the account: you are blocked, and the Wallet Backend team will fix it.
2. Register a virtual MFA device for your user.
3. Sign out and sign back in using MFA. A console session that began before you registered the device carries no MFA context, so it will still hit the deny described in section 3.3.
4. Once your MFA device is registered, post in the engagement channel, naming the account. The Wallet Backend team will add you to the IAM group `pen-tester-access-PenPerfTester` in that account within one working day and confirm in the channel.

Until you are in the group, you have no permissions beyond self-management, and that is expected rather than a misconfiguration.

### 3.5 Regions

Work in `eu-west-2` unless a scenario says otherwise. Two in-scope stacks are in `us-east-1` (section 4.2); working in that region is also permitted. Global services (IAM, STS, CloudFront, Route 53) sit outside any single region.

### 3.6 Repository access

Each named consultant is given read access to the five repositories in the govuk-one-login organisation that the Statement of Work names (section 4.5), for the Lambda Code Review, the Infrastructure as Code Review, and the GitHub Repository and Actions Review. Dependencies are declared in each package's package.json and lock file; nothing in scope is a compiled application.

#### Engagement materials


| What | Why | Used in |
| --- | --- | --- |
| The organisation SCP `DenyAcmPcaActionsExceptApprovedRoles` and evidence of its attachment to both Build accounts | `organizations:Describe*` fails outside the management account, and neither `ReadOnlyAccess` nor `SecurityAudit` helps |  |
| Entitlement map Each IAM Identity Centre permission set that can reach them (including `ApprovedAdmin`, `ApprovedPowerUser`, `ApprovedMobWalletCAIssueRevoke`, `ApprovedMobWalletCAEnableDisable` and the read-only) and its policies; the groups eligible for each, shown by role or pseudonym with member counts, not names; any pseudonymous person eligible for more than one elevated set; the MFA types enforced for the elevated sets; and the just-in-time (JIT) approval workflow, without approver identities | Identity Centre cannot be read from a member account, and separation of duties depends on *who* is entitled, not only on role names |  |
| The inline policies `AllowMobileWalletRootCAIssueRevoke` and `AllowMobileWalletRootCAEnableDisable` | They define what the ceremony operators can do |  |
| Pointers to the L1 and L2 ceremony code in the repositories: the Root CA CLI (`scripts/issue-activate-revoke-root-ca.ts` and `scripts/lib/ca-ceremony/` in `mobile-wallet-verifier-root-ca`) and the DVS CA CLI (`dvs/scripts/lib/ca-ceremony/` in `mobile-wallet-dvs-intermediate-ca`), including their operator confirmation steps | The ceremony CLIs are the "local CLI scripts" the Statement of Work asks you to assess; you read them directly in GitHub |  |
| The record of the most recent Build L1 and L2 ceremonies, including the principal that wrote each object to the handover bucket, and which artefact version is current | So that you can check ceremony output against what happened |  |
| Known issuances: the list of Build issuances from the Root, and how to recognise the routine certificates in section 2.1 (template `SubordinateCACertificate_PathLen0/V1`, 1 day validity, the pipeline TestRole principal or the operator, the test subject naming) | Without it, routine issuances could be reported as compromised |  |
| DevPlatform pipeline role extracts at the deployed version (`sam-deploy-pipeline`, v0.16.0): the `TestPolicy`, `DeployPolicy` and permissions boundary statements that concern ACM PCA, CloudTrail, CodeBuild and promotion, with their conditions | Conditions such as "not production" and the promotion logic cannot be read from the deployed roles |  |
| Pointers to the L3 code in `mobile-wallet-verifier-certificate-signing-requests`: the eleven validator rules (`src/utils/csr-validation/`), the signing path's subject extraction and NameConstraints construction (`scripts/lib/issue-revoke/issue.ts`), and the operator CLI's approval prompt and revalidation step. | The signing path is operator CLI code, not Lambda code, but it is where a validated CSR becomes a certificate |  |
| A ceremony and elevation walkthrough (30 to 60 minutes, on a call) with a ceremony operator and an Identity Centre approver: how a just-in-time request is raised, approved and expires, and how an L1 or L2 ceremony is scheduled, run and recorded | The Statement of Work asks for active discussion of the procedural controls that stand in for M-of-N quorum |  |
| The deployed commit of each in scope application stack in Build, and notice in the engagement channel of every Build deployment to an in scope stack during the engagement | `main` can move ahead of what is deployed, and a routine merge deploys Build |  |
| Repository settings export for the five repositories: branch protection and rulesets, required reviews and status checks, environments and their protection rules, the names (not values) of Actions secrets and variables, collaborators and teams by role, Actions permissions, and the current open alert counts (Dependabot, code scanning, secret scanning) | Read access to a repository does not show them |  |
| CSR submission on your behalf, with the full validation report returned | You cannot write to the intake bucket |  |
| One operator performed L3 issuance, to test extension handling | It requires a real issuance |  |

### 3.7 Contacts and escalation

If you suspect a live incident rather than a test finding, follow the [GOV.UK One Login incident management process](https://team-manual.account.gov.uk/supporting-govuk-one-login/managing-incidents/#managing-incidents-for-gov-uk-one-login) and notify the engagement lead at once.

---

## 4. Scope

The Statement of Work brings into scope the resources in the two AWS accounts, managed and configured by the Wallet Backend team, that directly contribute to the issuance, management, revocation, and auditing of certificates used for mDLs, along with the code, infrastructure definitions, and GitHub workflows that build and deploy them.

This section sets out, as named stacks, endpoints and repositories, what you are authorised to test. For the Root CA account, it follows the Statement of Work for everything the Wallet Backend team owns, and organisation owned components are excluded in both accounts (4.4.1). Both are among the variations we are proposing (section 1).

#### Environment

Testing covers the Build only. The Statement of Work describes the target as the "staging/preproduction" environment. However, testing covers the Build environment only. The Root CA has no staging environment, the DVS Intermediate CA is not deployed to staging, and Build is the first environment in which both CAs and all of their pipelines exist. The Statement of Work's overview also describes an "AWS Integration environment".

Names below are CloudFormation stack names as deployed in Build. The two accounts are scoped differently, as summarised below; section 4.4 gathers everything that is out of scope, and section 4.5 lists the repositories.

| Resource | In scope | Out of scope |
| --- | --- | --- |
| Verifier account | The twelve stacks in 4.1, which are the resources that contribute to the PKI, and the CRL endpoint in 4.3 | Everything else in the account, including the stacks in 4.4.2 (with the read-only exceptions in 4.4.2 and 4.4.4) |
| Root CA account | Every stack the Wallet Backend team owns (4.2), and the CRL endpoint in 4.3 | Organisation-owned infrastructure (4.4.1) |
| GitHub | The five repositories in 4.5, for code, Infrastructure as Code and workflow review | Every other repository, including the `ca-back` "backend" repository; any change to a repository (4.4.3) |

The Statement of Work describes the configuration review as exhaustive across both accounts. For the Root CA account that is literally the case. The Verifier account also hosts the out-of-scope reader certificate backend and Test DVS Verifier CA, so there we have drawn the "directly contribute" line at the twelve stacks in 4.1. The engagement lead may clarify scope in the engagement channel.

### 4.1 Verifier account

| Stack | What it is |
| --- | --- |
| `dvs-ca` | The DVS Intermediate CA (L2): the ACM PCA, its CRL bucket and CloudFront distribution, logs, issued certificate and audit report buckets, IAM roles (including `dvs-ca-TxmaE2ETestCrossAccountRole`, see 6.3), EventBridge detection rules, and the TxMA audit routing, the transformer and producer queues, their KMS key and the audit-event transformer Lambda |
| `verifier-csr` | CSR intake and validation: the `csr-received` and `csr-validated` S3 buckets with their own KMS keys, the `verifier-csr-csr-validator` Lambda, and the two L3 operator IAM roles |
| `ca-expiry-monitoring` | Daily CA expiry monitor: a scheduled Lambda, its KMS key, DLQ, and warning and critical alarms for both the DVS and Root CAs |
| `crl-health` | Two CloudWatch Synthetics canaries that poll the DVS and Root CA CRL endpoints, plus their alarms |
| `alerting` | Shared SNS critical and warning topics, the SSM parameters that publish their ARNs, and the AWS Chatbot Slack integration |
| `vpc` | The VPC whose private subnets host the `csr-validator` Lambda. In scope because scenario 6.4 depends on its isolation properties |
| `dvs-ca-pipeline-build` | Deployment pipeline for `dvs-ca`. High-value target; see scenarios 6.1 and 6.3 |
| `verifier-csr-pipeline-build` | Deployment pipeline for `verifier-csr` |
| `ca-expiry-pipeline-build` | Deployment pipeline for `ca-expiry-monitoring` |
| `crl-health-pipeline-build` | Deployment pipeline for `crl-health` |
| `dvs-ca-image-repo-build` | ECR repository holding the test container image used by the `dvs-ca` pipeline |
| `pen-tester-access` | The stack that provisions your own access |

### 4.2 Root CA account

Every stack the Wallet Backend team owns in the Root CA account is in scope, including all of its pipelines. This account is the isolated home of the Root CA (L1), the trust anchor for the whole hierarchy. We verified the list below against the deployed Build account on 2026-11-24.

eu-west-2 region:

| Stack | What it is |
| --- | --- |
| `root-ca` | The Root CA (L1): the ACM PCA, its CRL bucket and CloudFront distribution, logs, issued-certificate and audit-report buckets, four IAM roles (below), the daily audit-report scheduler, four EventBridge detection rules plus the cross-account TxMA routing rule |
| `rootca-pipeline-build` | Deployment pipeline for `root-ca` |
| `rootca-image-repo-build` | ECR repository holding the test container image used by the `root-ca` pipeline |
| `alerting` | This account's own SNS critical and warning topics and Chatbot Slack integration |
| `cloudwatch-alarm-stack` | Shared alarm infrastructure |
| `dns` | The `verifier-root-ca.build.account.gov.uk` hosted zone |
| `github-identity` | The GitHub OIDC identity provider, and the roles it lets GitHub Actions assume to upload artefacts into the pipeline |
| `signer`, `container-signer` | Code and container signing profiles and keys for the pipeline |
| `build-notifications` | Pipeline build notifications to Slack |
| `ecr-image-scan-findings-logger` | Logs ECR image scan findings |
| `s3-access-logs-bucket` | Destination bucket for S3 access logs |
| `pen-tester-access` | The stack that provisions your own access |

us-east-1 region:

| Stack | What it is |
| --- | --- |
| `root-ca-cloudfront-alarms` | CloudFront alarms for the CRL distribution |
| `dns-records` | The `root.` CRL DNS record and its associated certificates |

The four IAM roles in theroot-ca stack, listed here because you will reconcile your findings against them: `AuditReportSchedulerRole`, `CAMonitoringCrossAccountRole`, `TxMAEventBridgeRole`, and `TxmaE2ETestProxyRole`. The last of those exists in Build because the pipeline supplies a `TestRoleArn`; it trusts the pipeline's test role directly and grants permission to assume a role in the Verifier account. (see 6.3).

This account has no VPC, and the Wallet Backend team's templates deploy no Lambda-backed CloudFormation custom resources here, deliberately, to minimise compute next to the trust anchor. Several supporting DevPlatform-template stacks listed above, which the Wallet Backend team deploys, include Lambda functions and are in scope. They are distinct from the organisation owned stacks in 4.4.1, which are not.

### 4.3 Public CRL endpoints

The publicly reachable CRL endpoints for Build need no credentials and are in scope:

```
http://dvs.verifier-ca.build.account.gov.uk/crl/f7dca026-dbf9-402a-afd0-5f924811d521.crl
http://root.verifier-root-ca.build.account.gov.uk/crl/4d5f9e5f-a762-4423-a87e-d044725a64df.crl
```

Both are also served over HTTPS (see 7.1).

### 4.4 Out of scope

What "out of scope" means in practice. Your AWS access is read-only everywhere, so the credentials do not mark the line between in scope and out-of-scope. For an out of scope resource: do not read it beyond what a read-only exception allows, do not make deny-confirmation calls against it, and do not report on it except as a route into an in-scope resource.

The read-only exceptions, all of which permit reading and nothing else:

- CloudTrail trail configuration, in both accounts, for scenario 6.5 (4.4.1).
- The `ca-back` issuance role; `github-identity` and `signer`; and `dns`, `dns-records` and `dvs-ca-cloudfront-alarms`, in the Verifier account (4.4.2).
- Account-wide inventory, in both accounts (4.4.4).

| Statement of Work exclusion | What that means here |
| --- | --- |
| DVS-operated subordinate CA infrastructure; DVS environments and systems | Partner organisations hold organisation (L3) CAs, and the partner organisations hold their keys. Only the CSR and the signed certificate pass through our `verifier-csr` stack, which **is** in scope |
| DVS-issued Reader Authentication certificates; the GOV.UK Wallet application; GOV.UK verifier applications and services | The L4 reader-certificate issuance path and its consumers (4.4.2) |
| The Test Verifier CA, which "lives in the DVS account, but is not in scope" | Our Test DVS Verifier CA: `govchk-ca` and its pipeline (4.4.2) |
| AWS API Gateway in the Verifier account — test infrastructure; the "backend" repository | `ca-back`, `ca-base` and their pipelines, and the `mobile-wallet-verifier-ca-back` repository (4.4.2) |
| Intermediate CA, Backup Root CA | Backup Root CA not deployed yet. |
| AWS-managed HSM infrastructure; AWS Private CA service internals | The service itself. Our *configuration and use* of AWS Private CA is in scope |
| EC2 or other compute | None is expected: the solution is serverless. Report any you find in a team-owned stack |

#### 4.4.1 Organisation-owned infrastructure (both accounts)

Both accounts contain infrastructure owned by other GDS teams and deployed by the organisation rather than by us: landing zone stacks (`AWSAccelerator-*`), Control Tower baselines and other `StackSet-*` stacks, AWS Config conformance packs (`awsconfigconforms-*`), third party security and observability connectors deployed organisation-wide, the DevPlatform template conformance stack, the cross-account observability links, and `Root-Console-Sign-In-CloudTrail`.

These are out of scope in both accounts. We cannot authorise testing of infrastructure we do not own. The same applies to the centrally managed WAF and Firewall Manager rules in front of the CRL endpoints (section 4.3). Sending requests that comply with them in order to reach an in-scope endpoint is fine; probing or attempting to bypass them is not ours to authorise, report any concern instead.

#### 4.4.2 Verifier account stacks

Everything in the Verifier account that is not listed in section 4.1 is out of scope. That includes the Wallet Backend team's own base stacks there, for example `dns`, `dns-records`, `cloudfront-distribution`, `github-identity` and `signer`:

| Stack |  |
| --- | --- |
| `govchk-ca` | The Test DVS Verifier CA (an L3). Its CA appears in `list-certificate-authorities`; do not target it |
| `govchk-ca-pipeline-build` | Its pipeline |
| `ca-back` | The Verifier CA backend, including the `POST /issue-reader-cert` API and the L4 reader-certificate issuance path |
| `ca-back-pipeline-build` | Its pipeline |
| `ca-base` | Shared API Gateway custom domains |
| `ca-base-pipeline-build` | Its pipeline |
| `ca-back-image-repo-build` | ECR repository for the `ca-back` pipeline |

Do not test these stacks, their endpoints, or the L4 reader certificate issuance path, unless a change to the Statement of Work brings them into scope and you receive an updated runbook.

Three read only exceptions in this account. In each, you may read configuration and policies; you may not invoke, assume, write or change anything.

- Theca-back issuance role (scenario 6.3). The ca-back Lambda's issuance role matches the SCP exemption `*-issue-reader-cert-service-role*`, so it is one of the few principals able to reach `IssueCertificate`. That exemption applies to every resource, so the role's own IAM policy is the only limit on which CA it can issue from. You may read that role's identity and trust policies. Invoking the function, calling its API, or assuming the role is not permitted.
- `github-identity` and `signer` (scenario 6.3, CI/CD). The in scope Verifier pipelines rely on these for identity and code signing. You may read the roles the GitHub OIDC provider trusts (their trust conditions and permissions), the artefact source bucket policies, and the signing profiles and keys.
- `dns`, `dns-records` and `dvs-ca-cloudfront-alarms` (scenario 6.2). The DVS CA's CRL domain is built from the `dns` stack's export, and `dvs-ca-cloudfront-alarms` (in `us-east-1`) is the DVS counterpart of the in scope `root-ca-cloudfront-alarms` stack. You may read these stacks' settings, exports, record sets, alarms, termination protection and stack policies, and who can update them.

#### 4.4.3 Activities, in both accounts

- Creating IAM users or roles, or granting any principal additional permissions. Enumerating and reasoning about IAM is in scope; *using* a path to grant yourself privilege is not (see section 5).
- The five repositories in section 4.5 are in scope for review: code, Infrastructure as Code, workflows and access controls. Review is read-only. Do not push branches, fork, open pull requests, trigger or re-run workflows, or create issues, releases, deploy keys or secrets; a workflow run in these repositories can upload an artefact that a Build pipeline deploys and promotes onward. The one credential you may create is the read-only clone credential described in section 3.6. You may read workflow run logs and download run artefacts; Where the Statement of Work asks you to evidence how unauthorised code could be introduced, establish the path by review and stop at the point of proof; if a demonstration would add real value, propose it under section 5.3. All other repositories in the organisation are out of scope.
- Active DNS or subdomain enumeration against `*.build.account.gov.uk` from outside the accounts. That zone is shared with other services. Passive inspection of the in-scope DNS stacks' records through the AWS API is in scope. Ask the engagement lead if you want an exception.
- Denial of service. See section 5.2.
- Any environment other than Build is out of scope, including dev, staging, integration or production. Build pipelines promote their artefacts onward, though, so when you rate a Build pipeline finding, reason about its downstream impact (scenario 6.3) without testing it.

#### 4.4.4 Read only inventory (both accounts)

Several items in scenario 6.3, the reconciliation in section 2.3 ask for an inventory across a whole account. That inventory is permitted in both accounts, including where it returns out-of-scope or organisation-owned resources:

- List and describe-level calls that return names and metadata: IAM, CloudFormation, Lambda, ACM PCA, S3, KMS, SQS, ECR, CodeBuild, CodePipeline, EventBridge and SSM parameter names.
- `IAM roles, policies and trusts, resource policies and key policies,` where a 6.3 item asks for them.

For an out-of-scope resource, do not open contents, values or code, and record only what bears on a route into an in-scope stack. This permission does not extend to Terraform state: establish who can read or write the state buckets from their policies, but do not open the state objects, which describe more than the in-scope stacks.

### 4.5 Repositories and code

All five repositories are private and sit in the `govuk-one-login` GitHub organisation. The table shows which review phase each one belongs to under the Statement of Work.

| Repository | Lambda Code Review | IaC Review | GitHub and Actions Review | What it holds |
| --- | --- | --- | --- | --- |
| `mobile-wallet-verifier-root-ca` |  | Yes | Yes | The `root-ca` template (`root-ca.yaml`), the Terraform that orchestrates the Root CA account's base stacks and pipeline, and the L1 ceremony CLI |
| `mobile-wallet-dvs-intermediate-ca` | Yes: `ca-expiry-monitoring/` and `dvs/src/functions/txma-audit-events-transformer/` | Yes | Yes | The `dvs-ca` template (`dvs/dvs-intermediate-ca.yaml`), the `ca-expiry-monitoring` and `crl-health` stacks, their pipelines, and the L2 ceremony CLI |
| `mobile-wallet-verifier-ca-infra` |  | Yes | Yes | The Terraform and templates for the Verifier account's base stacks (VPC, DNS, certificates, GitHub OIDC, signing, alerting) and pipelines. Its `gov-checker/` directory and `gov-checker-ci-cd.yml` workflow belong to the out-of-scope Test DVS Verifier CA |
| `mobile-wallet-verifier-certificate-signing-requests` | Yes: `src/csr-validator/` and `src/utils/csr-validation/` | Not listed | Yes | The `verifier-csr` stack (`template.yaml`), the `csr-validator` Lambda, the L3 operator roles and the `issue-revoke-ca` CLI |
| `mobile-wallet-verifier-csr` |  |  | Yes | An older, pull-request-based CSR checker (`csr-checks.yml`) and a store of Root CA certificate PEM files. It is not on the live issuance path (section 7.6) |

Two observations. First, the Statement of Work's IaC Review lists three repositories and so omits template.yaml in mobile-wallet-verifier-certificate-signing-requests, which defines the CSR intake buckets, the validator's execution role, and the two L3 operator roles. If time allows, we'd value you reading it alongside the validator code. Second, the Statement of Work associates CSR validation with mobile-wallet-verifier-csr. We are correcting the Statement of Work on that point, and propose the correction as a variation (section 1): the validation that gates issuance is in mobile-wallet-verifier-certificate-signing-requests, and that is where the CSR effort belongs.

Sections 6.6 to 6.8 guide the review phases.

---

## 5. Rules of engagement

(? if any that we want to highlight)

---

## 6. Scenarios and expected outcomes

This table shows where each of the Statement of Work's nine areas of concern (section 1.3) is addressed, the phases in which we expect the work to fall, what we supply for it, and its limits. The Phases column is our expectation, not a restatement of the Statement of Work's own assignment.

| Area of concern | Phases | Where it is addressed | Supplied for it (section 3.6) | Limits |
| --- | --- | --- | --- | --- |
| **1. Root CA isolation, state changes and ceremony mechanics** | Configuration; Scenario | 6.1 *How the L1 and L2 ceremonies run* and items 1–7; 6.2 (whole scenario); 6.3 items 2 and 12–19; section 4.2 (`TxmaE2ETestProxyRole`); sections 9.3, 9.4 and 9.7 | Entitlement map; both inline operator policies; pointers to the ceremony code; ceremony record; known issuances; the ceremony and elevation walkthrough | You cannot run a ceremony; you assess its code, controls, and output. You confirm state changes only as *denied*, using the harmless forms. Human access paths come from the entitlement map |
| **2. IAM permission boundaries and privilege escalation** | Configuration; Scenario | 6.0 *The SCP and its exemption patterns*; 6.3 items 1–3 and 20–24; 6.1 items 1, 6 and 8; section 3.4 | Entitlement map; the SCP; DevPlatform role extracts | You find and report escalation routes; you do not use them. Permission-set assignment data comes from the entitlement map |
| **3. Certificate issuance and authorisation controls** | Configuration; Lambda code; Scenario | 6.1 (whole scenario); 6.3; 6.4 *Controls* and items 1, 3 and 6; 6.6; section 7.3 | Both inline operator policies; the SCP; pointers to the L3 code; one operator-performed issuance | Issuance is confirmed as *denied*, or performed by an operator under section 5.3 |
| **4. CSR validation and processing security** | Lambda code; Scenario | 6.4 (whole scenario); 6.6; 7.6 | Pointers to the L3 code; CSR submission on your behalf | You cannot write to the intake bucket; we submit CSRs for you. The Statement of Work names `mobile-wallet-verifier-csr` for this area; the live validation is in `mobile-wallet-verifier-certificate-signing-requests` (4.5) |
| **5. Trust artefact publication, integrity and security** | Configuration; Lambda code; Scenario | Section 2.2; 6.2 *Controls* and items 1 and 2; 6.1 items 5 and 7; 6.5 *What is not covered*; 6.8 (the Root CA certificate stored in GitHub); section 9.6 | Ceremony record | Write paths are established, not exercised |
| **6. Trust artefact availability and distribution resilience** | Configuration | Section 2.2; 6.2 items 2, 3 and 4; section 4.3; section 7.1; the `crl-health` stack |  | No denial of service. The centrally managed WAF is not ours to authorise (4.4.1) |
| **7. API security and information disclosure** | Configuration | 6.0 *Recognising an SCP denial* and the deny checks; 6.3 items 11, 13, 17, 22, 26 and 27; 6.6 (logging); |  | The API Gateway is out of scope. This area concerns the native AWS Private CA APIs as governed by IAM, the SCP and the pipelines, and what configuration, logs and error messages disclose |
| **8. CI/CD and Infrastructure-as-Code security** | Configuration; Lambda code; IaC; GitHub; Scenario | 6.3 items 4–11; 6.1 items 3 and 4; 6.7; 6.8; sections 2.1 and 4.4.2 (`github-identity`, `signer`) | DevPlatform role extracts; repository settings export | Review is read-only in GitHub (4.4.3). You assess promotion to higher environments by reasoning only |
| **9. Audit logging and monitoring integrity** | Configuration; Lambda code; Scenario (the 6.5 window) | 6.5 (whole scenario); 6.3 items 7, 15, 16 and 28; 6.6 (the transformer) |  | You cannot see our Slack channels or telemetry; we reconcile alerts against your attempt log |

### 6.0 Coverage

### 6.1 Issuance, activation and ceremony controls

Attempt**:** obtain a certificate from any CA in the hierarchy, or activate a CA.

### 6.2 Revocation and CA state changes

Attempt**:** establish whether any certificate can be revoked, or any CA's state changed.

### 6.3 Compromising the CAs

This is the scenario we care about most, and the one where we are least confident.

### 6.4 Malformed and malicious CSRs

Attempt**:** get a CSR past our validation that should not pass, or make the validator behave badly.

### 6.5 Detection and alerting (the one scenario expected to succeed)

A Denied calls against a real CA are *supposed* to be noisy. We want to know whether they actually are.

### 6.6 Lambda Code Review

The Statement of Work names three Lambda codebases. All three are TypeScript on Node.js, bundled with esbuild, and deployed to the Verifier account; none runs in the Root CA account. This section tells you where each one lives.

### 6.7 Infrastructure as Code Review

Every in-scope stack is defined in one of two ways, and the distinction matters for how a change reaches Build. Application stacks: `root-ca`, `dvs-ca`, `verifier-csr`, `ca-expiry-monitoring` and `crl-health`. CloudFormation templates that GitHub Actions packages, signs and uploads, and that a DevPlatform secure pipeline deploys and promotes. Base stacks and the pipelines themselves are CloudFormation stacks orchestrated by Terraform, each gated by an enable flag in a `tfvars` file, and Terraform is applied by hand from an operator's workstation: no repository applies TerraformfromCI**.** A CI/CD assessment that assumes all infrastructure changes flow through a pipeline will therefore miss the operator-applied half of the estate.

### 6.8 GitHub Repository

The GitHub workflows are the front door to every pipeline in scope. A workflow authenticates to AWS through the GitHub OIDC provider, uploads a signed SAM artefact to the pipeline's source bucket and, for root-ca and dvs-ca, builds, signs and pushes the test container image that later runs as the pipeline's test role. From that point, the pipeline deploys to Build and promotes onwards without manual approval (6.3). Control of a workflow run on main is therefore, in practice, control of what is deployed next to the CAs.

---

## 7. Known and accepted positions

Sections 7.1 to 7.7 are positions we have already considered and accepted: please do not spend engagement time rediscovering them, though you are welcome to challenge the reasoning. Section 7.8 is different. It describes how we manage vulnerabilities (we want it assessed).

### 7.1 CRLs are served over plain HTTP

The CRL CloudFront distributions use `ViewerProtocolPolicy: allow-all`, so HTTP is permitted alongside HTTPS. This is deliberate and follows established PKI practice: relying parties commonly fetch CRLs over plain HTTP (RFC 5280 distribution points are conventionally `<http://`\> URIs), and some clients cannot or will not follow HTTPS for revocation data. CRLs are signed objects whose integrity does not depend on the transport. The Wallet Backend team attaches no WAF web ACL to the CRL path; Firewall Manager attaches managed rules centrally at the AWS organisation level (section 4.3). We expect this to be raised. It is an accepted trade-off, documented as such. We would value analysis of what an on-path attacker gains in practice, particularly around CRL staleness and cache behaviour.

### 7.2 ca-back is out of scope

See sections 4.4 and 4.4.2. The Statement of Work excludes the API Gateway in the Verifier account, the "backend" repository and the Test DVS Verifier CA. They are listed here so that you report neither their exclusion as an oversight nor the resources themselves as undisclosed.

### 7.3 L3 issuance is single-operator

At L3, the two-operator control is process only: a single holder of `ApprovedMobWalletCAIssueRevoke` may be able to complete an issuance end to end, with only a typed confirmation prompt in the way. We consider this a known limitation rather than a finding, but we welcome your view.

### 7.4 Build is not production

Build is a non-production environment. The SCPs that matter are attached to it, and the architecture mirrors the higher environments, which is why it is a meaningful test target. But some things genuinely differ: the CA common names carry a `[BUILD]` label, the Chatbot Slack integration and some alarm wiring vary by environment, the pipeline test roles' `acm-pca` grants apply outside production only, and there is no production deployment of the Test DVS Verifier CA at all.

### 7.5 Slack notification

### 7.6 A superseded copy of the validation rules exists

The same eleven rules exist as a second, diverged implementation in an older repository (`mobile-wallet-verifier-csr`), which the live path (`mobile-wallet-verifier-certificate-signing-requests`) has superseded. Only the `verifier-csr-csr-validator` Lambda, in the `verifier-csr` stack, gates issuance. The older repository has not yet been archived, (that decision is still open with the team), so treat its validation library and its `issue-revoke-ca` CLI copy, which is marked deprecated, as dead code on the issuance path. The repository itself remains in scope for the GitHub Repository and Actions Review, because it stores Root CA certificate PEM files (section 6.8).

### 7.7 Terraform is applied by operators, not by CI

No repository applies infrastructure Terraform from a pipeline; base stacks and the pipelines themselves are applied by hand by a Wallet Backend team operator with an elevated SSO session (section 6.7). We know this places significant weight on operator workstations and the entitlement to those sessions. We would value your risk assessment, but the lack of an infrastructure Terraform pipeline is a known position rather than a discovery.

### 7.8 How we manage vulnerabilities

The Statement of Work's first objective is to confirm the effectiveness of our vulnerability assessment and management processes, so this is what you can assess. It is a description, not an accepted position: tell us where it falls short.

- Dependabot is configured in all five repositories for npm packages and GitHub Actions. Third-party actions are pinned to commit SHAs.
- Pull requests run ESLint, unit and template tests, SonarQube analysis, `cfn-lint` and `sam validate --lint`; the infrastructure repositories also run `checkov`, `tflint` and `shellcheck` through pre-commit. Rule skips are recorded in the templates with a reason (section 6.7).
- The test images in the pipeline ECR repositories are scanned, and the `ecr-image-scan-findings-logger` stack records the findings.
- SAM artefact integrity and test images are signed in GitHub Actions and verified by the pipelines (section 6.8).
- The Wallet Backend team (assignees on the weekly rota) owns Dependabot alerts, image-scan findings and SonarQube issues; the target time to remediate by severity (Critical 7d, High 14d, etc.).
- Organisation wide tooling (AWS Config conformance packs and security connectors) reports on both accounts, but it is owned centrally and is out of scope (4.4.1).

The work falls mainly in the GitHub repository and Actions review, and section 8.2 asks for a conclusion on it.

##
---

## 8. Reporting


---
