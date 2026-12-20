# Automated Windows Device Rename

An Azure Functions-based workflow that assigns a location-based Windows computer name during initial deployment. The solution uses an endpoint-side PowerShell script to identify the device and present its client certificate, while an HTTP-triggered Azure Function validates the certificate, queries Microsoft Graph, determines the target name, and updates the matching Windows Autopilot device's group tag.

> **Project status: Development**
>
> This repository contains the Function App files and endpoint script, but several implementation values and commands are still placeholders. Complete the items in [Known implementation gaps](#known-implementation-gaps) and test the end-to-end workflow before production deployment.

## Overview

The workflow separates the backend decision-making from the local computer rename:

1. `LocalScript.PS1` reads the Microsoft Entra device ID using `dsregcmd /status` and the BIOS serial number using `Win32_BIOS`.
2. The endpoint script searches `Cert:\LocalMachine\My` for a certificate that has a private key, has the subject `CN=<Entra device ID>`, and matches the configured issuer filter.
3. The endpoint script sends the device ID and serial number to the Azure Function over HTTPS, presenting the selected certificate.
4. `run.ps1` reads the forwarded client certificate from the `X-ARR-ClientCert` request header and builds an X.509 chain using the configured root and issuing certificates. Online revocation checking is enabled.
5. After certificate validation, the Function uses Microsoft Graph to locate the Entra device and inspect its group memberships. It uses the matching group name to derive the location prefix for the computer name.
6. The Function looks up the corresponding Windows Autopilot device by serial number and updates its group tag to `DesktopDeployed`.
7. The Function returns a `TargetName` value to the endpoint script.
8. If the returned name differs from the current computer name, the endpoint script writes a separate PowerShell rename script and registers a scheduled task to run it as `SYSTEM` at 1:00 AM the following day. The task renames the computer and restarts it.

The repository is still under development: the current source includes placeholders in certificate configuration, group matching, target-name construction, the Autopilot group tag, and the generated rename script.

## Naming convention

The intended computer name consists of the first six characters of the matched Entra group name, followed by a hyphen and the device's BIOS serial number:

```text
<first-six-characters-of-group>-<serial-number>
```

Example:

```text
ABCDEF-1234567
```

The six-character prefix represents the location or organizational identifier encoded in the Entra group naming convention.

## Autopilot group tag

The Function is intended to set the matching Windows Autopilot device's group tag to:

```text
DesktopDeployed
```

This is a deployment-status indicator for administrators. It does **not** trigger or perform the computer rename. The rename is performed locally by `LocalScript.PS1` through the scheduled task.

A corresponding `LaptopDeployed` workflow is not currently implemented.

## Repository structure

| File | Purpose |
|---|---|
| `run.ps1` | HTTP-triggered Function backend. Reads and validates the forwarded client certificate, queries Microsoft Graph, derives the target name, updates the Autopilot group tag, and returns an HTTP response. |
| `function.json` | Defines the HTTP trigger and HTTP response output binding. The trigger currently uses `authLevel: anonymous`; client-certificate validation is implemented separately in `run.ps1`. |
| `profile.ps1` | Connects to Microsoft Graph using the Function App's system-assigned managed identity. |
| `requirements.psd1` | Declares the PowerShell modules installed through managed dependencies. |
| `host.json` | Configures the Azure Functions host, extension bundle, and managed dependency behavior. |
| `LocalScript.PS1` | Endpoint-side client. Reads device identifiers, locates the client certificate, calls the Function, and schedules the local rename. |

## Runtime and hosting

- **Azure Functions runtime:** Windows.
- **Worker language:** PowerShell.
- **Extension bundle:** Version range `[4.*, 5.0.0)`.
- **Module management:** Managed dependencies are enabled in `host.json`; module requirements are declared in `requirements.psd1`.
- **Hosting plan:** Select a plan based on expected execution time, scale, and operational requirements. Consumption can be a low-cost option for this workload; the hosting plan can be selected according to the deployment environment.
- **Endpoint execution:** The scheduled rename runs as `SYSTEM` with the highest run level.

## Endpoint execution and scheduled rename

The endpoint script is intended to run during initial device deployment. It can be packaged as an Intune Win32 application or delivered through another endpoint-management or RMM platform that can run PowerShell with the required local permissions.

When the Function returns a target name that differs from `$env:COMPUTERNAME`, the endpoint script:

- Creates the configured working directory if it does not exist.
- Writes a PowerShell script that will run `Rename-Computer` and restart the device.
- Registers a scheduled task named `RenameDesktop`.
- Schedules the task for 1:00 AM the following day.
- Configures `-StartWhenAvailable` so a missed scheduled start can run when the device next becomes available.
- Sets a one-hour execution limit and configures the task to be deleted after its expiration window.

The scheduled task is created to run as `SYSTEM`. The generated script and task configuration must be completed and validated before deployment.

## Certificate and identity requirements

### Endpoint client certificate

The endpoint certificate is expected to:

- Be issued through the organization's Intune PKI/SCEP configuration.
- Be installed in `Cert:\LocalMachine\My`.
- Have an accessible private key for client authentication.
- Use the subject format currently checked by the script: `CN=<Entra device ID>`.
- Match the issuer filter configured in `LocalScript.PS1`.

The script currently checks the certificate subject and issuer using placeholders that must be replaced with the environment's actual values.

### Function certificate validation

The Function receives the forwarded certificate in the `X-ARR-ClientCert` header. It is intended to validate the certificate chain using:

- A configured trusted root certificate.
- A configured issuing/intermediate certificate.
- Custom root trust.
- Online certificate revocation checking.

The current `run.ps1` contains placeholder thumbprints and certificate-store paths. Confirm the appropriate certificate stores and ensure the Function App can access the required public certificates. Do not place certificate private keys, passwords, or other secrets in source control.

### Microsoft Graph authentication

`profile.ps1` connects to Microsoft Graph using the Function App's system-assigned managed identity:

```powershell
Connect-MgGraph -Identity -NoWelcome
```

Grant the managed identity the Microsoft Graph application permissions required for the implemented operations, including reading the Entra device and its group memberships and updating the Windows Autopilot device's group tag. Grant admin consent and validate the permissions in the target tenant.

The declared modules in `requirements.psd1` are:

- `Az.Accounts`
- `Microsoft.Graph.Authentication`
- `Microsoft.Graph.Identity.DirectoryManagement`
- `Microsoft.Graph.DeviceManagement.Enrollment`

Review module availability and compatibility in the selected Function runtime before deployment.

## Configuration checklist

Replace the source placeholders and configure environment-specific values before testing.

### `LocalScript.PS1`

- [ ] Azure Function URL (`$ProxyUrl`).
- [ ] Client-certificate issuer filter.
- [ ] Confirm the certificate subject matching rule (`CN=<Entra device ID>`).
- [ ] Working directory (`$ScriptDirectory`).
- [ ] Generated rename-script filename and path.
- [ ] Generated script parameter and `Rename-Computer` command.
- [ ] Confirm scheduled-task name and timing are appropriate for the deployment workflow.

### `run.ps1`

- [ ] Root certificate thumbprint and certificate-store path.
- [ ] Issuing/intermediate certificate thumbprint and certificate-store path.
- [ ] Entra group matching expression.
- [ ] Group-selection behavior, including how ambiguous matches are handled.
- [ ] Target computer-name expression using the six-character group prefix and serial number.
- [ ] Autopilot group tag (`DesktopDeployed`).
- [ ] Ensure the successful response returns the calculated `$NewComputerName` as `TargetName`.

### Azure Function App

- [ ] Deploy the Function App using the Windows PowerShell runtime.
- [ ] Configure the system-assigned managed identity.
- [ ] Assign and consent to the required Microsoft Graph application permissions.
- [ ] Confirm managed dependencies install successfully.
- [ ] Configure certificate trust and verify that the Function can access the required certificates.
- [ ] Confirm the HTTP endpoint is reachable from the endpoint network.
- [ ] Review the HTTP trigger's `anonymous` authorization setting and rely on the intended certificate-validation and network controls. Do not assume `authLevel: anonymous` provides request authentication.

## HTTP responses and endpoint behavior

The current Function code is intended to return these response paths:

| HTTP status | Meaning |
|---|---|
| `200 OK` | Certificate validation succeeded and the backend operation returned a response. |
| `403 Forbidden` | Client-certificate chain validation failed. |
| `500 Internal Server Error` | A caught exception occurred during certificate processing or backend operations. |

The endpoint script checks whether `TargetName` is present. If the returned target name matches the current computer name, it exits without scheduling a rename. If the Function call fails or no target name is returned, the script reports an error.

## Known implementation gaps

The source files in this repository are not yet production-ready. The following items remain to be completed or verified:

- **Certificate selection on the endpoint:** The issuer filter in `LocalScript.PS1` is a placeholder. Confirm the intended certificate subject format and issuer matching value for the SCEP certificate.
- **Letting Cert Expire After Use** Because the cert is only meant for authenticating to the Azure Function, it's best to have a target group of desktops that haven't been deployed and set the SCEP cert expiration to a week. This is where updating the group tag to indicate deployment is useful.
- **Function certificate configuration:** `$rootThumbprint`, `$issuerThumbprint`, and the certificate-store paths in `run.ps1` are placeholders. The current script retrieves certificates using placeholder paths rather than resolving them from completed configuration.
- **Group matching:** The group-name filter in `run.ps1` is a placeholder. Implement the actual group naming expression and define behavior for zero or multiple matching groups.
- **Computer-name construction:** The `$NewComputerName` expression and the `TargetName` response value are placeholders. Return the calculated name using the documented six-character group prefix and BIOS serial number.
- **Autopilot group tag:** Replace the group-tag placeholder with `DesktopDeployed`.
- **Endpoint rename script:** The generated script's parameter declaration and `Rename-Computer` command contain placeholders. Complete the parameter binding and ensure the scheduled task passes the target name correctly.
- **Graph behavior and permissions:** Confirm managed-identity authentication and the permissions required for device lookup, group membership lookup, and Autopilot updates.
- **Missing or ambiguous records:** Define and test behavior for a missing Entra device, no matching group, multiple matching groups, or no matching Autopilot record.
- **Certificate validation:** Test valid, expired, untrusted, and revoked certificates, including the Function App's ability to perform online revocation checks.
- **Deployment verification:** Add post-restart verification or reporting if administrators need confirmation that the computer rename completed successfully.

## Security considerations

- Do not commit private keys, passwords, access tokens, or other secrets.
- Use the Function App's managed identity for Microsoft Graph authentication.
- Restrict access to the Function endpoint through appropriate network and platform controls.
- Treat client-certificate validation as a required authentication control; the current HTTP trigger is configured with `authLevel: anonymous`.
- Validate the certificate chain and revocation status before processing device identity information.
- Test permissions using least privilege and grant only the required Graph application roles.
