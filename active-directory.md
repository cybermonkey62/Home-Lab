# Active Directory setup

How the `lab.internal` domain was built on a Windows Server 2025 virtual machine.

| Setting | Value |
|---|---|
| Server name | LAB-DC01 |
| Domain | `lab.internal` |
| Short (NetBIOS) name | `LAB` |
| Address | Static |
| DNS | Runs on LAB-DC01 and forwards internet lookups to Pi-hole |

`.internal` was chosen because it is reserved for private networks, so it will not clash with a public website.

## 1. Back up the virtual machine

Run in the Proxmox shell. Replace `<VMID>` with the ID of the virtual machine.

```bash
vzdump <VMID> --storage local --mode stop --compress zstd
```

The backup is saved on a different SSD from the main Windows disk.

## 2. Check the server name and address

Run in Terminal (Admin) on Windows Server. The name should be final and the address should be static before going further.

```powershell
hostname
ipconfig /all
```

## 3. Install the role

Run in Terminal (Admin) on Windows Server.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

## 4. Promote the server to a domain controller

Run in Terminal (Admin) on Windows Server. The server restarts when it finishes.

```powershell
Install-ADDSForest -DomainName "lab.internal" -DomainNetbiosName "LAB" -InstallDns
```

## 5. Verify

Run in Terminal (Admin) on Windows Server.

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName
Get-Service NTDS, DNS
net share
Get-DnsServerForwarder
nslookup google.com
```

Results:

- `lab.internal` resolves to LAB-DC01
- LAB-DC01 is listed as the domain controller
- `SYSVOL` and `NETLOGON` are shared
- The DNS forwarder is Pi-hole, and internet lookups work
