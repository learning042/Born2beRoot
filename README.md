*This project has been created as part of the 42 curriculum by tpinto-v.*

# Born2beRoot

## Description

Born2beRoot is a system-administration project focused on virtualization and the setup of a secure Linux server. The goal is to create a virtual machine in VirtualBox, install a minimal Debian system (no graphical interface) and configure it following strict rules: encrypted LVM partitions, SSH on port 4242, a firewall with only that port open, a strong password policy, a restricted `sudo` configuration, and a `monitoring.sh` script that broadcasts system information every 10 minutes.

This repository does not contain the virtual machine. It contains this `README.md`, which documents the concepts, the design decisions, the configuration procedures, the monitoring script and the submission requirements, and the `signature.txt` file with the SHA-1 hash of the virtual disk.

## Instructions

This repository documents the setup; it is not an installable application. To reproduce the project:

1. Create a VM in VirtualBox and install the latest stable Debian (no graphical interface), with encrypted LVM partitions (see section 3).
2. Configure SSH, the firewall, the users and groups, the hostname, the `sudo` rules and the password policy (sections 5, 6, 7 and 9).
3. Create `monitoring.sh` and schedule it with `cron` (section 8).
4. With the VM powered off, compute the SHA-1 of the `.vdi` file and save it in `signature.txt` (section 10).

At the root of the repository, submit only `README.md` and `signature.txt`. Never include the virtual machine disk.

## Project description

### Overview of the choices

- **Operating system:** Debian (latest stable, no testing/unstable) with VirtualBox. Debian is the option recommended for people new to system administration, has a huge package repository and AppArmor already enabled by default. Rocky Linux would be a good choice for enterprise-style servers, but its setup (SELinux, firewalld) is more complex. The detailed comparisons are in Table 7 (Debian vs. Rocky Linux), Table 5 (AppArmor vs. SELinux), Table 9 (UFW vs. firewalld), Table 8 (NAT vs. Bridged Adapter) and Table 3 (VirtualBox vs. UTM).
- **Partitioning:** encrypted partitions with LUKS and LVM on top, following the structure of the subject's example: an unencrypted `/boot`, and logical volumes for `/` (root), swap and `/home`, all inside the encrypted device (see section 3 and Figure 4).
- **Security policies:** AppArmor running at startup; UFW active with only port 4242 open; SSH on port 4242 with root login disabled; a strict `sudo` configuration (3 attempts, custom error message, input/output logs in `/var/log/sudo/`, TTY required and restricted `secure_path`); a strong password policy (30-day expiration, 2-day minimum, 7-day warning, `pam_pwquality` rules).
- **User management:** besides `root`, a user with my login that belongs to the `sudo` and `user42` groups; hostname equal to my login ending with `42`.
- **Services installed:** `openssh-server`, `ufw`, `libpam-pwquality` and `cron` (for the monitoring script). No graphical server was installed.

For the step-by-step setup I also followed two community guides [1], [2].

### 1. Virtual machine

A virtual machine (VM) is software that emulates a physical computer. It runs on a host (the physical computer that provides the real hardware: CPU, RAM, disk and network) and uses a hypervisor to share those resources among one or more isolated guest machines [3], [4]. In this way, many different guest machines can live on the same physical host.

#### 1.1. Pros and cons

| Pros | Cons |
|---|---|
| Runs several operating systems on the same physical computer. | Is less efficient and slower than a dedicated physical computer. |
| Provides secure, isolated environments for testing and development. | Running many VMs on one host can cause unstable performance if the hardware requirements are not met. |
| Is a safe place to experiment without affecting the host system. | |
| Makes it possible to run older operating systems and applications. | |
| Makes backup and restoration of a whole system state easy. | |

**Table 1: Pros and cons of virtual machines [5]**

#### 1.2. Some use cases

The most visible use is the public cloud: a third-party company rents out virtualized hardware over the internet [6]. VMs are also used in private and hybrid clouds and, in general, as virtual servers [7]. Compared with physical servers, they trade some raw performance for flexibility, scalability and lower costs [5].

#### 1.3. Types of VMs: process and system

VMs are classified by what they virtualize (not to be confused with the type 1 and type 2 hypervisors of the next section):

- **Process VM**: runs a single program on top of a host operating system and hides the details of the underlying hardware and OS, so the program behaves the same everywhere. The Java Virtual Machine is the classic example: the same Java program runs on any system that has a JVM.
- **System VM**: virtualizes a whole machine, so each guest runs its own complete operating system. It needs a hypervisor to share the host's resources.

#### 1.4. Hypervisor and its types

A hypervisor, or virtual machine monitor (VMM), is the software that creates and manages VMs. It translates the requests of the virtual resources into requests to the physical ones, which separates the guest's software from the host's hardware [4].

Hypervisors are also classified into two types, which should not be confused with the VM types above: process and system VMs describe what is virtualized, while type 1 and type 2 describe where the hypervisor runs. Both types create system VMs. What changes is who controls the hardware:

- **Type 1 (bare metal)**: the hypervisor is installed directly on the hardware and works like a minimal operating system whose only job is to run VMs. There is no other OS in between, so the VMs reach the hardware with little overhead. It is the usual choice for servers and data centers. Examples: VMware ESXi and Xen.
- **Type 2 (hosted)**: the hypervisor is an ordinary application that runs on a normal host operating system (Windows, macOS, Linux). When a VM needs the hardware, the request goes through the hypervisor and then through the host OS, which adds a layer. In exchange, it is easy to install and use on a personal computer. Examples: VirtualBox (used in this project) and VMware Workstation.

Read the figure from the bottom to the top: each box rests on the one below it. In type 1, the hypervisor sits directly on the hardware; in type 2, the host OS sits between the hardware and the hypervisor.

**Figure 1: Type 1 and type 2 hypervisors. In type 1 the hypervisor controls the hardware; in type 2 the host operating system does, and the hypervisor is just one of its applications.**

```text
TYPE 1 — BARE METAL                 TYPE 2 — HOSTED
┌──────────────┐ ┌──────────────┐   ┌──────────────┐ ┌──────────────┐
│ VM 1         │ │ VM 2         │   │ VM 1         │ │ VM 2         │
│ Apps         │ │ Apps         │   │ Apps         │ │ Apps         │
│ Guest OS     │ │ Guest OS     │   │ Guest OS     │ │ Guest OS     │
└──────────────┘ └──────────────┘   └──────────────┘ └──────────────┘
┌──────────────────────────────┐   ┌──────────────────────────────┐
│ Hypervisor (e.g. ESXi)       │   │ Hypervisor (e.g. VirtualBox) │
│ controls hardware directly   │   │ runs as an application       │
└──────────────────────────────┘   └──────────────────────────────┘
┌──────────────────────────────┐   ┌──────────────────────────────┐
│ Hardware                     │   │ Host operating system        │
└──────────────────────────────┘   │ controls the hardware        │
                                   ├──────────────────────────────┤
                                   │ Hardware                     │
                                   └──────────────────────────────┘
```

| Feature | Type 1 (bare metal) | Type 2 (hosted) |
|---|---|---|
| Runs on | Directly on the hardware | On top of a host operating system |
| Who controls the hardware | The hypervisor | The host operating system |
| Overhead | Lower | Higher (extra host OS layer) |
| Installation | Dedicated machine, more complex setup | Like any other application |
| Typical use | Servers, data centers and clouds | Personal computers, testing and learning |
| Examples | VMware ESXi, Xen | VirtualBox, VMware Workstation |

**Table 2: Type 1 vs. type 2 hypervisors**

#### 1.5. VirtualBox vs. UTM

The subject allows VirtualBox, or UTM when VirtualBox cannot be used (typically on Apple Silicon Macs). Both are type 2 hypervisors and both are free.

| Feature | VirtualBox | UTM |
|---|---|---|
| Host systems | Windows, Linux, macOS on Intel (recent versions also run on Apple Silicon, but only with ARM guests) | macOS (Intel and Apple Silicon), iOS |
| Guest architecture | Mainly x86/amd64 (same as the host) | Can run ARM natively on Apple Silicon and emulate other architectures (slower) |
| Based on | Its own hypervisor (Oracle) | QEMU, with Apple's virtualization framework when the architecture matches |
| Disk file of the VM | `.vdi` | `.qcow2` |
| Best suited for | Most PCs and Intel Macs | Apple Silicon Macs |

**Table 3: VirtualBox vs. UTM**

### 2. Security

#### 2.1. Access Control

Access control models decide who can access which resource [8]. The two models that matter here are MAC and DAC [9], [10].

##### 2.1.1. Access Control Models

- **Mandatory Access Control (MAC)**: a centrally defined security policy determines and enforces who or what can access a resource (for example, a file or a directory). Individual users and resource owners cannot override these restrictions. It is a non-discretionary model, commonly used in high-security environments such as military, government and classified systems.

**Figure 2: Mandatory Access Control (MAC)**

```text
Central security policy
          │
          ▼
   Access decision
          │
          ▼
     User / process ──requests──▶ Resource
          │                         │
          └──── policy enforced ────┘
```

- **Discretionary Access Control (DAC)**: the owner of a resource decides who is allowed to access it and which actions they can perform.

**Figure 3: Discretionary Access Control (DAC)**

```text
Resource owner
      │ sets permissions
      ▼
 Access decision ◀── user / process requests access
      │
      ▼
   Resource
```

##### 2.1.2. DAC vs. MAC

| DAC | MAC |
|---|---|
| Permissions are controlled by resource owners. | Permissions are controlled by a centrally defined security policy. |
| Owners can grant or revoke access to their resources. | Resource owners cannot override mandatory security restrictions. |
| Traditionally relies on users, groups and file permissions. | Relies on security policies, labels and contexts. |
| Users with appropriate permissions can modify access rights (e.g., with `chmod`). | Only authorized administrators can modify the security policy. |
| Example: traditional Linux file permissions. | Example: SELinux and other MAC frameworks. |

**Table 4: DAC vs. MAC**

##### 2.1.3. MAC Frameworks

On Linux, MAC is implemented through Linux Security Modules (LSM) [11]:

- **SELinux (Security-Enhanced Linux)**: enforces a security policy at the kernel level, based on labels (security contexts) attached to processes, files and ports [12].
- **AppArmor**: enforces application-specific security profiles, based on file paths.

The subject requires AppArmor to be running at startup on Debian, and SELinux on Rocky Linux.

| Feature | AppArmor | SELinux |
|---|---|---|
| Used by default on | Debian, Ubuntu | RHEL, Rocky Linux, Fedora |
| How it identifies resources | By file path | By label (security context) |
| Policy | One profile per application | System-wide policy with types and roles |
| Learning curve | Lower | Higher, but more granular |
| Check the status | `aa-status` | `sestatus` |

**Table 5: AppArmor vs. SELinux**

#### 2.2. Kernel Crash Dumping

Kdump (Kernel Dump) is a Linux kernel crash-dumping mechanism: when the kernel crashes, it captures the memory image of the crashed kernel so it can be analyzed later for debugging and troubleshooting. It is available on both Debian and Rocky Linux, although its configuration may vary depending on the distribution and installation, and in some cases extra configuration is required. The subject does not require setting up Kdump on Rocky.

#### 2.3. su and sudo

The `root` user has the highest level of privilege, with unrestricted access to all files, commands and resources on the system [13].

`su` stands for "substitute user" (or "switch user") and lets you change to another user from the current session. Its syntax is `su [option] [username]`; if no username is given, it defaults to `root`. For instance, `su -` switches to `root` and `su - wil` switches to the user `wil` (the examples in this document use `wil` as the login, as in the subject). The option `-` starts a login shell, which means the new session gets the target user's environment and home directory, as if that user had just logged in [14].

`sudo` stands for "superuser do" (or "substitute user do"). It runs a single command as another user without changing your identity, as `su` does. Since you must put `sudo` before every command that needs privileges and authenticate with your own password, there is less risk of doing something harmful by accident. An example is `sudo apt install vim` (on distributions that use `apt`). To run a command as a user other than `root`, use `-u`, as in `sudo -u wil whoami`. You can also start an interactive login shell with `-i`: `sudo -i` for `root`, or `sudo -u wil -i` for `wil`.

The section about the `sudo` policies required by the subject comes later in this document (Section 9.1).

### 3. Partitions

A disk is usually divided into partitions using the MBR or GPT scheme [15]. These schemes are limited: the number of partitions is restricted and, to give more space to a partition, you may have to repartition (or even reformat) the disk. LVM (Logical Volume Manager) appeared as a solution to that problem [16], [17].

LVM is a storage management framework that abstracts the physical storage into logical volumes, which can be created, resized and removed without touching the physical layout. Using the device mapper Linux kernel framework, its current version, LVM2, groups existing storage devices into pools and allocates logical units from the combined space as needed [18].

LVM components:

1. **Physical Volumes (PV)**: physical disks or partitions initialized for use by LVM.
2. **Volume Groups (VG)**: pools made of one or more physical volumes.
3. **Logical Volumes (LV)**: virtual partitions carved from a VG, which can span multiple physical volumes.

The subject also requires the partitions to be encrypted. This is done with LUKS (Linux Unified Key Setup, the standard disk encryption format on Linux; the decrypted device appears under `/dev/mapper`, with a name such as `sda5_crypt`): the partition is encrypted first, and LVM is created on top of the encrypted device. This is what the `lsblk` example of the subject shows (`sda5`, then `sda5_crypt`, then the logical volumes). There is also a video that explains these concepts [19].

The same `lsblk` example has two more partitions that are outside the encrypted layer:

- `sda1`, mounted on `/boot`, is not encrypted: the bootloader has to read the kernel and the initial RAM disk before the passphrase can be asked, so they must be readable without it.
- `sda2`, with only `1K`, is an extended partition. With the MBR scheme a disk has at most four primary partitions, so an extended partition works as a container for logical partitions, and `sda5` (the first logical partition) lives inside it.

**Figure 4: Layers of an encrypted LVM setup (based on the partitioning example of the subject)**

```text
Disk sda
  └── Partition sda5
       └── Encrypted device (LUKS): sda5_crypt
            └── Physical Volume (PV)
                 └── Volume Group (VG)
                      ├── Logical Volume root  → mounted on /
                      ├── Logical Volume swap  → [SWAP]
                      └── Logical Volume home  → mounted on /home
```

The logical volumes of the figure have different roles:

- **`/` (root):** the root of the file system. It holds the operating system, the installed programs and the configuration files (`/etc`, `/usr`, `/var`...). Without it the system does not start.
- **`swap`:** disk space that the system uses as extra memory when the RAM is full, moving the pages that are not being used to the disk. It is slower than RAM, so it works as a safety net and not as a replacement. It is mounted as `[SWAP]` instead of a directory, because it is not a file system with files: the kernel uses it directly. Being inside the encrypted device also protects the data that goes to the disk.
- **`/home`:** the personal files and settings of the users. Keeping it separate means that the system can be reinstalled or its volume filled up without losing or affecting the users' data, and that its size can be controlled on its own.

### 4. Package manager

A package manager is software that automates the installation, upgrade, configuration and removal of software packages on a system. It manages dependencies (other software that a package relies on) and resolves conflicts, so there is no need to download and install everything manually [20].

On Debian, the two common tools are `dpkg` (low-level) and `apt` (high-level). On Rocky Linux, they are `rpm` (low-level) and `dnf` (high-level). On Debian you can also install `aptitude`, which has some extra features compared to `apt`.

#### 4.1. APT vs. Aptitude

| APT | Aptitude |
|---|---|
| Command line only | Command line and TUI (interactive interface) |
| Installed by default on Debian | Must be installed separately |
| The dependency resolver gives one solution or fails | The resolver can offer alternative solutions (including removals and downgrades) |
| Cannot explain why a package is installed | Can explain why a package is installed or cannot be installed (`why`, `why-not`) |
| Can only hold a package | Can hold a package or forbid a specific version |

**Table 6: APT vs. Aptitude [21], [22]**

For more details, see the manual pages [23], [24] and the Debian aptitude manual [25].

#### 4.2. Debian vs. Rocky Linux

| Feature | Debian | Rocky Linux |
|---|---|---|
| Origin | Community project, independent | Community rebuild, binary-compatible with Red Hat Enterprise Linux (RHEL) |
| Package tools | `dpkg`, `apt` (and `aptitude`) | `rpm`, `dnf` |
| Default MAC | AppArmor | SELinux |
| Default firewall front-end | None enabled by default (UFW is available in the repositories and is the one used here) | firewalld |
| Releases | Stable release roughly every two years, with long community support | Follows RHEL major releases, with a very long support cycle (up to about 10 years) |
| Advantages | Easier for beginners, huge package repository, lightweight | Enterprise-oriented, strong security defaults, stable and predictable for servers |
| Disadvantages | Older package versions in stable | More complex setup (SELinux, firewalld), smaller community for desktop-style needs |
| Used here | Yes | No |

**Table 7: Debian vs. Rocky Linux**

### 5. SSH

SSH (Secure Shell) is a network protocol that lets you send commands to another computer remotely and securely, by encrypting the communication and authenticating the connection between the devices [26], [27]. Before it existed, administrators relied on tools such as Telnet, which transmit passwords and commands in plain text, visible to anyone on the network.

By default, the SSH server listens on TCP port 22 (Transmission Control Protocol, a reliable, connection-oriented transport protocol [28]), right between port 21 (FTP) and port 23 (Telnet). A port is a numbered channel that directs the traffic to a specific service running on a machine. Since port 22 is where SSH is expected, it is one of the first things firewalls and security teams control when managing remote access.

After the client connects to the port, this is what happens [29]:

1. Both sides negotiate which encryption algorithms to use.
2. They perform a Diffie-Hellman key exchange: each side generates a private value and shares only the corresponding public value. Using the other side's public value, both compute the same shared secret without it ever crossing the network. That secret is used to encrypt the rest of the session. During this exchange the server sends its host key (a public key) and signs the exchange with the matching private key, which proves that it is the real server.
3. The client checks the fingerprint of the host key against the record it has stored (in `~/.ssh/known_hosts`). On the first connection there is no record, so the client asks you to confirm it; if the key changes later, the client warns you.
4. The client authenticates, with a password or with a key pair. Public-key algorithms such as RSA [30] are used for the server's identity and for key-based authentication.

#### 5.1. Use cases

- Remote administration of servers through a terminal, the use in this project.
- Secure file transfer with `scp` and `sftp`.
- Tunneling and port forwarding, to reach services through an encrypted channel.
- Git over SSH, to authenticate against remote repositories without typing a password.

#### 5.2. Installing and using SSH on Debian

The most common implementation is OpenSSH (from the OpenBSD project) [31], [32]. To install the server:

```bash
sudo apt install openssh-server
```

To check the state of the service:

```bash
sudo service ssh status
```

The subject requires SSH to run on port 4242. For that, edit `/etc/ssh/sshd_config`, find `#Port 22` and change it to `Port 4242` (remember to remove the `#`, which comments the line out). You can use `nano` (`sudo nano /etc/ssh/sshd_config`), `vim` or any other editor; root privileges are needed.

`sshd` is the Secure Shell Daemon (a daemon is a program that runs in the background, waiting for requests): the process that listens for and handles incoming SSH connections. We edit `sshd_config` and not `ssh_config` because the VM works as the server, and not as the client [33].

The subject also requires disabling SSH login as `root`. In the same file, find `#PermitRootLogin prohibit-password` and change it to `PermitRootLogin no`. Then restart the service so the changes are applied:

```bash
sudo service ssh restart
```

##### 5.2.1. Connecting to the VM using NAT

By default, VirtualBox often uses NAT for the VM's network adapter. In this mode, the VM is behind a virtual network, so the host cannot directly connect to it using its IP address. Instead, we configure a port forwarding rule in VirtualBox (`Settings` -> `Network` -> `Advanced` -> `Port Forwarding`).

For example, configure the following rule:

- Host port: `4241`
- Guest port: `4242`

The host port can be any free port. Using a different port makes it easier to distinguish between the host and the VM.

Then connect with:

```bash
ssh <VM_user>@localhost -p 4241
```

The `-p` option selects a custom port. The client connects to port `4241` of the host; VirtualBox forwards that traffic to port `4242` of the VM, where `sshd` is listening.

**Figure 5: NAT with port forwarding: the host reaches the VM only through the forwarded port**

```text
┌─ Host (physical computer) ────────────────────────────────────────────────────┐
│                                                                               │
│  ┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐ │
│  │ Terminal of host   │ ──▶ │ VirtualBox NAT     │ ──▶ │ VM                 │ │
│  │ ssh user@localhost │     │ port forwarding    │     │ IP 10.0.2.15       │ │
│  │ -p 4241            │     │ host 4241 → 4242   │     │ sshd on port 4242  │ │
│  │                    │     │                    │     │ (private network)  │ │
│  └────────────────────┘     └────────────────────┘     └────────────────────┘ │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘

VM → Internet:      ✓ goes out through the host (e.g., apt)
Other devices → VM: ✗ the VM is hidden behind NAT
```

##### 5.2.2. Alternative: Bridged Adapter

Another way to connect to the VM is to use Bridged Adapter instead of NAT. This option is available in VirtualBox under `Settings` -> `Network` -> `Attached to`.

In this mode, the VM behaves like another device connected to the same physical network as the host. It receives its own IP address, usually through DHCP. Unlike NAT, no port forwarding rule is required.

To find the VM's IP address, run:

```bash
hostname -I
```

Alternatively, use:

```bash
ip -4 addr
```

Look for the IPv4 address assigned to the network interface connected to the bridged adapter. The address depends on the network's configuration and DHCP server. For example, a network might assign an address such as `10.11.123.45`, `192.168.1.20` or `172.16.0.10`. These are examples of private IP address ranges, not fixed addresses or requirements.

Then connect directly to the VM using its IP address and the SSH server's port:

```bash
ssh <VM_user>@<VM_IP> -p 4242
```

For example:

```bash
ssh user@192.168.1.20 -p 4242
```

In this case:

- The client connects directly to the VM's IP address.
- The connection uses port `4242`, where `sshd` is listening.
- No port forwarding rule is necessary.
- Other devices on the same network may also connect to the VM, provided that network routing and firewall rules allow it.

**Figure 6: Bridged Adapter: the VM is one more device on the physical network, with its own IP**

```text
┌─ Physical network (example: 192.168.1.0/24) ───────────────────────────────────┐
│                                                                                │
│                ┌────────────────────────────────────┐                          │
│                │ Router / switch                    │                          │
│                │ gives an IP to each device (DHCP)  │                          │
│                └────────────────────────────────────┘                          │
│            ↕                      ↕                       ↕                    │
│  ┌──────────────────┐   ┌───────────────────┐   ┌──────────────────┐           │
│  │ Host             │   │ VM                │   │ Other device     │           │
│  │ IP 192.168.1.10  │   │ IP 192.168.1.20   │   │ IP 192.168.1.30  │           │
│  │                  │   │ sshd on port 4242 │   │                  │           │
│  └──────────────────┘   └───────────────────┘   └──────────────────┘           │
│                                                                                │
│  ssh user@192.168.1.20 -p 4242 works from the host and from the other devices. │
└────────────────────────────────────────────────────────────────────────────────┘
```

Unlike the NAT example, the connection does not go through a host port. The VM has its own IP address on the network.

##### 5.2.3. Choosing between the two methods

- *NAT with port forwarding:* useful when you only need to connect to the VM from the host. The host connects to `localhost` using the forwarded port.
- *Bridged Adapter:* useful when you want the VM to behave like a separate device on the network and be accessible directly through its IP address.

| Feature | NAT + port forwarding | Bridged Adapter |
|---|---|---|
| IP of the VM | Private, behind VirtualBox (e.g., `10.0.2.15`) | Own IP on the physical network (DHCP) |
| Reached from the host | `localhost` + forwarded port (`4241`) | VM's IP + port `4242` |
| Reached from other devices | No | Yes, if routing and firewalls allow it |
| Port forwarding rule | Required | Not required |
| VM reaches the Internet | Yes, through the host | Yes, through the router |
| Typical use | Only the host connects to the VM | VM behaves like a separate machine on the network |

**Table 8: NAT vs. Bridged Adapter**

Both methods allow SSH connections to the VM on port `4242`. The difference is how the network connection reaches the VM.

### 6. Firewall

A firewall is a network security device or software that monitors, filters and controls incoming and outgoing network traffic based on security rules. It inspects data packets and compares them with predefined rules to decide whether to allow or block them. The rules can be based on factors such as source and destination IP addresses, ports and protocols [34], [35], [36].

The subject asks for `firewalld` on Rocky Linux and `UFW` on Debian, so we follow the instructions for UFW, since Debian is used here. UFW (Uncomplicated Firewall) is a simpler front-end for writing firewall rules: it is easier to use than `firewalld`, with less advanced features (such as zones), but it is not less secure by itself, since both manage the same kernel packet filtering.

Install UFW with `sudo apt install ufw`. The subject says that only port `4242` must be open, since it is used by SSH. Allow it before enabling the firewall, so you do not cut your own SSH connection, and then check the result:

```bash
sudo ufw allow 4242
sudo ufw enable
sudo ufw status
```

By default, UFW denies all incoming traffic and allows all outgoing traffic, so allowing port 4242 is enough to leave it as the only open port, while the VM can still reach the internet (for example, to run `apt`). You can check these defaults with `sudo ufw status verbose`, which shows `Default: deny (incoming), allow (outgoing)`.

| Feature | UFW | firewalld |
|---|---|---|
| Full name | Uncomplicated Firewall | Firewall daemon |
| Purpose | Simple front-end to make firewall rules easy to write | Dynamic firewall manager with support for network zones |
| Default distributions | Ubuntu (also available on Debian) | RHEL, Rocky Linux, CentOS, Fedora |
| Backend | iptables or nftables | nftables (iptables in older versions) |
| Rule model | Simple list of allow/deny rules per port or service | Zones with different trust levels, each with its own services and ports |
| Configuration tool | `ufw` | `firewall-cmd` (CLI), `firewall-config` (GUI) |
| Open a port | `ufw allow 4242` | `firewall-cmd --permanent --add-port=4242/tcp` |
| Apply changes | Rules are applied immediately and persist | Runtime and permanent configurations are separate: `--permanent` saves, `--reload` loads |
| Check status | `ufw status` | `firewall-cmd --list-all` |
| Learning curve | Low | Medium |
| Best suited for | Simple servers and personal machines | Complex setups with several networks or interfaces |

**Table 9: Comparison between UFW and firewalld**

### 7. User and group management

Linux identifies users and groups internally by numbers, not by names [37]. A UID (User ID) identifies a user and a GID (Group ID) identifies a group. The names are just labels mapped to those numbers (in `/etc/passwd` and `/etc/group`). Each user has one primary group (usually a group with the same name as the user, created automatically) and can belong to any number of secondary groups, which are the ones managed with the commands below.

| Command | Description |
|---|---|
| `sudo adduser <username>` | Create a new user (also creates its home directory and asks for a password). It is the friendly Debian wrapper around the lower-level `useradd`. |
| `sudo addgroup <groupname>` | Create a new group. Like `adduser`, it is a friendly wrapper around the lower-level `groupadd`. |
| `sudo adduser <username> <groupname>` | Add an existing user to a group. The user must log out and in again for the change to apply to the current session. |
| `sudo deluser <username> <groupname>` | Remove a user from a specific group (the user itself is not deleted). |
| `sudo deluser --remove-home <username>` | Delete a user and its home directory. |
| `sudo delgroup <groupname>` | Delete a group (it must not be the primary group of any user). |
| `getent group <groupname>` | Show a group's entry (name, GID and members), useful to check that it exists and who belongs to it. |
| `groups <username>` | List the groups a user belongs to. |
| `id <username>` | Show the UID, GID and all groups of a user. |
| `sudo passwd <username>` | Change a user's password. |

**Table 10: Commands to manage users and groups**

#### 7.1. The user and the user42 group

The subject requires, besides `root`, a user whose name is your login (here, `wil` is used as the example) that belongs to two groups: `sudo` and `user42`. Note that `user42` is the name of a group, not of a user. On Debian the `sudo` group already exists; `user42` has to be created:

```bash
sudo addgroup user42
sudo adduser wil user42
sudo adduser wil sudo
getent group user42
```

During the peer review you will be asked to create a new user and assign it to a group, which uses exactly these commands.

#### 7.2. Hostname

The hostname of the VM must be your login ending with `42` (for example, `wil42`), and you will have to change it during the peer review:

```bash
sudo hostnamectl set-hostname wil42
```

Also update the old name in `/etc/hosts` (the line with `127.0.1.1`), and reboot (or log in again) to see the new name in the prompt. Check it with `hostnamectl` or `hostname`.

#### 7.3. Notes

**Why `getent`?** The name comes from "get entries": it gets an entry from the system databases (users, groups, etc.), in the order configured in `/etc/nsswitch.conf`. For local groups it is the same as reading `/etc/group`, but `getent` is more reliable because it does not require knowing where the data is stored. Its output has the format `name:x:GID:members`, for example:

```text
sudo:x:27:wil
```

Here `sudo` is the group name, `x` means the group password is not used, `27` is the GID, and `wil` is the list of members (separated by commas). If the group does not exist, nothing is printed.

**`groups` vs. `id`:** `groups` only lists group names. `id` also shows the numbers, which is useful to know the primary group:

```text
uid=1000(wil) gid=1000(wil) groups=1000(wil),27(sudo),1001(user42)
```

Here `gid` is the primary group, and `groups` lists all of them (primary and secondary).

**Why `adduser`?** `adduser` is a higher-level, friendlier command built on top of the low-level `useradd` [38]. With `useradd` you have to pass every option yourself (home directory, shell, password...). `adduser` does it for you with sensible defaults: it creates the home directory, creates the user's primary group and asks for the password interactively.

### 8. Monitoring script and cron

The subject asks for a script, `monitoring.sh`, written in `bash`, that shows information about the system on all terminals at startup and every 10 minutes. These are the commands used to build it [39], [40]:

| Command | Description |
|---|---|
| `uname` | Short for "Unix name". Prints system information. Without options it is the same as `-s` (kernel name); `-a` prints everything. You can check the options of every command with `--help` and with the manual pages (`man`). |
| `grep [pattern] [file]` | Stands for g/re/p (global, regular expression, print). Searches a file (or a stream) for lines that match the pattern and prints them. |
| `wc [file]` | Word count. Without options it prints the number of lines (`-l`), words (`-w`) and bytes (`-c`). It also counts the lines of a pipe, as in `... \| wc -l`. |
| `free` | Displays the total amount of free and used physical and swap memory, as well as the buffers and caches used by the kernel. The information is read from `/proc/meminfo`. The option `--mega` shows the values in MB (decimal) and `--mebi` (or `-m`) in MiB (binary); see the section about units. |
| `df` | Disk free: reports file system disk space usage. The option `--block-size=SIZE` (short form `-B`) chooses the unit: `-BMB` shows the sizes in MB (decimal) and `-BM` (or `-m`) in MiB (binary); see the section about units. |
| `awk [options] 'pattern {action}'` | The name comes from its creators: Alfred Aho, Peter Weinberger and Brian Kernighan (Bell Labs, 1977). It reads text line by line, splits each line into columns, and lets you select, filter or calculate with those columns. The `pattern` selects which lines to process and the `action` is what is done with them. |
| `lscpu` | Displays information about the CPU architecture, such as the number of sockets (physical processors). |
| `vmstat [options] [delay [count]]` | Shows virtual memory statistics, including the percentage of CPU time spent idle (column `id`). `vmstat 1 2` takes two samples, one second apart. |
| `tail [options] [file]` | Outputs the last part of files (the last 10 lines by default). |
| `who` | Shows who is logged on. `who -b` shows the time of the last system boot. |
| `lsblk` | Lists block devices (except RAM disks). Used here to detect whether LVM is in use. |
| `ss` | Dumps socket statistics, similar to `netstat` but with more TCP and state information. |
| `users` | Prints the names of the users currently logged in. |
| `hostname` | Shows or sets the system's host name. With `-I` it prints the IP addresses. |
| `ip [object]` | Shows and manipulates routing, network devices, interfaces and tunnels. Here the object is `link`, which shows the network devices (and their MAC addresses). |
| `journalctl` | Queries the journal of systemd, the suite that runs as the first process (PID 1) and manages the system's background services. Here it is used to count the commands executed with `sudo`. |
| `wall` | "Write all": sends a message to the terminals of all logged users. |

**Table 11: Commands used in the monitoring script**

#### 8.1. Units: MB vs. MiB

The script prints sizes of memory and disk, so it has to be clear about what "MB" and "GB" mean, because two systems of prefixes are in use:

- Decimal (SI) prefixes: kilo, mega, giga... are powers of 1000. For example, 1 MB is $10^6$ bytes.
- Binary (IEC) prefixes: kibi, mebi, gibi... are powers of 1024. For example, 1 MiB is $2^{20}$ bytes.

Why 1024? Computers work in binary, and memory is addressed in powers of two, so memory sizes are naturally powers of two. Since $2^{10} = 1024$ is close to 1000, for a long time 1024 bytes were called "a kilobyte". Why 1000? The SI prefixes always mean powers of ten, and manufacturers of disks and SSDs sell the capacity in decimal units. To remove the ambiguity, the IEC created the binary prefixes (KiB, MiB, GiB) in the late 1990s.

| Unit | Symbol | Bytes | System |
|---|---|---:|---|
| Megabyte | MB | $10^6 = 1,000,000$ | Decimal (SI) |
| Mebibyte | MiB | $2^{20} = 1,048,576$ | Binary (IEC) |
| Gigabyte | GB | $10^9 = 1,000,000,000$ | Decimal (SI) |
| Gibibyte | GiB | $2^{30} = 1,073,741,824$ | Binary (IEC) |

**Table 12: Decimal and binary units**

The difference grows with the prefix: 1 GiB is about 7.4% larger than 1 GB. That is why a disk sold as 500 GB appears as roughly 466 GiB in the tools that count in powers of 1024.

The tools of the script can print in both systems:

| Tool | Decimal (MB, GB) | Binary (MiB, GiB) |
|---|---|---|
| `free` | `--mega`, `--giga` | `--mebi` (or `-m`), `--gibi` (or `-g`) |
| `df` | `--block-size=MB`, `--block-size=GB` | `--block-size=M` (or `-m`), `--block-size=G` |

**Table 13: Options to choose the unit**

For `df`, the option that chooses the unit is `--block-size=SIZE` (short form `-B`). `SIZE` is a number (1 by default) followed by a unit: `M`, `G`... mean powers of 1024 (MiB, GiB), while `MB`, `GB`... mean powers of 1000. So `--block-size=MB` shows everything in MB, and `-m` is just a shortcut for `--block-size=1M`. `-BMB` is the short form of `--block-size=MB`.

The options `-h` and `-H` ("human readable") are not the same thing: they choose a different unit for each line (powers of 1024 for `-h`, of 1000 for `-H`), and `-h` prints `M` and `G` even though they mean MiB and GiB. Since every line may have its own unit, they are not suitable for summing values in a script. Also, a fixed unit larger than needed is rounded up: with `--block-size=G`, a file system that uses 6.6 GiB is shown as `7G`, so a smaller unit such as MB is more precise.

The important rule is never to mix the systems: the unit in the label must be the one used in the calculation. The script below uses the decimal system everywhere (`free --mega`, `df -BMB` and `/ 1000`), so the labels `MB` and `GB` are correct. The percentages do not depend on the unit.

The example of the subject writes `MB` and `Gb` without saying which system it uses, so either one is acceptable as long as the label matches the calculation (note that a lowercase `b` means bit, so `Gb` would be gigabits and `GB` is the correct label). To get the binary version, change `--mega` to `--mebi`, `-BMB` to `-BM`, `/ 1000` to `/ 1024` and the labels `MB` and `GB` to `MiB` and `GiB`.

The final script is the following:

```bash
#!/bin/bash

# Architecture of the OS and kernel version
arch=$(uname -a)

# Physical and virtual processors
cpu_physical=$(lscpu | awk '/^Socket\(s\):/ {print $2}')
cpu_virtual=$(grep -c "^processor" /proc/cpuinfo)

# Units: decimal everywhere (MB and GB are powers of 1000)
# See the section "Units: MB vs. MiB"

# RAM (in MB)
ram_total=$(free --mega | awk '$1 == "Mem:" {print $2}')
ram_used=$(free --mega | awk '$1 == "Mem:" {print $3}')
ram_pct=$(free --mega | awk '$1 == "Mem:" {printf("%.2f", $3 / $2 * 100)}')

# Disk: only real devices ("^/dev/"), without /boot.
# df -BMB(--block-size=MB) prints in MB (1000^2 bytes); the total is converted to GB
disk_used=$(df -BMB | grep "^/dev/" | grep -v "/boot" | awk '{used += $3} END {print used}')
disk_total=$(df -BMB | grep "^/dev/" | grep -v "/boot" | awk '{total += $2} END {printf("%.1f", total / 1000)}')
disk_pct=$(df -BMB | grep "^/dev/" | grep -v "/boot" | awk '{used += $3; total += $2} END {printf("%d", used / total * 100)}')

# CPU load: 100 - idle (column 15 of the last vmstat sample)
cpu_load=$(vmstat 1 2 |  tail -n 1  | awk '{printf("%.1f", 100 - $15)}')

# Last boot
last_boot=$(who -b | awk '$1 == "system" {print $3 " " $4}')

# LVM in use?
lvm_use=$(if [ "$(lsblk | grep -c "lvm")" -gt 0 ]; then echo yes; else echo no; fi)

# Active TCP connections (-t: TCP sockets, -a: all states)
tcp_conn=$(ss -ta | grep -c "ESTAB")

# Number of users logged in
users_log=$(users | wc -w)

# Network: IPv4 and MAC address
ip_addr=$(hostname -I | awk '{print $1}')
mac_addr=$(ip link | grep "link/ether" | awk '{print $2}')

# Number of commands executed with sudo
sudo_cmds=$(journalctl _COMM=sudo | grep -c "COMMAND")

printf '%s\n' \
"#Architecture: $arch" \
"#Physical CPU: $cpu_physical" \
"#vCPU: $cpu_virtual" \
"#Memory Usage: $ram_used/${ram_total}MB ($ram_pct%)" \
"#Disk Usage: ${disk_used}MB/${disk_total}GB ($disk_pct%)" \
"#CPU load: $cpu_load%" \
"#Last boot: $last_boot" \
"#LVM use: $lvm_use" \
"#TCP Connections: $tcp_conn ESTABLISHED" \
"#User log: $users_log" \
"#Network: IP $ip_addr ($mac_addr)" \
"#Sudo: ${sudo_cmds:-0} cmd"
```

#### 8.2. Crontab

`cron` is a background service (daemon) that runs commands or scripts automatically at times we define. The schedule is stored in a file called `crontab` (cron table). Since the script must run every 10 minutes, `cron` is the tool used to schedule it.

First, we open the `crontab` of `root` with:

```bash
sudo crontab -u root -e
```

- `crontab`: the command that manages the scheduled tasks.
- `-u root`: edit the crontab that belongs to `root`, so the script runs with root privileges (needed to read the journal with the sudo logs; `wall` itself does not require root).
- `-e`: open the file in a text editor. When we save and exit, `cron` loads the new schedule automatically.

At the end of the file, we add the line that schedules the script (with the real path of the file):

```text
*/10 * * * * sh /home/your_username/monitoring.sh | wall
```

**Figure 7: Fields of a crontab line**

```text
*/10   *     *          *       *            sh monitoring.sh
minute hour  day of     month   day of        command
             month              week
```

Each task is defined on a single line, with five time fields followed by the command:

- `m` (minute): 0 to 59.
- `h` (hour): 0 to 23.
- `dom` (day of month): 1 to 31.
- `mon` (month): 1 to 12.
- `dow` (day of week): 0 to 7 (both 0 and 7 mean Sunday).
- `command`: what will be executed.

An asterisk (`*`) means "any value". The `*/10` in the minute field means "every 10 minutes", so the script runs at minutes 0, 10, 20, 30, 40 and 50 of every hour, every day. The other four asterisks mean there is no restriction on hour, day, month or weekday.

To also run the script when the server starts, as the subject asks, add this second line:

```text
@reboot sh /home/your_username/monitoring.sh
```

Cron uses the system's clock and time zone to decide when to run each task. The output of the job (including errors) is sent by email to the owner of the crontab, unless it is redirected. To check that the task was saved, list the crontab with:

```bash
sudo crontab -u root -l
```

During the peer review you will have to stop the script without modifying it. Since the script is only started by `cron`, you can comment out (or remove) its lines in the crontab with `sudo crontab -u root -e`, or stop the service with `sudo systemctl stop cron`.

### 9. Policies

#### 9.1. sudo policies

The rules are described in the Red Hat documentation [41]. You can edit `/etc/sudoers` directly, but it is better to create a file in `/etc/sudoers.d/`: the changes are kept apart from the main file, which can be replaced when the system is updated. So, create a new file there:

```bash
sudo touch /etc/sudoers.d/sudo_config
```

(`sudo` ignores files in this directory whose names contain a `.` or end with `~`, so avoid those characters in the file name.)

`sudo` does not create a log directory by itself. The subject asks for the logs to be saved in `/var/log/sudo/`, so we create it:

```bash
sudo mkdir /var/log/sudo
```

We use `/var` because it is the standard location for dynamic data that changes frequently during normal system operation, such as logs, caches and temporary files (its main purpose is to store files that grow or are written to continuously, which allows the static system binaries in `/usr` to remain read-only).

Now edit the file so that it looks like this (I recommend `sudo visudo -f /etc/sudoers.d/sudo_config`, because `visudo` checks the syntax before saving: a typo in a sudoers file can lock you out of `sudo`):

```text
# Number of password attempts allowed before sudo gives up (default is 3)
Defaults  passwd_tries=3

# Message shown when the password is wrong (replace with your own text)
Defaults  badpass_message="Error, Invalid password!"

# Text log file: one line per sudo command (who, when, which command, from where)
Defaults  logfile="/var/log/sudo/sudo_config"

# Also record what the user types (log_input) and what the terminal prints (log_output)
Defaults  log_input, log_output

# Directory where those input/output recordings are stored
Defaults  iolog_dir="/var/log/sudo"

# sudo only works from a real terminal (TTY), so it is blocked from scripts, cron or remote tricks without a terminal
Defaults  requiretty

# PATH used for commands run with sudo, ignoring the user's own PATH (prevents running a fake binary placed in a user-controlled folder)
Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

Files in `/etc/sudoers.d/` should have the permissions `0440` (`sudo chmod 440 /etc/sudoers.d/sudo_config`); otherwise `sudo` may ignore or complain about them.

#### 9.2. Password policies

##### 9.2.1. Password expiration

First, edit `/etc/login.defs`. Find the lines with the variables below and change them like this:

```text
# Password aging controls:
#
#       PASS_MAX_DAYS   Maximum number of days a password may be used.
#       PASS_MIN_DAYS   Minimum number of days allowed between password changes.
#       PASS_WARN_AGE   Number of days warning given before a password expires.
#
PASS_MAX_DAYS   30
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```

This looks right, but it does not work for the users that already exist. As the manual page `man login.defs` says [42]:

> `PASS_MAX_DAYS`, `PASS_MIN_DAYS` and `PASS_WARN_AGE` are only used at the time of account creation. Any changes to these settings won't affect existing accounts.

To apply the policy to the existing users, including `root`, use:

```bash
sudo chage -M 30 -m 2 -W 7 <username>
```

`chage` stands for "change age". It is a command-line utility used to view and modify the password aging information of a user, which is stored in `/etc/shadow` (a file that only root can read; it stores the hashed passwords and the password aging information, and it was introduced to separate sensitive authentication data from `/etc/passwd`, which is readable by everyone and only holds basic account details, such as user names and home directories). The options map directly to the variables above: `-M` is the maximum number of days, `-m` the minimum and `-W` the warning period. Check the result with `sudo chage -l <username>`.

> **Order matters.** With a minimum of 2 days, `passwd` refuses to change a password that was changed less than 2 days ago. So change the passwords (see the end of the next section) **before** running `chage`, or temporarily set `-m 0`.

##### 9.2.2. Password strength (PAM)

The expiration rules in `/etc/login.defs` only control when a password must be changed. To control how strong a password must be, we use PAM (Pluggable Authentication Modules). PAM is the framework that Linux uses for authentication: programs such as `login`, `sudo`, `passwd` and `ssh` do not check passwords by themselves; they ask PAM, which runs the modules configured in `/etc/pam.d/`. This allows the security policy to be changed in one place without modifying each program.

The module that checks password strength is `pam_pwquality`, provided by the `libpam-pwquality` package. First, install it:

```bash
sudo apt install libpam-pwquality
```

Then edit `/etc/pam.d/common-password`, which holds the rules applied when a password is created or changed. Find the line that loads `pam_pwquality.so`, which by default only has `retry=3`:

```text
password requisite pam_pwquality.so retry=3
```

Replace it with:

```text
password requisite pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root
```

The subject has one rule that does not apply to the root password: the new password must differ from the previous password by at least 7 character changes (`difok`). All the other password quality rules apply to root as well.

This can be configured with a single `pam_pwquality` line. There is no need to create separate rules for root and normal users because `pam_pwquality` already handles the old-password comparison differently when root changes a password.

**How it works**

- When a normal user changes their own password, they must provide their old password. `pam_pwquality` can compare the old and new passwords and enforce `difok=7`.
- When root changes another user's password, root does not need to provide that user's old password. Therefore, the comparison required by `difok` cannot be performed.
- When root changes the root password, root is also not asked for the old password. Consequently, the comparison required by `difok` is not performed.
- `enforce_for_root` ensures that password quality failures are enforced when changing the root password. Without this option, root can normally set a password that fails the quality checks, even though warnings may be displayed.

**Structure of the line**

- `password`: the rule applies when a password is being set or changed.
- `requisite`: if the module rejects the password, the process fails immediately.
- `pam_pwquality.so`: the module responsible for checking password quality.

**Options of `pam_pwquality`**

- `retry=3`: the user has up to 3 attempts to enter a valid new password before the command fails.
- `minlen=10`: the password must have at least 10 characters. Since the credit values below are negative, they do not provide additional length bonuses.
- `ucredit=-1`: requires at least 1 uppercase letter. A negative value means "at least this many"; a positive value would give a bonus towards the minimum length.
- `lcredit=-1`: requires at least 1 lowercase letter.
- `dcredit=-1`: requires at least 1 digit.
- `maxrepeat=3`: no more than 3 identical consecutive characters are allowed (for example, `aaaa` is rejected).
- `reject_username`: the password cannot contain the user's name in a recognizable form.
- `difok=7`: requires at least 7 character changes between the old and new passwords. This comparison is only possible when the old password is available.
- `enforce_for_root`: makes password quality checks mandatory when changing the root password. Without it, root can normally bypass failed quality checks.

These rules are only checked when a password is changed. Passwords that were set before the configuration are not evaluated again. After applying the configuration, change the passwords with `passwd` (for normal users) and `sudo passwd root` (for root), as required by the subject.

**Testing the configuration**

1. **Normal user:** Change the password using `passwd`. Try a new password that differs from the old one by fewer than 7 character changes. It should be rejected by `difok`.
2. **Root resetting another user:** Use `sudo passwd username`. The old-password comparison is skipped because root does not need to provide the user's previous password. The other quality checks should still apply.
3. **Root password:** Use `sudo passwd root`. The other quality checks must be enforced because of `enforce_for_root`. The `difok` comparison is skipped because root is not asked for the previous password.
4. **Short passwords:** Try a password that does not meet the minimum length. It should be rejected for both normal users and root.

Keep a root session open while testing, since a mistake in this file can prevent passwords from being changed.

### 10. Submission: signature and snapshots

Only `README.md` and `signature.txt` are submitted to Git; the VM itself must **never** be placed in the repository. The signature is the SHA-1 hash of the virtual disk file (`.vdi` in VirtualBox), taken while the VM is powered off from the folder where the VM files are stored (such as `~/VirtualBox VMs/<vm_name>/`):

```bash
sha1sum <disk_file>.vdi | awk '{print $1}' > signature.txt
```

This saves only the 40-character hash in `signature.txt`, without the file name that `sha1sum` prints after it. The hash changes as soon as the VM is started again, so the disk file should be duplicated (or a backup copy kept) before the first boot after taking the signature. Each defense must start with no snapshots; a snapshot dedicated to the defense is created and deleted at its end. If the signature in the repository differs from the one of the VM, the grade is 0.

## Resources

### Bibliography

[1] "Born2beroot guide." [Online]. Available: https://noreply.gitbook.io/born2beroot  
[2] Chlimous, "42-born2beroot_guide." [Online]. Available: https://github.com/chlimous/42-born2beroot_guide  
[3] "What is a virtual machine?." [Online]. Available: https://www.vmware.com/topics/virtual-machine  
[4] "What is a hypervisor?." [Online]. Available: https://www.vmware.com/topics/hypervisor  
[5] "Physical vs. virtual servers." [Online]. Available: https://www.connectwise.com/blog/physical-vs-virtual-servers  
[6] "What is a public cloud?." [Online]. Available: https://www.vmware.com/topics/public-cloud  
[7] "What is server virtualization?." [Online]. Available: https://www.vmware.com/topics/server-virtualization  
[8] "Access control models." [Online]. Available: https://www.shkcorp.com/blog/access-control-models  
[9] "Mandatory access control." [Online]. Available: https://www.geeksforgeeks.org/ethical-hacking/mandatory-access-control/  
[10] "Difference between DAC and MAC." [Online]. Available: https://www.geeksforgeeks.org/computer-networks/difference-between-dac-and-mac/  
[11] "AppArmor vs. SELinux isolation." [Online]. Available: https://www.redhat.com/en/blog/apparmor-selinux-isolation  
[12] "What is SELinux?." [Online]. Available: https://www.redhat.com/en/topics/linux/what-is-selinux  
[13] "The difference between sudo and su." [Online]. Available: https://www.redhat.com/en/blog/difference-between-sudo-su  
[14] "What are login and non-login shells?." [Online]. Available: https://askubuntu.com/questions/155865/what-are-login-and-non-login-shells  
[15] "MBR vs GPT: understanding disk partitioning schemes." [Online]. Available: https://codefinity.com/blog/MBR-vs-GPT%3A-Understanding-Disk-Partitioning-Schemes  
[16] "An introduction to LVM concepts, terminology, and operations." [Online]. Available: https://www.digitalocean.com/community/tutorials/an-introduction-to-lvm-concepts-terminology-and-operations  
[17] "LVM." [Online]. Available: https://wiki.archlinux.org/title/LVM  
[18] "Overview of logical volume management." [Online]. Available: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/overview-of-logical-volume-management_configuring-and-managing-logical-volumes  
[19] LVM video tutorial. [Online Video]. Available: https://www.youtube.com/watch?v=Ap-S2faYjbA  
[20] "What is a package manager in Linux?." [Online]. Available: https://itsfoss.com/package-manager/  
[21] "Know the difference between apt and aptitude." [Online]. Available: https://blog.packagecloud.io/know-the-difference-between-apt-and-aptitude/  
[22] "APT vs. Aptitude." [Online]. Available: https://www.fosslinux.com/43884/apt-vs-aptitude.htm  
[23] "apt(8) manual page." [Online]. Available: https://man.archlinux.org/man/apt.8.en  
[24] "aptitude(8) manual page." [Online]. Available: https://linux.die.net/man/8/aptitude  
[25] "Aptitude user's manual." [Online]. Available: https://www.debian.org/doc/manuals/aptitude/ch02s04s05.en.html  
[26] "What is SSH?." [Online]. Available: https://www.cloudflare.com/learning/access-management/what-is-ssh/  
[27] "What is Secure Shell (SSH)?." [Online]. Available: https://duo.com/learn/what-is-secure-shell-ssh  
[28] "What is Transmission Control Protocol (TCP)?." [Online]. Available: https://www.geeksforgeeks.org/computer-networks/what-is-transmission-control-protocol-tcp/  
[29] "Introduction to SSH (Secure Shell) keys." [Online]. Available: https://www.geeksforgeeks.org/computer-networks/introduction-to-ssh-secure-shell-keys/  
[30] "RSA cryptosystem." [Online]. Available: https://en.wikipedia.org/wiki/RSA_cryptosystem  
[31] "OpenSSH." [Online]. Available: https://wiki.archlinux.org/title/OpenSSH  
[32] "SSH." [Online]. Available: https://wiki.debian.org/SSH  
[33] "OpenSSH." [Online]. Available: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-openssh  
[34] "What is a firewall?." [Online]. Available: https://www.cisco.com/site/us/en/learn/topics/security/what-is-a-firewall.html  
[35] "What is a firewall?." [Online]. Available: https://www.fortinet.com/resources/cyberglossary/firewall  
[36] "How does a firewall work?." [Online]. Available: https://www.fortinet.com/resources/cyberglossary/how-does-a-firewall-work  
[37] "User account UID and GID." [Online]. Available: https://www.redhat.com/en/blog/user-account-gid-uid  
[38] "What is the difference between adduser and useradd?." [Online]. Available: https://askubuntu.com/questions/345974/what-is-the-difference-between-adduser-and-useradd  
[39] "What is a TTY and how do I access a TTY?." [Online]. Available: https://askubuntu.com/questions/66195/what-is-a-tty-and-how-do-i-access-a-tty  
[40] "Printf examples." [Online]. Available: https://www.gnu.org/software/gawk/manual/html_node/Printf-Examples.html  
[41] "Managing sudo access." [Online]. Available: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-sudo-access_configuring-basic-system-settings  
[42] "login.defs(5) manual page." [Online]. Available: https://man.archlinux.org/man/core/shadow/login.defs.5.en  

### Use of AI

AI (Claude) was used as a support tool, not to replace my own work on the VM:

- **Review and correction of this report:** checking technical statements and correcting errors (for example, the UFW/firewalld "default distributions" row, the Debian default firewall row and the VirtualBox host systems row).
- **Explanations to understand concepts:** how AppArmor is checked on Debian, how the `pam_pwquality` options work (including why `difok` cannot be checked when root changes a password and what `enforce_for_root` does), the difference between `lscpu` and `/proc/cpuinfo` for counting physical CPUs, how `sha1sum` and `awk` produce the hash saved in `signature.txt`, and the difference between NAT with port forwarding and Bridged Adapter.
- **Formatting:** converting the report written in Typst to this `README.md`, and creating the diagrams (as text in the README and as Typst figures in the article).

The configuration of the virtual machine, the monitoring script and the explanations in the defense are my own responsibility, and I verified the commands in the VM before relying on them.
