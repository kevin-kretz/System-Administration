# Firewalls
## Introduction
### What is a firewall
- A security device (hardware or software)
- Monitors and controls network traffic (ingress & egress)
- Rules

## Core Concept
The firewall is like a traffic cop. It decides which traffic is allowed to pass through and which traffic is blocked.
- Ingress Traffic - Traffic coming *into* your network
- Egress Traffic - Traffic going *out of* your network

### Ingress Traffic
- Internet to your pc (downloading a webpage)

## Egress Traffic
- Data going out of your network (sending an email)

## Where do firewalls sit?
- Perimeter - at the edge of your network (internet gateway)
- Internal - segmenting large networks
- Host-based - On individual computers (software based firewall)

## Key Concepts
- Rules/Policies - Instructions for how to handle traffic
- Default Deny - Block everything unless allowed
- Stateful vs Stateless - Track connections vs. treats each packet individually

## Types of Firewalls
1. Packet Filtering Firewalls

   Examine basic packet info: IP, Port, Protocol
   - Pros: simple, fast, low cost
   - Cons: limited context, vulnerable to spoofing, no application awareness

2. Stateful Inspection Firewalls

   Maintain a "state table" to track active connections. Allows legit traffic to return traffic automatically
   - Analogy: Bouncer who remembers you
   - Pros: More secure than packet filters, better performance for established connections
   - Cons: More complex, limited application visibility

3. Proxy Firewalls

   Acts as an intermediary, inspecting traffic at the application layer
   - Analogy: Concierge who handles and inspects requests
   - Pros: Deep packet inspection, application-aware filtering.
   - Cons: Performance overhead (latency), application specific

4. Next Gen Firewalls (NGFWs)

   Combine traditional functions with advanced features like IPS, application control, and threat intelligence.
   - Analogy: Highly intelligent security system with behavior analysis
   - Pros: Comprehensive security, protects against modern threats
   - Cons: More complex, higher cost, resource intense.

## The Rule Set
Firewalls process rules in a specific order. Once a packet matches a rule, the action is taken.

### Anatomy of a Rule:
  - Source: IP, Network, User
  - Destination: IP, Network, Service
  - Protocol: TCP, UDP, ICMP, etc.
  - Port: 80, 443, 22, etc.
  - Action: Allow, Deny/Reject, Drop

