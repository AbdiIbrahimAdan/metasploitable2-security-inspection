# RPC Security Assessment – Metasploitable 2

## 1. Assessment Overview

- Target: Metasploitable 2
- Target IP: 192.168.56.102
- Attacker: Kali Linux
- Port: TCP 111
- Service: rpcbind
- Tool: Nmap 7.991
- Assessment type: Authorized security assessment in an isolated VirtualBox lab

## 2. Objective

Identify the RPC service running on the target and enumerate associated RPC programs and network services.

## 3. Methodology

Service detection:

nmap -sV -p 111 $TARGET

RPC enumeration:

nmap -p 111 --script rpcinfo $TARGET

## 4. Results

Port 111 was found open, running rpcbind version 2.

RPC enumeration identified:

| RPC Program | Service | Port |
|---|---|---|
| 100000 | rpcbind | 111 TCP/UDP |
| 100003 | NFS | 2049 TCP/UDP |
| 100005 | mountd | 34050 UDP, 46531 TCP |
| 100021 | nlockmgr | 55345 TCP, 58072 UDP |
| 100024 | status | 36040 UDP, 53574 TCP |

## 5. Security Findings

### Finding 1: Exposed RPC service

TCP port 111 is accessible on the target. Exposed RPC services can reveal information about network services and infrastructure.

### Finding 2: NFS service discovery

RPC enumeration identified NFS on port 2049, indicating that network file-sharing functionality is available.

### Finding 3: Mount service exposure

The mountd service was also identified, indicating that the server provides NFS mount-management functionality.

## 6. Potential Security Impact

If RPC and NFS services are not properly restricted, unauthorized clients may be able to discover network shares or access files.

The actual impact depends on NFS export permissions, client restrictions, and access controls. These have not yet been verified.

## 7. Recommendations

- Restrict RPC access to trusted network segments.
- Disable unnecessary RPC services.
- Review NFS export configurations.
- Restrict NFS mounts to authorized clients.
- Apply security updates to outdated services.
- Monitor RPC and NFS network activity.

## 8. Conclusion

RPC enumeration successfully identified rpcbind and several associated services, including NFS and mountd.

The discovery of NFS on port 2049 provides an opportunity for further security assessment.

No exploitation or modification of target files was performed during this stage.

## 9. Assessment Status

- Completed: RPC service identification and enumeration.
- Pending: NFS export enumeration and permission assessment.
- Environment: Isolated VirtualBox cybersecurity lab.
