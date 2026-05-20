# Driver

> **OS:** Windows
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Windows box rooted via default web credentials (`admin:admin`) on a printer-admin portal, then SCF-file + Responder to capture an SMB hash from the print-spooler workflow, evil-winrm for shell, and a printer-driver privesc.

## Foothold

Default credentials `admin:admin` got into the management interface.

The portal accepted a printer share via SCF/.URL files — by uploading one pointing at the attacker host and waiting for the printer-driver process to access it, Responder captured an NTLM hash for `tony` (`liltony`).

```
rpcclient $> enumdomusers
user:[Administrator] rid:[0x1f4]
user:[DefaultAccount] rid:[0x1f7]
user:[Guest] rid:[0x1f5]
user:[tony] rid:[0x3eb]
```

Cracked the hash and used `evil-winrm` to land an interactive shell on the box (ports 5985/5986).

## Privilege Escalation

Used the Print Spooler / driver workflow to escalate. Added a malicious printer driver:

```powershell
Add-Printer -PrinterName "RICOH_PCL6" -DriverName 'RICOH PCL6 UniversalDriver V4.23' -PortName 'lpt1:'
```

<!-- TODO: source notes do not document the full PrintNightmare-style exploitation steps -->

## Lessons learned

- When the next step depends on **another user triggering your attack**, pair SCF files with Responder to harvest hashes passively.
- Once you have valid Windows credentials, try `evil-winrm` against 5985/5986 before anything heavier.
- `evil-winrm`'s built-in `upload` command and `menu` are easy to forget but very useful inside a session.
