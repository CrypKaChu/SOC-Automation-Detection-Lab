# SOC Lab Setup: Core Infrastructure

# **Prerequisites**

## Hardware

- Minimum 32 GB RAM (recommended: 64 GB)
- Minimum 500 GB SSD storage
- CPU with virtualization support (Intel VT-x / AMD-V)

## Software Prerequisites

- **Hypervisor**: Proxmox VE 8.x
- **Operating System**:
    - Ubuntu Server 22.04 LTS (Wazuh, Suricata, n8n VMs)
    - Kali Linux ISO
    - Windows 10 ISO
- **Application**: OWASP Juice Shop (Docker or VM)

# Architecture

Logical Diagram

The lab utilises three distinct Linux Bridges to enforce network segmentation, isolating management traffic from simulated attack traffic.

```mermaid
graph TB
    Internet(["Internet"]) --> HomeRouter["Home Router"]
    HomeRouter --> ProxmoxHost
    HomeRouter -.->|"Wazuh Dashboard :443"| Laptop["Personal Laptop"]

    subgraph ProxmoxHost["Proxmox Host"]
        subgraph vmbr0["vmbr0 - WAN (DHCP)"]
            NAT["NAT Gateway"]
        end

        subgraph vmbr1["vmbr1 - SIEM (10.10.10.0/24)"]
            Wazuh["Wazuh Manager"]
            Suricata["Suricata IDS"]
        end

        subgraph vmbr2["vmbr2 - Targets (10.10.20.0/24)"]
            Win10["Windows 10"]
            JuiceShop["Juice Shop"]
        end

        subgraph vmbr3["vmbr3 - Attackers (10.10.30.0/24)"]
            Kali["Kali Linux"]
        end
    end

    NAT --> Wazuh
    NAT --> Kali
    Kali -->|"Attacks"| Win10
    Kali -->|"Attacks"| JuiceShop
    Win10 -->|"Logs"| Wazuh
    Suricata -.->|"SPAN Port Mirror"| vmbr2
```

**Network Configuration Matrix**

| **Purpose** | **Bridge** | Subnet | Role |
| --- | --- | --- | --- |
| WAN / Internet access | vmbr0 | DHCP (home router) | External access and updates |
| SIEM network | vmbr1 | 10.10.10.1/24 | Management and SOAR communication |
| Targets network | vmbr2 | 10.10.20.1/24 | Protected assets and monitoring segment |
| Attackers network | vmbr3 | 10.10.30.1/24 | Isolated adversarial segment |

**Asset IP Reference**

| VM | Bridge(s) | IP Address(es) | Role |
| --- | --- | --- | --- |
| Wazuh | vmbr0, vmbr1, vmbr2 | DHCP, 10.10.10.10, 10.10.20.5 | SIEM |
| Suricata | vmbr0, vmbr1, vmbr2 | DHCP, 10.10.10.20, 10.10.20.6 | IDS/IPS |
| Windows 10 | vmbr2 | 10.10.20.10 | Target (Windows) |
| OWASP Juice Shop | vmbr2 | 10.10.20.20 | Target (Web App) |
| Kali Linux | vmbr0, vmbr3 | DHCP, 10.10.30.10 | Attacker |

Compute Resource Allocation

| **VM** | **vCPU** | **RAM** | **Disk** | **Role** |
| --- | --- | --- | --- | --- |
| **Wazuh Manager** | 4 | 8 GB | 50 GB | Central SIEM and Log Aggregator |
| **Suricata IDS** | 2 | 4 GB | 20 GB | Network IDS/IPS |
| **n8n SOAR** | 2 | 4 GB | 20 GB | Automation Engine (Optional) |
| **Windows 10** | 2 | 4-8 GB | 40 GB | Endpoint Target |
| **Kali Linux** | 2 | 4 GB | 20 GB | Attack Simulation Host |

# Installation Procedures

## 01 - Proxmox Network Bridges

Navigate to Node → System → Network → Create → Linux Bridge and define the following virtual switches. Ensure “Bridge ports” remains empty to maintain internal isolation.

| Name | IPv4/CIDR | Description |
| --- | --- | --- |
| vmbr1 | 10.10.10.1/24 | SIEM Management Segment |
| vmbr2 | 10.10.20.1/24 | Targets Segment |
| vmbr3 | 10.10.30.1/24 | Attackers Segment |

> 💡Tip: After clicking **Apply Configuration**, SSH into Proxmox or open shell on Proxmox web UI and run `ip a` to confirm the bridges are active.
> 

## 02 - Wazuh & Suricata Deployment

Assign three network interfaces to each Ubuntu (Wazuh and Suricata) instance to ensure multi-segment visibility.

Navigate **VM → Hardware → Add → Network Device** and select the bridge.

### Network Interface Mapping

1. **ens18 (vmbr0)**: Internet access for updates.
2. **ens19 (vmbr1)**: Management interface for Wazuh/n8n.
3. **ens20 (vmbr2)**: Monitoring and data collection interface.

### Wazuh

Disable cloud-init network management:

```bash
sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg << 'EOF'
network: {config: disabled}
EOF
```

Static Network Configuration (Netplan)

Apply the following configuration to `/etc/netplan/99-static.yaml` on Wazuh VMs.

```yaml
network:
  version: 2
  ethernets:
    ens18:               # WAN
      dhcp4: true
    ens19:               # SIEM Management
      addresses: [10.10.10.10/24]
    ens20:               # Target Subnet
      addresses: [10.10.20.5/24]
```

```bash
sudo netplan apply
```

Install Wazuh

```bash
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

Open required ports:

```bash
sudo ufw allow 22/tcp       # SSH
sudo ufw allow 443/tcp      # Dashboard
sudo ufw allow 1514/tcp     # Agent communications
sudo ufw allow 1515/tcp     # Agent registration
sudo ufw allow 55000/tcp    # Wazuh API
sudo ufw enable
```

Access dashboard: `https://<wazuh-eth0-ip>` 

### Suricata

Apply the following configuration to `/etc/netplan/99-suricata-static.yaml` on Suricata VMs.

```yaml
network:
  version: 2
  ethernets:
    ens18:                   # WAN
      dhcp4: true
    ens19:                   # Suricata
      addresses: [10.10.10.20/24]
    ens20:                   # Target Subnet
      addresses: [10.10.20.6/24]
```

**Install Suricata**:

```bash
sudo add-apt-repository ppa:oisf/suricata-stable -y
sudo apt-get install -y suricata suricata-update
sudo suricata-update
```

**Suricata Promiscuous Mode**

Enable the monitoring interface to capture all traffic traversing the target segment for Deep Packet Inspection (DPI).

```bash
# On Suricata VM
sudo ip link set ens20 promisc on

# Persist configuration across reboots
sudo tee /etc/networkd-dispatcher/routable.d/promisc << 'EOF'
#!/bin/bash
ip link set ens20 promisc on
EOF
sudo chmod +x /etc/networkd-dispatcher/routable.d/promisc
```

## 03 - Agent Deployment

In the Wazuh dashboard: Agent Management → Summary → Deploy new agent:

Deploy the Wazuh agent to target machines by specifying the Manager's receiver IP (`10.10.20.5`). and define a unique identifier for the agent.

Windows 10 (PowerShell as Admin):

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.12.0-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='10.10.20.5' WAZUH_AGENT_NAME='windows10-lab' 
```

Start the agent:

```powershell
NET START WazuhSvc
```

OWASP Juice Shop:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.12.0-1_amd64.deb && sudo WAZUH_MANAGER='10.10.20.5' WAZUH_AGENT_NAME='JuiceShop-Target' dpkg -i ./wazuh-agent_4.12.0-1_amd64.deb
```

Start the agent:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Suricata

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.12.0-1_amd64.deb && sudo WAZUH_MANAGER='10.10.20.5' WAZUH_AGENT_NAME='Suricata-Sensor' dpkg -i ./wazuh-agent_4.12.0-1_amd64.deb
```

Start the agent:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

---

# **🔧 Configuration Details**

**Suricata (`/etc/suricata/suricata.yaml`)**

```bash
# Monitoring interface (vmbr2 NIC)
af-packet:
  - interface: ens20
    cluster-id: 99
    cluster-type: cluster_flow
    defrag: yes

# Target network definition
vars:
  address-groups:
    HOME_NET: "[10.10.20.0/24]"
    EXTERNAL_NET: "!$HOME_NET"

# EVE JSON output
outputs:
  - eve-log:
      enabled: yes
      filename: /var/log/suricata/eve.json
```

---

## Verification

Execute the following tests to confirm correct network logic and tool integration:

1. **Connectivity Test**: From Kali (`10.10.30.10`), ping the Windows Target (`10.10.20.10`).
    - **Expected Result**: Success. Traffic should flow from the Attacker segment to the Target segment.
2. **Isolation Test**: From Kali, attempt to ping the Wazuh Manager (`10.10.10.10`).
    - **Expected Result**: Failure. The SIEM Management segment must remain isolated from the Attacker segment.
3. **IDS Visibility**: On the Suricata VM, monitor the capture interface: `sudo tcpdump -i ens20`. Perform an `nmap` scan from Kali to the Target.
    - **Expected Result**: Traffic between the Attacker and Target should be visible to Suricata via the SPAN/Mirror port.

---

# Troubleshooting

- **"No Route to Host"**:
    - Verify YAML indentation in Netplan configurations; syntax errors will prevent interface activation.
- **Wazuh Dashboard Accessibility**:
    - Verify the service status using `sudo wazuh-control info` and ensure firewall rules allow traffic on Port 443.
- **Log Ingestion Issues:**
    - Confirm that the Suricata `eve.json` path in the Wazuh `ossec.conf` accurately reflects the file's directory: `/var/log/suricata/eve.json`..

---

# Future Enhancements

## n8n SOAR (Planned)

- **Specs:** 2 CPU | 4 GB RAM | 20 GB Disk | NIC: vmbr1 only
- Purpose: Automated incident response.