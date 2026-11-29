# PowerShell Analysis – Keylogger

## 1. Overview

**Challenge:** PowerShell Analysis – Keylogger  
**Category:** Malware Analysis / Static Analysis  
**Completion Date:** 16 September 2026

### Objective

Analyze a suspicious PowerShell script and identify relevant indicators, including its file hash, email configuration, SMTP settings, Windows API dependency, and keylogger output location.

The investigation was performed through static inspection. The suspicious code was examined without executing the keylogger.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| `sha256sum` | Calculate the SHA256 hash of the analyzed file |
| `grep` | Search the script for relevant keywords and configuration values |
| `nano` / `vim` | Inspect text files in the Linux environment |

## 3. Evidence Preparation and Identification

The analysis was conducted from the Downloads directory.

```bash
cd ~/Downloads
ls -la
```

The identified PowerShell script was inspected as a text file without execution.

The SHA256 hash was calculated to establish file integrity and identify the exact analyzed sample.

```bash
sha256sum HDWallpaperEngine.txt
```

Result:

```text
e0b7a2ad2320ac32c262aeb6fe2c6c0d75449c6e34d0d18a531157c827b9754e  HDWallpaperEngine.txt
```

## 4. Static Analysis Methodology

The analysis followed a keyword-based approach. Searches focused on code structures and configuration categories rather than entering expected challenge answers directly.

### 4.1 Email Configuration

The following search was used to locate email-related configuration:

```bash
grep -iE "From|To|Pass|Mail|Smtp" HDWallpaperEngine.txt
```

Identified SMTP configuration:

```powershell
$SMTPServer = "smtp.mail.com"
$SMTPPort = "587"
```

The following email address was also identified:

```text
chaudhariparth454@gmail.com
```

The same address appeared in sender and recipient-related fields.

A password-like value was present in the script but was excluded from this documentation.

### 4.2 SMTP Port and Windows API Dependency

The following search was used to identify network and Windows API references:

```bash
grep -iE "Port|587|user32|DllImport" HDWallpaperEngine.txt
```

Relevant SMTP configuration:

```powershell
$SMTPPort = "587"
```

Windows API declaration:

```text
[DllImport("user32.dll"...)]
```

The `DllImport` declaration references `user32.dll`, a Windows system library.

### 4.3 Keylogger Output Location

The following search was used to locate logging and temporary-directory references:

```bash
grep -iE "keylog|temp|txt" HDWallpaperEngine.txt
```

Identified function declaration:

```powershell
function Start-KeyLogger($Path="$env:temp\keylogger.txt")
```

Default output location:

```text
%TEMP%\keylogger.txt
```

The function declaration therefore specifies a keylogger output file in the current user's temporary directory.

## 5. Technical Findings

### 5.1 File Identification

| Parameter | Value |
|---|---|
| SHA256 | `e0b7a2ad2320ac32c262aeb6fe2c6c0d75449c6e34d0d18a531157c827b9754e` |

The SHA256 value provides a unique identifier for the analyzed file and can be used for integrity verification and sample correlation.

### 5.2 Email and SMTP Configuration

| Parameter | Identified Value |
|---|---|
| Email address | `chaudhariparth454@gmail.com` |
| SMTP server | `smtp.mail.com` |
| SMTP port | `587` |
| Email subject/body reference | `Keylogger Results` |

A password-like value was identified during analysis but is intentionally not reproduced.

These values represent configuration references found in the script. Their presence alone does not establish that an email was successfully transmitted.

### 5.3 Windows API Dependency

The script references:

```text
user32.dll
```

The `user32.dll` library provides Windows user-interface functionality and is commonly associated with input and window-management operations.

The presence of this dependency is relevant to the keylogger investigation. However, the exact API calls and runtime behavior should not be inferred beyond the code that was actually identified.

### 5.4 Keylogger Output Path

The identified function declaration specifies:

```powershell
function Start-KeyLogger($Path="$env:temp\keylogger.txt")
```

The default output path resolves to:

```text
%TEMP%\keylogger.txt
```

This indicates that the script defines a location in the current user's temporary directory for keylogger output.

## 6. Investigation Workflow

```mermaid
flowchart TD
    A["PowerShell sample"] --> B["SHA256 identification"]
    B --> C["Static keyword-based inspection"]
    C --> D["Email and SMTP configuration"]
    C --> E["Windows API dependency"]
    C --> F["Keylogger output path"]
    D --> G["Technical findings"]
    E --> G
    F --> G
    G --> H["Assessment without executing the sample"]
```

## 7. Security Assessment

The analyzed script contains several indicators relevant to a keylogging investigation:

- Email-related configuration, including an SMTP server and port.
- An email address referenced in sender and recipient-related fields.
- A reference to the Windows `user32.dll` library.
- A function declaration specifying a keylogger output file under the user's temporary directory.

The combination of these findings is consistent with a script designed to collect input-related data and reference email delivery configuration.

The investigation was limited to static inspection. No execution-based behavior, successful data transmission, or actual keylogging activity was verified.

## 8. Conclusion

Static analysis identified the sample's SHA256 hash, email-related configuration, SMTP server and port, Windows API dependency, and default keylogger output location.

The findings provide useful indicators for further malware investigation and detection engineering.

The sample was not executed during the investigation, preventing potential activation of malicious functionality in the analysis environment.