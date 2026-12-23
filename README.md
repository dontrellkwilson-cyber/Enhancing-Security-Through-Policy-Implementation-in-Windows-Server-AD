# Enhancing Security Through Policy Implementation in Windows Server AD

<p align="center">
  <strong>Group Policy Enforcement, Password & Account Lockout Hardening, File System Auditing, and Microsoft Defender Antivirus Controls</strong>
</p>

---

## Objective

The objective of this lab was to strengthen **ABC Tech's** Windows Server Active Directory (AD) security posture by implementing **Group Policy Object (GPO)** controls on **`ZYWIN01`**.

The workflow included enforcing a stronger domain password and account lockout policy, enabling file system auditing, and configuring centralized Microsoft Defender Antivirus scanning and signature-update policies.

## Skills Demonstrated

- Active Directory Group Policy administration (`Default Domain Policy` and `gpupdate`)
- Password length and account lockout hardening
- Advanced Audit Policy Configuration (`Audit File System`)
- Microsoft Defender Antivirus policy enforcement via ADMX templates
- Risk-based endpoint scanning and signature update scheduling
- Security policy documentation

## Lab Environment

| Component | Details |
|---|---|
| Domain Controller | `ZYWIN01` (Windows Server AD) |
| Active Directory Domain | `mycompany.com` |
| Group Policy Object | `Default Domain Policy` |
| Scenario Organization | ABC Tech |

## Tools Used

| Tool | Purpose |
|---|---|
| **Server Manager** | Accessed Group Policy Management |
| **Group Policy Management Editor** | Configured password, account lockout, audit, and Microsoft Defender Antivirus policies |
| **Windows PowerShell** | Forced immediate policy updates using `gpupdate` |

## Scenario

In this lab, I acted as a cybersecurity specialist at **ABC Tech**. Following recent security incidents that exposed gaps in password management, auditing, and malware protection, ABC Tech issued new directives to harden its Windows Server Active Directory infrastructure.

My responsibilities were to:

1. Enforce a minimum password length of **12 characters** and account lockout controls (**6 failed attempts**, **25-minute duration**).
2. Enable **file system auditing** to monitor object access activities.
3. Configure **Microsoft Defender Antivirus** settings for downloads, removable drives, and pre-scan security intelligence updates.
4. Establish scheduled **quick scans every 5 hours** and **full system scans on Sundays**.

---

## Hands-On Walkthrough

### Part 1: Configure Password and Account Lockout Policies

On `ZYWIN01`, I opened **Server Manager → Tools → Group Policy Management**, right-clicked **Default Domain Policy** under `mycompany.com`, and selected **Edit**.

I navigated to `Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy` and configured:

| Policy Setting | Configured Value |
|---|---|
| **Minimum password length** | `12` characters |

Next, under **Account Lockout Policy**, I configured:

| Policy Setting | Configured Value |
|---|---|
| **Account lockout threshold** | `6` invalid logon attempts |
| **Account lockout duration** | `25` minutes |

I then ran `gpupdate` in PowerShell to apply the changes immediately:

```powershell
gpupdate
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/2150f2e8-82b5-4df8-a2b1-d8c13404e547" width="550" alt="Windows Server security policy configuration, screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/6c674ffc-bda2-4b57-b999-06e73ec96517" width="550" alt="Windows Server security policy configuration, screenshot 2"/>
  <img src="https://github.com/user-attachments/assets/ecf1c0a6-82fa-4bc5-8feb-6ba6b46e2253" width="550" alt="Windows Server security policy configuration, screenshot 3"/>
  <img src="https://github.com/user-attachments/assets/9129add0-cbda-4330-b1d4-fa66fa8e51c1" width="550" alt="Windows Server security policy configuration, screenshot 4"/>
</p>

---

### Part 2: Enable File System Auditing

In **Group Policy Management Editor**, I navigated to:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Advanced Audit Policy Configuration
                └── Audit Policies
                    └── Object Access
```

I opened **Audit File System**, checked **Configure the following audit events**, selected **Success** and **Failure**, clicked **OK**, and ran `gpupdate` in PowerShell.

<p align="center">
  <img src="https://github.com/user-attachments/assets/10c39983-6487-44ca-9c94-d76c23377977" width="550" alt="Windows Server Group Policy configuration, screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/663f66d0-5061-4757-aad2-4e8de16c3835" width="550" alt="Windows Server Group Policy configuration, screenshot 2"/>
</p>

---

### Part 3: Configure Microsoft Defender Antivirus Policies

In **Group Policy Management Editor**, I navigated to:

```text
Computer Configuration
└── Policies
    └── Administrative Templates
        └── Windows Components
            └── Microsoft Defender Antivirus
```

Under **Real-time Protection**, I configured:

| Policy Setting | Configured Value |
|---|---|
| **Scan all downloaded files and attachments** | `Enabled` |

Under **Scan**, I configured:

| Policy Setting | Configured Value |
|---|---|
| **Check for the latest virus and spyware security intelligence before running a scheduled scan** | `Enabled` |
| **Scan removable drives** | `Enabled` |
| **Specify the interval to run quick scans per day** | `Enabled` (`5`) |
| **Specify the scan type to use for a scheduled scan** | `Enabled` (`Full system scan`) |
| **Specify the day of the week to run a scheduled scan** | `Enabled` (`Sunday`) |

Finally, I ran `gpupdate` in PowerShell to enforce all updated policies across the domain.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e47d06a5-a8eb-498d-b420-837ba7c38d49" width="550" alt="Windows Server Group Policy configuration, screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/a5eb7e8d-823c-4309-b41a-1b1b277f8734" width="550" alt="Windows Server Group Policy configuration, screenshot 2"/>
  <img src="https://github.com/user-attachments/assets/3efef359-efbe-4915-9906-ff29f5c92809" width="550" alt="Windows Server Group Policy configuration, screenshot 3"/>
  <img src="https://github.com/user-attachments/assets/969a6ce7-5597-4dad-a1b5-6b899dfb7de6" width="550" alt="Windows Server Group Policy configuration, screenshot 4"/>
  <img src="https://github.com/user-attachments/assets/2af7f276-6fc4-4805-aa1f-36684b0d041f" width="550" alt="Windows Server Group Policy configuration, screenshot 5"/>
  <img src="https://github.com/user-attachments/assets/003b927b-ba1c-464e-8914-ac3b820588c6" width="550" alt="Windows Server Group Policy configuration, screenshot 6"/>
  <img src="https://github.com/user-attachments/assets/ebcac879-8d1b-401f-832f-4e07971000b3" width="550" alt="Windows Server Group Policy configuration, screenshot 7"/>
</p>

## Key Takeaways

- Raising the minimum password length to **12 characters** and enforcing a **6-attempt / 25-minute lockout** significantly reduces susceptibility to brute-force and password-spraying attacks.
- Enabling **Audit File System** at the GPO level establishes domain-wide monitoring readiness; in practice, it is paired with NTFS auditing entries on sensitive folders to generate Event ID `4663` logs.
- Checking for the latest security intelligence before scheduled scans, scanning downloads and removable media, and pairing frequent quick scans with weekly Sunday full scans provides layered, predictable endpoint protection.

## Conclusion

This scenario demonstrated how centralized Group Policy settings in Windows Server Active Directory enforce baseline security controls across authentication, auditing, and anti-malware protection to align infrastructure with organizational security directives.
