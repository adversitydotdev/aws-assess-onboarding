# Adversity AWS Security Assessment Onboarding

Public, client-auditable AWS CloudFormation template used to grant [Adversity](https://adversity.dev) temporary, **read-only** access for an AWS security assessment.

## What `client-audit-role.yaml` Creates

- **1 IAM Role** (`ClientReadOnlyAuditRole`)
- **Read-only AWS managed policies only:**
  - `arn:aws:iam::aws:policy/SecurityAudit`
  - `arn:aws:iam::aws:policy/job-function/ViewOnlyAccess`
- **Zero write or destructive permissions**
- **Single-tenant role pinning (`aws:PrincipalArn`) + `sts:ExternalId`:** trust policy strictly restricts assumption to your dedicated per-engagement enclave role ARN (`aws-assess-<client-slug>-enclave`) and requires the unique engagement `ExternalId`. No other user, admin, or client enclave in Adversity's AWS account can assume the role.
- **Short-lived STS sessions:** capped at 1 hour (`MaxSessionDuration: 3600` by default).

## Deployment

Use the pre-filled AWS Console **Quick-Create Stack** link provided in your Adversity welcome email, or deploy manually with AWS CLI:

```bash
aws cloudformation deploy \
  --stack-name adversity-readonly-audit \
  --template-file client-audit-role.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AssessorAccountId="<12-digit-adversity-account-id>" \
    AssessorRoleArn="<exact-enclave-role-arn>" \
    ExternalId="<unique-engagement-external-id>"
```

For multi-account AWS Organizations environments, deploy once via **CloudFormation StackSets** across target OUs with `RoleName=AdversityReadOnlyAudit` and `CAPABILITY_NAMED_IAM`.

## Revoking Access at Closeout

Delete the `adversity-readonly-audit` CloudFormation stack (or StackSet) at any time to immediately remove the role and revoke all access:

```bash
aws cloudformation delete-stack --stack-name adversity-readonly-audit
```
