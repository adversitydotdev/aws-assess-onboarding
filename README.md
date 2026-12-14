# Adversity AWS Security Assessment Onboarding

Public, client-auditable AWS CloudFormation template used to grant [Adversity](https://adversity.dev) temporary, **read-only** access for an AWS security assessment.

## What `client-audit-role.yaml` Creates

- **1 IAM Role** (`ClientReadOnlyAuditRole`)
- **Read-only AWS managed policies only:**
  - `arn:aws:iam::aws:policy/SecurityAudit`
  - `arn:aws:iam::aws:policy/job-function/ViewOnlyAccess`
- **Zero write or destructive permissions**
- **Mandatory confused-deputy protection:** trust policy strictly requires the unique `ExternalId` shared for your engagement and only trusts the specified `AssessorPrincipalArn`.
- **Short-lived STS sessions:** capped at 1 hour (`MaxSessionDuration: 3600` by default).

## Deployment

Use the pre-filled AWS Console **Quick-Create Stack** link provided in your Adversity onboarding email, or deploy manually with AWS CLI:

```bash
aws cloudformation deploy \
  --stack-name adversity-readonly-audit \
  --template-file client-audit-role.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    AssessorPrincipalArn="<provided-by-adversity>" \
    ExternalId="<unique-engagement-external-id>"
```

Once the stack reaches `CREATE_COMPLETE`, share the `AuditRoleArn` value from the stack's **Outputs** tab with your assessor.

## Revoking Access at Closeout

Delete the `adversity-readonly-audit` CloudFormation stack at any time to immediately remove the role and revoke all access:

```bash
aws cloudformation delete-stack --stack-name adversity-readonly-audit
```
