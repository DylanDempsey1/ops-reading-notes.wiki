## What is the main goal of Threat Hunting and how is it different from traditional threat monitoring?
- Threat Hunting refers to a proactive approach where security analysts or threat hunters actively seek out, identify, and isolate threats that may have gone undetected by automated security tools. The goal of threat hunting is to minimize the dwell time (the time between when a threat infiltrates a system and when it's detected) and reduce the potential damage that a threat can cause. This process involves the use of both automated tools and human analytical skills.

## What are the four types of YARA rules and what does each one of them use to identify and classify malicious software?
- Meta Rules: These are descriptive rules that include metadata about the malware, such as its author, date of creation, description, etc.

- String Rules: These rules are based on unique string values that may be found within the malware. These could include specific text, binary strings, or regular expressions.

- Condition Rules: These rules identify where or when a string or pattern occurs. They are based on logical operations and can be used to create more complex rules.

- External Variables: These are a special type of condition rule. External variables allow you to define variables outside the YARA rule and use them within your condition.


## How are YARA rules similar to how Anti-Virus programs detect malicious software?
- YARA rules and Anti-Virus programs have a similar objective, which is to detect and identify malware. Both use signatures or patterns that are unique to specific types of malware to identify them.