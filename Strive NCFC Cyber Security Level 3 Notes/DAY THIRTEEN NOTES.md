### DAY THIRTEEN NOTES ###

## UNIT 4 DEVELOP AN INCIDENT POST-MORTEM (IPM) REPORT # 

# WHAT IS AN INCIDENT POST MORTEM # 

- Process intended to help learn from past incidents 
- 48-72 hrs after the attack has finished is the normal timescale due to the human element and evidence gathering 
- Blame-free analysis: CANNOT BECOME A FINGER POINTING EXERCISE 
- Peacetime opportunity to reflect, what went well what went poorly 

# STRUCTURE OF AN INCIDENT POST-MORTEM # 

The report will often have a range of these but Executive Summary and Root cause identification are 100% necessary 

Executive summary 
lead up 
fault 
impact 
detection 
response 
recovery 
root cause identification 
recurrence 
lessons learnt 

- Root Cause Identification: the 5 Whys (Keep asking 'why' until you get to the root cause) 

# IMPORTANT POINTS # 

- Integrity 
  - Allows everyone to contribute, learn and build trust 
  - Blameless post mortems can be challenging to write but this shouldn't be the focus 
  - An 'OWNER' is an accountable individual who performs select admin tasks, follows up and drives the post mortem to completion

- Rigour 
  - Skimping on details and not doing it properly will not help
  - Link to tickets, updates, screenshots, monitoring charts anything and all relevant data in all formats 

- Discipline 
  - Post mortems must be reviewed and learned from with regular review sessions 
  - Owner arranges the reviews 
  - What have we learnt? Have the changes been implemented? 
  - Transparency to help other in the company learn 
  
  
  
## UNIT 2 UNDERSTANDING THREAT MODELS ## 

Threat modelling is used to evaluate potential risks. Often a team will use multiple models 

Cyber Kill Chain is most common. 

3 others: 

# STRIDE # 
- https://www.youtube.com/watch?v=J3V4x5QtFus

- DFD -> Data flow diagrams. 0 level is basic. Level 1 & 2 go into more and more detail. Architecture diagrams

- Trust boundaries are places in the DFD where trust level change e.g. external user -> internal user. Normal user -> admin user 

Look at all trust boundaries in the DFD and compare with all 6 categories of threats STRIDE. Strengths and weaknesses for both sides of the boundary (in and out) (mitigations = strengths) (vulnerabilities = weaknesses) 

- Developed by Microsoft, 6 categories of threats. 

1. Spoofing - impersonating another person or system, violating authenticity 
2. Tampering - Modifying data without authorization, violates integrity 
3. Repudiation - Denying an action and making it impossible to trace back to you (counter with logs and digital signatures) 
4. Information Disclosure - Exposing sensitive information violating confidentiality (counter with encryption & access controls)
5. Denial of service - Overloading or disrupting services, violating availability (counter with traffic filters and load balancing) 
6. Elevation of Privilege - Gaining unauthorized access to higher-level functions, violating authorization. (counter with least privilege and system updates)


- Microsoft threat model tool: can create a data flow diagram with all IT components you can track where all 6 threat categories may appear


# CVSS #
- https://www.youtube.com/watch?v=HkBNhzhvY4E
- Usually used alongside STRIDE: P2P 9.2 

1. Common 
2. Vulnerability 
3. Scoring 
4. System

- Understand a vulnerability from multiple perspectives: 

1. Attack vector: Can the vulnerability be carried out locally, physically or over the network
2. Attack Complexity: Is the vulnerability easy or difficult to exploit 
3. Permission required: Does the attacker need a level of privilege to carry out the attack or can it be done unauthenticated 

CIA Triad: (high or low) - gives a better view of impact 

4. confidentiality, 
5. integrity 
6. availability 

# Attack Tree #

- Representation of a goal that an attacker wants to achieve. Goal centric threat modelling approach
- Representation of an attackers plan 
- Final step is to apply the attack tree to the asset you want to protect 
