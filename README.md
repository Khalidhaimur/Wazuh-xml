# Wazuh XML Configuration

A practical collection of **Wazuh XML configurations** focused on improving security monitoring, log collection, event filtering, and SIEM visibility.

Repository:
https://github.com/Khalidhaimur/Wazuh-xml

---

## Why XML Configuration Matters in Wazuh

Wazuh is more than simply installing an agent and receiving alerts.

A large part of an effective Wazuh SIEM deployment is **how endpoints are configured to collect, filter, and forward security events**.

Wazuh uses XML-based configuration files to control different components of the platform, including:

* Log collection
* Windows Event Channels
* Syscheck / File Integrity Monitoring
* System inventory
* Security Configuration Assessment
* Vulnerability Detection
* Agent communication
* Rules and decoders
* Event filtering

The `ossec.conf` file is one of the most important configuration files in a Wazuh deployment. It exists on both the Wazuh manager and agents, with the agent configuration controlling what the endpoint collects and monitors.

---

# Wazuh Architecture

A simplified flow looks like this:

```text
                    Windows Endpoint
                           │
                           │
                    Wazuh Agent
                           │
                           │
                    ossec.conf
                           │
             ┌─────────────┴─────────────┐
             │                           │
       Event Collection            Log Filtering
             │                           │
             └─────────────┬─────────────┘
                           │
                           ▼
                    Wazuh Manager
                           │
                    Rules / Decoders
                           │
                           ▼
                    Wazuh Indexer
                           │
                           ▼
                   Wazuh Dashboard
```

The important concept is that **the endpoint generates the event first**.

The Wazuh Agent is responsible for collecting the relevant data and forwarding it to the Wazuh Manager, where the events can be analyzed and converted into structured data.

---

# Installing the Wazuh Agent

For Windows endpoints, the Wazuh Agent can be downloaded and installed using PowerShell.

Example:

```powershell
Invoke-WebRequest `
  -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.5-1.msi `
  -OutFile $env:TEMP\wazuh-agent.msi
```

The MSI can then be installed and configured to communicate with the Wazuh Manager.

After installation, the Windows agent configuration is located at:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

This file controls what the agent monitors and collects from the endpoint.

---

# The Role of `ossec.conf`

The `ossec.conf` file is an XML-based configuration file.

For example, a Windows endpoint can be configured to collect Windows Event Channels using:

```xml
<localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
</localfile>
```

The same mechanism can be used for:

```text
Security
System
Application
Windows Defender
PowerShell
Sysmon
PrintService
Other Windows Event Channels
```

Wazuh supports Windows Event Channels and can collect structured event information from them. By default, Windows agents monitor the System, Application, and Security channels.

---

# Why We Should Not Collect Everything

One of the biggest mistakes when deploying a SIEM is:

> **Collect everything and analyze everything.**

A Windows endpoint can generate a huge number of events.

Not every event represents a security incident.

For example:

```text
Normal application activity
Normal service activity
Routine system events
Successful authentication
Background Windows operations
Expected scheduled tasks
Expected software activity
```

Sending all of these events to the SIEM can create:

* High event volume
* Storage consumption
* Increased EPS
* Alert fatigue
* More false positives
* Difficult investigations
* Increased resource consumption

The objective should therefore be:

```text
Endpoint
   ↓
Collect relevant telemetry
   ↓
Filter unnecessary events
   ↓
Forward useful security data
   ↓
Analyze in Wazuh
   ↓
Generate meaningful alerts
```

Wazuh provides configuration options for filtering and restricting collected data, including options such as `query`, `exclude`, `ignore`, and `restrict` within `localfile`.

---

# Example: Collecting Specific Windows Events

Instead of collecting an entire Windows channel without filtering, Wazuh can use Windows Event Channel queries.

For example:

```xml
<localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
    <query>
        <QueryList>
            <Query Id="0" Path="Security">
                <Select Path="Security">
                    *[System[(EventID=4624 or EventID=4625)]]
                </Select>
            </Query>
        </QueryList>
    </query>
</localfile>
```

This allows the agent to focus on specific Windows events.

For example:

```text
4624 → Successful Logon
4625 → Failed Logon
```

This approach can significantly improve the quality of telemetry being sent to the SIEM.

---

# Example: Windows Defender Logs

Security products can also be monitored through Wazuh.

For example, Windows Defender events can be collected using:

```xml
<localfile>
    <location>Microsoft-Windows-Windows Defender/Operational</location>
    <log_format>eventchannel</log_format>
</localfile>
```

This provides visibility into Defender detections, scans, and related security events.

---

# XML Rules vs `ossec.conf`

It is important to understand that these are **not the same thing**.

### `ossec.conf`

Controls **what Wazuh collects and how the component behaves**.

Example:

```text
What logs should I collect?

What Windows Event Channel should I monitor?

What files should I monitor?

What system inventory should I collect?
```

### Wazuh Rules

Control **how collected events are interpreted and alerted on**.

Example:

```text
Does this event represent suspicious behavior?

What severity should it receive?

What rule should match it?

Should it generate an alert?

What MITRE ATT&CK technique does it represent?
```

The Wazuh ruleset itself is also XML-based, and the manager loads rules and decoders through the ruleset configuration.

---

# The Complete Detection Flow

A useful way to think about Wazuh is:

```text
                 WINDOWS ENDPOINT
                        │
                        ▼
                 Windows Events
                        │
                        ▼
                  Wazuh Agent
                        │
                        ▼
                  ossec.conf
                        │
              ┌─────────┴─────────┐
              │                   │
           Collect              Filter
              │                   │
              └─────────┬─────────┘
                        │
                        ▼
                 Wazuh Manager
                        │
                        ▼
               Decoders + Rules
                        │
                        ▼
                    Alert
                        │
                        ▼
                Wazuh Indexer
                        │
                        ▼
               Wazuh Dashboard
```

This separation is important:

**Agent configuration decides what data enters the pipeline.**

**Rules decide how that data is interpreted.**

---

# Configuration Philosophy

The configurations in this repository follow a simple principle:

> **Collect security-relevant telemetry, reduce unnecessary noise, and generate meaningful alerts.**

The goal is not to create the largest possible amount of logs.

The goal is to create **high-quality security telemetry** that can actually be used by a SOC team.

---

# Configuration Example

A simplified Wazuh configuration may look like:

```xml
<ossec_config>

    <!-- Windows Security Events -->
    <localfile>
        <location>Security</location>
        <log_format>eventchannel</log_format>
    </localfile>

    <!-- Windows System Events -->
    <localfile>
        <location>System</location>
        <log_format>eventchannel</log_format>
    </localfile>

    <!-- Windows Defender -->
    <localfile>
        <location>Microsoft-Windows-Windows Defender/Operational</location>
        <log_format>eventchannel</log_format>
    </localfile>

</ossec_config>
```

The exact configuration should be adapted to the organization's monitoring requirements.

---

# Applying Configuration

After modifying the Windows agent configuration, restart the Wazuh service:

```powershell
Restart-Service -Name wazuh
```

Wazuh recommends validating configurations before applying them. For the agent, configuration testing can be performed using:

```bash
/var/ossec/bin/wazuh-agentd -t
```

and log collection configuration can be tested using:

```bash
/var/ossec/bin/wazuh-logcollector -t
```

---

# Centralized Configuration

For larger environments, manually modifying `ossec.conf` on every endpoint is not practical.

Wazuh supports centralized configuration through:

```text
agent.conf
```

This allows configurations to be distributed to groups of agents from the Wazuh Manager.

This is especially useful when managing:

```text
10 endpoints
100 endpoints
500 endpoints
1000+ endpoints
```

Instead of manually changing every Windows machine, the configuration can be managed centrally.

Wazuh documentation notes that centralized `agent.conf` settings take precedence over local agent settings.

---

# What This Repository Provides

This repository is intended to provide practical Wazuh XML configurations that can be used as a starting point for:

* Windows Security Monitoring
* SIEM Log Optimization
* Event Collection
* Event Filtering
* Security Monitoring
* SOC Operations
* Threat Detection
* Blue Team Operations

The configurations can be adapted according to the organization's infrastructure, security requirements, and monitoring strategy.

---

# Important Note

Do not blindly deploy XML configurations into production.

Always:

1. Review the configuration.
2. Understand which events are being collected.
3. Test the configuration.
4. Monitor false positives.
5. Tune event collection.
6. Validate Wazuh Manager performance.
7. Confirm that important security events are not being excluded.

A good SIEM is not the one that receives the most logs.

**A good SIEM is the one that receives the right logs.**

---

## Author

**Khalid Haimur**

Cybersecurity | SIEM | SOC | Blue Team | Threat Detection

GitHub:
https://github.com/Khalidhaimur

---

## References

* Wazuh Documentation – Local `ossec.conf` Configuration
* Wazuh Documentation – Windows Log Collection
* Wazuh Documentation – `localfile`
* Wazuh Documentation – Wazuh Ruleset XML Syntax
