# Step-by-Step Guide: Installing Red Hat Satellite on RHEL 9

## Prerequisites
- RHEL 9 server with at least 8 CPU cores, 32 GB RAM, and 500 GB storage

The following requirements apply to the networked base operating system:
- x86_64 architecture
- The latest version of Red Hat Enterprise Linux 9 or Red Hat Enterprise Linux 8
- 4-core 2.0 GHz CPU at a minimum
- A minimum of 20 GB RAM is required for Satellite Server to function. In addition, a minimum of 4 GB RAM of swap space is also recommended. Satellite running with less RAM than the minimum value might not operate correctly.
- A unique host name, which can contain lower-case letters, numbers, dots (.) and hyphens (-)
- A current Red Hat Satellite subscription
- Administrative user (root) access
- Full forward and reverse DNS resolution using a fully-qualified domain name
- Valid Red Hat subscription
- Internet access or local repositories


### Storage Requirements

The following table details storage requirements for specific directories. These values are based on expected use case scenarios and can vary according to individual environments.

The runtime size was measured with Red Hat Enterprise Linux 7, 8, and 9 repositories synchronized.

**Table of Storage requirements for a Satellite Server installation**

| Directory         | Installation Size | Runtime Size    |
|-------------------|------------------|----------------|
| `/var/log`        | 10 MB            | 10 GB          |
| `/var/lib/pgsql`  | 100 MB           | 20 GB          |
| `/usr`            | 10 GB            | Not Applicable |
| `/opt/puppetlabs` | 500 MB           | Not Applicable |
| `/var/lib/pulp`   | 1 MB             | 300 GB         |

### Supported Operating Systems

You can install the operating system from a disc, local ISO image, Kickstart, or any other method that Red Hat supports. Red Hat Satellite Server is supported on the latest versions of Red Hat Enterprise Linux 9 and Red Hat Enterprise Linux 8 available at the time of installation. Previous versions of Red Hat Enterprise Linux, including EUS or z-stream, are not supported.

**Table: Operating systems supported by satellite-installer**

| Operating System             | Architecture |
|------------------------------|--------------|
| Red Hat Enterprise Linux 9   | x86_64 only  |            
| Red Hat Enterprise Linux 8   | x86_64 only  |

### Satellite Server Incoming Traffic

The following table lists the required incoming ports, protocols, and services for Red Hat Satellite Server operation.

**Table of Satellite Server incoming traffic**

| Destination Port | Protocol      | Service      | Source                | Required For         | Description                                                                                       |
|------------------|--------------|--------------|-----------------------|----------------------|---------------------------------------------------------------------------------------------------|
| 53               | TCP and UDP  | DNS          | DNS Servers, Clients  | Name resolution      | DNS (optional)                                                                                    |
| 67               | UDP          | DHCP         | Client                | Dynamic IP           | DHCP (optional)                                                                                   |
| 69               | UDP          | TFTP         | Client                | TFTP Server          | TFTP Server (optional)                                                                            |
| 443              | TCP          | HTTPS        | Capsule               | Red Hat Satellite API| Communication from Capsule                                                                        |
| 443, 80          | TCP          | HTTPS, HTTP  | Client                | Global Registration  | Registering hosts to Satellite. Port 443 for registration initiation, uploading facts, and sending installed packages and traces. Port 80 notifies Satellite on the /unattended/built endpoint that registration has finished. |
| 443              | TCP          | HTTPS        | Red Hat Satellite     | Content Mirroring    | Management                                                                                         |
| 443              | TCP          | HTTPS        | Red Hat Satellite     | Capsule API          | Smart Proxy functionality                                                                         |
| 443, 80          | TCP          | HTTPS, HTTP  | Capsule               | Content Retrieval    | Content                                                                                           |
| 443, 80          | TCP          | HTTPS, HTTP  | Client                | Content Retrieval    | Content                                                                                           |
| 1883             | TCP          | MQTT         | Client                | Pull based REX       | Content hosts for REX job notification (optional)                                                 |
| 5910–5930        | TCP          | HTTPS        | Browsers              | Virtual Console      | Compute Resource’s virtual console                                                                |
| 8000             | TCP          | HTTP         | Client                | Provisioning templates| Template retrieval for client installers, iPXE or UEFI HTTP Boot                                  |
| 8000             | TCP          | HTTPS        | Client                | PXE Boot             | Installation                                                                                      |
| 8140             | TCP          | HTTPS        | Client                | Puppet agent         | Client updates (optional)                                                                         |
| 9090             | TCP          | HTTPS        | Red Hat Satellite     | Capsule API          | Smart Proxy functionality                                                                         |
| 9090             | TCP          | HTTPS        | Client                | OpenSCAP             | Configure Client (if the OpenSCAP plugin is installed)                                            |
| 9090             | TCP          | HTTPS        | Discovered Node       | Discovery            | Host discovery and provisioning (if the discovery plugin is installed)                            |
| 9090             | TCP          | HTTPS        | Client                | Pull based REX       | Content hosts for REX job notification (optional)                                                 |

### Satellite Server Outgoing Traffic

The following table lists the required outgoing ports, protocols, and services for Red Hat Satellite Server operation.

**Table of Satellite Server outgoing traffic**

| Destination Port      | Protocol      | Service         | Destination                  | Required For                       | Description                                                                                                   |
|----------------------|--------------|-----------------|------------------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------|
| ICMP                 | ICMP         | ping            | Client                       | DHCP                               | Free IP checking (optional)                                                                                   |
| 7                    | TCP          | echo            | Client                       | DHCP                               | Free IP checking (optional)                                                                                   |
| 22                   | TCP          | SSH             | Target host                  | Remote execution                   | Run jobs                                                                                                      |
| 22, 16514            | TCP          | SSH, SSH/TLS    | Compute Resource             | Satellite originated communications| For compute resources in libvirt                                                                              |
| 53                   | TCP and UDP  | DNS             | DNS Servers on the Internet  | DNS Server                         | Resolve DNS records (optional)                                                                                |
| 53                   | TCP and UDP  | DNS             | DNS Server                   | Capsule DNS                        | Validation of DNS conflicts (optional)                                                                        |
| 53                   | TCP and UDP  | DNS             | DNS Server                   | Orchestration                      | Validation of DNS conflicts                                                                                   |
| 68                   | UDP          | DHCP            | Client                       | Dynamic IP                         | DHCP (optional)                                                                                               |
| 80                   | TCP          | HTTP            | Remote repository            | Content Sync                       | Remote repositories                                                                                           |
| 389, 636             | TCP          | LDAP, LDAPS     | External LDAP Server         | LDAP                               | LDAP authentication, only if external authentication is enabled. Port customizable when LDAPAuthSource defined|
| 443                  | TCP          | HTTPS           | Satellite, Capsule           | Configuration management           | Template retrieval, OpenSCAP, Remote Execution result upload                                                  |
| 443                  | TCP          | HTTPS           | Amazon EC2, Azure, Google GCE| Compute resources                  | Virtual machine interactions (query/create/destroy) (optional)                                                |
| 443                  | TCP          | HTTPS           | console.redhat.com           | Red Hat Cloud plugin API calls     |                                                                                                               |
| 443                  | TCP          | HTTPS           | cdn.redhat.com               | Content Sync                       | Red Hat CDN                                                                                                   |
| 443                  | TCP          | HTTPS           | cert.console.redhat.com      | Red Hat Insights                   | Required for Inventory upload and Cloud Connector connection                                                  |
| 443                  | TCP          | HTTPS           | api.access.redhat.com        | SOS report                         | Assisting support cases filed through the Red Hat Customer Portal (optional)                                  |
| 443                  | TCP          | HTTPS           | cert-api.access.redhat.com   | Telemetry data upload and report   |                                                                                                               |
| 443                  | TCP          | HTTPS           | connect.cloud.redhat.com:443 | RHCD communication                 | MQTT message broker                                                                                           |
| 443                  | TCP          | HTTPS           | Capsule                      | Content mirroring initiation       |                                                                                                               |
| 443                  | TCP          | HTTPS           | Infoblox DHCP Server         | DHCP management                    | Management of DHCP leases (optional)                                                                          |
| 623                  | -            | -               | Client                       | Power management                   | BMC On/Off/Cycle/Status                                                                                       |
| 5000                 | TCP          | HTTPS           | OpenStack Compute Resource   | Compute resources                  | Virtual machine interactions (query/create/destroy) (optional)                                                |
| 5900–5930            | TCP          | SSL/TLS         | Hypervisor                   | noVNC console                      | Launch noVNC console                                                                                          |
| 7911                 | TCP          | DHCP, OMAPI     | DHCP Server                  | DHCP                               | ISC and remote_isc use configurable port (default 7911) and OMAPI                                             |
| 8443                 | TCP          | HTTPS           | Client                       | Discovery                          | Capsule sends reboot command to discovered host (optional)                                                    |
| 9090                 | TCP          | HTTPS           | Capsule                      | Capsule API                        | Management of Capsules                                                                                        |

##  Enabling connections from a client to Satellite Server

## Open the ports for clients on Satellite Server
```bash 
firewall-cmd \
--add-port="8000/tcp" \
--add-port="9090/tcp"
```
## Allow access to services on Satellite Server
```bash 
firewall-cmd \
--add-service=dns \
--add-service=dhcp \
--add-service=tftp \
--add-service=http \
--add-service=https \
--add-service=puppetmaster
```
## Make the changes persistent
```bash
firewall-cmd --runtime-to-permanent
```

##  Register the System
```bash
sudo subscription-manager register
```
## Disable all repositories
```bash 
subscription-manager repos --disable "*"
```
##  Enable Required Repositories
```bash
 subscription-manager repos \
--enable=rhel-9-for-x86_64-baseos-rpms \
--enable=rhel-9-for-x86_64-appstream-rpms \
--enable=satellite-6.16-for-rhel-9-x86_64-rpms \
--enable=satellite-maintenance-6.16-for-rhel-9-x86_64-rpms
```
## Verify that the required repositories are enabled:
```bash 
dnf repolist enabled
```
## Update the System
```bash
dnf update -y
```

## Install Satellite Packages
```bash
dnf install satellite -y
```

## Run Satellite Installer
```bash
satellite-installer --scenario satellite \
--foreman-initial-organization "My_Organization" \
--foreman-initial-location "My_Location" \
--foreman-initial-admin-username admin_user_name \
--foreman-initial-admin-password admin_password
```
**Note: change the Organisation, Location, Username amd user password Accourding to you**

## 6. Access the Web Interface
- Open: `https://<your-server-hostname>`
- Login with admin credentials (default: admin, password set during installation)

## 7. Complete Initial Configuration
- Follow the web UI prompts to configure organizations, locations, and sync repositories.

## 8. Register Clients
- Download and install the katello-ca-consumer RPM from the Satellite server on client systems.
- Register clients using `subscription-manager`.

## References
- [Red Hat Satellite Documentation](https://access.redhat.com/documentation/en-us/red_hat_satellite/)
