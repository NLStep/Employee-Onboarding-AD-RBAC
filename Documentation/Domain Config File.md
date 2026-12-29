# Domain Configuration

- Domain name: NMG.com
- Domain Controller name: NMG-DC01
- Static IP: 192.168.12.200 (private lab network)
- Operating system: Windows Server 2019 Standard Evaluation
- Virtualization: Oracle VirtualBox (4 GB RAM, 1 CPU, 40 GB disk, Bridged Adapter)
- Date completed: 12/27/2026

## Issues and Fixes

**VM froze at startup**
- Problem: The VM got stuck on the Windows logo when it was set to 2 CPUs.
- Likely cause: VirtualBox showed that Hyper-V was active on my PC.
- Fix: I lowered the VM to 1 CPU, and Windows installed normally. I tried 2 CPUs again later and had the same trouble, so I kept it at 1.

**VM could not ping my PC**
- Problem: After I set the static IP, pings to my PC timed out with 100% loss.
- Cause: My PC's firewall was blocking them.
- Fix: I added a firewall rule that allows pings only from the VM. The next ping had 0% loss.

**Domain health check showed two failed tests**
- Problem: DFSREvent and SystemLog failed when I ran dcdiag.
- Likely cause: Both tests check recent event logs. I had just set up the domain and had to power off the VM after a freeze.
- Result: All the other tests passed, including Connectivity, Advertising, NetLogons, and Services.
