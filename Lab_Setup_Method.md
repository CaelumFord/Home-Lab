# Method:

## Introduction:

This methodology document outlines the step-by-step deployment, configuration, and integration process for the Wazuh SIEM home lab environment, spanning hypervisor network setup, endpoint provisioning, and telemetry validation.


## Phase 1: Hypervisor & Virtual Network Provisioning:

### VirtualBox Configuration:

Oracle VirtualBox Version 7.2.4 was downloaded from https://www.virtualbox.org/. Navigate to the Network tab in the dropdown menu on the left hand side of the VirtualBox UI and add a new internal NAT Network (10.0.2.0/24) called "SOC_Lab". Set DHCP to enabled to automatically assign VMs with IP Addresses across the Nat Network. 

Note: The Network tab is not visible unless the settings menu is set to "Expert" instead of "Basic".

<img width="1535" height="862" alt="Screenshot 2026-11-27 154616" src="https://github.com/user-attachments/assets/78b202a6-993b-46f8-8a53-25a85f5bd96c" />

### VM Provisioning:

Download the ISO Files for each of the following Operating Systems:
- "Microsoft Windows Server 2022 Standard Edition" as the vulnerable endpoint - https://www.microsoft.com/en-gb/evalcenter/download-windows-server-2022
- Any Microsoft Windows version for the analyst's workstation (I used "Microsoft Windows 11 Pro") - https://www.microsoft.com/en-gb/software-download/windows11
- "Ubuntu 26.04.1 LTS" to host the SIEM Manager (Wazuh) - https://releases.ubuntu.com/resolute/
- "Parrot Security 7.1 (Echo)" to act as the attacking node - https://parrotsec.org/download/

Note: Do not download the "Home Edition" of the Microsoft Windows Server 2022 ISO file or manually upgrade it to the "Standard Edition". The Home edition does not allow for Active Directory capabilities.


For the Attacking Node, click "New Machine" in the Machines tab and name it "Parrot Machine". Set the "ISO Image" to the file path for the downloaded Parrot ISO. Assign it a reasonable amount of RAM and cores (RAM = 4096 MB, Cores = 4).


<img width="1201" height="816" alt="Screenshot 2026-11-27 164358" src="https://github.com/user-attachments/assets/360a86cb-d270-479a-9dda-5bf6718aa8e7" />


For the Analyst Workstation, click "New Machine" in the Machines tab and name it "Windows Machine". Set the "ISO Image" to the file path for the downloaded Windows 11 Pro ISO. Assign it a reasonable amount of RAM and cores (RAM = 4096 MB, Cores = 2).


<img width="1086" height="812" alt="Screenshot 2026-11-27 164317" src="https://github.com/user-attachments/assets/8e099389-b776-4aa2-b54c-ded4af784914" />


For the Vulnerable Endpoint, click "New Machine" in the Machines tab and name it "Windows Server". Set the "ISO Image" to the file path for the downloaded Windows Server ISO. Assign it a reasonable amount of RAM and cores (RAM = 2048 MB, Cores = 1).


<img width="1091" height="797" alt="Screenshot 2026-11-27 164236" src="https://github.com/user-attachments/assets/14edba87-bef2-40f1-b42f-4583d4a03639" />


For the SIEM Manager, click "New Machine" in the Machines tab and name it "Ubuntu Server". Set the "ISO Image" to the file path for the downloaded Ubuntu ISO. Assign it a reasonable amount of RAM and cores (Wazuh is quite RAM intensive) (RAM = 12036 MB, Cores = 4).


<img width="1093" height="762" alt="Screenshot 2026-11-27 170629" src="https://github.com/user-attachments/assets/b3309c97-9ac5-4369-bc1e-fd0a25a3b2f1" />


Note: Promiscuous mode allows for VMs to view each others traffic and should be set to Allow All. This is needed to use tools like Wireshark to intercept packets sent between VMs. 




{{{{{ Set up shared folders to allow for Copy and Paste. }}}}





## Phase 2: Core SIEM Deployment (Wazuh Manager):

### OS Setup:

### Wazuh Installation:

### Service Verification:


## Phase 3: Endpoint Enrollment & Log Shipping (Windows Server):

### Agent Development:

### Manager Registration:

### Telemetry Configuration:


## Phase 4: Attack Simulation & Detection Engineering:

### Threat Modeling:

### Execution:

### Telemetry Validation:






