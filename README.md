# Born2beRoot
*This project has been created as part of the 42 curriculum by <login>.*

# Born2beRoot

## Description

Born2beRoot is a system-administration project focused on virtualization and the setup of a secure Linux server. This document presents the concepts, design decisions, configuration procedures, monitoring script, and submission requirements for the project.

### Project choices and comparisons

The project report uses **Debian** and **VirtualBox**. The detailed rationale and comparisons are included below: Debian vs. Rocky Linux, AppArmor vs. SELinux, UFW vs. firewalld, and VirtualBox vs. UTM. The setup also covers encrypted LVM partitions, SSH, firewall configuration, user/group management, sudo and password policies, and monitoring.

## Instructions

This repository documents the setup; it is not an installable application. Follow the setup and configuration instructions in the sections below. The monitoring script is `monitoring.sh`; its cron configuration is described in the monitoring section. At the repository root, submit `README.md` and `signature.txt` only. Do not include the virtual machine disk. Replace `<login>` above with your 42 login.

## Resources

The references used in the report are listed in the bibliography at the end. AI assistance was used to help organize and review the documentation; the configuration and project understanding should be verified and explained by the student during evaluation.

---

For the step-by-step setup I also followed two community guides [1], [2].

### Virtual machine
A virtual machine (VM) is software that emulates a physical computer. It runs on a host (the physical
computer that provides the real hardware: CPU, RAM, disk and network) and uses a hypervisor to
share those resources among one or more isolated guest machines [3], [4]. In this way, many different
guest machines can live on the same physical host.

#### Pros and cons
 Pros                                                  Cons
 • Runs several operating systems on the               • Is less efficient and slower than a dedicated
   same physical computer.                               physical computer.
 • Provides secure, isolated environments for          • Running many VMs on one host can cause
   testing and development.                              unstable performance if the hardware
 • Is a safe place to experiment without                 requirements are not met.
   affecting the host system.
 • Makes it possible to run older operating
   systems and applications.
 • Makes backup and restoration of a whole
   system state easy.

**Table 1: Pros and cons of virtual machines [5]**

#### Some use cases
The most visible use is the public cloud: a third-party company rents out virtualized hardware over
the internet [6]. VMs are also used in private and hybrid clouds and, in general, as virtual servers [7].
Compared with physical servers, they trade some raw performance for flexibility, scalability and lower
costs [5].

#### Types of VMs: process and system
VMs are classified by what they virtualize (not to be confused with the type 1 and type 2 hypervisors
of the next section):
• Process VM: runs a single program on top of a host operating system and hides the details of
  the underlying hardware and OS, so the program behaves the same everywhere. The Java Virtual
  Machine is the classic example: the same Java program runs on any system that has a JVM.
• System VM: virtualizes a whole machine, so each guest runs its own complete operating system.
  It needs a hypervisor to share the host’s resources.

#### Hypervisor and its types
A hypervisor, or virtual machine monitor (VMM), is the software that creates and manages VMs. It
translates the requests of the virtual resources into requests to the physical ones, which separates the
guest’s software from the host’s hardware [4].
Hypervisors are also classified into two types, which should not be confused with the VM types above:
process and system VMs describe what is virtualized, while type 1 and type 2 describe where the
hypervisor runs. Both types create system VMs. What changes is who controls the hardware:
• Type 1 (bare metal): the hypervisor is installed directly on the hardware and works like a minimal
  operating system whose only job is to run VMs. There is no other OS in between, so the VMs reach



  the hardware with little overhead. It is the usual choice for servers and data centers. Examples:
  VMware ESXi and Xen.
• Type 2 (hosted): the hypervisor is an ordinary application that runs on a normal host operating
  system (Windows, macOS, Linux). When a VM needs the hardware, the request goes through the
  hypervisor and then through the host OS, which adds a layer. In exchange, it is easy to install and
  use on a personal computer. Examples: VirtualBox (used in this project) and VMware Workstation.
Read the figure from the bottom to the top: each box rests on the one below it. In type 1, the
hypervisor sits directly on the hardware; in type 2, the host OS sits between the hardware and the
hypervisor.
                 Type 1 (bare metal)                                          Type 2 (hosted)
                                                                       VM 1                            VM 2
                                                                       Apps                            Apps
                                                                     Guest OS                      Guest OS
         VM 1                              VM 2
         Apps                              Apps                        Hypervisor (e.g., VirtualBox)
       Guest OS                          Guest OS                      an application running on the host OS


            Hypervisor (e.g., ESXi)                                       Host operating system
                controls the hardware directly                                 controls the hardware


                        Hardware                                                   Hardware
                               Virtual machines     Hypervisor      Host OS       Hardware

**Figure 1: Type 1 and type 2 hypervisors. In type 1 the hypervisor controls the hardware; in type 2**
         the host operating system does, and the hypervisor is just one of its applications.

                                        Type 1 (bare metal)                   Type 2 (hosted)
 Runs on                                Directly on the hardware              On top of a host operating
                                                                              system
 Who controls the hardware              The hypervisor                        The host operating system
 Overhead                               Lower                                 Higher (extra host OS layer)
 Installation                           Dedicated machine, more               Like any other application
                                        complex setup
 Typical use                            Servers, data centers and             Personal computers, testing
                                        clouds                                and learning
 Examples                               VMware ESXi, Xen                      VirtualBox, VMware
                                                                              Workstation

**Table 2: Type 1 vs. type 2 hypervisors**

#### VirtualBox vs. UTM
The subject allows VirtualBox, or UTM when VirtualBox cannot be used (typically on Apple Silicon
Macs). Both are type 2 hypervisors and both are free.

                              VirtualBox                                UTM
 Host systems                 Windows, Linux, macOS on Intel            macOS (Intel and Apple Silicon),
                                                                        iOS



                        VirtualBox                              UTM
 Guest architecture     Mainly x86/amd64 (same as the           Can run ARM natively on Apple
                        host)                                   Silicon and emulate other
                                                                architectures (slower)
 Based on               Its own hypervisor (Oracle)             QEMU, with Apple’s virtualization
                                                                framework when the architecture
                                                                matches
 Disk file of the VM    .vdi                                    .qcow2

 Best suited for        Most PCs and Intel Macs                 Apple Silicon Macs

**Table 3: VirtualBox vs. UTM**

### Security
#### Access Control
Access control models decide who can access which resource [8]. The two models that matter here
are MAC and DAC [9], [10].

##### Access Control Models
• Mandatory Access Control (MAC): a centrally defined security policy determines and enforces
   who or what can access a resource (for example, a file or a directory). Individual users and resource
   owners cannot override these restrictions. It is a non-discretionary model, commonly used in high-
   security environments such as military, government and classified systems.





**Figure 2: Mandatory Access Control (MAC)**
• Discretionary Access Control (DAC): the owner of a resource decides who is allowed to access
  it and which actions they can perform.





**Figure 3: Discretionary Access Control (DAC)**





##### DAC vs. MAC

 DAC                                                  MAC
 Permissions are controlled by resource owners.       Permissions are controlled by a centrally
                                                      defined security policy.
 Owners can grant or revoke access to their           Resource owners cannot override mandatory
 resources.                                           security restrictions.
 Traditionally relies on users, groups and file       Relies on security policies, labels and contexts.
 permissions.
 Users with appropriate permissions can modify        Only authorized administrators can modify the
 access rights (e.g., with chmod).                    security policy.
 Example: traditional Linux file permissions.         Example: SELinux and other MAC
                                                      frameworks.

**Table 4: DAC vs. MAC**

##### MAC Frameworks
On Linux, MAC is implemented through Linux Security Modules (LSM) [11]:
• SELinux (Security-Enhanced Linux): enforces a security policy at the kernel level, based on labels
  (security contexts) attached to processes, files and ports [12].
• AppArmor: enforces application-specific security profiles, based on file paths.
The subject requires AppArmor to be running at startup on Debian, and SELinux on Rocky Linux.

                               AppArmor                              SELinux
 Used by default on            Debian, Ubuntu                        RHEL, Rocky Linux, Fedora
 How it identifies resources   By file path                          By label (security context)
 Policy                        One profile per application           System-wide policy with types
                                                                     and roles
 Learning curve                Lower                                 Higher, but more granular
 Check the status              aa-status                             sestatus


**Table 5: AppArmor vs. SELinux**

#### Kernel Crash Dumping
Kdump (Kernel Dump) is a Linux kernel crash-dumping mechanism: when the kernel crashes, it
captures the memory image of the crashed kernel so it can be analyzed later for debugging and
troubleshooting. It is available on both Debian and Rocky Linux, although its configuration may vary
depending on the distribution and installation, and in some cases extra configuration is required. The
subject does not require setting up Kdump on Rocky.

#### su and sudo
The root user has the highest level of privilege, with unrestricted access to all files, commands and
resources on the system [13].
su stands for “substitute user” (or “switch user”) and lets you change to another user from the
current session. Its syntax is su [option] [username]; if no username is given, it defaults to root.



For instance, su - switches to root and su - wil switches to the user wil (the examples in this
article use wil as the login, as in the subject). The option - starts a login shell, which means the
new session gets the target user’s environment and home directory, as if that user had just logged
in [14].
sudo stands for “superuser do” (or “substitute user do”). It runs a single command as another user
without changing your identity, as su does. Since you must put sudo before every command that needs
privileges and authenticate with your own password, there is less risk of doing something harmful by
accident. An example is sudo apt install vim (on distributions that use apt). To run a command
as a user other than root, use -u, as in sudo -u wil whoami. You can also start an interactive login
shell with -i: sudo -i for root, or sudo -u wil -i for wil.
The section about the sudo policies required by the subject comes later in this article (Section 9.1).

### Partitions
A disk is usually divided into partitions using the MBR or GPT scheme [15]. These schemes are
limited: the number of partitions is restricted and, to give more space to a partition, you may have
to repartition (or even reformat) the disk. LVM (Logical Volume Manager) appeared as a solution
to that problem [16], [17].
LVM is a storage management framework that abstracts the physical storage into logical volumes,
which can be created, resized and removed without touching the physical layout. Using the device
mapper Linux kernel framework, its current version, LVM2, groups existing storage devices into pools
and allocates logical units from the combined space as needed [18].
LVM components:
### Physical Volumes (PV): physical disks or partitions initialized for use by LVM.
### Volume Groups (VG): pools made of one or more physical volumes.
### Logical Volumes (LV): virtual partitions carved from a VG, which can span multiple physical
   volumes.
The subject also requires the partitions to be encrypted. This is done with LUKS1: the partition is
encrypted first, and LVM is created on top of the encrypted device. This is what the lsblk example
of the subject shows (sda5, then sda5_crypt, then the logical volumes). There is also a video that
explains these concepts [19].
The same lsblk example has two more partitions that are outside the encrypted layer:
• sda1, mounted on /boot, is not encrypted: the bootloader has to read the kernel and the initial
  RAM disk before the passphrase can be asked, so they must be readable without it.
• sda2, with only 1K, is an extended partition. With the MBR scheme a disk has at most four
  primary partitions, so an extended partition works as a container for logical partitions, and sda5
  (the first logical partition) lives inside it.




      Linux Unified Key Setup, the standard disk encryption format on Linux. The decrypted device appears under /dev/
mapper, with a name such as sda5_crypt.



                                               Disk sda
                                                   ↓
                                             Partition sda5
                                                   ↓
                              Encrypted device (LUKS) sda5_crypt
                                                   ↓
                                         Physical Volume (PV)
                                                   ↓
                                          Volume Group (VG)
                                                   ↓
                       LV root                  LV swap               LV home
                     mounted on /               [SWAP]            mounted on /home

**Figure 4: Layers of an encrypted LVM setup (based on the partitioning example of the subject).**

### Package manager
A package manager is software that automates the installation, upgrade, configuration and removal
of software packages on a system. It manages dependencies (other software that a package relies on)
and resolves conflicts, so there is no need to download and install everything manually [20].
On Debian, the two common tools are dpkg (low-level) and apt (high-level). On Rocky Linux, they
are rpm (low-level) and dnf (high-level). On Debian you can also install aptitude, which has some
extra features compared to apt.

#### APT vs. Aptitude
 APT                                                   Aptitude
 Command line only                                     Command line and TUI (interactive interface)
 Installed by default on Debian                        Must be installed separately
 The dependency resolver gives one solution or         The resolver can offer alternative solutions
 fails                                                 (including removals and downgrades)
 Cannot explain why a package is installed             Can explain why a package is installed or
                                                       cannot be installed (why, why-not)
 Can only hold a package                               Can hold a package or forbid a specific version

**Table 6: APT vs. Aptitude [21], [22]**
For more details, see the manual pages [23], [24] and the Debian aptitude manual [25].

#### Debian vs. Rocky Linux
                             Debian                                  Rocky Linux
 Origin                      Community project, independent          Community rebuild, binary-
                                                                     compatible with Red Hat
                                                                     Enterprise Linux (RHEL)




                                      Debian                                    Rocky Linux
 Package tools                        dpkg, apt (and aptitude)                  rpm, dnf

 Default MAC                          AppArmor                                  SELinux
 Default firewall front-end           UFW (installed separately)                firewalld
 Releases                             Stable release roughly every two          Follows RHEL major releases,
                                      years, with long community                with a very long support cycle
                                      support                                   (up to about 10 years)
 Advantages                           Easier for beginners, huge                Enterprise-oriented, strong
                                      package repository, lightweight           security defaults, stable and
                                                                                predictable for servers
 Disadvantages                        Older package versions in stable          More complex setup (SELinux,
                                                                                firewalld), smaller community
                                                                                for desktop-style needs
 Used here                            Yes                                       No

**Table 7: Debian vs. Rocky Linux**

### SSH
SSH (Secure Shell) is a network protocol that lets you send commands to another computer remotely
and securely, by encrypting the communication and authenticating the connection between the devices
[26], [27]. Before it existed, administrators relied on tools such as Telnet, which transmit passwords
and commands in plain text, visible to anyone on the network.
By default, the SSH server listens on TCP2 port 22, right between port 21 (FTP) and port 23 (Telnet).
A port is a numbered channel that directs the traffic to a specific service running on a machine. Since
port 22 is where SSH is expected, it is one of the first things firewalls and security teams control
when managing remote access.
After the client connects to the port, this is what happens [29]:
### Both sides negotiate which encryption algorithms to use.
### They perform a Diffie-Hellman key exchange: each side generates a private value and shares only
   the corresponding public value. Using the other side’s public value, both compute the same shared
   secret without it ever crossing the network. That secret is used to encrypt the rest of the session.
   During this exchange the server sends its host key (a public key) and signs the exchange with the
   matching private key, which proves that it is the real server.
### The client checks the fingerprint of the host key against the record it has stored (in ~/.ssh/
   known_hosts). On the first connection there is no record, so the client asks you to confirm it; if
   the key changes later, the client warns you.
### The client authenticates, with a password or with a key pair. Public-key algorithms such as RSA
   [30] are used for the server’s identity and for key-based authentication.

#### Use cases
• Remote administration of servers through a terminal, the use in this project.
• Secure file transfer with scp and sftp.
• Tunneling and port forwarding, to reach services through an encrypted channel.
• Git over SSH, to authenticate against remote repositories without typing a password.
      Transmission Control Protocol, a reliable, connection-oriented transport protocol [28].


#### Installing and using SSH on Debian
The most common implementation is OpenSSH (from the OpenBSD project) [31], [32]. To install
the server:

 sudo apt install openssh-server


To check the state of the service:

 sudo service ssh status


The subject requires SSH to run on port 4242. For that, edit /etc/ssh/sshd_config, find #Port 22
and change it to Port 4242 (remember to remove the #, which comments the line out). You can
use nano (sudo nano /etc/ssh/sshd_config), vim or any other editor; root privileges are needed.
The sshd is the Secure Shell Daemon3: the process that listens for and handles incoming SSH
connections. We edit sshd_config and not ssh_config because the VM works as the server, and not
as the client [33].
The subject also requires disabling SSH login as root. In the same file, find #PermitRootLogin
prohibit-password and change it to PermitRootLogin no. Then restart the service so the changes
are applied:

 sudo service ssh restart


To connect to the VM from your host, add a port forwarding rule in VirtualBox (Settings, Network,
Advanced, Port Forwarding): guest port 4242 (the VM) and a free host port, for instance 4241.
Any free port works; using a different one just makes it easier to see which side is which. Then
connect with:

 ssh <VM_user>@localhost -p 4241


The -p option selects a custom port. The client connects to port 4241 of the host; VirtualBox forwards
that traffic to port 4242 of the VM, where sshd is listening. To connect from another machine, use
the host’s IP address instead of localhost.

                Host                        VirtualBox port forwarding                        VM
 ssh user@localhost -p              →        host 4241 → guest 4242              →   sshd listening on 4242


**Figure 5: Path of an SSH connection to the VM through port forwarding.**

### Firewall
A firewall is a network security device or software that monitors, filters and controls incoming and
outgoing network traffic based on security rules. It inspects data packets and compares them with
predefined rules to decide whether to allow or block them. The rules can be based on factors such as
source and destination IP addresses, ports and protocols [34], [35], [36].
The subject asks for firewalld on Rocky Linux and UFW on Debian, so we follow the instructions
for UFW, since Debian is used here. UFW (Uncomplicated Firewall) is a simpler front-end for writing



      A daemon is a program that runs in the background, waiting for requests.


firewall rules: it is easier to use than firewalld, with less advanced features (such as zones), but it is
not less secure by itself, since both manage the same kernel packet filtering.
Install UFW with sudo apt install ufw. The subject says that only port 4242 must be open, since
it is used by SSH. Allow it before enabling the firewall, so you do not cut your own SSH connection,
and then check the result:

  sudo ufw allow 4242
  sudo ufw enable
  sudo ufw status



 Feature                  UFW                                      firewalld
 Full name                Uncomplicated Firewall                   Firewall daemon
 Purpose                  Simple front-end to make firewall        Dynamic firewall manager with
                          rules easy to write                      support for network zones
 Default distributions    Debian, Ubuntu                           RHEL, Rocky Linux, CentOS,
                                                                   Fedora
 Backend                  iptables or nftables                     nftables (iptables in older versions)
 Rule model               Simple list of allow/deny rules per      Zones with different trust levels,
                          port or service                          each with its own services and
                                                                   ports
 Configuration tool       ufw                                      firewall-cmd (CLI), firewall-
                                                                   config (GUI)

 Open a port              ufw allow 4242                           firewall-cmd --permanent --
                                                                   add-port=4242/tcp

 Apply changes            Rules are applied immediately and        Runtime and permanent
                          persist                                  configurations are separate: --
                                                                   permanent saves, --reload loads

 Check status             ufw status                               firewall-cmd --list-all

 Learning curve           Low                                      Medium
 Best suited for          Simple servers and personal              Complex setups with several
                          machines                                 networks or interfaces

**Table 8: Comparison between UFW and firewalld**

### User and group management
Linux identifies users and groups internally by numbers, not by names [37]. A UID (User ID) identifies
a user and a GID (Group ID) identifies a group. The names are just labels mapped to those numbers
(in /etc/passwd and /etc/group). Each user has one primary group (usually a group with the same
name as the user, created automatically) and can belong to any number of secondary groups, which
are the ones managed with the commands below.





 Command                                              Description
 sudo adduser <username>                              Create a new user (also creates its home
                                                      directory and asks for a password). It is the
                                                      friendly Debian wrapper around the lower-level
                                                      useradd.

 sudo addgroup <groupname>                            Create a new group. Like adduser, it is a
                                                      friendly wrapper around the lower-level
                                                      groupadd.

 sudo adduser <username> <groupname>                  Add an existing user to a group. The user
                                                      must log out and in again for the change to
                                                      apply to the current session.
 sudo deluser <username> <groupname>                  Remove a user from a specific group (the user
                                                      itself is not deleted).
 sudo deluser --remove-home <username>                Delete a user and its home directory.
 sudo delgroup <groupname>                            Delete a group (it must not be the primary
                                                      group of any user).
 getent group <groupname>                             Show a group’s entry (name, GID and
                                                      members), useful to check that it exists and
                                                      who belongs to it.
 groups <username>                                    List the groups a user belongs to.
 id <username>                                        Show the UID, GID and all groups of a user.
 sudo passwd <username>                               Change a user’s password.

**Table 9: Commands to manage users and groups**

#### The user and the user42 group
The subject requires, besides root, a user whose name is your login (here, wil is used as the example)
that belongs to two groups: sudo and user42. Note that user42 is the name of a group, not of a
user. On Debian the sudo group already exists; user42 has to be created:

 sudo addgroup user42
 sudo adduser wil user42
 sudo adduser wil sudo
 getent group user42


During the peer review you will be asked to create a new user and assign it to a group, which uses
exactly these commands.

#### Hostname
The hostname of the VM must be your login ending with 42 (for example, wil42), and you will have
to change it during the peer review:

 sudo hostnamectl set-hostname wil42





Also update the old name in /etc/hosts (the line with 127.0.1.1), and reboot (or log in again) to
see the new name in the prompt. Check it with hostnamectl or hostname.

#### Notes
Why getent? The name comes from “get entries”: it gets an entry from the system databases (users,
groups, etc.), in the order configured in /etc/nsswitch.conf. For local groups it is the same as
reading /etc/group, but getent is more reliable because it does not require knowing where the data
is stored. Its output has the format name:x:GID:members, for example:

  sudo:x:27:wil


Here sudo is the group name, x means the group password is not used, 27 is the GID, and wil is the
list of members (separated by commas). If the group does not exist, nothing is printed.
groups vs. id: groups only lists group names. id also shows the numbers, which is useful to know
the primary group:

  uid=1000(wil) gid=1000(wil) groups=1000(wil),27(sudo),1001(user42)


Here gid is the primary group, and groups lists all of them (primary and secondary).
Why adduser? adduser is a higher-level, friendlier command built on top of the low-level useradd
[38]. With useradd you have to pass every option yourself (home directory, shell, password…). adduser
does it for you with sensible defaults: it creates the home directory, creates the user’s primary group
and asks for the password interactively.

### Monitoring script and cron
The subject asks for a script, monitoring.sh, written in bash, that shows information about the
system on all terminals at startup and every 10 minutes. These are the commands used to build it
[39], [40]:

 Command                                  Description
 uname                                    Short for “Unix name”. Prints system information.
                                          Without options it is the same as -s (kernel name); -a
                                          prints everything. You can check the options of every
                                          command with --help and with the manual pages
                                          (man).
 grep [pattern] [file]                    Stands for g/re/p (global, regular expression, print).
                                          Searches a file (or a stream) for lines that match the
                                          pattern and prints them.
 wc [file]                                Word count. Without options it prints the number of
                                          lines (-l), words (-w) and bytes (-c). It also counts the
                                          lines of a pipe, as in ... | wc -l.
 free                                     Displays the total amount of free and used physical and
                                          swap memory, as well as the buffers and caches used by
                                          the kernel. The information is read from /proc/meminfo.
                                          The option --mega shows the values in MB (decimal)





 Command                               Description
                                       and --mebi (or -m) in MiB (binary); see the section
                                       about units.
 df                                    Disk free: reports file system disk space usage. The
                                       option --block-size=SIZE (short form -B) chooses the
                                       unit: -BMB shows the sizes in MB (decimal) and -BM (or
                                       -m) in MiB (binary); see the section about units.

 awk [options] 'pattern {action}'      The name comes from its creators: Alfred Aho, Peter
                                       Weinberger and Brian Kernighan (Bell Labs, 1977). It
                                       reads text line by line, splits each line into columns, and
                                       lets you select, filter or calculate with those columns.
                                       The pattern selects which lines to process and the
                                       action is what is done with them.

 lscpu                                 Displays information about the CPU architecture, such
                                       as the number of sockets (physical processors).
 vmstat [options] [delay [count]]      Shows virtual memory statistics, including the
                                       percentage of CPU time spent idle (column id). vmstat
                                       1 2 takes two samples, one second apart.

 tail [options] [file]                 Outputs the last part of files (the last 10 lines by
                                       default).
 who                                   Shows who is logged on. who -b shows the time of the
                                       last system boot.
 lsblk                                 Lists block devices (except RAM disks). Used here to
                                       detect whether LVM is in use.
 ss                                    Dumps socket statistics, similar to netstat but with
                                       more TCP and state information.
 users                                 Prints the names of the users currently logged in.
 hostname                              Shows or sets the system’s host name. With -I it prints
                                       the IP addresses.
 ip [object]                           Shows and manipulates routing, network devices,
                                       interfaces and tunnels. Here the object is link, which
                                       shows the network devices (and their MAC addresses).
 journalctl                            Queries the journal of systemd, the suite that runs as
                                       the first process (PID 1) and manages the system’s
                                       background services. Here it is used to count the
                                       commands executed with sudo.
 wall                                  “Write all”: sends a message to the terminals of all
                                       logged users.

**Table 10: Commands used in the monitoring script**

#### Units: MB vs. MiB
The script prints sizes of memory and disk, so it has to be clear about what “MB” and “GB” mean,
because two systems of prefixes are in use:


• Decimal (SI) prefixes: kilo, mega, giga… are powers of 1000. For example, 1 MB is 106 bytes.
• Binary (IEC) prefixes: kibi, mebi, gibi… are powers of 1024. For example, 1 MiB is 220 bytes.
Why 1024? Computers work in binary, and memory is addressed in powers of two, so memory sizes
are naturally powers of two. Since 210 = 1024 is close to 1000, for a long time 1024 bytes were called
“a kilobyte”. Why 1000? The SI prefixes always mean powers of ten, and manufacturers of disks and
SSDs sell the capacity in decimal units. To remove the ambiguity, the IEC created the binary prefixes
(KiB, MiB, GiB) in the late 1990s.

 Unit          Symbol     Bytes                                                         System
 Megabyte      MB         106 = 1 000 000                                               Decimal (SI)
 Mebibyte      MiB        220 = 1 048 576                                               Binary (IEC)
 Gigabyte      GB         109 = 1 000 000 000                                           Decimal (SI)
 Gibibyte      GiB        230 = 1 073 741 824                                           Binary (IEC)

**Table 11: Decimal and binary units**
The difference grows with the prefix: 1 GiB is about 7.4% larger than 1 GB. That is why a disk sold
as 500 GB appears as roughly 466 GiB in the tools that count in powers of 1024.
The tools of the script can print in both systems:

         Decimal (MB, GB)                                  Binary (MiB, GiB)
 free    --mega, --giga                                    --mebi (or -m), --gibi (or -g)

 df      --block-size=MB, --block-size=GB                  --block-size=M (or -m), --block-size=G


**Table 12: Options to choose the unit**
For df, the option that chooses the unit is --block-size=SIZE (short form -B). SIZE is a number (1
by default) followed by a unit: M, G… mean powers of 1024 (MiB, GiB), while MB, GB… mean powers of
### So --block-size=MB shows everything in MB, and -m is just a shortcut for --block-size=1M.
-BMB is the short form of --block-size=MB.

The options -h and -H (“human readable”) are not the same thing: they choose a different unit for
each line (powers of 1024 for -h, of 1000 for -H), and -h prints M and G even though they mean MiB
and GiB. Since every line may have its own unit, they are not suitable for summing values in a script.
Also, a fixed unit larger than needed is rounded up: with --block-size=G, a file system that uses 6.6
GiB is shown as 7G, so a smaller unit such as MB is more precise.
The important rule is never to mix the systems: the unit in the label must be the one used in
the calculation. The script above uses the decimal system everywhere (free --mega, df -BMB and /
1000), so the labels MB and GB are correct. The percentages do not depend on the unit.

The example of the subject writes MB and Gb without saying which system it uses, so either one is
acceptable as long as the label matches the calculation (note that a lowercase b means bit, so Gb
would be gigabits and GB is the correct label). To get the binary version, change --mega to --mebi,
-BMB to -BM, / 1000 to / 1024 and the labels MB and GB to MiB and GiB.

The final script is the following:

  #!/bin/bash

  # Architecture of the OS and kernel version




arch=$(uname -a)

# Physical and virtual processors
cpu_physical=$(lscpu | awk '/^Socket\(s\):/ {print $2}')
cpu_virtual=$(grep -c "^processor" /proc/cpuinfo)

# Units: decimal everywhere (MB and GB are powers of 1000).
# See the section "Units: MB vs. MiB".

# RAM (in MB)
ram_total=$(free --mega | awk '$1 == "Mem:" {print $2}')
ram_used=$(free --mega | awk '$1 == "Mem:" {print $3}')
ram_pct=$(free --mega | awk '$1 == "Mem:" {printf("%.2f", $3 / $2 * 100)}')

# Disk: only real devices ("^/dev/"), without /boot.
# df -BMB (--block-size=MB) prints in MB (1000^2 bytes); the total is converted to
GB (/ 1000).
disk_used=$(df -BMB | grep "^/dev/" | grep -v "/boot" | awk '{used += $3} END
{print used}')
disk_total=$(df -BMB | grep "^/dev/" | grep -v "/boot" | awk '{total += $2} END
{printf("%.1f", total / 1000)}')
disk_pct=$(df -BMB | grep "^/dev/" | grep -v "/boot" | awk '{used += $3; total +=
$2} END {printf("%d", used / total * 100)}')

# CPU load: 100 - idle (column 15 of the last vmstat sample)
cpu_load=$(vmstat 1 2 | tail -n 1 | awk '{printf("%.1f%%", 100 - $15)}')

# Last boot
last_boot=$(who -b | awk '{print $3 " " $4}')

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

wall "
    #Architecture: $arch
    #Physical CPU: $cpu_physical
    #vCPU: $cpu_virtual
    #Memory Usage: $ram_used/${ram_total}MB ($ram_pct%)
    #Disk Usage: ${disk_used}MB/${disk_total}GB ($disk_pct%)
    #CPU load: $cpu_load
    #Last boot: $last_boot
    #LVM use: $lvm_use
    #TCP Connections: $tcp_conn ESTABLISHED
    #User log: $users_log
    #Network: IP $ip_addr ($mac_addr)
    #Sudo: $sudo_cmds cmd
"





#### Crontab
cron is a background service (daemon) that runs commands or scripts automatically at times we
define. The schedule is stored in a file called crontab (cron table). Since the script must run every
10 minutes, cron is the tool used to schedule it.
First, we open the crontab of root with:

  sudo crontab -u root -e


• crontab: the command that manages the scheduled tasks.
• -u root: edit the crontab that belongs to root, so the script runs with root privileges (needed to
  read the journal with the sudo logs; wall itself does not require root).
• -e: open the file in a text editor. When we save and exit, cron loads the new schedule automatically.
At the end of the file, we add the line that schedules the script (with the real path of the file):

  */10 * * * * bash /home/your_username/monitoring.sh



    */10             *              *               *              *           bash monitoring.sh

                                  day of                        day of
   minute          hour                          month                               command
                                  month                          week

**Figure 6: Fields of a crontab line.**
Each task is defined on a single line, with five time fields followed by the command:
• m (minute): 0 to 59.
• h (hour): 0 to 23.
• dom (day of month): 1 to 31.
• mon (month): 1 to 12.
• dow (day of week): 0 to 7 (both 0 and 7 mean Sunday).
• command: what will be executed.
An asterisk (*) means “any value”. The */10 in the minute field means “every 10 minutes”, so the
script runs at minutes 0, 10, 20, 30, 40 and 50 of every hour, every day. The other four asterisks
mean there is no restriction on hour, day, month or weekday.
To also run the script when the server starts, as the subject asks, add this second line:

  @reboot bash /home/your_username/monitoring.sh


Cron uses the system’s clock and time zone to decide when to run each task. The output of the job
(including errors) is sent by email to the owner of the crontab, unless it is redirected. To check that
the task was saved, list the crontab with:

  sudo crontab -u root -l


During the peer review you will have to stop the script without modifying it. Since the script is only
started by cron, you can comment out (or remove) its lines in the crontab with sudo crontab -u
root -e, or stop the service with sudo systemctl stop cron.





### Policies
#### sudo policies
The rules are described in the Red Hat documentation [41]. You can edit /etc/sudoers directly, but
it is better to create a file in /etc/sudoers.d/: the changes are kept apart from the main file, which
can be replaced when the system is updated. So, create a new file there:

  sudo touch /etc/sudoers.d/sudo_config


(sudo ignores files in this directory whose names contain a . or end with ~, so avoid those characters
in the file name.)
sudo does not create a log directory by itself. The subject asks for the logs to be saved in /var/log/
sudo/, so we create it:


  sudo mkdir /var/log/sudo


We use /var because it is the standard location for dynamic data that changes frequently during
normal system operation, such as logs, caches and temporary files4.
Now edit the file so that it looks like this (I recommend sudo visudo -f /etc/sudoers.d/
sudo_config, because visudo checks the syntax before saving: a typo in a sudoers file can lock you
out of sudo):

  # Number of password attempts allowed before sudo gives up (default is 3)
  Defaults passwd_tries=3

  # Message shown when the password is wrong (replace with your own text)
  Defaults badpass_message="Error, Invalid password!"

  # Text log file: one line per sudo command (who, when, which command, from where)
  Defaults logfile="/var/log/sudo/sudo_config"

  # Also record what the user types (log_input) and what the terminal prints
  (log_output)
  Defaults log_input, log_output

  # Directory where those input/output recordings are stored
  Defaults iolog_dir="/var/log/sudo"

  # sudo only works from a real terminal (TTY), so it is blocked from scripts, cron
  or remote tricks without a terminal
  Defaults requiretty

  # PATH used for commands run with sudo, ignoring the user's own PATH (prevents
  running a fake binary placed in a user-controlled folder)
  Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/
  bin:/snap/bin"


Files in /etc/sudoers.d/ should have the permissions 0440 (sudo chmod 440 /etc/sudoers.d/
sudo_config); otherwise sudo may ignore or complain about them.




    Its main purpose is to store files that grow or are written to continuously, which allows the static system binaries
in /usr to remain read-only.


#### Password policies
##### Password expiration
First, edit /etc/login.defs. Find the lines with the variables below and change them like this:

  # Password aging controls:
  #
  #       PASS_MAX_DAYS   Maximum number of days a password may be used.
  #       PASS_MIN_DAYS   Minimum number of days allowed between password changes.
  #       PASS_WARN_AGE   Number of days warning given before a password expires.
  #
  PASS_MAX_DAYS   30
  PASS_MIN_DAYS   2
  PASS_WARN_AGE   7


This looks right, but it does not work for the users that already exist. As the manual page man
login.defs says [42]:


  PASS_MAX_DAYS, PASS_MIN_DAYS and PASS_WARN_AGE are only used at the time of account creation.
  Any changes to these settings won’t affect existing accounts.

To apply the policy to the existing users, including root, use:

  sudo chage -M 30 -m 2 -W 7 <username>


chage stands for “change age”. It is a command-line utility used to view and modify the password
aging information of a user, which is stored in /etc/shadow5. The options map directly to the variables
above: -M is the maximum number of days, -m the minimum and -W the warning period. Check the
result with sudo chage -l <username>.

  Order matters. With a minimum of 2 days, passwd refuses to change a password that was changed
  less than 2 days ago. So change the passwords (see the end of the next section) before running
  chage, or temporarily set -m 0.


##### Password strength (PAM)
The expiration rules in /etc/login.defs only control when a password must be changed. To control
how strong a password must be, we use PAM (Pluggable Authentication Modules). PAM is the
framework that Linux uses for authentication: programs such as login, sudo, passwd and ssh do not
check passwords by themselves, they ask PAM, which runs the modules configured in /etc/pam.d/.
This allows the security policy to be changed in one place without touching any program.
The module that checks the strength of passwords is pam_pwquality, provided by the libpam-
pwquality package. First, install it:


  sudo apt install libpam-pwquality


Then edit /etc/pam.d/common-password, which holds the rules applied every time a password is
created or changed. Find the line that loads pam_pwquality.so, which by default only has retry=3:

     A file that only root can read. It stores the hashed passwords and the password aging information. It was introduced
to separate sensitive authentication data from /etc/passwd, which is readable by everyone and only holds basic account
details, such as user names and home directories.


 password           requisite                            pam_pwquality.so retry=3


The subject has one rule that does not apply to root: the password must contain at least 7 characters
that were not part of the previous password (difok). All the other rules apply to everyone, root
included. A single pam_pwquality line cannot express this, because enforce_for_root applies every
option to root, difok included. So we replace that line with four lines: a test, the rule for normal
users, another test and the rule for root:

 password [success=2 default=ignore] pam_succeed_if.so quiet user = root
 password requisite                    pam_pwquality.so retry=3 minlen=10 ucredit=-1
 dcredit=-1 lcredit=-1 maxrepeat=3 reject_username difok=7
 password [success=1 default=ignore] pam_succeed_if.so quiet user != root
 password requisite                    pam_pwquality.so retry=3 minlen=10 ucredit=-1
 dcredit=-1 lcredit=-1 maxrepeat=3 reject_username difok=0 enforce_for_root


How it works
### If the user is root, skip the next 2 lines and go to line 4. Otherwise, continue to line 2.
### Rule for normal users, with difok=7.
### Reached only by normal users that passed line 2: skip line 4, so they never go through the rule
   of root.
### Rule for root: the same rules, but with difok=0, which disables that check, and with
   enforce_for_root, so root still has to follow the others.

Structure of the lines
• password: the rule applies when a password is being set or changed.
• requisite: if the password fails the check, it is rejected immediately and the process stops.
• [success=N default=ignore]: if the module succeeds, skip the next N lines; otherwise, ignore the
  result and continue with the next line.
• pam_succeed_if.so: succeeds when a condition is true. quiet avoids logging and user = root
  tests the name of the user whose password is being changed.
• pam_pwquality.so: the module that checks the strength of the password.
Options of pam_pwquality
• retry=3: the user has 3 attempts to enter a valid new password before the command fails.
• minlen=10: the password must have at least 10 characters.
• ucredit=-1: at least 1 uppercase letter. A negative value means “at least this many”; a positive
  value would only give a bonus to the length.
• dcredit=-1: at least 1 digit.
• lcredit=-1: at least 1 lowercase letter.
• maxrepeat=3: no more than 3 identical consecutive characters (for example, aaaa is rejected).
• reject_username: the password cannot contain the user name, forwards or backwards.
• difok=7: at least 7 characters of the new password must be different from the old one (normal
  users only; on the line of root it is 0).
• enforce_for_root: the rules also apply to root, who by default could bypass them (only on the
  line of root, since normal users do not need it).
These rules are only checked when a password is changed. Passwords that were set before the
configuration are not evaluated again, so after applying it, change them with passwd (for the user)
and sudo passwd root (for root), as the subject requires.
To test it, change the password of a normal user to one that shares more than 3 characters with the
old one: it must be rejected by difok. Do the same as root: it must be accepted, as long as it meets



the other rules. A short password must be rejected in both cases. Keep a root session open while
testing, since a mistake in this file can prevent passwords from being changed.

### Submission: signature and snapshots
Only the README.md and a signature.txt are submitted to Git; the VM itself must never be in the
repository. The signature is the SHA-1 hash of the virtual disk file (.vdi in VirtualBox, .qcow2 in
UTM), taken from the folder where the VMs are saved (~/VirtualBox VMs/ on Linux and macOS):

  sha1sum rocky_serv.vdi          # Linux
  shasum rocky_serv.vdi           # macOS


Paste the result in signature.txt. The hash changes as soon as the VM is started again, so the disk
file should be duplicated (or a snapshot used) before the first boot after taking the signature. Each
defense must start with no snapshots; a snapshot dedicated to the defense is created and deleted at
its end. If the signature in the repository differs from the one of the VM, the grade is 0.

## Resources and bibliography
[1]   “Born2beroot guide.” [Online]. Available: https://noreply.gitbook.io/born2beroot
[2]   Chlimous, “42-born2beroot_guide.” [Online]. Available: https://github.com/chlimous/42-born
      2beroot_guide
[3]   “What is a virtual machine?.” [Online]. Available: https://www.vmware.com/topics/virtual-
      machine
[4]   “What is a hypervisor?.” [Online]. Available: https://www.vmware.com/topics/hypervisor
[5]   “Physical vs. virtual servers.” [Online]. Available: https://www.connectwise.com/blog/physical-
      vs-virtual-servers
[6]   “What is a public cloud?.” [Online]. Available: https://www.vmware.com/topics/public-cloud
[7]   “What is server virtualization?.” [Online]. Available: https://www.vmware.com/topics/server-
      virtualization
[8]   “Access control models.” [Online]. Available: https://www.shkcorp.com/blog/access-control-
      models
[9]   “Mandatory access control.” [Online]. Available: https://www.geeksforgeeks.org/ethical-
      hacking/mandatory-access-control/
[10] “Difference between DAC and MAC.” [Online]. Available: https://www.geeksforgeeks.org/
     computer-networks/difference-between-dac-and-mac/
[11] “AppArmor vs. SELinux isolation.” [Online]. Available: https://www.redhat.com/en/blog/
     apparmor-selinux-isolation
[12] “What is SELinux?.” [Online]. Available: https://www.redhat.com/en/topics/linux/what-is-
     selinux
[13] “The difference between sudo and su.” [Online]. Available: https://www.redhat.com/en/blog/
     difference-between-sudo-su
[14] “What are login and non-login shells?.” [Online]. Available: https://askubuntu.com/questions/
     155865/what-are-login-and-non-login-shells




[15] “MBR vs GPT: understanding disk partitioning schemes.” [Online]. Available: https://codefinity.
     com/blog/MBR-vs-GPT%3A-Understanding-Disk-Partitioning-Schemes
[16] “An     introduction   to   LVM      concepts,  terminology,  and     operations.”    [On­
     line]. Available: https://www.digitalocean.com/community/tutorials/an-introduction-to-lvm-
     concepts-terminology-and-operations
[17] “LVM.” [Online]. Available: https://wiki.archlinux.org/title/LVM
[18] “Overview of logical volume management.” [Online]. Available: https://docs.redhat.com/
     en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_
     volumes/overview-of-logical-volume-management_configuring-and-managing-logical-volumes
[19] LVM video tutorial. [Online Video].     Available: https://www.youtube.com/watch?v=Ap-S2
     faYjbA
[20] “What is a package manager in Linux?.” [Online]. Available: https://itsfoss.com/package-
     manager/
[21] “Know the difference between apt and aptitude.” [Online]. Available: https://blog.packagecloud.
     io/know-the-difference-between-apt-and-aptitude/
[22] “APT vs. Aptitude.” [Online]. Available: https://www.fosslinux.com/43884/apt-vs-aptitude.
     htm
[23] “apt(8) manual page.” [Online]. Available: https://man.archlinux.org/man/apt.8.en
[24] “aptitude(8) manual page.” [Online]. Available: https://linux.die.net/man/8/aptitude
[25] “Aptitude user's manual.” [Online]. Available: https://www.debian.org/doc/manuals/aptitude/
     ch02s04s05.en.html
[26] “What is SSH?.” [Online].            Available:   https://www.cloudflare.com/learning/access-
     management/what-is-ssh/
[27] “What is Secure Shell (SSH)?.” [Online]. Available: https://duo.com/learn/what-is-secure-shell-
     ssh
[28] “What is Transmission Control Protocol (TCP)?.” [Online]. Available: https://www.
     geeksforgeeks.org/computer-networks/what-is-transmission-control-protocol-tcp/
[29] “Introduction to SSH (Secure Shell) keys.” [Online]. Available: https://www.geeksforgeeks.org/
     computer-networks/introduction-to-ssh-secure-shell-keys/
[30] “RSA cryptosystem.” [Online]. Available: https://en.wikipedia.org/wiki/RSA_cryptosystem
[31] “OpenSSH.” [Online]. Available: https://wiki.archlinux.org/title/OpenSSH
[32] “SSH.” [Online]. Available: https://wiki.debian.org/SSH
[33] “OpenSSH.” [Online]. Available: https://docs.redhat.com/en/documentation/red_hat_
     enterprise_linux/7/html/system_administrators_guide/ch-openssh
[34] “What is a firewall?.” [Online]. Available: https://www.cisco.com/site/us/en/learn/topics/
     security/what-is-a-firewall.html
[35] “What is a firewall?.” [Online]. Available: https://www.fortinet.com/resources/cyberglossary/
     firewall
[36] “How does a firewall work?.” [Online]. Available: https://www.fortinet.com/resources/
     cyberglossary/how-does-a-firewall-work




[37] “User account UID and GID.” [Online]. Available: https://www.redhat.com/en/blog/user-
     account-gid-uid
[38] “What is the difference between adduser and useradd?.” [Online]. Available: https://askubuntu.
     com/questions/345974/what-is-the-difference-between-adduser-and-useradd
[39] “What is a TTY and how do I access a TTY?.” [Online]. Available: https://askubuntu.com/
     questions/66195/what-is-a-tty-and-how-do-i-access-a-tty
[40] “Printf examples.” [Online]. Available: https://www.gnu.org/software/gawk/manual/html_
     node/Printf-Examples.html
[41] “Managing sudo access.” [Online]. Available: https://docs.redhat.com/en/documentation/red_
     hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-sudo-access_
     configuring-basic-system-settings
[42] “login.defs(5) manual page.” [Online]. Available: https://man.archlinux.org/man/core/shadow/
     login.defs.5.en

