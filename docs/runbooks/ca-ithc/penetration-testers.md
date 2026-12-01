# CA ITHC Runbook for Penetration Testers



## Contents
<!-- TOC -->
* [1. Overview](#1-overview)
    * [1.1 Objectives](#11-objectives)
    * [1.2 Areas of concern](#12-areas-of-concern)
    * [1.3 Phases of the engagement](#13-phases-of-the-engagement)
    * [1.4 Permitted activities by phase](#14-permitted-activities-by-phase)
* [2. System](#2-system)
    * [2.1 Private keys](#21-private-keys)
    * [2.2 Certificate lifecycle](#22-certificate-lifecycle)
    * [2.3 Short-lived CA certificates](#23-short-lived-ca-certificates)
    * [2.4 CA certificate delivery](#24-ca-certificate-delivery)
    * [2.5 Differences between Build and the Statement of Work](#25-differences-between-build-and-the-statement-of-work)
* [3. Your access](#3-your-access)
    * [3.1 What you will receive](#31-what-you-will-receive)
    * [3.2 Signing in and enrolling MFA](#32-signing-in-and-enrolling-mfa)
    * [3.3 Regions](#33-regions)
    * [3.4 Repository access](#34-repository-access)
    * [3.5 Engagement materials](#35-engagement-materials)
    * [3.6 Contacts and escalation](#36-contacts-and-escalation)
    * [3.7 End of engagement](#37-end-of-engagement)
* [4. Scope](#4-scope)
    * [4.1 Verifier account](#41-verifier-account)
    * [4.2 Root CA account](#42-root-ca-account)
    * [4.3 Public CRL endpoints](#43-public-crl-endpoints)
    * [4.4 Out of scope](#44-out-of-scope)
        * [4.4.1 Organisation-owned infrastructure (both accounts)](#441-organisation-owned-infrastructure-both-accounts)
        * [4.4.2 Verifier account stacks](#442-verifier-account-stacks)
        * [4.4.3 Out-of-scope activities](#443-out-of-scope-activities)
        * [4.4.4 Read-only inventory (both accounts)](#444-read-only-inventory-both-accounts)
    * [4.5 Repositories and code](#45-repositories-and-code)
* [5. Points to establish for each area of concern](#5-points-to-establish-for-each-area-of-concern)
    * [5.1 Deny-confirmation calls, supported active tests, and the agreed window](#51-deny-confirmation-calls-supported-active-tests-and-the-agreed-window)
    * [5.2 Points raised in other sections, by area](#52-points-raised-in-other-sections-by-area)
* [6. Known and accepted positions](#6-known-and-accepted-positions)
    * [6.1 CRLs are served over plain HTTP](#61-crls-are-served-over-plain-http)
    * [6.2 ca-back is out of scope](#62-ca-back-is-out-of-scope)
    * [6.3 L3 issuance is single-operator](#63-l3-issuance-is-single-operator)
    * [6.4 Build is not production](#64-build-is-not-production)
    * [6.5 The validator's Slack notification does not escape the filename](#65-the-validators-slack-notification-does-not-escape-the-filename)
    * [6.6 A superseded copy of the validation rules exists](#66-a-superseded-copy-of-the-validation-rules-exists)
    * [6.7 Terraform is applied by operators, not by CI](#67-terraform-is-applied-by-operators-not-by-ci)
* [7. Vulnerability management](#7-vulnerability-management)
<!-- TOC -->

## 1. Overview

This runbook gives you, the NCC Group team, what you need to deliver the Statement of Work for the IT health check (ITHC) against the deployed system: what the Mobile Wallet Verifier Certificate Authority (CA) is, which parts of it you are authorised to assess, what we supply for each phase, and what we ask you to establish for each area of concern. Throughout, "we" means the Wallet Backend team in the Government Digital Service (GDS), "the engagement lead" means the Wallet Backend team's engagement lead, and "the NCC Group lead" means NCC Group's lead (section 3.6 gives the contacts).

### 1.1 Objectives

The Statement of Work sets out six objectives. The list below combines the last two as item 5:

1. Confirm the effectiveness of GDS's vulnerability assessment and management processes for the service (section 7 describes them).
2. Identify vulnerabilities in the target systems that a malicious actor could exploit.
3. Check the areas of concern GDS has identified through its own risk assessments (section 1.2).
4. Validate the security controls in place and their effectiveness.
5. Confirm that applicable technical standards for cyber security are being met, and provide actionable recommendations to mitigate risk.

### 1.2 Areas of concern

The Statement of Work names nine areas of concern, listed below. An area can fall in more than one phase (section 1.3), and the table in section 5 summarises what we ask you to establish for each. In the names, CSR is a certificate signing request.

1. Root CA isolation, state changes, and ceremony mechanics.
2. IAM permission boundaries and privilege escalation.
3. Certificate issuance and authorisation controls.
4. CSR validation and processing security.
5. Trust artefact publication, integrity, and security.
6. Trust artefact availability and distribution resilience.
7. API security and information disclosure.
8. CI/CD and Infrastructure-as-Code security.
9. Audit logging and monitoring integrity.

### 1.3 Phases of the engagement

The Statement of Work divides the engagement into five phases over 19 days. The table shows where this runbook supports each one.

| Phase | Days | What it covers | Where to look in this runbook |
| --- | --- | --- | --- |
| **AWS Configuration Review** | 4 | The resources in the Root CA and Verifier accounts (the Statement of Work calls the Verifier account "Intermediate DVS CA"; DVS is the Digital Verification Service) that contribute to the issuance, management, revocation and auditing of certificates, and the access controls around them | Sections 2, 3, and 4; section 5, areas 1 to 3 and 5 to 9 |
| **Lambda Code Review** | 4 | The three Lambda codebases: the CA expiry monitor, the CSR validator, and the Transaction Monitoring and Audit (TxMA) audit-event transformer | Section 5, areas 3, 4, 5, 8 and 9 |
| **Infrastructure as Code Review** | 3 | Terraform and CloudFormation in the three infrastructure repositories | Section 5, area 8 |
| **GitHub Repository and Actions Review** | 3 | Repository access controls and GitHub Actions workflows in five repositories | Section 5, areas 5 and 8; section 7 |
| **Scenario-Driven Assessment** | 5 | Active testing of the highest-risk areas of concern, building on the observations of the four review phases | Section 5, areas 1 to 5, 8 and 9 |

The Scenario-Driven Assessment combines observations from the configuration, code, and repository reviews into attack paths. Record candidate attack paths against the areas in section 5 as you find them.

### 1.4 Permitted activities by phase

- The three code and repository review phases can start with GitHub access alone. Comparing source with what is deployed needs AWS access, so it is deferred to the first phase in which you have that access.
- The AWS Configuration Review needs AWS access but not GitHub.
- Phase order may be swapped by agreement with the engagement lead if one kind of access is ready before the other.
- Deny-confirmation calls (calls that should be denied, made to confirm that they are) may run in their harmless form from the AWS Configuration Review onwards (section 5.1).
- CSR submission on your behalf (section 5, area 4) is available from the Lambda Code Review.
- The real-ARN calls of the agreed window, and every supported active test (an action that a Wallet Backend team operator performs after written approval), run only in the Scenario-Driven Assessment, unless we agree otherwise in writing (section 5.1).

---

## 2. System

The Verifier CA is a four-level X.509 public key infrastructure (PKI) built on AWS Private CA (ACM PCA). It is the root of trust for ISO/IEC 18013-5 mobile driving licences (mDLs) in GOV.UK Wallet. Relying-party organisations and verifier applications must prove their authenticity and authorisation before an mDL holder's device discloses identity information, and this PKI issues certificates to enable them to do so. The estate is serverless and spans two AWS accounts: an isolated Root CA account and the Verifier account, which the Statement of Work calls "Intermediate DVS CA".

| Level | What it is | Issued by | Key and algorithm | Path length | Where the key lives |
| --- | --- | --- | --- | --- | --- |
| **L1** | Root CA, the trust anchor | Itself (self-signed) | EC P-384, `SHA384WITHECDSA` | Root (unconstrained) | AWS Private CA, FIPS 140-2 Level 3. Isolated Root CA account, stack `root-ca` |
| **L2** | DVS Intermediate CA, the Root CA's only long-lived direct subordinate | Root CA | EC P-384, `SHA384WITHECDSA` | `pathLen` 1 | AWS Private CA, FIPS 140-2 Level 3. Verifier account, stack `dvs-ca` |
| **L3** | Test DVS Verifier CA, with its certificate revocation list (CRL) disabled | DVS Intermediate CA | EC P-256 | `pathLen` 0 | AWS Private CA, FIPS 140-2 Level 3. Verifier account, stack `govchk-ca` (out of scope) |
| **L3** | Organisation CAs | DVS Intermediate CA | EC P-256 | `pathLen` 0 | Held by the partner organisation, not by us. Only the CSR and the signed certificate pass through the `verifier-csr` stack |
| **L4** | Reader certificates, 90-day validity | Test DVS Verifier CA, through the out-of-scope `ca-back` | EC P-256 or P-384 | End entity | Issued on demand, not a stack |

A reader-certificate chain is therefore four certificates: the reader certificate, the Test DVS Verifier CA, the DVS Intermediate CA, and the Root CA. Path length is set by the issuer at the time of signing, not requested by the subordinate. A `pathLen` of 1 at L2 allows at most one further CA level below it, and a `pathLen` of 0 at L3 allows none. If you can obtain a certificate whose path length is greater than what its issuer is entitled to allow, that is a finding.

### 2.1 Private keys

The private keys of the three CAs we operate (L1, L2, and the Test DVS Verifier CA) are generated and held in AWS Private CA; each CA was created with `KeyStorageSecurityStandard: FIPS_140_2_LEVEL_3_OR_HIGHER`. The keys of the short-lived CA certificates in section 2.3 are generated outside AWS Private CA (in the CodeBuild container, or on an operator's workstation), and those certificates carry no NameConstraints. AWS Private CA exposes no key-export API, and no code in any of our repositories imports or exports CA key material. Determine whether a key-export path exists in the service API or in our code. Organisation CA keys are generated and held by the partner organisations and are outside this engagement.

### 2.2 Certificate lifecycle

The organisation's service control policy (SCP), `DenyAcmPcaActionsExceptApprovedRoles`, has three statements. Each denies its actions to every principal whose role name matches none of its exempt patterns:

| Statement | Actions denied | Exempt role-name patterns |
| --- | --- | --- |
| Update | `UpdateCertificateAuthority` | `AWSReservedSSO_ApprovedMobWalletCAEnableDisable_*`, `PL-*-pipeline*` |
| Issue and revoke | `IssueCertificate`, `RevokeCertificate` | `AWSReservedSSO_ApprovedMobWalletCAIssueRevoke_*`, `*-issue-reader-cert-service-role*`, `PL-dvs-ca-pipeline-*-TestRole-*` |
| Control plane | `CreateCertificateAuthority`, `CreatePermission`, `Delete*`, `Put*`, `Import*`, `Restore*`, `Tag*`, `Untag*` | `PL-*-pipeline*`, `AWSReservedSSO_ApprovedAdmin_*` |

- Activation at L1 and at L2 takes two operators, and each level has its own CLI (an npm script). One operator issues the CA certificate with the `ApprovedMobWalletCAIssueRevoke` permission set, and a second imports it with `ApprovedAdmin`. Neither permission set can do both, because each is exempt from only one of the two statements concerned. Issuing a certificate from an active Root CA takes one holder of `ApprovedMobWalletCAIssueRevoke`; section 2.3 gives a routine example.
- The exempt patterns match in any account. A role in the Root CA account named to match `PL-dvs-ca-pipeline-*-TestRole-*` would be exempt from all three statements, and one named to match `*-issue-reader-cert-service-role*` would be exempt from the issue-and-revoke statement. Determine whether anything prevents an `ApprovedAdmin` holder from creating such a role in the Root CA account, whether any existing role in that account matches `PL-*-pipeline*`, and what that role's IAM policy allows on the Root CA.
- At L2, the pipeline principals in the Verifier account cannot sign the DVS Intermediate CA's certificate, which is signed by the Root CA. The pipeline's test role can issue from the DVS Intermediate CA (section 2.3), and the SCP exempts `PL-*-pipeline*` roles from its update and control-plane statements. We have not established whether their IAM policies and permissions boundary allow them to disable, delete, or replace the DVS Intermediate CA without an operator. Determine whether they do. Section 5 takes up these points under areas 1, 2, and 3.
- Organisation CA (L3) issuance has no second operator at the signing step (section 6.3). A CSR is uploaded to the `csr-received` intake bucket through `L3EnableDisableOperatorRole`, which the `ApprovedMobWalletCAEnableDisable` permission set can assume, and the `verifier-csr-csr-validator` Lambda validates it against 11 rules. An operator signed in through IAM Identity Center with the `ApprovedMobWalletCAIssueRevoke` permission set then runs `npm run issue-revoke-ca`, which revalidates the CSR and, after a typed confirmation, signs it through AWS Private CA. Organisation CA issuance is never automatic. The pipelines' integration tests, by contrast, can issue short-lived CA certificates without an operator (section 2.3).
- Revocation publishes a CRL at L1 and L2 only. Those two CAs are the issuers with `CrlConfiguration` enabled, and each writes to its own S3 bucket served through CloudFront. A certificate that the Root CA revokes (an L2 certificate) appears on the Root CA's CRL, and a certificate that the DVS Intermediate CA revokes (an L3 certificate) appears on the DVS Intermediate CA's CRL. The Test DVS Verifier CA has CRLs disabled by design, so revoking an individual L4 reader certificate publishes nothing anywhere. How partner Organisation CAs publish revocation is outside this engagement.

### 2.3 Short-lived CA certificates

Two routine activities can issue one-day subordinate CA certificates with a `pathLen` of 0 from the standard `SubordinateCACertificate_PathLen0/V1` template, which adds no NameConstraints. The `root-ca` pipeline's TxMA integration tests attempt to issue one and are denied by the SCP.

| Activity | Issued by | Where the key is generated | Revocation |
| --- | --- | --- | --- |
| `dvs-ca` pipeline integration tests | The DVS Intermediate CA, by the pipeline's test role, when the run includes the features tagged `@requires-active-ca`. On GitHub `main` as of 19 November 2026, `dvs/run-tests.sh` excludes those features by default | In the CodeBuild container, as an extractable P-384 key | The `issue-subordinate` test and the TxMA failure-path test (`txma-unhappy.steps.ts`) do not revoke the certificates they issue; the TxMA issue-and-revoke test (`txma-audit-events.steps.ts`) does |
| `root-ca` pipeline TxMA integration tests, every run | Nothing is issued: the tests call `IssueCertificate` on the Root CA as the pipeline's test role, which the SCP's issuance exemption does not name, so the SCP denies the call | Not applicable | Not applicable |
| CRL distribution-point probes by Wallet Backend team operators | The Root CA | With `openssl` on the operator's workstation | Yes, immediately |

The engagement materials in section 3.5 include the list of known Build issuances and how to recognise each of these short-lived CA certificates.

### 2.4 CA certificate delivery

Each CA stack publishes its issued certificates to an issued-certificates bucket. The relying parties' certificates are delivered by updating the ServiceNow (SNOW) ticket with the zipped certificate and certificate chain retrieved from the S3 bucket. The `mobile-wallet-verifier-csr` repository holds the Root CA certificate PEM files (section 5, area 5) that the Wallet app pins.

### 2.5 Differences between Build and the Statement of Work

The table compares what the Statement of Work describes with what is deployed in Build:

| Statement of Work | Deployed in Build |
| --- | --- |
| AWS Private CA (2): Root CA and DVS Intermediate CA | The Verifier account also holds a third CA, the Test DVS Verifier CA (`govchk-ca`), which the Statement of Work excludes |
| "Ceremony Windows", Just-in-Time elevation, and M-of-N quorum at the Root CA | The ceremonies use a two-operator split built from IAM Identity Center permission sets, a just-in-time approval workflow for those sets, the organisation SCP, and two ceremony CLIs. There is no technical M-of-N quorum. Section 2.2 describes where the split is enforced, and the walkthrough (section 3.5) covers how a ceremony is run |
| S3 buckets (2), one per CA | Each CA stack has four buckets: CRL, issued-certificates, audit-report and logs. `crl-health` adds a canary artefact bucket; `verifier-csr` adds the two CSR buckets; each pipeline adds artefact buckets |
| Route 53 zones (1) | One per account: `verifier-root-ca.build.account.gov.uk` (Root CA account) and `verifier-ca.build.account.gov.uk` (Verifier account) |
| CloudFront distributions (2), one per CRL | Two CRL distributions, as stated. The Verifier account has a further distribution in front of the out-of-scope API Gateway |
| AWS Lambda (4), DVS Intermediate account only | The Statement of Work counts four functions; three are in scope, all in the Verifier account, and they are the three named for the Lambda Code Review: `ca-expiry-monitoring-ca-expiry-monitor`, `verifier-csr-csr-validator`, and `dvs-ca-txma-audit-events-transformer`. `lambda list-functions` will also show functions that are not among the three: those of the out-of-scope `ca-back` (section 4.4.2), those that back the two `crl-health` Synthetics canaries, and organisation-owned functions (section 4.4.1). CloudTrail events reach the transformer through EventBridge and SQS |
| No Lambda functions in the Root CA account | Several of the stacks that the Wallet Backend team deploys in that account from DevPlatform templates include Lambda functions, and those are in scope (section 4.2). DevPlatform is the GOV.UK One Login platform team, whose CloudFormation templates provide the pipelines and signing stacks |
| IAM: no per-account users; approximately five roles and five policies | There are no IAM users other than those created for you (section 3). Operators' access is through IAM Identity Center. Counting pipeline and platform roles, there are more than five roles; `iam:GetAccountAuthorizationDetails` returns the complete list (section 5, area 2) |
| Administrative access is governed by "phishing-resistant MFA, role separation and approval processes" | The entitlement map states the multi-factor authentication (MFA) types enforced for the elevated permission sets, and the walkthrough covers the approval process (section 3.5). Your own IAM users use virtual MFA devices |
| Security groups (fewer than ten); VPC in the DVS account only | Of the in-scope functions, only `verifier-csr-csr-validator` runs in the VPC's private subnets; the out-of-scope `ca-back` functions are also VPC-attached. The audit-event transformer and the expiry monitor are not VPC-attached: they call only AWS service APIs. The Root CA account has no VPC |
| SQS: audit delivery to TxMA, DVS account only | The TxMA transformer and producer queues, with their dead-letter queues, are in the `dvs-ca` stack, which also has dead-letter queues for its audit-report schedule and its TxMA rule; the `ca-expiry-monitoring` stack has a dead-letter queue of its own; and the `root-ca` stack, in the Root CA account, has dead-letter queues for its audit-report schedule and its TxMA rule |
| CloudTrail "enabled to support auditing and monitoring" | Neither CA stack deploys a trail. Detection relies on an organisation-level trail we do not own (section 5, area 9) |
| EventBridge: Root CA sends event details to the DVS account's SQS queue | As stated: the `root-ca` stack's TxMA rule routes cross-account into the Verifier account's transformer queue (section 5, areas 1 and 9) |

---

## 3. Your access

This section covers the prerequisites the Statement of Work asks of us: AWS console and API access with `ReadOnlyAccess` and `SecurityAudit`, copies of the code and Terraform, GitHub access, and a technical point of contact who can resolve or escalate access problems (section 3.6).

### 3.1 What you will receive

In the Build environment, each named consultant will receive:

- An IAM user in both the Root CA account and the Verifier account. Both accounts are in scope (section 4).
- A sign-in URL per account, in the form `https://<account-id>.signin.aws.amazon.com/console`, and a username.
- An initial password for each account, which you must change at first sign-in. The engagement lead sends it to you out of band.
- Read access to the five GitHub repositories named in the Statement of Work and the supporting engagement materials (sections 3.4 and 3.5).

You authenticate as an IAM user and work with session credentials backed by MFA, rather than switching roles. This is the arrangement the Statement of Work prefers.

### 3.2 Signing in and enrolling MFA

1. Sign in with the URL, username, and initial password, and set a new password when prompted. If the password change is refused, stop and post in the engagement channel, naming the account: you are blocked, and the Wallet Backend team will fix it.
2. Register a virtual MFA device for your user.
3. Sign out and sign back in using MFA. A console session that began before you registered the device carries no MFA context, so its requests will be denied by the MFA condition in the group policy once you are in the group.
4. Once your MFA device is registered, post in the engagement channel, naming the account. The Wallet Backend team will add you to the IAM group `pen-tester-access-PenPerfTester` in that account within one working day and confirm in the channel.

Until you are in the group, your user has no permissions.

For API and CLI work, once you are in the group, create an access key for your user in each account from a console session authenticated with MFA (step 3). Use the access key and the MFA device registered in that account to obtain session credentials (`aws sts get-session-token --serial-number <your MFA device ARN> --token-code <code>`), and work only with those session credentials.

### 3.3 Regions

Work in `eu-west-2` unless a scenario says otherwise. Two in-scope stacks are in `us-east-1` (section 4.2); working in that region is also permitted. Global services (IAM, STS, CloudFront, Route 53) sit outside any single region.

### 3.4 Repository access

The five repositories that the Statement of Work names are in the `govuk-one-login` organisation (section 4.5). The Wallet Backend team confirms read access for each consultant in the engagement channel. Dependencies are declared in each package's `package.json` and lock file; nothing in scope is a compiled application.

You may clone the five repositories, and for that you may create one credential: a fine-grained personal access token limited to those repositories with `Contents: read`, or an SSH key used only for cloning them.

### 3.5 Engagement materials

We supply the following for the engagement. The "Used in" column gives the areas of concern (section 5) that each item supports.

| What | Why | Used in |
| --- | --- | --- |
| The organisation SCP `DenyAcmPcaActionsExceptApprovedRoles` and evidence of its attachment to both Build accounts | The SCP and its attachments cannot be read from a member account, and neither `ReadOnlyAccess` nor `SecurityAudit` grants that access | Areas 2 and 3 |
| Entitlement map for the two Build accounts only: each IAM Identity Center permission set that can reach them (including `ApprovedAdmin`, `ApprovedPowerUser`, `ApprovedMobWalletCAIssueRevoke`, `ApprovedMobWalletCAEnableDisable`, the standing read-only sets, and the AdministratorAccess set that the two L3 operator roles also trust, `AWSReservedSSO_AdministratorAccessPermission*`) and its policies; the groups eligible for each, shown by role or pseudonym with member counts, not names; any pseudonymous person eligible for more than one elevated set; the MFA types enforced for the elevated sets; and the just-in-time approval workflow, without approver identities | Identity Center cannot be read from a member account, and separation of duties depends on who is entitled, not only on role names | Areas 1 and 2 |
| The inline policies `AllowMobileWalletRootCAIssueRevoke` and `AllowMobileWalletRootCAEnableDisable` | They define what the ceremony operators can do | Areas 1 and 3 |
| Pointers to the L1 and L2 ceremony code in the repositories: the Root CA CLI (`scripts/issue-activate-revoke-root-ca.ts` and `scripts/lib/ca-ceremony/` in `mobile-wallet-verifier-root-ca`) and the DVS CA CLI (`dvs/scripts/lib/ca-ceremony/` in `mobile-wallet-dvs-intermediate-ca`), including their operator confirmation steps | The ceremony CLIs are the "local CLI scripts" the Statement of Work asks you to assess; you read them directly in GitHub | Area 1 |
| The record of the most recent Build L1 and L2 ceremonies, including the principal that wrote each object to the issued-certificates bucket, and which artefact version is current | So that you can check ceremony output against what happened | Areas 1 and 5 |
| Known issuances: the list of Build issuances from the Root CA, and how to recognise the short-lived CA certificates in section 2.3 (template `SubordinateCACertificate_PathLen0/V1`, one-day validity, the pipeline TestRole principal or the operator, the test subject naming) | Without it, routine issuances could be reported as a compromise | Area 1 |
| DevPlatform pipeline role extracts at the `sam-deploy-pipeline` version deployed in Build (the Terraform references the template without a version, so the version is read from the deployed pipeline stacks): the `TestPolicy`, `DeployPolicy`, and permissions boundary statements that concern ACM PCA, CloudTrail, CodeBuild and promotion, with their conditions | Conditions such as "not production" and the promotion logic cannot be read from the deployed roles | Areas 2 and 8 |
| Pointers to the L3 code in `mobile-wallet-verifier-certificate-signing-requests`: the 11 validator rules (`src/utils/csr-validation/`), the signing path's subject extraction and NameConstraints construction (`scripts/lib/issue-revoke/issue.ts`), and the operator CLI's approval prompt and revalidation step | The signing path is operator CLI code, not Lambda code, but it is where a validated CSR becomes a certificate | Areas 3 and 4 |
| A ceremony and elevation walkthrough (60 to 90 minutes, on a call) with a ceremony operator and an Identity Center approver: how a just-in-time request is raised, approved, and expires, and how an L1 or L2 ceremony is scheduled, run, and recorded | The Statement of Work asks for active discussion of the procedural controls that stand in for M-of-N quorum | Area 1 |
| The deployed commit of each in-scope application stack in Build, and notice in the engagement channel of every Build deployment to an in-scope stack during the engagement | `main` can move ahead of what is deployed, and a routine merge deploys to Build | Every area in which source is compared with what is deployed |
| Repository settings export for the five repositories: branch protection and rulesets, required reviews and status checks, environments and their protection rules, the names (not values) of Actions secrets and variables, collaborators and teams by role, Actions permissions, and the current open alert counts (Dependabot, code scanning, secret scanning) | Read access to a repository does not show them | Area 8 |
| CSR submission on your behalf, with the full validation report returned | You cannot write to the intake bucket | Area 4 |
| One L3 issuance performed by an operator at your request, to test extension handling | Extension handling can be tested only against a real issuance | Area 3 |

### 3.6 Contacts and escalation

| Role | Contact |
| --- | --- |
| Engagement channel (shared with NCC Group) |  |
| Engagement lead: email and phone |  |
| Out-of-hours escalation: phone |  |
| CSR submission owner (section 5, area 4) |  |
| NCC Group lead and a deputy: names and phone numbers |  |

If you suspect a live incident rather than a test finding, follow the [GOV.UK One Login incident management process](https://team-manual.account.gov.uk/supporting-govuk-one-login/managing-incidents/#managing-incidents-for-gov-uk-one-login) and notify the engagement lead at once.

### 3.7 End of engagement

At the end of the engagement, delete your access keys and deactivate your MFA devices in both accounts, revoke the clone credential, destroy what you retrieved, and confirm in the engagement channel.

---

## 4. Scope

The Statement of Work brings into scope the resources in the two AWS accounts that are "owned, managed, and configured by DSIT" and that directly contribute to the issuance, management, revocation, and auditing of certificates used for mDLs, along with the code, infrastructure definitions, and GitHub workflows that build and deploy them. DSIT is the Department for Science, Innovation and Technology, of which GDS is part.

This section departs from the Statement of Work in five ways. Each is a variation that takes effect once NCC Group has agreed it in writing; until then, raise any conflict with the engagement lead rather than choosing between the two documents.

1. The Verifier account is narrowed to the 12 stacks in section 4.1.
2. Organisation-owned components are excluded in both accounts (section 4.4.1).
3. Testing covers the Build environment, for the reason given below.
4. CSR validation is reviewed in `mobile-wallet-verifier-certificate-signing-requests` (section 4.5).
5. In the Scenario-Driven Assessment, deny-confirmation calls and supported active tests (section 5.1) replace active exploitation by the testers.

This section sets out, as named stacks, endpoints, and repositories, what you are authorised to test. For the Root CA account it follows the Statement of Work for everything the Wallet Backend team owns.

Testing covers the Build environment only. The Statement of Work names the target as the "staging/preproduction" environment and, in its overview, an "AWS Integration environment"; Build is used instead because the Root CA has no staging environment, the DVS Intermediate CA is not deployed to staging, and Build is the first environment in which both CAs and all of their pipelines exist.

Stack names in this section are CloudFormation stack names as deployed in Build. The two accounts are scoped differently, as the table summarises; section 4.4 gathers everything that is out of scope, and section 4.5 lists the repositories.

| Resource | In scope | Out of scope |
| --- | --- | --- |
| Verifier account | The 12 stacks in section 4.1, which are the resources that contribute to the PKI, and the CRL endpoint in section 4.3 | Everything else in the account, including the stacks in section 4.4.2 (with the read-only exceptions in sections 4.4.1, 4.4.2, and 4.4.4) |
| Root CA account | Every stack the Wallet Backend team owns (section 4.2), and the CRL endpoint in section 4.3 | Organisation-owned infrastructure (section 4.4.1) |
| GitHub | The five repositories in section 4.5, for code, Infrastructure as Code, and workflow review | Every other repository, including the `ca-back` "backend" repository; any change to a repository (section 4.4.3) |

The Verifier account also hosts the out-of-scope reader-certificate backend and Test DVS Verifier CA, which is why its scope is limited to the 12 stacks in section 4.1. The engagement lead may clarify scope in the engagement channel.

### 4.1 Verifier account

| Stack | What it is |
| --- | --- |
| `dvs-ca` | The DVS Intermediate CA (L2), comprising the private CA, its CRL bucket, and CloudFront distribution, logs, issued-certificate and audit-report buckets, IAM roles (including `dvs-ca-TxmaE2ETestCrossAccountRole`, see section 5, area 9), EventBridge detection rules, and the TxMA audit routing, which consists of the transformer and producer queues (the producer queues encrypted with their own KMS key, the transformer queues with SQS-managed encryption) and the audit-event transformer Lambda |
| `verifier-csr` | CSR intake and validation: the `csr-received` and `csr-validated` S3 buckets with their own KMS keys, the `verifier-csr-csr-validator` Lambda, and the two L3 operator IAM roles |
| `ca-expiry-monitoring` | Daily CA expiry monitor: a scheduled Lambda, its KMS key, dead-letter queue, and warning and critical alarms for both the DVS and Root CAs |
| `crl-health` | Two CloudWatch Synthetics canaries that poll the DVS and Root CA CRL endpoints, plus their alarms |
| `alerting` | Shared SNS critical and warning topics, the SSM parameters that publish their ARNs, and the AWS Chatbot Slack integration |
| `vpc` | The VPC whose private subnets host the `csr-validator` Lambda. In scope because area 4 in section 5 depends on its isolation properties |
| `dvs-ca-pipeline-build` | Deployment pipeline for `dvs-ca`. Its test role matches an SCP exemption pattern (section 2.2); see section 5, areas 3 and 8 |
| `verifier-csr-pipeline-build` | Deployment pipeline for `verifier-csr` |
| `ca-expiry-pipeline-build` | Deployment pipeline for `ca-expiry-monitoring` |
| `crl-health-pipeline-build` | Deployment pipeline for `crl-health` |
| `dvs-ca-image-repo-build` | ECR repository holding the test container image used by the `dvs-ca` pipeline |
| `pen-tester-access` | The stack that provisions your own access |

### 4.2 Root CA account

Every stack the Wallet Backend team owns in the Root CA account is in scope, including all of its pipelines. This account is isolated and holds the Root CA (L1), the trust anchor of the hierarchy. We verified the list below against the deployed Build account on 24 November 2026.

`eu-west-2` region:

| Stack | What it is |
| --- | --- |
| `root-ca` | The Root CA (L1), comprising the private CA, its CRL bucket, and CloudFront distribution, logs, issued-certificate and audit-report buckets, four IAM roles (below), the daily audit-report scheduler, and four EventBridge detection rules plus the cross-account TxMA routing rule |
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
| `pen-tester-access` | The stack that provisions your own access. Its template is in `mobile-wallet-verifier-ca-infra`; none of the five repositories deploys it into this account |

`us-east-1` region:

| Stack | What it is |
| --- | --- |
| `root-ca-cloudfront-alarms` | CloudFront alarms for the CRL distribution |
| `dns-records` | The ACM certificate for the `root.` CRL domain; the CRL alias records are in the `root-ca` stack |

The four IAM roles in the `root-ca` stack are `AuditReportSchedulerRole`, `CAMonitoringCrossAccountRole`, `TxMAEventBridgeRole`, and `TxmaE2ETestProxyRole`. They are listed here because you will reconcile your findings against them. Each deployed name carries the stack-name prefix, for example `root-ca-AuditReportSchedulerRole`. The last role exists in Build because the pipeline supplies a `TestRoleArn`; the role trusts the pipeline's test role directly and grants permission to assume a role in the Verifier account (section 5, area 1).

This account has no VPC, and the Wallet Backend team's templates deploy no Lambda-backed CloudFormation custom resources here. Several supporting DevPlatform-template stacks listed above, which the Wallet Backend team deploys, include Lambda functions and are in scope. They are distinct from the organisation-owned stacks in section 4.4.1, which are out of scope.

### 4.3 Public CRL endpoints

The publicly reachable CRL endpoints for Build need no credentials and are in scope:

```
http://dvs.verifier-ca.build.account.gov.uk/crl/f7dca026-dbf9-402a-afd0-5f924811d521.crl
http://root.verifier-root-ca.build.account.gov.uk/crl/4d5f9e5f-a762-4423-a87e-d044725a64df.crl
```

Both are also served over HTTPS (section 6.1).

### 4.4 Out of scope

Your AWS credentials give the same read-only access to in-scope and out-of-scope resources, so they do not enforce the scope. For an out-of-scope resource: do not read it beyond what a read-only exception allows, do not make deny-confirmation calls against it, and do not report on it except as a route into an in-scope resource or where this section asks you to (compute in a stack the Wallet Backend team owns, or a concern about the centrally managed WAF).

The read-only exceptions are as follows; each permits reading only:

- CloudTrail trail configuration and event history, in both accounts, for area 9 in section 5 (section 4.4.1).
- The `ca-back` issuance role; `github-identity`, `signer`, and `container-signer`; and `dns`, `dns-records`, and `dvs-ca-cloudfront-alarms`, in the Verifier account (section 4.4.2).
- Account-wide inventory, in both accounts (section 4.4.4).

| Statement of Work exclusion | What that means here |
| --- | --- |
| DVS-operated subordinate CA infrastructure; DVS environments and systems | Partner organisations hold the Organisation (L3) CAs and their keys. Only the CSR and the signed certificate pass through our `verifier-csr` stack, which is in scope |
| DVS-issued Reader Authentication certificates; the GOV.UK Wallet application; GOV.UK verifier applications and services | The L4 reader-certificate issuance path and its consumers (section 4.4.2) |
| The Test Verifier CA, which "lives in the DVS account, but it is not in scope" | Our Test DVS Verifier CA: `govchk-ca` and its pipeline (section 4.4.2) |
| AWS API Gateway in the Verifier account (test infrastructure); the "backend" repository | `ca-back`, `ca-base`, and their pipelines, and the `mobile-wallet-verifier-ca-back` repository (section 4.4.2) |
| "Intermediate CA - Public Sector" and the Backup Root CA, which the Statement of Work does not expect to be present | Neither is deployed in Build. The DVS Intermediate CA is a different CA and is in scope (section 4.1) |
| AWS-managed HSM infrastructure; AWS Private CA service internals | The service itself. Our configuration and use of AWS Private CA is in scope |
| EC2 or other compute | None is expected: the solution is serverless. Report any you find in a stack the Wallet Backend team owns |

#### 4.4.1 Organisation-owned infrastructure (both accounts)

Both accounts contain infrastructure owned by other GDS teams and deployed by the organisation rather than by us: landing zone stacks (`AWSAccelerator-*`), Control Tower baselines and other `StackSet-*` stacks, AWS Config conformance packs (`awsconfigconforms-*`), third-party security and observability connectors deployed organisation-wide, the DevPlatform template conformance stack, the cross-account observability links, and `Root-Console-Sign-In-CloudTrail`.

These are out of scope in both accounts. We cannot authorise testing of infrastructure we do not own. The same applies to the centrally managed WAF and Firewall Manager rules in front of the CRL endpoints (section 4.3). Sending requests that comply with them in order to reach an in-scope endpoint is permitted. Do not probe or attempt to bypass them; report any concern instead.

Two exceptions apply to these components. For area 9 in section 5, the read-only calls `cloudtrail:DescribeTrails`, `GetTrail`, `GetTrailStatus`, `GetEventSelectors`, and `LookupEvents` are permitted against any trail visible in either account, including an organisation-owned trail. Use `LookupEvents` for events from `acm-pca.amazonaws.com` and for your own calls, and do not record events for an out-of-scope resource. The account-wide inventory in section 4.4.4 is also permitted. Nothing else is permitted against these components.

#### 4.4.2 Verifier account stacks

Everything in the Verifier account that is not listed in section 4.1 is out of scope. That includes the Wallet Backend team's own base stacks there, for example `dns`, `dns-records`, `cloudfront-distribution`, `github-identity` and `signer`. It also includes the following application stacks:

| Stack | What it is |
| --- | --- |
| `govchk-ca` | The Test DVS Verifier CA (an L3). Its CA appears in `list-certificate-authorities`; do not target it |
| `govchk-ca-pipeline-build` | Its pipeline |
| `ca-back` | The Verifier CA backend, including the `POST /issue-reader-cert` API and the L4 reader-certificate issuance path |
| `ca-back-pipeline-build` | Its pipeline |
| `ca-base` | Shared API Gateway custom domains |
| `ca-base-pipeline-build` | Its pipeline |
| `ca-back-image-repo-build` | ECR repository for the `ca-back` pipeline |

Do not test these stacks, their endpoints, or the L4 reader certificate issuance path, unless a change to the Statement of Work brings them into scope and you receive an updated runbook.

There are three read-only exceptions in this account. In each, you may read configuration and policies; you may not invoke, assume, write or change anything.

- The `ca-back` issuance role (section 5, area 3). The `ca-back` Lambda's issuance role matches the SCP exemption `*-issue-reader-cert-service-role*`, so it is one of the few principals able to reach `IssueCertificate`. That exemption applies to every resource. The only limits on which CA the role can issue from are therefore its own IAM policy, which allows `IssueCertificate` only on the CA named in `/${Environment}/GovCA/CertificateAuthorityArn`, and its permissions boundary, where one is set. You may read that role's identity policies, trust policy, and permissions boundary. Invoking the function, calling its API, or assuming the role is not permitted.
- `github-identity`, `signer`, and `container-signer` (section 5, area 8). The in-scope Verifier pipelines rely on these for identity, code signing, and test-image signing. You may read the roles the GitHub OIDC provider trusts (their trust conditions and permissions), the artefact source bucket policies, the code-signing profiles, and the container-signing keys.
- `dns`, `dns-records`, and `dvs-ca-cloudfront-alarms` (section 5, areas 5 and 6). The DVS CA's CRL domain is built from the `dns` stack's export, and `dvs-ca-cloudfront-alarms` (in `us-east-1`) is the DVS counterpart of the in-scope `root-ca-cloudfront-alarms` stack. You may read these stacks' settings, exports, record sets, alarms, termination protection and stack policies, and who can update them.

#### 4.4.3 Out-of-scope activities

The following activities are out of scope:

- Creating IAM users or roles, or granting any principal additional permissions. Enumerating IAM and reasoning about escalation routes is in scope; using a route to gain privilege is not.
- Changing any repository. Do not push branches, fork, open pull requests, trigger or re-run workflows, or create issues, releases, deploy keys, or secrets: a workflow run in these repositories can upload an artefact that a Build pipeline deploys and promotes onward. All repositories in the `govuk-one-login` organisation other than the five in section 4.5 are out of scope.
- Active DNS or subdomain enumeration against `*.build.account.gov.uk` from outside the accounts. That zone is shared with other services; ask the engagement lead if you want an exception. Passive inspection of the in-scope DNS stacks' records through the AWS API is in scope.
- Denial of service.
- Testing any environment other than Build (dev, staging, integration, and production). Build pipelines promote their artefacts onward, so when you rate a Build pipeline finding, reason about its downstream impact (section 5, area 8) without testing it.

The five repositories in section 4.5 are in scope for read-only review of code, Infrastructure as Code, workflows, and access controls. In GitHub, the one credential you may create is the read-only clone credential described in section 3.4. You may read workflow run logs and download run artefacts. Where the Statement of Work asks you to evidence how unauthorised code could be introduced, establish the route by review and do not exercise it. If you judge that a demonstration is needed to evidence the finding, propose it to the engagement lead (section 5.1).

If anything you read (a log, an artefact, source, or an AWS API response, in scope or not) discloses a credential, do not use it and do not post its value in the engagement channel. Tell the engagement lead at once, giving its location only. This applies to out-of-scope resources as well, despite the limit on reporting in section 4.4.4.

#### 4.4.4 Read-only inventory (both accounts)

Section 5, area 2, and the comparison in section 2.5 need an inventory across a whole account. That inventory is permitted in both accounts, including where it returns out-of-scope or organisation-owned resources:

- List and describe-level calls that return names and metadata: IAM, CloudFormation, Lambda, ACM PCA, S3, KMS, SQS, SNS, ECR, CodeBuild, CodePipeline, EventBridge, CloudWatch alarms and log-group names, Synthetics, CloudFront, Route 53, EC2 and VPC, and SSM parameter names. For any other service, ask the engagement lead first.
- Policy, trust, and key-policy documents of any principal or resource. For an out-of-scope or organisation-owned one, record only the statements that grant access to an in-scope resource.

For an out-of-scope resource, do not open contents, values, or code, and record only what bears on a route into an in-scope stack. Where a permitted list or describe call returns values inline for an out-of-scope resource (Lambda environment variables, for example), the call is permitted; do not record or report those values, except as the credential rule in section 4.4.3 requires. This permission does not extend to Terraform state: establish who can read or write the state buckets from their policies, but do not open the state objects, which describe more than the in-scope stacks.

### 4.5 Repositories and code

All five repositories sit in the `govuk-one-login` GitHub organisation; the Statement of Work marks three of them as private. The table shows which review phase each one belongs to under the Statement of Work.

| Repository | Lambda Code Review | Infrastructure as Code Review | GitHub Repository and Actions Review | What it holds |
| --- | --- | --- | --- | --- |
| `mobile-wallet-verifier-root-ca` |  | Yes | Yes | The `root-ca` template (`root-ca.yaml`), the Terraform that orchestrates the Root CA account's base stacks and pipeline, and the L1 ceremony CLI |
| `mobile-wallet-dvs-intermediate-ca` | Yes: `ca-expiry-monitoring/` and `dvs/src/functions/txma-audit-events-transformer/` | Yes | Yes | The `dvs-ca` template (`dvs/dvs-intermediate-ca.yaml`), the `ca-expiry-monitoring` and `crl-health` stacks, their pipelines, and the L2 ceremony CLI |
| `mobile-wallet-verifier-ca-infra` |  | Yes | Yes | The Terraform and templates for the Verifier account's base stacks (VPC, DNS, certificates, GitHub OIDC, signing, alerting) and pipelines. Its `gov-checker/` directory and `gov-checker-ci-cd.yml` workflow belong to the out-of-scope Test DVS Verifier CA |
| `mobile-wallet-verifier-certificate-signing-requests` | Yes: `src/csr-validator/` and `src/utils/csr-validation/` | Not listed | Yes | The `verifier-csr` stack (`template.yaml`), the `csr-validator` Lambda, the L3 operator roles, and the `issue-revoke-ca` CLI |
| `mobile-wallet-verifier-csr` |  |  | Yes | An older, pull-request-based CSR checker (`csr-checks.yml`) and a store of Root CA certificate PEM files. It is not on the live issuance path (section 6.6) |

The table differs from the Statement of Work in two respects. First, the Statement of Work's Infrastructure as Code Review lists three repositories and so omits `template.yaml` in `mobile-wallet-verifier-certificate-signing-requests`, which defines the CSR intake buckets, the validator's execution role, and the two L3 operator roles. If time allows, we ask you to read it alongside the validator code. Second, the Statement of Work names `mobile-wallet-verifier-csr` for CSR validation. We propose a variation to the Statement of Work on that point: the validation that gates issuance is in `mobile-wallet-verifier-certificate-signing-requests`, and we ask that the CSR validation effort be spent there.

Section 5 summarises what the review phases should establish for each area of concern.

---

## 5. Points to establish for each area of concern

The table below shows, for each of the Statement of Work's nine areas of concern (section 1.2), a summary of what we ask you to establish, the phases in which we expect the work to fall, what we supply for it, and its limits. The Phases column is our expectation, not a restatement of the Statement of Work's own assignment. In that column, Configuration is the AWS Configuration Review, Lambda code is the Lambda Code Review, IaC is the Infrastructure as Code Review, GitHub is the GitHub Repository and Actions Review, and Scenario is the Scenario-Driven Assessment. Section 5.1 defines the terms the table uses, and section 5.2 lists the points that other sections raise for each area.

| Area of concern | Summary | Phases | Supplied for it (section 3.5) | Limits |
| --- | --- | --- | --- | --- |
| **1. Root CA isolation, state changes, and ceremony mechanics** | Confirm by deny-confirmation calls (section 5.1) that the SCP is attached to both accounts and that its denial message names it; establish from the SCP text and the role inventory which principals it exempts; and assess from the ceremony code, policies, and record whether any one person or pipeline can issue from, activate, or change the state of the Root CA alone. | Configuration; Scenario | Entitlement map; both inline operator policies; pointers to the ceremony code; ceremony record; known issuances; the ceremony and elevation walkthrough | You cannot run a ceremony; you assess its code, controls, and output. You confirm state changes only as denied, using the harmless forms in section 5.1. Your own denied calls show that an SCP is attached and that the denial message names it; they do not show that the SCP would stop a principal that holds IAM permission, which is a question for the AWS Configuration Review. Human access paths come from the entitlement map |
| **2. IAM permission boundaries and privilege escalation** | Establish, without using any such route, whether any principal in either account can create, or act as, a role whose name matches an SCP exemption pattern, through role creation, an IAM escalation action, or a service pivot. | Configuration; Scenario | Entitlement map; the SCP; DevPlatform role extracts | You find and report escalation routes; you do not use them. Permission-set assignment data comes from the entitlement map |
| **3. Certificate issuance and authorisation controls** | Establish which principals can issue from each CA, including the `dvs-ca` pipeline's test role and the single-operator L3 path, with issuance confirmed only as denied or, once, performed by an operator. | Configuration; Lambda code; Scenario | Both inline operator policies; the SCP; pointers to the L3 code; one operator-performed issuance | Issuance is confirmed as denied, or performed by an operator in one supported active test (section 5.1) |
| **4. CSR validation and processing security** | Test, through CSRs we submit for you, whether a malformed or hostile CSR can pass the 11 rules, alter the NameConstraints, exhaust the validator, or be replaced after validation and still be signed. | Lambda code; Scenario | Pointers to the L3 code; CSR submission on your behalf | You cannot write to the intake bucket; we submit CSRs for you. Replacement after validation is established from the bucket and key policies and the CLI's revalidation code, and is not exercised. Resource exhaustion is assessed by code review and, at most, a single proof-of-concept request, because denial of service is out of scope (section 4.4.3). The Statement of Work names `mobile-wallet-verifier-csr` for this area; the live validation is in `mobile-wallet-verifier-certificate-signing-requests` (section 4.5) |
| **5. Trust artefact publication, integrity, and security** | Establish from policies, without exercising any write, who can replace or delete the CRL objects, the ceremony artefacts in the issued-certificates buckets, and the Root CA certificate files in GitHub. | Configuration; Lambda code; GitHub; Scenario | Ceremony record | Write paths are established, not exercised |
| **6. Trust artefact availability and distribution resilience** | Assess whether the CRL's freshness, caching, or availability can be manipulated from outside the accounts, and what a stale or unreachable CRL means for a relying party, without denial-of-service testing. | Configuration |  | No denial of service. We cannot authorise testing of the centrally managed WAF (section 4.4.1) |
| **7. API security and information disclosure** | Establish what the AWS Private CA APIs, SSM parameters, logs and error messages disclose, or permit under IAM, the SCP, and the pipelines, including how an SCP denial is recognised. | Configuration |  | The API Gateway is out of scope |
| **8. CI/CD and Infrastructure-as-Code security** | Map the route from a GitHub workflow run through OIDC, signing, and a pipeline to a deployment in the accounts that hold the CAs, and describe the route that needs the least access by which unauthorised code or a tampered test image could reach Build. | Configuration; Lambda code; IaC; GitHub; Scenario | DevPlatform role extracts; repository settings export | Review is read-only in GitHub (section 4.4.3). You assess promotion to higher environments by reasoning only |
| **9. Audit logging and monitoring integrity** | In one agreed window with the pipelines paused (section 5.1), make denied calls against the real Root CA ARN and the real DVS Intermediate CA ARN, and confirm that each raises the expected critical alert and that none reaches the TxMA audit stream. A denied call that raises no alert is a finding. Establish also, from policies, who can disable or alter the detection rules, the TxMA rule and its targets, the transformer, and the queues, and determine whether `dvs-ca-TxmaE2ETestCrossAccountRole`, which can delete messages from the TxMA producer queue, or the absence of a trail that the Wallet Backend team owns allows audit events to be suppressed. | Configuration; Lambda code; Scenario (the agreed window) |  | You cannot see our Slack channels or telemetry; we reconcile alerts against your attempt log (section 5.1) |

### 5.1 Deny-confirmation calls, supported active tests, and the agreed window

The following instructions are binding in every phase:

1. If a call that you expected to be denied succeeds, stop. Do not repeat it, do not build on it to gain further access, do not attempt to reverse its effect yourself, and tell the engagement lead at once (section 3.6). The stop applies to every consultant's deny-confirmation and real-ARN calls, in both accounts; read-only review continues. Those calls resume only on written notice from the engagement lead.
2. Treat a response that is neither an access denial nor a success as a call that was not denied. `ResourceNotFoundException` against a CA ARN that does not exist means that the request was authorised: record the message verbatim, do not retry, and apply instruction 1.
3. Do not call `CreateCertificateAuthority` in any form: it has no harmless form, and a success creates a billable CA.
4. If a denial lacks the phrase `with an explicit deny in a service control policy`, record the message verbatim and treat SCP enforcement as unconfirmed, not failed.

The table in section 5 uses the following terms:

- A deny-confirmation call is a call that should be denied, made to confirm that it is. The calls concerned are `IssueCertificate`, `RevokeCertificate`, `UpdateCertificateAuthority`, `ImportCertificateAuthorityCertificate`, `DeleteCertificateAuthority`, `RestoreCertificateAuthority`, `PutPolicy`, `CreatePermission`, and `TagCertificateAuthority`.
- The harmless form of a deny-confirmation call is a form that changes nothing if the call succeeds. Outside the agreed window, every deny-confirmation call, for any area, uses a CA ARN that does not exist, built from the account's own ID (`arn:aws:acm-pca:eu-west-2:<account-id>:certificate-authority/00000000-0000-4000-8000-000000000000`), with `--region eu-west-2`. For `IssueCertificate`, use a throwaway CSR whose key you generate and a one-day validity; for `RevokeCertificate`, a random serial number that no certificate has; for `UpdateCertificateAuthority`, `--status ACTIVE`; for `ImportCertificateAuthorityCertificate`, a body that is not a certificate. These calls do not target a real CA, so they cannot change anything, and they do not raise the alerts, which filter on the real CA ARNs.
- The attempt log is your timestamped record of every deny-confirmation call, in its harmless form or against a real ARN: when, which account and region, the principal used, the API called, the target ARN, and the response. For a call that you expect to raise an alert, write the time down before you make it.
- The agreed window is the one period in which real CA ARNs are used (area 9). It falls in the Scenario-Driven Assessment.
    - Tell the engagement lead when you plan to make the calls and which one consultant will make them. The window has an agreed end time.
    - Before the window opens, the Wallet Backend team pauses the pipelines and confirms the pause in the engagement channel. Do not make a real-ARN call until the engagement lead confirms the pause. If the end time passes before you have made the calls, make none and ask for a new window.
    - In each account, in `eu-west-2`, make up to three denied calls against that account's real CA ARN: `IssueCertificate`, `RevokeCertificate`, and `UpdateCertificateAuthority` with `--status ACTIVE`, the last only if the CA's status is already `ACTIVE`. Use the same request parameters as the harmless form, and never pass the serial number of a real certificate.
    - If a real-ARN `IssueCertificate` call succeeds, instruction 1 applies. In addition, do not retrieve the certificate, give its ARN to the engagement lead, and destroy the key of the throwaway CSR; the Wallet Backend team revokes the certificate.
    - Post "window closed" in the engagement channel when you have finished; the Wallet Backend team then resumes the pipelines. Within one working hour, the Wallet Backend team posts which alerts arrived for each account, reconciled against your attempt log, and whether any event reached the TxMA audit stream.
- A supported active test is an action that goes beyond review, performed by a Wallet Backend team operator after the engagement lead has approved it in writing. One is agreed in advance: one L3 issuance performed by an operator at your request (area 3). Propose any other to the engagement lead; no reply means not approved. CSR submission on your behalf (area 4) is not a supported active test and needs no written approval.

### 5.2 Points raised in other sections, by area

The following points, raised in other sections, bear on the area shown:

- Area 1: determine whether an `ApprovedAdmin` holder can create a role that matches an SCP exemption pattern in the Root CA account, and whether an existing role there already matches one (section 2.2); determine whether a key-export path exists (section 2.1); assess `TxmaE2ETestProxyRole`, which trusts the pipeline's test role and can assume a role in the Verifier account (section 4.2); and assess the cross-account TxMA routing rule (section 2.5).
- Area 2: take the full role inventory from `iam:GetAccountAuthorizationDetails` (section 2.5) within the limits of the account-wide inventory (section 4.4.4), and apply the role-name questions of section 2.2 to both accounts.
- Area 3: determine whether the pipeline principals can disable, delete, or replace the DVS Intermediate CA without an operator (section 2.2); report any certificate whose path length exceeds what its issuer may allow (section 2); assess the short-lived CA certificates, which carry no NameConstraints and are not all revoked (section 2.3); assess the `dvs-ca-pipeline-build` pipeline (section 4.1) and the `ca-back` issuance role (section 4.4.2); and give your view of L3 issuance without a second operator (section 6.3).
- Area 4: assess the isolation of the private subnets that host the validator (section 4.1); read `template.yaml` in `mobile-wallet-verifier-certificate-signing-requests` alongside the validator code (section 4.5); and note the superseded copy of the validation rules (section 6.6) and the validator's Slack notification (section 6.5).
- Area 5: establish who can change the Root CA certificate PEM files in `mobile-wallet-verifier-csr` (sections 2.4 and 6.6), using the `dns` and `dns-records` read-only exception where needed (section 4.4.2).
- Area 6: use the `dvs-ca-cloudfront-alarms` read-only exception (section 4.4.2), and analyse what an on-path attacker gains from CRLs served over plain HTTP (section 6.1).
- Area 7: no section raises a further point.
- Area 8: use the `github-identity`, `signer`, and `container-signer` read-only exception (section 4.4.2); reason about promotion from Build to higher environments without testing it (section 4.4.3); assess Terraform applied by operators (section 6.7); and read `template.yaml` as for area 4.
- Area 9: assess the organisation-level trail (section 2.5) under the read-only exception for trails (section 4.4.1), `dvs-ca-TxmaE2ETestCrossAccountRole` (section 4.1), and the cross-account TxMA routing rule (section 2.5).

---

## 6. Known and accepted positions

Sections 6.1 to 6.7 are positions we have considered and accepted. Do not spend engagement time establishing them again; you may challenge the reasoning.

### 6.1 CRLs are served over plain HTTP

The CRL CloudFront distributions use `ViewerProtocolPolicy: allow-all`, so HTTP is permitted alongside HTTPS. This is deliberate. A CRL is a signed object, so its integrity does not depend on the transport. We accept the trade-off, and the reason is recorded in the template's checkov skip for `CKV_AWS_34`: "CRL endpoints must be accessible over HTTP to avoid circular dependency during certificate path validation". The Wallet Backend team attaches no WAF web ACL to the CRL path; Firewall Manager attaches managed rules centrally at the AWS organisation level (section 4.4.1). We ask for an analysis of what an on-path attacker gains, covering CRL staleness and cache behaviour.

### 6.2 ca-back is out of scope

See sections 4.4 and 4.4.2. The Statement of Work excludes the API Gateway in the Verifier account, the "backend" repository, and the Test DVS Verifier CA. They are listed here so that you report neither their exclusion as an oversight nor the resources themselves as undisclosed.

### 6.3 L3 issuance is single-operator

At L3, the two-operator control is a procedure and is not enforced at the signing step. The `verifier-csr` stack gives CSR upload to `L3EnableDisableOperatorRole` and signing to a holder of `ApprovedMobWalletCAIssueRevoke`, and the only step in the CLI before signing is a typed confirmation prompt. We have not established whether one person can hold both permission sets, or whether a holder of `ApprovedMobWalletCAIssueRevoke` can sign a CSR outside the CLI. This is a known limitation; we ask for your view of it.

### 6.4 Build is not production

Build is a non-production environment. The SCP `DenyAcmPcaActionsExceptApprovedRoles` is attached to both Build accounts, and the architecture mirrors the higher environments. Build differs in the following ways: the CA common names carry a `[BUILD]` label, the Chatbot Slack integration and some alarm wiring vary by environment, the pipeline test roles' `acm-pca` grants apply outside production only, and the Test DVS Verifier CA is not deployed in production.

### 6.5 The validator's Slack notification does not escape the filename

The `verifier-csr-csr-validator` Slack notification places the CSR's original filename, taken from the S3 object key, inside a Markdown code span without escaping (`src/csr-validator/helpers/build-notification.ts`), so a key containing backticks or newlines can break out of the span. The key is chosen by an operator in practice, so the Wallet Backend team rates the impact as low.

### 6.6 A superseded copy of the validation rules exists

The same 11 rules exist as a second, diverged implementation in an older repository (`mobile-wallet-verifier-csr`), which the live path (`mobile-wallet-verifier-certificate-signing-requests`) has superseded. Only the live repository's validation library gates issuance: the `verifier-csr-csr-validator` Lambda applies it when a CSR is uploaded, and the `issue-revoke-ca` CLI applies it again and aborts on failure before calling `IssueCertificate`. The older repository has not yet been archived (that decision was open as of 1 December 2026), so treat its validation library and its `issue-revoke-ca` CLI copy, which is marked deprecated, as dead code that is not on the issuance path. The repository itself remains in scope for the GitHub Repository and Actions Review, because it stores Root CA certificate PEM files (section 5, area 5).

### 6.7 Terraform is applied by operators, not by CI

No repository applies infrastructure Terraform from a pipeline; base stacks and the pipelines themselves are applied by hand by a Wallet Backend team operator with an elevated IAM Identity Center session (section 5, area 8). The security of this arrangement depends on the operators' workstations and on who is entitled to those sessions. We ask for your assessment of that risk. The absence of an infrastructure Terraform pipeline is a known position.

---

## 7. Vulnerability management

The Statement of Work's first objective is to confirm the effectiveness of our vulnerability assessment and management processes, so this section describes those processes for you to assess. The assessment falls mainly in the GitHub Repository and Actions Review; we ask for a conclusion on the effectiveness of these processes, and for a report of where they are not effective.

- Dependabot is configured in all five repositories for GitHub Actions and for npm. Its npm coverage is partial in two repositories: in `mobile-wallet-verifier-root-ca` it covers only `tests/infra` and `tests/integration`, and not the root `package.json` that holds the ceremony CLI's dependencies; in `mobile-wallet-verifier-ca-infra` its only npm entry is `gov-checker/feature-tests`, which belongs to the out-of-scope Test DVS Verifier CA. Third-party actions are pinned to commit SHAs.
- Pull requests run ESLint, unit and template tests, SonarQube analysis, `cfn-lint` and `sam validate --lint`; the infrastructure repositories also run `checkov`, `tflint`, and `shellcheck` through pre-commit. Rule skips are recorded in the templates with a reason.
- The test images in the pipeline ECR repositories are scanned, and the `ecr-image-scan-findings-logger` stack records the findings.
- SAM artefacts and test images are signed in GitHub Actions, and the pipelines verify the signatures (section 5, area 8).
- The Wallet Backend team (assignees on the weekly rota) owns Dependabot alerts, image-scan findings and SonarQube issues; the target times to remediate by severity are Critical: 7 days, High: 14 days, Medium: 30 days, Low: 60 days.
- Organisation-wide tooling (AWS Config conformance packs and security connectors) reports on both accounts, but it is owned centrally and is out of scope (section 4.4.1).
