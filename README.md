# I Built a Mini SOC at Home, Then Attacked My Own Honeypot

I wanted to get past reading about cybersecurity and actually see what happens between an SSH login attempt and a security alert. So I took an HP EliteDesk G3 Mini with an Intel Core i5, 16 GB of RAM and a 1 TB SSD, installed Proxmox, and built a small, isolated security lab from scratch.

The idea was simple: generate my own activity on a honeypot, collect the evidence, investigate it and see whether I could get a detection rule to fire. The build was anything but simple, and that ended up being the best part of the project.

**Want to build this yourself?** The [step-by-step setup guide](SETUP.md) includes official download links, VM settings, commands, safety checks, dashboard creation and alert validation.

In simple terms, I built a decoy computer service that records activity, a system that collects those records, and a dashboard that helps identify unusual behavior. All testing took place on my own isolated virtual network.

## The setup

I ran three virtual machines on a single Proxmox host: an Ubuntu server running Cowrie and Filebeat, a Kali Linux workstation for testing, and a second Ubuntu server running Elasticsearch and Kibana.

![My Proxmox host with all three lab VMs.](assets/01-proxmox-overview.png)

*My Proxmox host with all three lab VMs.*

Keeping this environment off my home network during testing was a priority. I created a dedicated virtual bridge, vmbr1, with no physical uplink, assigned the VMs static private addresses, and removed their default routes. I used the regular network only when I needed to install packages.

![The dedicated vmbr1 bridge in Proxmox.](assets/02-private-network-bridge.png)

*The dedicated vmbr1 bridge in Proxmox.*

## Checking isolation before testing

Before sending any test traffic, I checked the network from Kali. Both internal servers responded with zero packet loss, while a ping to an external address returned “Network is unreachable.” That was the result I wanted. The lab was designed for my own controlled traffic, not for exposing a honeypot to the public internet.

![Internal connectivity succeeds; the external IPv4 test has no route.](assets/03-isolation-test.png)

*Internal connectivity succeeds; the external IPv4 test has no route.*

The final layout: Kali at 10.10.10.10, Cowrie at 10.10.10.20 and Elastic at 10.10.10.30. All three share the isolated 10.10.10.0/24 subnet.

## From reconnaissance to a simulated SSH session

I ran Nmap against my own Cowrie server, initially finding the port closed because the honeypot was not running. After starting Cowrie and repeating the scan, TCP port 2222 was open and presenting an SSH service.

![Nmap identifies the simulated SSH service on port 2222.](assets/04-nmap-ssh-discovery.png)

*Nmap identifies the simulated SSH service on port 2222.*

I generated failed authentication attempts with fictional credentials, then used a deliberately configured test account. The fake shell let me run commands like whoami, pwd, ls -la and uname -a. Cowrie recorded the session, but I had not gained root access to the real Ubuntu host.

![A controlled SSH session inside Cowrie's emulated shell.](assets/05-simulated-ssh-session.png)

*A controlled SSH session inside Cowrie's emulated shell.*

## Getting the logs into Elastic

Cowrie was writing JSON logs locally. I could read them with jq, but my goal was to make them searchable in a central location. I installed Filebeat on the same VM and configured it to forward the Cowrie events to Elasticsearch.

This part took patience. I had to work through certificate hostname mismatches, API key authentication, JSON parsing and configuration mistakes. I kept certificate verification enabled and stored a restricted ingestion API key in the Filebeat keystore instead of putting my Elasticsearch administrator password in the configuration.

![Filebeat passes its configuration and output tests, with TLS certificate verification enabled.](assets/06-filebeat-tls-verification.png)

*Filebeat passes its configuration and output tests, with TLS certificate verification enabled.*

Seeing Config OK and a successful TLS handshake was a turning point. I could finally move on from figuring out why the data was not arriving to figuring out what the data meant.

## Making the logs useful

In Kibana Discover, I created a data view for the Cowrie indices and filtered for command activity. I could now connect the source IP, timestamp, event type and command to the session I had just generated. I also created a runtime field for displaying the captured commands in a useful format.

![Discover shows the command events from my Kali VM.](assets/07-discover-command-events.png)

*Discover shows the command events from my Kali VM.*

I built a six-panel dashboard covering total events, failed logins, successful logins, activity over time, source IPs and commands. My final screenshot shows 71 total events, 12 failed SSH logins and two successful SSH logins for the selected dashboard time range.

![The completed security dashboard using my own simulated activity.](assets/08-soc-dashboard.png)

*The completed security dashboard using my own simulated activity.*

## Getting a detection rule to fire

I did not want to stop at a dashboard. I wanted a detection to actually trigger. I created a custom threshold rule for repeated failed SSH logins, grouped by source IP, with a five-event threshold and a deliberately short schedule for testing.

![The custom rule searches the Cowrie logs and groups failed logins by source IP.](assets/09-threshold-rule-configuration.png)

*The custom rule searches the Cowrie logs and groups failed logins by source IP.*

![The enabled rule, with Medium severity and a risk score of 47.](assets/10-rule-status.png)

*The enabled rule, with Medium severity and a risk score of 47.*

At first, I could see the failed logins in Discover but could not see an alert. The rule was running successfully; I simply had not generated enough matching events within its search window. After repeating the test, I checked the execution history.

![The scheduled execution succeeded in 219 ms and created one alert.](assets/11-alert-producing-execution.png)

*The scheduled execution succeeded in 219 ms and created one alert.*

## What I took away from the build

My favorite part was not the final dashboard. It was the troubleshooting that got me there. A Kali desktop that refused to start, a network bridge with the wrong settings, a TLS certificate that did not match the address, and logs that arrived without the fields I expected all forced me to slow down and look for evidence.

I came away with more hands-on experience in Linux administration, virtualization, network isolation, secure log forwarding, SIEM investigations and basic detection engineering. I also learned that a successful rule execution does not automatically mean a security event occurred. A detection needs the right data, query, timing and threshold.

The project is now backed by snapshots of all three VMs, and I have a complete internal rebuild guide so I can return to the environment and practice again. There is plenty of room to improve it, but I now have something that I can use to learn rather than just another set of notes.

Every event in this project was generated for an authorized exercise on my own isolated infrastructure. Nothing was intentionally exposed to the public internet.

If you are learning cybersecurity, my biggest takeaway is to build something, break it in a controlled environment, and get comfortable finding out why it stopped working. Seeing the first alert from an environment I built myself made the effort worth it.
