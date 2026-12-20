# Automated Windows Device Rename

An Azure Function and endpoint-side PowerShell script that assign a
location-based Windows computer name during initial deployment. The
Function handles certificate validation and Microsoft Graph lookups; the
endpoint script requests the target name and performs the rename
locally.

> **Status:** Development project. Review the known implementation gaps
> and validate the complete workflow in a test environment before
> production use.

## How it works

1.  The endpoint script reads the device's Microsoft Entra device ID
    with `dsregcmd /status` and its BIOS serial number from
    `Win32_BIOS`.
2.  It finds the device's client certificate in `Cert:\LocalMachine\My`.
    The certificate is issued through the organization's Intune PKI/SCEP
    configuration and is selected using the configured subject-name
    match (currently documented as `CN=<Entra device ID>`). The
    certificate must have an accessible private key.
3.  The script sends the device ID and serial number to the Azure
    Function over HTTPS, presenting the client certificate.
4.  The Function reads the forwarded certificate from the
    `X-ARR-ClientCert` request header and validates its chain against
    the configured root and issuing certificates. Online revocation
    checking is enabled.
5.  After successful validation, the Function uses its managed identity
    to query Microsoft Graph, find the Entra device and its relevant
    group, and derive the target name.
6.  The Function also updates the matching Windows Autopilot device's
    group tag to `DesktopDeployed`.
7.  The Function returns the target name. If it differs from the current
    computer name, the endpoint script creates a rename script and
    registers a scheduled task to run as `SYSTEM` at 1:00 AM the
    following day.
8.  The scheduled task renames the computer and restarts it.
    `-StartWhenAvailable` allows a missed scheduled start to run when
    the device next becomes available.

## Naming convention

The target name is built from the first six characters of the matched
Entra group name, followed by a hyphen and the device's BIOS serial
number:

``` text
<first-six-characters-of-group>-<serial-number>
```

Example: `ABCDEF-1234567`

The six-character group prefix represents the location or organizational
identifier used by the naming convention.

## Important distinction: Autopilot deployment tag

`DesktopDeployed` is an Autopilot deployment-status indicator. It is
written to the Autopilot device's group tag so administrators can
distinguish deployed desktop devices from devices that have not yet been
deployed.

The tag does not trigger, perform, or control the computer rename. The
rename is handled separately by the endpoint script and its scheduled
task. A corresponding `LaptopDeployed` workflow is not currently
implemented.

## Components

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `AzureFunction.ps1`                 HTTP-triggered backend: validates
                                      the client certificate, queries
                                      Microsoft Graph, determines the
                                      target name, and updates the
                                      Autopilot group tag.

  `LocalScript.PS1`                   Endpoint client: identifies the
                                      device, locates its certificate,
                                      calls the Function, and schedules
                                      the local rename.
  -----------------------------------------------------------------------

## Runtime and hosting

-   **Azure Functions runtime:** Windows with the PowerShell
    worker/runtime.
-   **Hosting plan:** Choose a plan appropriate to the environment and
    expected execution requirements. Consumption is a low-cost option
    for this workload; the plan can be changed to suit development or
    operational needs.
-   **Endpoint execution:** The local rename is scheduled to run as
    `SYSTEM`.

## Deployment

The endpoint script is intended for initial deployment and can be
packaged as an Intune Win32 application. It can also be delivered
through another endpoint-management or RMM platform capable of running
the script with the required permissions.

The rename is intentionally scheduled outside normal working hours. If
the device is unavailable at the scheduled time, `-StartWhenAvailable`
allows the task to run when it next becomes available.

## Certificate and identity requirements

### Endpoint certificate

-   Issued through Intune PKI using SCEP.
-   Installed in `Cert:\LocalMachine\My`.
-   Selected using the configured certificate subject-name matching rule
    (currently `CN=<Entra device ID>`).
-   Includes an accessible private key for client authentication.

### Azure Function identity

The Function App uses a managed identity to authenticate to Microsoft
Graph. Assign only the Graph application permissions required by the
implemented device, group, and Autopilot operations, and grant admin
consent.

### Function certificate trust

Configure the root and issuing/intermediate certificate thumbprints and
certificate-store locations used for chain validation. Do not store
private keys or credentials in source control.

## Configuration

Configure environment-specific values outside the scripts wherever
practical.

### Azure Function

-   Root and issuing/intermediate certificate thumbprints and store
    locations.
-   Microsoft Graph managed-identity permissions.
-   Group-name matching expression and group-selection behavior.
-   Autopilot group tag (`DesktopDeployed`).
-   Function settings, module dependencies, and HTTP trigger
    configuration.

### Endpoint script

-   Expected client-certificate subject match.
-   Azure Function URL.
-   Working directory and generated rename-script path.
-   Scheduled-task name and execution settings.

## Responses and failure behavior

The documented Function response paths are:

-   `200 OK` for a successful backend response.
-   `403 Forbidden` when client-certificate chain validation fails.
-   `500 Internal Server Error` when a caught exception occurs during
    certificate processing or backend operations.

The endpoint script checks the HTTP result and returned `TargetName`. It
does not schedule a rename when the returned name matches the current
computer name.

## Repository scope and deployment files

The repository currently documents the two PowerShell scripts. A
complete deployable Function App package may also require `host.json`,
function trigger metadata, `profile.ps1` (if used), module/dependency
configuration, application settings, and certificate installation/trust
configuration.

Never commit private keys, passwords, access tokens, or other secrets.
Use managed identity and an appropriate certificate/secret-management
process.

## Known implementation gaps

The supplied scripts still require review and completion in the
following areas before production deployment:

-   The Function calculates `$NewComputerName`, but the success response
    currently contains a placeholder for `TargetName`.
-   `$rootThumbprint` and `$issuerThumbprint`, along with
    certificate-store paths, are placeholders and are not yet used to
    select the validation certificates.
-   The group-matching expression and final computer-name expression
    contain placeholders. The intended name format is documented above.
-   The generated endpoint rename script has unfinished placeholders in
    its parameter declaration and `Rename-Computer` command.
-   Confirm the managed identity's Graph authentication setup and
    required permissions in the deployment environment.
-   Define and test behavior for a missing Entra device, no matching
    group, multiple matching groups, or no matching Autopilot record.
-   Add post-restart verification or reporting if operational
    confirmation of a completed rename is required.
