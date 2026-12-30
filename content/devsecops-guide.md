Title: The DevSecOps Guide: Hardening, IAM, and Incident Response
Date: 2026-08-15
Category: DevSecOps
Tags: devsecops, security, iam, kubernetes, incident-response, tls
Slug: devsecops-guide
Og_image: images/og/devsecops-guide.png
Author: Oliver Rivas
Summary: A hub for the DevSecOps writing on rivassec.com: IAM blast radius, TLS, incident response, and controls that hold up in production.

<!-- TODO: expand intro - flesh out the narrative framing for each cluster
     (IAM, cryptography/TLS, incident response, adoption-as-control) and add a
     short "start here" recommendation for new readers. -->

This is the hub page for the DevSecOps writing on rivassec.com. The posts below
share one throughline: security controls only matter if they hold up under real
operational pressure - the day a role is assumed at scale, the moment an alert
fires against your own tooling, or the 208th day of uptime.

## Identity and Access

- [secure-iam-lint v1.2.0: Catching Guardrails That Never Fire](secure-iam-lint-v1-2-0.html)
- [IAM Blast Radius in CI: Designing a Gate That Fails Closed](iam-blast-radius-github-action.html)
- [IAM Blast Radius Is an Architecture Problem, Not a Policy Problem](iam-blast-radius-architecture-problem.html)
- [IAM Roles That Fail Loud: Small Defaults, Big Difference](iam-safe-defaults-fail-loud.html)
- Interactive: [IAM Blast Radius analyzer](/tools/iam-blast-radius/) - paste an IAM policy, see its potential blast radius in your browser
- [Testing an IAM Analyzer Against Its Own Claims](testing-an-iam-analyzer-against-its-own-claims.html)
- [Elasticsearch Snapshot Verification, Minimal Privileges](elasticsearch-secure-snapshot-verification.html)

## Cryptography and Transport

- [TLS Has Three Jobs. Forget the Rest.](tls-three-jobs.html)

## Operating Under Pressure

- [Every Alert Is Your Alert: When IR Tooling Trips Your Own EDR](every-alert-is-your-alert.html)
- [Finding the Cryptominer Hiding in a Docker overlay2 Layer](cryptominer-in-the-docker-layer.html)
- [The 208.5-Day Kernel Bug: Uptime, Overflow, and Risk](208-day-kernel-bug-lessons.html)
- [Taming the OOM Killer: Process Priorities on Linux](oom-killer-process-prioritization.html)
- [Bandit-Clean Pwnagotchi Plugins: How subprocess Goes From Risk to Routine](pwnagotchi-plugin-bandit-hardening.html)
- [Never Lose Connection: Multi-Phone Bluetooth Tethering for Pwnagotchi](pwnagotchi-bluetooth-tethering.html)
- [Hardening Kubernetes Deployments](hardening-k8s.html)
- [The 2012 Leap Second: When Time Broke Java and the Cloud](leap-second-chaos-2012.html)
- [The Teensy That Failed in Public: An EFI Brute Force, Hours Late](teensy-efi-bruteforce-hours-late.html)

## Program and Adoption

- [Adoption Is a Security Control: Notes from Paving a Road](paved-road-adoption-as-control.html)
- [The Discovery Layer Is Broken: Hiring as an Observability Problem](hiring-discovery-layer-broken.html)
- [The Trust Decay: Why Modern Hiring Has Become an Adversarial System](trust-decay-adversarial-hiring.html)

## AI Security and Threat Intelligence

- [Qualifying a Local Model Is a Production Gate, Not a Benchmark](local-model-qualification-production-gate.html)
- [When Security Guardrails Become Obstacles: 40 Days of Denied Tool Calls](when-security-guardrails-become-obstacles.html)
- [The Laptop Is the Point of No Return: DPRK IT Worker Fraud](detecting-dprk-it-worker-hiring-fraud.html)
- [When the Output Carries the Signal: Claude, SynthID-Text, and the New Detection Attack Surface](claude-synthid-text-watermark-attack-surface.html)
- [Prompt Injection Will Become a Supply Chain Evasion Technique](prompt-injection-supply-chain-evasion.html)
- [Catching a Nation-State Proxy: OSINT on Twitter](venezuela-twitter-proxy-osint.html)
- [When Telemetry Turns Predatory: A DevSecOps Look at Digital Repression in Venezuela](telemetry-turns-predatory.html)
