---
layout: cluedin
title: Email
parent: Configuration
grand_parent: Deploy & operate
nav_order: 40
permalink: /operate/configuration/configure-email
content_type: how-to
redirect_from: ["/deployment/infra-how-tos/configure-email"]
source_path: docs/190-paas-operations/configuration/040-configure-email.md
tags: ["deployment", "kubernetes", "email"]
headerIcon: "paas"
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

Emails within CluedIn application are primarily used for inviting a user to the platform for management.
When single-sign on becomes enabled, the use of emails is not really required anymore.

In order to send emails, CluedIn must be configured with an SMTP server.
This can be a company owned one for your organization or a temporary one using a service such as MailTrap or Sendgrid, for example, which are useful for simple testing.

## Email configuration - local installation (Home)

Email configuration is simplified when running locally by using the `cluedin.ps1` helper script that comes part of the CluedIn Home repository.

You can configure any email settings as environment variables that will be passed into the application at runtime.

This is achieve by using the `env` command :

```bash
./cluedin.ps1 env -set [NAME]=[VALUE]
```

The possible values for configuring email in CluedIn are:

```
CLUEDIN_EMAIL_HOST             (default: <blank>)
CLUEDIN_EMAIL_PASS             (default: <blank>)
CLUEDIN_EMAIL_PORT             (default: 587)
CLUEDIN_EMAIL_SENDER           (default: noreply@cluedin.com)
CLUEDIN_EMAIL_USER             (default: <blank>)   
```

## Email configuration - Kubernetes

When using Kubernetes, the SMTP setting can be configured in the `values.yaml`. This can be done by setting the following properties:

```yaml
boostrap:
  email:
    host:
    port:
    user:
    password:
    senderName:
    senderDisplayName:
    fromAddress:
```

This will create a secret, storing the user and password information.  
Should you want to pass a secret already containing those details, you can create a secret with the keys:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: <my-email-secret>
type: Opaque
data:
  EmailUserName: 
  EmailPassword: 
```

And pass the name of the secret in the property

```yaml
email:
  secretRef: <my-email-secret>
```

Passing a secret in this way will override the use of explicit user/password properties.
## Password reset emails

When a user selects **I forgot my password** on the sign-in page, CluedIn sends the password reset link to their email address only. Without a working SMTP server, users can't reset their own password.

To prevent CluedIn accounts from being discovered or taken over, the password reset request behaves as follows:

- The sign-in page always shows the same confirmation message, whether or not an account exists for the email address.
- Users who sign in only through single sign-on (SSO) and have no CluedIn password don't receive a password reset email.
- Requests are rate limited: by default, each account receives at most 3 password reset emails, and each client IP address can make at most 10 password reset requests, every 15 minutes. Further requests from that IP address are rejected with HTTP `429 Too Many Requests`.

You can change this behavior with the following server settings. As with other server settings, you can set them through environment variables on the CluedIn server, for example `CLUEDIN_appSettings__Authentication_ForgotPassword_MaxEmailsPerAccount: "5"`.

| Setting | Default value | Description |
| --- | --- | --- |
| `Authentication.ForgotPassword.MaxEmailsPerAccount` | `3` | The maximum number of password reset emails sent to one account per window. Set to `0` to remove the limit. |
| `Authentication.ForgotPassword.PermitsPerClient` | `10` | The maximum number of password reset requests accepted from one client IP address per window. Set to `0` to remove the limit. |
| `Authentication.ForgotPassword.RateLimitWindowInMinutes` | `15` | The length of the rate-limiting window, in minutes. |
| `Authentication.ForgotPassword.AllowSsoOnlyUsers` | `false` | Send password reset emails to users who sign in only through SSO. |
| `Authentication.ForgotPassword.ReturnResetCodeInResponse` | `false` | Also return the password reset code in the response to the password reset request. Use only on an isolated test instance with no email server: when enabled, anyone who knows a user's email address can reset that user's password. |
