---
layout: post
title: "Before Blocking Traffic, Watch What You Would Block"
date: 2026-12-17 09:00:00 +0100
categories: systems docker networking security operations
excerpt: "A Docker firewall policy can be observed before it is enforced. The logs help reveal dependencies, but they do not prove that every workload has been exercised."
---

I run self-hosted services in Docker. Some publish ports on the host so that other systems can reach them. I wanted a clearer boundary around that access: permit traffic from intended networks and block other connections to published container ports.

Changing a firewall policy is easy. Knowing everything that depends on the existing policy is harder. A service may be reached by an automated job that runs only once a week, or by a client that is not obvious from the application's configuration. Blocking first would make those dependencies visible, but possibly as an outage.

The approach was to separate observation from enforcement. The proposed Docker firewall configuration first logged traffic that matched the candidate blocking policy. Turning those matches into actual blocks was a separate decision.

## Why Docker needs a closer look

On Linux, Docker creates firewall rules for bridge networking and published ports. Published traffic can be diverted before the ordinary UFW rules an administrator might expect it to encounter. Docker documents this interaction and recommends accounting for it when filtering container traffic.[1]

With Docker's iptables firewall backend, `DOCKER-USER` is the documented place for user-defined forwarding rules that should run before Docker's own forwarding rules.[2] This is a distinction from Docker's native nftables backend, which has different integration points.[3]

There is another detail when interpreting matches: by the time traffic reaches `DOCKER-USER`, destination NAT has already taken place. The visible destination can therefore be the container address and port rather than the original host address and published port. Docker documents the connection-tracking options for matching the original destination when needed.[2]

## Observe the candidate policy

The configuration used an allowlist for intended source networks. Traffic outside that set was logged as a candidate for blocking, while enforcement remained disabled. A log entry meant that traffic matched the candidate policy. It did not mean the firewall had blocked the connection.

This distinction is important. An iptables `LOG` target records a matching packet but does not itself terminate rule evaluation. Later rules can still accept or drop it.[4] Log-only is therefore not a firewall bypass in general; it means that this particular candidate rule does not itself enforce the proposed block. Other existing controls still apply.

The useful question is not simply how many log entries appeared. It is what each unexpected match represents:

- Which source initiated the connection, and which service was it trying to reach?
- Is that access expected and necessary, or is it unrelated to an intended workload?
- Is the destination shown before or after address translation?
- Is this one connection producing many packet-level entries?

A match is a lead to investigate, not an instruction to add an exception. An exception should correspond to a real access requirement. Otherwise the allowlist gradually becomes a record of everything that happened to connect.

## Quiet logs are not proof

Observation only covers traffic that occurs during the observation window and reaches the relevant rule. A few quiet days say little about a monthly job or a rarely used recovery path. Logging limits, retention, collection failures, rule ordering and traffic that never traverses this chain can also hide evidence.

The practical response is to combine logs with an inventory of important paths. For each representative service, identify the expected client and exercise a normal request. Include scheduled jobs, monitoring and recovery workflows where practical. Check that the logging path itself works, too: a controlled test that should match the candidate policy is more informative than assuming silence means nothing matched.

That still cannot prove every dependency has been found. It does make the remaining uncertainty explicit.

## Enforcement is a separate change

Before enforcement, I would review unexpected matches, test representative allowed and disallowed paths, and decide how to recover if an important client loses access. That includes access to the host for rollback and a way to verify the effective rules after the change. Existing connections may behave differently from new ones, so the test should include new connections rather than relying on an already-open session.

Enforcement should then be applied deliberately, with a way back and verification of both outcomes: intended traffic still works, and a controlled request that should be denied actually fails. Afterward, continued monitoring matters because the first observation window will not have exercised every workload.

The available record for this change describes the log-only phase and leaves enforcement as a separate decision. It does not establish that enforcement was subsequently enabled, or that a particular outage was prevented.

## The useful boundary

A dry run does not make a firewall change safe by itself. It changes the order in which the risk becomes visible. Instead of learning about a dependency from a failed request, there is an opportunity to investigate it while the existing behaviour is still in place.

The engineering decision is to keep observation, evaluation and enforcement distinct. Logs supply evidence for that decision. They do not make it for us.

## References

1. [Docker: Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
2. [Docker: Docker with iptables](https://docs.docker.com/engine/network/firewall-iptables/)
3. [Docker: Docker with nftables](https://docs.docker.com/engine/network/firewall-nftables/)
4. [iptables-extensions manual: LOG target](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html)
