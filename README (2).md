# Rocksters Interactive — Security Risk Assessment (CIA Triad)

A security posture assessment for a fictional global game development studio, evaluating its risk landscape through the Confidentiality, Integrity, and Availability (CIA) triad, and proposing a defense-in-depth remediation architecture.

## Scenario

Rocksters Interactive manages millions of players' personal data, in-game payment information, and proprietary game engine source code, operating live-service multiplayer titles with 24/7 uptime requirements. The assessment identifies where its current security posture falls short and what a mature defense should look like.

## CIA Triad findings

**Confidentiality**
- Over-permissive internal access — junior staff have the same file access as lead engineers, exposing source code to unnecessary risk
- Player PII and payment data are not consistently encrypted → recommendation: mandatory AES-256 encryption aligned with ISO/IEC 27001

**Integrity**
- The flagship multiplayer title relies on a client-side trust model, making it vulnerable to memory-injection cheating and economy manipulation
- Recommendation: migrate to an authoritative-server model where the server validates every action before it's rendered
- Update pipelines should be SHA-256 verified to guarantee patches reach players unaltered

**Availability**
- Legacy, geographically concentrated data centers can't absorb traffic surges during game launches, risking costly outages
- Recommendation: move to auto-scaling cloud infrastructure that can spin capacity up and down with demand

## Threat landscape

- Credential stuffing / account takeover from third-party data leaks
- Distributed Denial of Service (DDoS) attacks against live-service infrastructure
- Social engineering and APTs targeting developer credentials and unreleased source code

## Defense-in-depth architecture proposed

![Defense-in-depth architecture](./images/defence-in-depth-architecture.png)

- **Network layer:** DMZ-isolated public-facing servers behind a Next-Generation Firewall (NGFW) with DDoS scrubbing
- **Host layer:** hardened OS images and EDR on all servers and developer workstations
- **Application layer:** WAF protection, encrypted PII database, kernel-level anti-cheat for the game client

## Access control recommendations

- **Role-Based Access Control (RBAC)** — access strictly scoped to job function
- **Principle of Least Privilege** — standard accounts for daily work, separately monitored admin accounts for maintenance
- **Mandatory MFA** — for all employee logins, VPN access, and source-code repository commits

## Prioritized recommendations

1. **Highest priority (low cost):** enforce MFA everywhere, audit RBAC across all accounts
2. **Medium priority:** deploy EDR and DLP fleet-wide, encrypt legacy databases with AES-256
3. **Long-term:** migrate to cloud infrastructure, contract annual third-party penetration testing, add anti-DDoS scrubbing

## Skills demonstrated

- CIA triad risk analysis applied to a real-world business context
- Defense-in-depth architecture design
- Access control strategy (RBAC, least privilege, MFA)
- Cost-prioritized security recommendations for senior management
