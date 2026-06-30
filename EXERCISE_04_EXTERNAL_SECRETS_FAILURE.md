# Exercise 4 – External Secrets Failure Investigation

# Overview

This case study is based on a production issue where an application deployed in an Amazon EKS cluster fails immediately during startup. Instead of becoming available, the pod enters a crash loop because one of the required environment variables is missing.

The application depends on a database password that is stored securely in **AWS Secrets Manager**. Rather than storing this password directly inside Kubernetes, the cluster uses the **External Secrets Operator (ESO)** to fetch the secret from AWS and create a Kubernetes Secret automatically.

During deployment, the application expects the database password to be available through the environment variable **DB_PASSWORD**. However, the External Secret is unable to retrieve the value from AWS, resulting in the Kubernetes Secret never being created. Since the application cannot find the required environment variable, it terminates during startup.

The purpose of this exercise is to investigate the failure, determine whether the problem originates from AWS, Kubernetes, or the secret configuration itself, restore the application successfully, and identify practices that can prevent similar incidents in the future.

---

# Incident Details

## Application Logs

```text
FATAL:

Database password not found

Environment Variable DB_PASSWORD missing
```

---

## External Secret Status

```bash
kubectl get externalsecret
```

Output

```text
READY=False
```

---

## Describe Output

```text
SecretSyncedError

AccessDeniedException

User is not authorized to perform:

secretsmanager:GetSecretValue
```

---

# Current Architecture

```
Application Pod

        │

        ▼

Environment Variable

(DB_PASSWORD)

        │

        ▼

Kubernetes Secret

        │

        ▼

External Secret

        │

        ▼

External Secrets Controller

        │

        ▼

AWS Secrets Manager
```

Under normal conditions, the External Secrets Controller retrieves the database password from AWS Secrets Manager and creates a Kubernetes Secret. The application then reads the password through the environment variable during startup.

In this incident, that process fails before the application starts.

---

# Objective of the Investigation

The investigation focuses on answering three important questions.

- Is the problem caused by AWS?
- Is the problem caused by Kubernetes?
- Is the problem caused by the secret configuration?

---

# Understanding External Secrets

Applications require credentials such as

- database passwords
- API keys
- access tokens
- certificates

Storing these values directly inside Kubernetes YAML files is insecure.

Instead, organizations usually store secrets in a secure secret management service such as AWS Secrets Manager.

The External Secrets Operator continuously synchronizes secrets from AWS into Kubernetes.

The normal workflow is

```
AWS Secrets Manager

        │

        ▼

External Secrets Controller

        │

        ▼

Kubernetes Secret

        │

        ▼

Application Pod
```

The application never communicates directly with AWS.

It simply reads the Kubernetes Secret.

---

# Expected Secret Synchronization Flow

When everything is configured correctly, the process is straightforward.

```
Application starts

↓

External Secret requests secret

↓

External Secrets Controller

↓

AWS Secrets Manager

↓

Secret downloaded

↓

Kubernetes Secret created

↓

DB_PASSWORD available

↓

Application starts successfully
```

---

# What Actually Happened

The synchronization process stopped before the Kubernetes Secret was created.

```
Application starts

↓

Environment Variable missing

↓

Kubernetes Secret not found

↓

External Secret failed

↓

AWS returned AccessDeniedException
```

Since the Kubernetes Secret does not exist, the application cannot load the required password.

---

# How This Incident Can Be Simulated

The issue can be reproduced intentionally inside an EKS cluster.

---

## Step 1

Create a secret inside AWS Secrets Manager.

Example

```
database-password
```

Value

```
MySecurePassword123
```

---

## Step 2

Install the External Secrets Operator.

Configure it to communicate with AWS Secrets Manager.

---

## Step 3

Create a SecretStore.

Example

```yaml
provider:

  aws:

    service: SecretsManager

    region: ap-south-1
```

---

## Step 4

Create an External Secret.

Example

```yaml
apiVersion: external-secrets.io/v1beta1

kind: ExternalSecret

metadata:

  name: database-secret
```

Configure it to retrieve

```
database-password
```

from AWS Secrets Manager.

---

## Step 5

Deploy the application.

Configure the Deployment to load

```
DB_PASSWORD
```

from the Kubernetes Secret.

The application starts successfully.

---

## Step 6

Now intentionally remove

```
secretsmanager:GetSecretValue
```

permission from the IAM Role used by the External Secrets Controller.

Wait for synchronization.

Now

```bash
kubectl get externalsecret
```

returns

```
READY=False
```

The application starts failing with

```
DB_PASSWORD missing
```

The incident has now been reproduced successfully.

---

# Investigation Process

The first step is to inspect the External Secret.

```bash
kubectl describe externalsecret
```

The output reports

```
SecretSyncedError
```

This confirms that the controller attempted to synchronize the secret but failed.

---

The next step is to inspect the controller logs.

```bash
kubectl logs deployment/external-secrets-controller
```

The logs contain

```
AccessDeniedException

secretsmanager:GetSecretValue
```

This immediately points toward an authorization problem while communicating with AWS Secrets Manager.

---

# AWS Investigation

The error message provides the most important clue.

```
AccessDeniedException
```

This means AWS rejected the request.

Possible causes include:

---

## 1. IAM Role Missing Permissions

The IAM Role used by the External Secrets Controller does not contain

```
secretsmanager:GetSecretValue
```

Without this permission, AWS refuses access.

---

## 2. Incorrect IRSA Configuration

If the controller is not using the intended IAM Role through IRSA, it may fall back to another role that lacks permission to access AWS Secrets Manager.

---

## 3. Incorrect AWS Region

The controller may be requesting the secret from the wrong AWS Region.

Example

```
Secret stored:

ap-south-1

Controller configured:

us-east-1
```

---

## 4. Secrets Manager Resource Policy

The secret itself may contain a resource policy that blocks access from the IAM Role.

---

## 5. Secret Deleted

The requested secret may no longer exist inside AWS Secrets Manager.

---

# Kubernetes Investigation

The Kubernetes configuration should also be verified carefully.

---

## Verify SecretStore

Check that the SecretStore points to the correct AWS account and Region.

---

## Verify External Secret

Ensure that

- secret name
- property name
- SecretStore reference

are correct.

---

## Verify Controller

Ensure the External Secrets Controller is running.

```bash
kubectl get pods
```

The controller pod should be in the

```
Running
```

state.

---

## Verify Kubernetes Secret

Run

```bash
kubectl get secret
```

The expected secret is missing because synchronization failed.

---

## Verify Deployment

Ensure the application references the correct Kubernetes Secret.

Example

```yaml
env:

- name: DB_PASSWORD
```

The Secret name and key should match exactly.

---

# Secret Investigation

Even if AWS permissions are correct, the secret itself may still contain configuration issues.

Possible problems include

---

## Wrong Secret Name

External Secret requests

```
database-password
```

Actual AWS secret

```
prod/database-password
```

Synchronization fails.

---

## Wrong Property Name

AWS secret

```json
{
  "password": "MyPassword"
}
```

External Secret requests

```
dbPassword
```

The property cannot be found.

---

## Secret Deleted

The secret no longer exists.

---

## Secret Rotation

The secret was rotated, renamed, or replaced without updating the External Secret configuration.

---

# Root Cause

Based on the available evidence, the primary issue is an AWS authorization failure.

The External Secrets Controller attempted to retrieve the database password from AWS Secrets Manager.

AWS rejected the request because the IAM Role used by the controller did not have permission to execute

```
secretsmanager:GetSecretValue
```

Since the controller could not retrieve the secret, it failed to create the Kubernetes Secret.

Without the Kubernetes Secret, the application could not populate the

```
DB_PASSWORD
```

environment variable and terminated during startup.

---

# Resolution

The issue can be resolved by correcting the AWS and Kubernetes configuration.

---

## Fix 1

Grant the required IAM permission.

Example

```json
{
    "Effect": "Allow",
    "Action": [
        "secretsmanager:GetSecretValue"
    ],
    "Resource": "*"
}
```

For production environments, replace `"*"` with the specific secret ARN to follow the principle of least privilege.

---

## Fix 2

Verify IRSA configuration.

Ensure the External Secrets Controller is using the correct IAM Role.

---

## Fix 3

Verify the SecretStore configuration.

Confirm

- AWS Region
- SecretStore reference
- authentication method

are correct.

---

## Fix 4

Verify the External Secret.

Ensure the requested secret name exactly matches the secret stored inside AWS Secrets Manager.

---

## Fix 5

Restart synchronization.

```bash
kubectl annotate externalsecret database-secret force-sync=$(date +%s)
```

or restart the controller.

---

## Fix 6

Restart the application.

Once the Kubernetes Secret has been created successfully,

restart the Deployment.

```bash
kubectl rollout restart deployment payment-service
```

The application should now start successfully.

---

# Verification

After applying the fixes, verify each component.

Check External Secret.

```bash
kubectl get externalsecret
```

Expected

```
READY=True
```

---

Check Kubernetes Secret.

```bash
kubectl get secret
```

The secret should now exist.

---

Describe the External Secret.

```bash
kubectl describe externalsecret
```

No synchronization errors should appear.

---

Verify the application.

```bash
kubectl get pods
```

The pod should enter the

```
Running
```

state instead of crashing.

---

Verify the environment variable.

```bash
kubectl exec -it <pod-name> -- env
```

Expected

```
DB_PASSWORD=********
```

---

# Preventive Measures

To reduce the likelihood of similar incidents, the following best practices should be adopted.

### 1. Follow the Principle of Least Privilege

Grant only the permissions required by the External Secrets Controller while ensuring that `secretsmanager:GetSecretValue` is available for the necessary secrets.

---

### 2. Use IRSA Instead of Node IAM Roles

Always authenticate the External Secrets Controller through IAM Roles for Service Accounts (IRSA) instead of relying on worker node permissions.

---

### 3. Monitor External Secret Status

Configure monitoring to alert whenever an External Secret enters the `READY=False` state.

---

### 4. Enable CloudTrail Logging

CloudTrail records all Secrets Manager API calls and helps identify authorization failures quickly.

---

### 5. Validate Secret Synchronization During Deployments

Include a pipeline step that verifies the External Secret has synchronized successfully before deploying dependent applications.

---

### 6. Use Consistent Naming Standards

Maintain standardized names for AWS secrets, Kubernetes Secrets, and External Secret resources to reduce configuration mistakes.

---

### 7. Test Secret Access Regularly

Periodically verify that the External Secrets Controller can retrieve secrets successfully after IAM policy updates or infrastructure changes.

---

### 8. Protect SecretStore Configuration

Store SecretStore manifests under version control and require code reviews for any modifications.

---

### 9. Document Secret Ownership

Clearly document which applications depend on each secret and who is responsible for maintaining it.

---

# Lessons Learned

This incident demonstrates that application failures are not always caused by application code.

In this case, the application itself was functioning correctly. The actual problem occurred much earlier in the startup process when the External Secrets Controller failed to retrieve the required database password from AWS Secrets Manager.

Without the Kubernetes Secret, the expected environment variable was never created, causing the application to terminate immediately.

The investigation also highlights the importance of verifying every layer involved in secret management, including AWS IAM permissions, IRSA configuration, Kubernetes resources, and the secret definition itself.

---

# Conclusion

This case study illustrates how a seemingly simple startup failure can originate from an issue far outside the application itself.

The root cause was an authorization failure while the External Secrets Controller attempted to retrieve a secret from AWS Secrets Manager. Because the controller lacked the required `secretsmanager:GetSecretValue` permission, the Kubernetes Secret was never created, leaving the application without the `DB_PASSWORD` environment variable required for startup.

By systematically investigating AWS permissions, Kubernetes resources, controller logs, and secret configuration, the issue can be identified and resolved efficiently. Adopting proper IAM policies, using IRSA, monitoring External Secret health, and validating secret synchronization during deployments significantly reduce the risk of similar production incidents in the future.