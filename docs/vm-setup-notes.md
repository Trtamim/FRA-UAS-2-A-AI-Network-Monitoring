# VM setup notes (Tamim)

Date: 31.12.2026. These notes describe how the 5G test network was brought up on my laptop and which problems had to be solved. They may help other members with a similar Windows laptop.

## Environment

| Item | Value |
|---|---|
| Host | Windows 11, Intel i7-13700H, 16 GB RAM |
| Virtualization | VirtualBox 7.2.24 |
| Guest | Ubuntu 26.04.1 LTS Desktop |
| RAM / disk | 8 GB / 50 GB (dynamic) |
| vCPU | 1 at the moment, see problem 1 |
| Network | NAT, virtio-net, VM address 10.0.2.15 (same as `HOST_IP_ADDRESS` in `build-files/open5gs.env`) |
| Docker / Compose | 29.10.2 / 5.8.1 |

All packages from the README are installed in the VM.

## Problems and solutions

1. **VM froze on a black screen while booting.** The VirtualBox log shows `VT-x is not available` and `Snail execution mode is active`: the Windows hypervisor is running, so VirtualBox cannot use VT-x directly. With 4 vCPUs the VM froze several times, with 2 vCPUs it froze once in two starts, with 1 vCPU every start has worked so far. The README recommends 4 cores, so this still has to be improved.
2. **Ubuntu installer very slow and failing downloads.** The mirror `de.archive.ubuntu.com` delivered only about 100 kB/s. Solution: install without network and use `archive.ubuntu.com` afterwards.
3. **No IPv4 address after the offline installation.** The connection only had a link-local address. Solution:
   ```bash
   nmcli c m netplan-enp0s3 ipv4.method auto
   nmcli c up netplan-enp0s3
   ```

## Result

The UERANSIM scenario from the template runs with 14 containers. The UE registers, gets a PDU session and reaches 8.8.8.8 through the UPF with 0 % packet loss.

- `docs/images/sprint2/tamim-basic.png`: containers and ping from the UE
- `docs/images/sprint2/tamim-registration-log.png`: subscriber and UE registration log
- `docs/images/sprint2/tamim-wireshark-ngap-pfcp-gtp.png`: NGAP, PFCP and GTP messages
