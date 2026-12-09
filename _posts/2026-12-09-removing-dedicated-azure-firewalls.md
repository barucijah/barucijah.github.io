---
layout: post
title: "Removing 11 dedicated Azure Firewalls without anyone noticing"
date: 2026-12-09 01:20:00 +0100
categories: [Azure, Cost]
tags: [azure, firewall, terraform, finops]
---

> **Draft** — numbers are real, names are genericized.

We run a multi-tenant Kubernetes platform on AKS across six Azure regions,
in two environments (non-prod and prod). For years, every regional landing
zone shipped with its **own dedicated Azure Firewall** — plus the central
hub firewalls that our network team operates anyway.

That's double inspection, double rules maintenance, and — most visibly —
double cost. This is the story of removing eleven dedicated firewalls
with zero tenant disruption, and what it saves.

## The numbers first

An idle **Azure Firewall Standard** costs about **€500 per month** just for
being deployed (~$1.25/hour, before any traffic processing). Our actual
Cost Management data for the non-prod subscription showed:

| | |
|---|---|
| Dedicated non-prod firewalls | 6 (one per region) |
| Actual cost per firewall | ~€420–600/month |
| Non-prod spend, Jan–Nov | **~€32,000** (pre-tax, EUR) |
| Total firewalls removed (both envs) | **11** |
| Gross run-rate saving | **~€5,500–6,000/month ≈ €65–70k/year** |

Honesty section: it's a *gross* saving. Traffic still flows through the
shared hub firewalls, so some of it comes back as processing charges and
internal chargeback. Public IPs, logging and peering are also separate
line items. But the deployment charge — the biggest chunk — is simply gone.

## Why it worked: the traffic had already moved

The single most important fact about this cleanup: **we didn't remove
firewalls that were carrying traffic.** The actual migration happened
earlier and separately — route tables in each region were repointed from
the local firewall to the shared hub firewall, and the platform ran like
that long enough to trust it.

By the time the removal PRs came, the dedicated firewalls were warm,
expensive decoration. That's the whole disruption story: **decouple the
routing change from the decommissioning.** Each step is boring on its own.
Boring is the goal.

## How the removal was structured

**One region, one PR.** Five separate pull requests, reviewed and applied
independently. When something looks off in region three, regions four and
five haven't happened yet.

**A parallel module version instead of in-place surgery.** Our network
Terraform module gained a `_v1` sibling: identical, minus the firewall
resource and its rules. Regions migrated by switching the module source —
easy to diff, easy to revert.

**Keep what tenants own.** The *firewall policies* stayed. Tenants manage
their own rule collection groups against those policies, and deleting them
would have turned a cost cleanup into a tenant migration project. Resource
lifecycle boundaries matter more than tidiness.

**Watch for shared infrastructure hiding in "firewall" code.** In one
region, the firewall-logging Terraform also owned an Event Hub namespace
and a Function App — which other services used for their own log shipping.
Deleting "the firewall logging" would have broken an unrelated pipeline.
We found it by reading the plan, not by being clever.

## Gotchas we hit anyway

- **Provider version drift.** While the cleanup was in flight, a shared
  AKS module bumped its minimum AzureRM provider version. A region whose
  root still pinned the old version failed CI at `terraform init` — after
  its own PR had passed. Lesson: module version bumps and root pins need
  to move together, or CI needs a canary for it.
- **Branch tracking.** One feature branch was accidentally created
  tracking `main`, and a push went straight to the default branch. Create
  cleanup branches with `--no-track`. Ask me how I know.
- **Terraform plans add things you didn't touch.** Reviewing removal plans
  surfaced unrelated drift (a provider wanting to "fix" resources that
  live happily in Azure). Every plan line got read. Tedious, worth it.

## Takeaways

1. **Migrate routing first, delete later.** Never combine the two.
2. **Region by region, PR by PR.** Blast radius is a choice.
3. **Respect ownership boundaries** — tenant-managed policies survived.
4. **Read the whole plan.** Shared resources hide in the strangest modules.
5. **Measure actual costs, not list prices.** Cost Management queries made
   the business case unarguable: ~€500/month per firewall, eleven times.

The platform behaves exactly as before. The invoice doesn't.
