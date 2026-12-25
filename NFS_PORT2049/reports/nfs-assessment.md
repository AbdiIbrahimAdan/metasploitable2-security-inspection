# NFS Security Assessment – Metasploitable 2

## 1. Assessment Overview

- Target: Metasploitable 2
- Target IP: 192.168.56.102
- Attacker: Kali Linux
- Port: TCP 2049
- Service: Network File System (NFS)
- Tool: Nmap 7.991

## 2. Objective

Identify the NFS service and investigate whether network file-sharing exports are exposed.

## 3. Methodology

Service detection:

nmap -sV -p 2049 $TARGET

NFS export enumeration:

nmap -p 2049 --script nfs-showmount $TARGET

## 4. Results

- TCP port 2049 is open.
- Nmap identified NFS versions 2–4.
- The nfs-showmount scan did not return export information.
- NFS export permissions have not yet been verified.

## 5. Potential Security Impact

Exposed NFS services may allow unauthorized clients to discover or access network file shares if export permissions are improperly configured.

## 6. Recommendations

- Restrict NFS access to trusted clients.
- Review export permissions.
- Disable unnecessary NFS versions.
- Restrict NFS traffic using firewall rules.
- Monitor access to NFS services.

## 7. Assessment Status

NFS service detection completed.
Export enumeration pending.
No exploitation or modification of remote files performed.
