---
title: "Power BI Workspace Roles: What Admin, Member, Contributor, and Viewer Can Actually Do"
date: "2027-01-01"
tags: ["power-bi", "governance", "beginner"]
excerpt: "The four workspace roles in Power BI look like a simple permissions ladder, but the gaps between them trip up almost every team the first time someone can't do something they assumed they could."
---

Someone on the team gets added to a Power BI workspace, opens a report, and immediately hits a wall — they can't edit a visual, or can't add a teammate, or can't see a dataset they swore they had access to last week. Workspace roles aren't a single on/off switch; they're four distinct tiers, and the differences between them matter more than the names suggest.

**1. Viewer is read-only, full stop.** A Viewer can open reports and dashboards in the workspace, interact with slicers and filters, and export data they're allowed to see — but can't edit a report, change a dataset, or republish anything. This is the right default for stakeholders who only ever need to consume a report, not build on it.

**2. Contributor can build, but can't manage who else is in the room.** Contributors can create, edit, and publish reports and datasets within the workspace — effectively full building rights — but they can't add or remove other members, and they can't change workspace-level settings like the workspace's storage format or its connection to a deployment pipeline.

**3. Member can build *and* manage the guest list.** A Member has everything a Contributor has, plus the ability to add or remove other Viewers, Contributors, and Members. This is the role that quietly causes the most confusion, because it sounds like a lesser version of Admin when it's actually closer to a Contributor with invite rights.

**4. Admin is the only role that can touch the workspace itself.** Only an Admin can rename or delete the workspace, change its license mode (Pro vs. Premium-per-user vs. Fabric capacity), manage its connection to deployment pipelines, and add or remove other Admins. Losing the last Admin on a workspace — say, when that person leaves the company — is a real problem, which is why every workspace should have at least two.

**5. Workspace roles are not the same thing as an App's audience.** Granting someone a workspace role gives them access to the *workspace itself*, including every report and dataset in development inside it. Distributing a finished report to a wider audience — executives, other departments — should usually go through a published **App** with its own audience list instead, so viewers only ever see the polished, published version and never a half-built report someone is mid-edit on.

**6. The most common mistake is over-granting Contributor.** It's tempting to make everyone who "just needs to tweak a chart" a Contributor, but that also hands them the ability to edit the shared dataset, delete visuals another analyst built, or publish a broken report over a working one. If someone only needs to view and occasionally export, Viewer is enough; reserve Contributor for people actually building reports.

**7. Roles are managed from one place: Manage access.** From the workspace list, click the **•••** next to a workspace and choose **Manage access** (or **Workspace access** depending on your tenant's Power BI version) to see and change every person's role. This is also where you'd notice, after an audit, that a contractor who left six months ago is still sitting there as a Member.

Workspace roles decide who can change what, not who can see what data — row-level security and sensitivity labels still apply on top of whatever role someone holds. Getting the role right mostly means asking one question before adding anyone: does this person need to build here, or just read what's already built?
