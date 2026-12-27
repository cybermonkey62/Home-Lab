# Troubleshooting log

Problems found while building the lab, with the cause and the fix.

## Domain controller promotion reports an unrecognized argument

**Symptom:** `Install-ADDSForest` failed its prerequisite check with "The specified argument 'DomainNetbiosName' was not recognized." After a restart and without that option, it failed the same way on `InstallDNS`.

**Investigation:** Both options are valid, so the command was not the cause. Reports of similar errors described running the promotion on a server that had already been promoted.

**Cause:** LAB-DC01 was already a domain controller.

**Fix:** No change was needed. DNS records, the domain controller listing, and the `SYSVOL` and `NETLOGON` shares confirmed that the domain was working.

**Lesson:** Check the current state of a server before running a setup command again.

## Proxmox page does not load over the VPN

**Symptom:** The laptop could not open the Proxmox web page from outside the lab network.

**Cause:** There were two problems. The laptop was signed in to the Tailscale website but did not have the Tailscale app installed, so it was not on the VPN. The address was also missing part of the full `https://<proxmox-ip>:8006` form.

**Fix:** Installed and connected the app, confirmed the route by pinging the lab router, then used the full address.

**Lesson:** Test the network path first, then the service.

## Pi-hole reports time sync permission errors

**Symptom:** Pi-hole's diagnosis page showed "Failed to set time during NTP sync" with insufficient permission.

**Cause:** Pi-hole runs in a container, which is not allowed to change the system clock. The Proxmox host manages the time.

**Fix:** In the Pi-hole web page, switched Settings from Basic to Expert, opened All settings, and turned off `ntp.sync.active` under Network Time Sync.
