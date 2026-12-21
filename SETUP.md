# Rebuild the Orion cybersecurity lab

This walkthrough recreates the three-VM learning environment demonstrated in the [project article](README.md). It starts with clean operating system installers and takes you from an isolated network to a validated log pipeline, dashboard and detection alert.

**Scope:** Run every exercise only against your own isolated VMs. Do not expose the honeypot, Elasticsearch, Kibana or Proxmox management interface to the internet. Do not use real passwords in the honeypot. The configurations below are examples, not copies of my live secrets or a production deployment.

## 1. Download the installers

Use the vendor's official download page and verify each ISO against its published checksum or signature.

| Software | Download or install |
|---|---|
| Proxmox VE | [Official ISO downloads](https://download.proxmox.com/iso/) |
| Ubuntu Server 24.04 LTS (amd64) | [Ubuntu Server downloads](https://ubuntu.com/download/server) |
| Kali Linux (64-bit Installer, Xfce) | [Get Kali](https://www.kali.org/get-kali/) |
| Rufus, if using Windows to prepare a USB | [Rufus](https://rufus.ie/) |
| Cowrie | [Installation documentation](https://docs.cowrie.org/en/stable/INSTALL.html) |
| Elasticsearch, Kibana, Filebeat | [Elastic downloads](https://www.elastic.co/downloads/) |

ISOs are not distributed in this repository. My documented lab used Proxmox VE 9.3.1 and Elastic Stack 9.6.0. The Ubuntu 24.04 LTS recommendation is the original build target; the exact installed point release was not recorded. Use supported releases and matching Elastic package versions. UI labels may differ. This guide is reconstructed from the documented build and has not been independently tested from a completely fresh installation.

## 2. Plan the lab

A dedicated x86-64 virtualization host with hardware virtualization enabled, 16 GB RAM and sufficient free SSD space is a practical starting point. Ensure you can wipe the host drive before installing Proxmox. Back up any data you need first.

| VM | Role | vCPU | RAM | Disk | IP |
|---|---|---:|---:|---:|---|---|
| 100 | Ubuntu / Cowrie + Filebeat | 2 | 2 GB | 32 GB | 10.10.10.20/24 |
| 101 | Kali / test workstation | 2 | 3 GB | 80 GB | 10.10.10.10/24 |
| 102 | Ubuntu / Elasticsearch + Kibana | 2 | 6 GB | 100 GB | 10.10.10.30/24 |

These are suggested starting allocations, not minimum requirements or performance guarantees. The user can tune them for available resources. If memory is tight, shut down Kali while installing the back end.

```text
                 vmbr1 (isolated private network)
Kali 10.10.10.10  -->  Cowrie 10.10.10.20  -->  Elastic 10.10.10.30
       SSH:2222                 Filebeat HTTPS:9200
       |__________________________________________________|
                     Kibana browser access:5601
```

A honeypot imitates a service so that it can record activity. Filebeat forwards its logs. Elasticsearch stores and searches those logs; Kibana presents them as a dashboard and evaluates alerts.

## 3. Install Proxmox and create an isolated bridge

1. Write the Proxmox ISO to a USB drive. Boot from it, select the graphical installer, and carefully select your **dedicated** target disk. Installation erases it.
2. Configure a strong root password and a management IP appropriate for your own LAN. Use a hostname such as `orion.lab`. Do not port-forward Proxmox.
3. From your LAN computer, open `https://YOUR-PROXMOX-MANAGEMENT-IP:8006` and sign in. Verify the local management certificate/fingerprint before trusting it.
4. In the Proxmox node, select **local > ISO Images > Upload**. Upload Ubuntu and Kali.
5. Under the node's **System > Network**, create a Linux Bridge named `vmbr1`. Enable autostart and leave the bridge ports, IP addresses and gateways blank. Apply the configuration without changing the management bridge `vmbr0`.

![Two virtual bridges in Proxmox](assets/02-private-network-bridge.png)

The lab bridge is an internal virtual switch, not another connection to the home LAN. Check the host configuration below before running any simulated activity:

```bash
cat /etc/network/interfaces
ip -br addr
bridge link
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
```

The intended `vmbr1` has no physical uplink, IP address, NAT or route to another network. Verify that no forwarding/firewall rule connects it to the LAN, and that each lab VM has only one adapter. Host forwarding settings alone do not establish isolation. Stop if you cannot verify this boundary.

## 4. Create VMs and install all required packages

Create three VMs using the sizing table above. Use VirtIO network devices and local-lvm for VM disks if that is your configured storage. During the installation phase only, attach each guest to `vmbr0` to download packages. No Cowrie, Filebeat, Elasticsearch or Kibana service should operate on that temporary LAN connection.

- VM 100: Ubuntu Server. Use a normal administrator account and hostname `ubuntu-cowrie`.
- VM 101: Kali graphical installer, default Xfce desktop, regular user, no domain name required.
- VM 102: Ubuntu Server, hostname **elastic-siem**. Use a normal administrator account.

Create unique administrator passwords, choose DHCP during installation, and install to the virtual disks. No Ubuntu OpenSSH server is needed because the Proxmox console provides access. Detach the ISO after each installation.

On **VM 100**:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y python3 python3-venv python3-pip build-essential \
  libssl-dev libffi-dev libpython3-dev git curl wget gnupg jq acl
sudo adduser --disabled-password --gecos "" cowrie
sudo su - cowrie
mkdir -p ~/my-honeypot
cd ~/my-honeypot
python3 -m venv cowrie-env
source cowrie-env/bin/activate
python -m pip install --upgrade pip
python -m pip install cowrie
cowrie init
deactivate
exit
```

Do not start Cowrie yet.

On **VMs 100 AND 102**, install the official Elastic package repository. Run the following once on each machine; if you already have the key or repo file, inspect rather than duplicating it.

```bash
sudo apt update
sudo apt install -y curl wget gnupg apt-transport-https
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | \
  sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
echo 'deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main' | \
  sudo tee /etc/apt/sources.list.d/elastic-9.x.list
sudo apt update
```

On **VM 102**:

```bash
sudo apt upgrade -y
echo 'vm.max_map_count=1048576' | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system
sudo apt install -y elasticsearch kibana
dpkg-query -W elasticsearch kibana
sudo systemctl disable --now kibana elasticsearch
```

On **VM 100**:

```bash
apt-cache policy filebeat
sudo apt install -y filebeat
dpkg-query -W filebeat
sudo systemctl disable --now filebeat
```

Ensure Elasticsearch, Kibana and Filebeat have matching versions. If they differ, use `apt-cache policy PACKAGE` and `sudo apt install PACKAGE=VERSION` for a supported matching version. Do not proceed with a mismatch. The installed software in the original lab was 9.6.0; later apt updates may select a newer release.

On **VM 101**:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y nmap openssh-client curl jq
```

Confirm all installers completed successfully. Shut down each guest with `sudo shutdown -h now`.

## 5. Move each VM to vmbr1 and set static addresses

In Proxmox, select each stopped VM > **Hardware > Network Device > Edit**. Change the bridge to **vmbr1**. Confirm its only NIC is attached to vmbr1, and boot it from the console.

On **both Ubuntu VMs**, find the interface and the actual Netplan file:

```bash
ip -br link
ls -l /etc/netplan/
```

Back up your active file (the filename below is an example). Remove conflicting DHCP or gateway settings from active Netplan files; keep the backup outside the Netplan directory.

```bash
sudo cp /etc/netplan/00-installer-config.yaml ~/netplan-original.yaml
sudo nano /etc/netplan/00-installer-config.yaml
```

For VM 100, use this example, replacing `ens18` if your interface differs. For VM 102, change only the address to `10.10.10.30/24`. Indent with spaces.

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      addresses:
        - 10.10.10.20/24
```

Save (Ctrl+O, Enter, Ctrl+X), validate and apply:

```bash
sudo netplan generate
sudo netplan apply
ip -br addr
ip route
ip -6 route
```

On **Kali**, check the exact connection profile using `nmcli connection show`. Substitute that profile if it differs from the example.

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual ipv4.addresses 10.10.10.10/24 \
  ipv4.gateway "" ipv4.dns "" ipv4.never-default yes ipv6.method disabled
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
ip -br addr
ip route
ip -6 route
ping -c 3 10.10.10.20
ping -c 3 10.10.10.30
```

You should see the local subnet route, **no IPv4 or IPv6 default route**, and successful internal pings. IPv6 link-local addresses on Ubuntu are normal. Confirm the bridge, device and host routing checks from step 3. The original lab also verified that an external address had no route; a failed external ping alone would not prove isolation.

![Isolation verification](assets/03-isolation-test.png)

**Stop here if isolation is not confirmed.** Keep the lab services off until that is fixed.

## 6. Start Cowrie on the isolated network

On VM 100:

```bash
sudo su - cowrie
cd ~/my-honeypot
source cowrie-env/bin/activate
nano etc/userdb.txt
```

Set an invented lab-only credential (replace the sample password locally). Format: username, UID placeholder, password.

```text
root:x:LabOnly-ChangeThis-123!
```

Do not use an actual account password. Cowrie can record attempted passwords in plaintext. Confirm the configured listener is SSH on TCP 2222, not the host's real SSH port.

```bash
cowrie start
cowrie status
ss -lnt | grep 2222
ls -l var/log/cowrie/
```

## 7. Test Elasticsearch and configure Kibana

On VM 102 only, make the hostname resolve locally. Preserve existing localhost and IPv6 entries in `/etc/hosts`; replace the old elastic-siem hostname mapping with:

```text
10.10.10.30 elastic-siem
```

Ensure `getent hosts elastic-siem` returns 10.10.10.30. Start Elasticsearch on the isolated network and allow its packaged security auto-configuration to finish.

```bash
sudo systemctl enable --now elasticsearch
sudo systemctl status elasticsearch --no-pager
sudo cp -p /etc/elasticsearch/elasticsearch.yml /etc/elasticsearch/elasticsearch.yml.bak
sudo nano /etc/elasticsearch/elasticsearch.yml
```

Edit existing keys or add missing ones; do not make duplicates. Comment out `cluster.initial_master_nodes` if present when selecting single-node discovery. **Preserve generated security and TLS settings.**

```yaml
discovery.type: single-node
http.host: 10.10.10.30
transport.host: 127.0.0.1
```

```bash
sudo systemctl restart elasticsearch
sudo systemctl status elasticsearch --no-pager
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic -i \
  --url https://elastic-siem:9200
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic \
  https://elastic-siem:9200
```

Expect a JSON response. Type a strong, unique Elasticsearch password at the prompt. If the certificate does not validate for elastic-siem, inspect its subject alternative names and use a matching name or issue a valid certificate. Never bypass TLS verification. See the [official Elastic TLS guidance](https://www.elastic.co/docs/deploy-manage/security/set-up-basic-security-plus-https).

**Kibana (manual authentication method used in the demonstrated lab):**

```bash
sudo systemctl stop kibana
sudo cp -p /etc/kibana/kibana.yml /etc/kibana/kibana.yml.bak
sudo cp /etc/elasticsearch/certs/http_ca.crt /etc/kibana/http_ca.crt
sudo chown root:kibana /etc/kibana/http_ca.crt
sudo chmod 640 /etc/kibana/http_ca.crt
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u kibana_system -i \
  --url https://elastic-siem:9200
cd /usr/share/kibana
sudo -u kibana env KBN_PATH_CONF=/etc/kibana bin/kibana-keystore create
sudo -u kibana env KBN_PATH_CONF=/etc/kibana bin/kibana-keystore add elasticsearch.password
```

If the keystore already exists, do not overwrite it. Enter the unique `kibana_system` backend password, not the `elastic` administrator password. Edit `/etc/kibana/kibana.yml` with these settings; do not activate a plaintext password or a separate enrollment token:

```yaml
server.host: "10.10.10.30"
elasticsearch.hosts: ["https://elastic-siem:9200"]
elasticsearch.username: "kibana_system"
elasticsearch.ssl.certificateAuthorities: ["/etc/kibana/http_ca.crt"]
```

For Kibana alerting, configure persistent encryption keys. **For a fresh install with no existing keys only**, generate them privately and append to the configuration (never repeat this on an existing configured installation without checking). Inspect only key names:

```bash
sudo grep -oE '^xpack\..*encryptionKey' /etc/kibana/kibana.yml
sudo /usr/share/kibana/bin/kibana-encryption-keys generate -q | \
  sudo tee -a /etc/kibana/kibana.yml >/dev/null
sudo systemctl enable --now kibana
sudo systemctl status kibana --no-pager
```

If keys already exist (including in the keystore), preserve them and consult Elastic's [encrypted saved objects documentation](https://www.elastic.co/docs/deploy-manage/security/secure-saved-objects).

From Firefox **inside Kali**, visit `http://10.10.10.30:5601` and sign in as `elastic`. The browser connection is HTTP and only appropriate inside the isolated lab. Do not publish port 5601. Production environments need appropriate HTTPS and least-privilege access.

## 8. Configure secure log forwarding

On VM 102, create a limited ingestion key. Save this JSON locally as `~/cowrie-api-key.json`. It contains permissions, not credentials.

```json
{
  "name": "filebeat-cowrie-lab",
  "role_descriptors": {
    "cowrie_writer": {
      "cluster": ["monitor"],
      "indices": [
        {
          "names": ["logs-cowrie-*"],
          "privileges": ["auto_configure", "create_doc", "view_index_metadata"]
        }
      ]
    }
  }
}
```

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic \
  -H 'Content-Type: application/json' \
  -X POST https://elastic-siem:9200/_security/api_key \
  -d @"$HOME/cowrie-api-key.json"
```

Record the returned ID and API key privately in a password manager. Never publish output of this command. Use the format `id:api_key` (no spaces) for Filebeat.

On VM 100, add the following to `/etc/hosts`:

```text
10.10.10.30 elastic-siem
```

Transfer **only the public CA certificate** over the isolated network, never the private key or passwords. One method used in the lab:

On VM 102, as the normal administrator:

```bash
mkdir -p ~/cert-transfer
sudo cp /etc/elasticsearch/certs/http_ca.crt ~/cert-transfer/
sudo chmod 644 ~/cert-transfer/http_ca.crt
sudo openssl x509 -in /etc/elasticsearch/certs/http_ca.crt -noout -fingerprint -sha256
python3 -m http.server 8000 --bind 10.10.10.30 --directory ~/cert-transfer
```

On VM 100:

```bash
sudo mkdir -p /etc/filebeat/certs
sudo curl --fail http://10.10.10.30:8000/http_ca.crt -o /etc/filebeat/certs/http_ca.crt
sudo openssl x509 -in /etc/filebeat/certs/http_ca.crt -noout -fingerprint -sha256
```

Compare fingerprints exactly. On VM 102, press Ctrl+C to stop the temporary server. Confirm port 8000 no longer listens. If fingerprints differ, stop and troubleshoot.

On VM 100, store the API key in the Filebeat keystore (do not overwrite an existing keystore):

```bash
sudo filebeat keystore create
sudo filebeat keystore add ES_API_KEY
sudo filebeat keystore list
sudo cp -p /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.bak
sudo nano /etc/filebeat/filebeat.yml
```

Use the following example configuration. The `${ES_API_KEY}` reference stays literal; Filebeat retrieves the value from its keystore. This is a reconstructed root-field configuration consistent with the observed searchable fields, rather than a verbatim export of my final VM.

```yaml
filebeat.inputs:
  - type: filestream
    id: cowrie-logs
    enabled: true
    paths:
      - /home/cowrie/my-honeypot/var/log/cowrie/cowrie.json
    parsers:
      - ndjson:
          target: ""
          add_error_key: true

setup.ilm.enabled: false
setup.template.enabled: false

output.elasticsearch:
  hosts: ["https://elastic-siem:9200"]
  api_key: "${ES_API_KEY}"
  index: "logs-cowrie-%{+yyyy.MM.dd}"
  ssl.certificate_authorities:
    - /etc/filebeat/certs/http_ca.crt
```

```bash
sudo filebeat test config
sudo filebeat test output
sudo systemctl enable --now filebeat
sudo systemctl status filebeat --no-pager
```

Expect config OK, valid TLS and a successful Elasticsearch connection. Ensure the packaged Filebeat service can read the Cowrie log; if you see permission errors, inspect the actual service user and grant only the required log/directory access, not broad permissions.

![Filebeat connectivity validation](assets/06-filebeat-tls-verification.png)

## 9. Generate and investigate your own test data

From Kali, **only against your own isolated Cowrie VM**:

```bash
nmap -n -sV -p 2222 10.10.10.20
ssh -p 2222 root@10.10.10.20
```

Confirm the host identity before accepting the fingerprint. Enter a deliberately incorrect fictional password, then the invented password from step 6. In the emulated shell use harmless commands such as `whoami`, `pwd`, `ls -la`, and `exit`. The apparent root prompt is simulated.

![Controlled SSH exercise](assets/05-simulated-ssh-session.png)

On VM 100, as the cowrie user in the honeypot directory, read the local log:

```bash
jq 'select(.eventid=="cowrie.login.failed")' var/log/cowrie/cowrie.json
jq -r 'select(.eventid=="cowrie.command.input") | [.timestamp,.src_ip,.input] | @tsv' var/log/cowrie/cowrie.json
jq -s '[.[] | select(.eventid=="cowrie.login.failed")] | length' var/log/cowrie/cowrie.json
```

On VM 102, verify the index exists and has documents:

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic \
  'https://elastic-siem:9200/_cat/indices/logs-cowrie-*?v'
```

In Kibana select **Discover**, and create a data view named **Cowrie Honeypot** with index pattern `logs-cowrie-*` and time field `@timestamp`. Choose a time range covering your test. Try these KQL searches one at a time:

```text
eventid: "cowrie.login.failed"
eventid: "cowrie.login.success"
eventid: "cowrie.command.input"
```

If none appear, confirm Filebeat is active, inspect its journal, verify the index and check timestamps. A successful connectivity test by itself does not prove event ingestion.

## 10. Build the dashboard

Use **Dashboards > Create dashboard > Create visualization (Lens)** and select the Cowrie Honeypot data view. For individual command labels, if the structured input field is not aggregatable, create a Keyword runtime field named `cowrie_command` in the data view with this Painless script (check a command document's actual message format first):

```java
def msg = params._source['message'];
if (msg instanceof String && msg.startsWith('CMD: ')) {
  emit(msg.substring(5));
}
```

Create the following panels, applying filters to individual panels rather than the entire dashboard:

| Panel | Visualization and filter |
|---|---|
| Total events | Metric, count of records |
| Failed logins | Metric, count; `eventid: "cowrie.login.failed"` |
| Successful logins | Metric, count; `eventid: "cowrie.login.success"` |
| Activity over time | Stacked bar, @timestamp histogram, count, split by eventid |
| Source IPs | Bar, top values of src_ip, count |
| Commands | Table, top values of cowrie_command, count; command input filter |

Save the dashboard. The recorded project had 71 events, 12 failed SSH logins and 2 successful SSH logins in its selected time range; your counts will differ.

![Example completed dashboard](assets/08-soc-dashboard.png)

## 11. Validate an automated detection

In **Security > Rules > Detection rules (SIEM)**, create a Threshold rule.

| Setting | Value |
|---|---|
| Name | Cowrie - Potential SSH Brute Force |
| Index | logs-cowrie-* |
| KQL | `eventid: "cowrie.login.failed"` |
| Group by | src_ip |
| Threshold | 5 |
| Severity | Medium |
| Risk score | 47 |
| Schedule | Every minute; 4-minute additional lookback |
| Actions | None for this exercise |

Enable the rule. Generate several manual failed SSH logins on your Cowrie VM with fictional passwords, and confirm Discover actually contains at least five matching events from Kali within the rule's search window. Wait for the scheduled execution and look in Security Alerts or the rule's Execution results. The recorded test produced one alert. A successful scheduled run with zero alerts means the rule ran but did not necessarily find a match; check the time range and fields rather than weakening the configuration.

![Alert-producing rule execution](assets/11-alert-producing-execution.png)

## 12. Save and operate the lab

- End testing and shut down Kali first.
- On VM 100, switch to cowrie, activate its virtual environment, run `cowrie stop`, then return to the administrator account. Allow Filebeat to forward pending events and stop Filebeat before shutting down.
- On VM 102, stop Kibana and then Elasticsearch, and shut down.
- Take snapshots of all three powered-off VMs in Proxmox. Snapshots are not a replacement for separate backups.
- Next time boot VM 102 first, then VM 100 and Kali. Verify services and start Cowrie manually from its virtual environment. Check the bridge configuration before testing.

## Where to go next

[Proxmox documentation](https://pve.proxmox.com/pve-docs/) · [Cowrie documentation](https://docs.cowrie.org/en/stable/) · [Kali documentation](https://www.kali.org/docs/) · [Elasticsearch Debian package](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-debian-package) · [Kibana Debian package](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-kibana-with-debian-package) · [Filebeat documentation](https://www.elastic.co/docs/reference/beats/filebeat/)

This is a personal learning project, not a production architecture or an externally exposed honeypot.
