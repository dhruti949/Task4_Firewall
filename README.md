# Task 4: Setup and Use a Firewall

## Objective

The objective of this task is to configure and test basic firewall rules to allow or block network traffic using Windows Firewall. This helps in understanding how firewalls protect systems from unauthorized access.

---

## Tools Used

* Windows OS
* Windows Defender Firewall
* Command Prompt (Admin)

---

## Steps Performed

### 1. Open Firewall Settings

* Open Control Panel
* Navigate to:
  `Windows Defender Firewall → Advanced Settings`

---

### 2. View Existing Rules

* Click on "Inbound Rules"
* Observed all pre-configured firewall rules

---

### 3. Create a Rule to Block Port 23 (Telnet)

* Click "New Rule"
* Select "Port"
* Choose "TCP" and enter port "23"
* Select "Block the connection"
* Apply to all profiles (Domain, Private, Public)
* Name the rule: "Block Telnet Port 23"

---

### 4. Test the Rule

Command used:

telnet localhost 23

* The connection failed, confirming that the firewall rule is working correctly.

---

### 5. Remove the Rule

* Deleted the rule "Block Telnet Port 23"
* Restored firewall to original state

---

## Screenshots

Screenshots are included in the `screenshots` folder:

* Firewall dashboard
* Inbound rules list
* Created rule
* Telnet test result
* Rule deletion

---

## Key Concepts

A firewall is a security system that monitors and controls incoming and outgoing network traffic based on predefined rules.

* Inbound Rules: Control incoming traffic to the system
* Outbound Rules: Control outgoing traffic from the system

Port 23 is used by Telnet, which is an insecure protocol that transmits data in plain text. Blocking it helps improve system security.

---

## Outcome

* Learned how to configure firewall rules
* Understood how ports can be blocked or allowed
* Successfully tested firewall behavior using Telnet

---

## Conclusion

This task provided hands-on experience with firewall configuration and demonstrated how network traffic can be controlled to enhance system security.

---
