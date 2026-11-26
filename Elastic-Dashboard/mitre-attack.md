# MITRE ATT&CK

## What it is

[MITRE ATT&CK](https://attack.mitre.org/) is a public knowledge base of how real attackers behave. It catalogues their **TTPs**:

| Term | Meaning | Example |
|------|---------|---------|
| **Tactic** | The attacker's goal (the *why*) | Persistence |
| **Technique** | How they reach that goal (the *how*) | Creating a new account |
| **Procedure** | How a specific group actually does it | The exact commands a known group runs |

It's split into **matrices** for different environments, such as Enterprise, Mobile and Cloud. Each matrix lines up tactics with the techniques used to achieve them.

## How a SOC uses it

| Use | In short |
|-----|----------|
| Detection and response | Build alerts and playbooks around known attacker techniques |
| Gap analysis | See which techniques you can't detect yet, and fix the biggest gaps first |
| SOC maturity | Measure how many techniques the team can detect and respond to |
| Threat intelligence | Describe attacks in a common language that other teams understand |
| Intel enrichment | Add context to alerts and IOCs by linking them to known techniques |
| Behavioural analytics | Turn techniques into "normal vs abnormal" behaviour rules |
| Red teaming / pentesting | Copy real attacker techniques to test the defences |
| Training | A structured way to learn how attacks work |

## Key takeaway

ATT&CK gives defenders a shared map of attacker behaviour. That makes it easier to plan detections, find blind spots and talk about threats consistently.
