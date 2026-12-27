# Remote access with Tailscale

The lab can be managed from another network through Tailscale, a private VPN. Remote Desktop and the Proxmox web page are not exposed to the internet.

## How it works

The lab router joins the Tailscale network and advertises the lab subnet. A laptop signed in to the same Tailscale account can then reach every lab device by its normal address, without installing Tailscale on each one.

## Setup

1. **Router admin page:** under Applications > Tailscale, enable Tailscale and link it to the account.
2. **Router admin page:** turn on Advertise LAN Subnets. Leave the WAN subnet and exit node options off.
3. **Tailscale admin console:** on the Machines page, open the menu for the router, choose Edit subnet routes, and approve the lab subnet.
4. **Laptop:** install the Tailscale app, sign in with the same account, and confirm that subnet routes are turned on.

## Pi-hole on remote devices

In the Tailscale admin console, on the DNS page, Pi-hole is added as a custom nameserver and Override DNS servers is turned on. The laptop then uses Pi-hole on any network.

The tradeoff is that the laptop depends on the lab for DNS. If the lab is offline, disconnecting Tailscale restores normal lookups.

## Verify

Run in Command Prompt on the laptop, while connected to a different network from the lab.

```
ping <lab-router-ip>
nslookup doubleclick.net
```

- Replies from the router confirm that the subnet route works.
- An answer of `0.0.0.0` confirms that Pi-hole is blocking the ad domain.
- The Proxmox web page also loads at `https://<proxmox-ip>:8006`.

## Security choices

- The sign-in account uses two-factor authentication.
- No router ports are forwarded for remote access.
- Router, VPN, firewall, and address changes are made on-site, to avoid being locked out.
