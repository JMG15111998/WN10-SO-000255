# WN10-SO-000255

# 🛡️ Vulnerability Management Lab – WN10-SO-000255

**Title:** User Account Control must automatically deny elevation requests for standard users  
**STIG ID:** WN10-SO-000255  
**Compliance Frameworks:** DISA STIG, HIPAA, NIST 800-53, PCI DSS  
**Lab Type:** Vulnerability Simulation, Detection, Remediation, and Verification  
**Tools Used:** Azure, Windows 10, PowerShell, Tenable.sc / Nessus

---

## 📋 Lab Objectives

This lab provides a hands-on demonstration of identifying and remediating **Windows 10 STIG control WN10-SO-000255**, which requires that **User Account Control (UAC)** is configured to automatically **deny elevation requests** from standard users.

Participants will:
- Deploy a Windows 10 VM in Azure  
- Simulate a misconfiguration violating the STIG control  
- Use Tenable to detect the vulnerability  
- Remediate via PowerShell  
- Re-scan to verify compliance  

---

## 📁 Table of Contents

1. [Azure VM Setup](#azure-vm-setup)  
2. [Vulnerability Simulation](#vulnerability-simulation)  
3. [Tenable Scan Configuration](#tenable-scan-configuration)  
4. [Initial Vulnerability Scan](#initial-vulnerability-scan)  
5. [Remediation via PowerShell](#remediation-via-powershell)  
6. [Post-Remediation Verification](#post-remediation-verification)  
7. [Security Rationale](#security-rationale)  
8. [Appendix: PowerShell Commands](#appendix-powershell-commands)

---

## ☁️ Azure VM Setup

### 🔹 1. Provision Windows 10 VM

| Setting              | Value                    |
|----------------------|--------------------------|
| VM Name              | `Win10-STIGLab-UAC`      |
| OS Image             | Windows 10 Pro (Gen 2)   |
| Size                 | Standard D2s v3          |
| Resource Group       | `vm-lab-uac`             |
| Region               | Closest to analyst       |

### 🔹 2. Secure Credential Policy

> ⚠️ **DO NOT use weak or default credentials (e.g., `labuser/Cyberlab123!`)**  
> ✅ Use strong, unique passwords and store them in a secure password manager.

### 🔹 3. Network Security Group (NSG)

- Allow:
  - RDP (TCP 3389)
  - WinRM (TCP 5985) – if remote PowerShell will be used
- Deny all other ports by default

### 🔹 4. Local VM Configuration

#### Disable Firewall (for lab purposes only)
```bash
# Run wf.msc and disable Domain, Private, Public profiles
```

#### Enable Remote PowerShell Access
```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "LocalAccountTokenFilterPolicy" -Value 1 -Type DWord -Force
```

---

## ⚠️ Vulnerability Simulation

### 🔸 STIG Control: `WN10-SO-000255`
This setting ensures standard users **cannot elevate privileges via UAC**. The non-compliant state allows UAC prompts to appear for standard users.

### 🔸 Simulate Vulnerability
```powershell
# Simulate misconfiguration: Allow standard users to request elevation
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "ConsentPromptBehaviorAdmin" -Value 5
```

> `5` = Prompt for credentials on the secure desktop (non-compliant for standard users)  
> `2` is the required value to **deny elevation for standard users**.

📸 **Screenshot Placeholder:** `Screenshot_01_UAC_Vulnerability_Config_PowerShell.png`

---

## 🔍 Tenable Scan Configuration

### 🔸 Scan Template: **Advanced Network Scan**

#### ✅ Basic Settings
- Name: `STIG Scan – Win10 UAC`
- Target: Azure VM IP

#### ✅ Discovery Settings
- Enable:
  - Ping remote host
  - TCP full connect scan
  - SMB/NetBIOS probing

#### ✅ Assessment Settings
- Enable:
  - Remote Registry
  - Administrative shares
  - Thorough tests
- Provide local admin credentials for authenticated scanning

#### ✅ Compliance Settings
- Upload and enable:  
  `DISA STIG – Microsoft Windows 10 v3r4.audit`

---

## 🧪 Initial Vulnerability Scan

Once the scan completes:

| Finding ID | WN10-SO-000255 |
|------------|----------------|
| Status     | ❌ **Fail**     |
| Required Value | `ConsentPromptBehaviorAdmin = 2` |
| Detected Value | `ConsentPromptBehaviorAdmin = 5` |

📸 **Screenshot Placeholder:** `Screenshot_02_Tenable_Vuln_Finding_BeforeFix.png`

---

## 🛠️ Remediation via PowerShell

Apply the secure STIG-compliant setting:

```powershell
# Remediate UAC to deny elevation requests from standard users
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "ConsentPromptBehaviorAdmin" -Value 2
```

📸 **Screenshot Placeholder:** `Screenshot_03_PowerShell_Remediation_Applied.png`

---

## 🔁 Post-Remediation Verification

### 🔸 Manual Registry Check
```powershell
# Verify that ConsentPromptBehaviorAdmin is set correctly
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "ConsentPromptBehaviorAdmin"
```

**Expected Output:**
```
ConsentPromptBehaviorAdmin : 2
```

### 🔸 Tenable Rescan
Re-run the previous scan with the same credentials and STIG audit file.

| STIG ID  | WN10-SO-000255 |
|----------|----------------|
| Status   | ✅ **Pass**     |

📸 **Screenshot Placeholder:** `Screenshot_04_Tenable_AfterRemediation_Pass.png`

---

## 🔐 Security Rationale

### Why This Matters
If UAC allows standard users to elevate their privileges by supplying administrator credentials, it introduces a **high-risk path for privilege escalation**, especially if credentials are leaked or reused.

### Compliance Alignment

| Framework       | Control Reference                              |
|------------------|------------------------------------------------|
| **DISA STIG**     | WN10-SO-000255                                 |
| **HIPAA**         | §164.308(a)(3)(ii)(B) – Access control         |
| **NIST 800-53**   | AC-6 – Least Privilege                         |
| **PCI DSS**       | 7.1 – Restrict access based on business need   |

---

## 🧼 Cleanup (Optional)

After testing:

- Delete the Azure resource group:
```bash
az group delete --name vm-lab-uac --yes --no-wait
```

- Remove any credentials from Tenable scan settings  
- Shut down and deallocate any unused Azure VMs

---

## 📎 Appendix: PowerShell Commands

| Purpose                        | Command |
|--------------------------------|---------|
| Simulate vulnerability         | `Set-ItemProperty -Path HKLM:\...\System -Name ConsentPromptBehaviorAdmin -Value 5` |
| Remediate vulnerability        | `Set-ItemProperty -Path HKLM:\...\System -Name ConsentPromptBehaviorAdmin -Value 2` |
| Verify registry value          | `Get-ItemProperty -Path HKLM:\...\System -Name ConsentPromptBehaviorAdmin` |
| Enable remote PowerShell       | `Set-ItemProperty -Path HKLM:\...\System -Name LocalAccountTokenFilterPolicy -Value 1` |

---

✅ **Lab Complete**  
You’ve now documented and resolved the `WN10-SO-000255` vulnerability using best practices for authenticated scanning, PowerShell-based remediation, and compliance verification.

For additional STIG labs, see the `/labs/` directory in this repo.
