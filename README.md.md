# Network Attack Analysis: SYN Flood Incident Report

A network log analysis exercise identifying and explaining a Denial of Service (DoS) attack based on raw connection logs.

## Scenario

A company's website began returning connection timeout errors. As part of the response, I reviewed network logs to identify the root cause and explain the technical mechanism behind the outage.

## Findings

**Attack type identified:** SYN Flood (a network-level Denial of Service attack)

The logs showed repeated SYN requests originating from a single source IP address, without the expected follow-through of a normal TCP handshake.

## Technical breakdown

A normal TCP connection follows a three-step handshake:
1. Client sends `SYN`
2. Server responds `SYN, ACK`
3. Client responds `ACK` — connection established

In this incident, the attacker initiated the handshake correctly a handful of times, then began flooding the server with `SYN` requests it never completed. Each incomplete handshake left a connection "half-open," consuming server resources while it waited for a response that never came. As the volume of unanswered SYN requests grew, the server's connection table filled up and it could no longer accept legitimate requests — resulting in the timeout errors users experienced.

## Business impact

- Website downtime for legitimate users
- Potential exposure of company data/systems during the disruption
- Financial and reputational risk from an extended outage

## Skills demonstrated

- Reading and interpreting raw network logs
- Identifying attack signatures (SYN flood vs. other DoS variants)
- Explaining technical findings in terms of business impact
- Understanding of the TCP three-way handshake and how it can be abused

## What I'd do next

- Recommend rate-limiting SYN requests per source IP
- Recommend enabling SYN cookies to avoid resource exhaustion
- Set up alerting for abnormal SYN-to-ACK ratios going forward

## Background

Completed as part of the Google Cybersecurity Certificate (Sound the Alarm: Detection and Response), adapted here as a standalone portfolio write-up.
