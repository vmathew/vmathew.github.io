---
layout: post
title: "Coming Home from the Cloud: What Runs on My NAS, and Why"
date: 2026-11-26
categories: [AI, Architecture]
tags: [Self-Hosting, Homelab, NAS, Local AI, RAG, Privacy, Password Manager, Monitoring, Ollama, pgvector]
description: "In a month when open-source AI agents were tied to break-ins at organizations far better defended than me, I moved my photos, videos, key documents and AI tools onto a small box at home. It doesn't fix the problem; it limits what I'm exposed to. Six jobs, one rule, the open-source tools I used, and an order to build it in if you want to do the same."
author: Vivek Mathew
image: /assets/og/coming-home-from-the-cloud.png
figure: homelab--coming-home.svg
---

# Coming Home from the Cloud: What Runs on My NAS, and Why
<figure class="fig">
{% include figures/homelab--coming-home.svg %}
</figure>

November was the month attacks run by AI agents became ordinary news.

On November 13 the FBI [warned](https://www.theregister.com/cyber-crime/2026/11/16/attackers-are-using-ai-agents-to-automate-cybercrime-at-industrial-scale-fbi-and-aws-warn/5310223) that criminals and state-linked groups have been using Artex since at least August. Artex is a free, open-source framework built for security testing: you give it a goal in plain language and it hands the work to a set of AI agents, which carry out the stages of an intrusion on their own. The incidents tied to it so far:

- **The European Commission** [confirmed an "AI generated" campaign](https://www.techrepublic.com/article/news-european-commission-ai-assisted-cyberattack-emea/) that kept staff HR systems offline for more than ten days.
- **Financial institutions in South Korea** lost personal information on about 67,000 people, [according to the FBI](https://www.dallasnews.com/business/technology/article/fbi-dallas-hackers-warning-22535909.php).
- **Self-hosted AI tools** were swept for credentials. Amazon's decoy servers [recorded agents hunting API keys](https://thehackernews.com/2026/11/amazon-uncovers-ai-agent-campaign.html) in exposed installs of popular AI gateways, then using the stolen keys to pay for the models that ran the hunt. Amazon can't verify what the agents claimed to take.
- **The CIA and the Office of the Director of National Intelligence** [confirmed a breach](https://cyberscoop.com/cia-odni-osint-data-breach/) of an unclassified system. Investigators [reportedly suspect](https://www.cnn.com/2026/11/24/politics/cia-odni-hack-unclassified-information) Artex there too, though that isn't officially confirmed.

<figure class="fig">
{% include figures/threat--one-goal-many-agents.svg %}
<figcaption>The stages are old. Having software walk through them unattended is what's new.</figcaption>
</figure>

I spend my working days on agents: the loop, the tools, the harness around the model. This is the same architecture pointed the other way. When the work of breaking in is automated it gets cheap, and when it gets cheap, being too small to bother with stops being a defense.

I'd already been moving my own data out of cloud services and onto a small storage box at home. It was a slow, someday project. This month turned it into a decision: my photos, my videos, my key documents, and the tools I use on them stay local.

This post is a tour of what that looks like. It isn't a step-by-step guide. My aim is to show that the whole thing fits on one modest box, name the open-source tools so you can look them up, and give you an order to build it in. If one person reads this and brings their family photos home, it was worth writing.

*Opinions here are my own and don't represent my employer. This is a personal project on personal hardware. I've left out addresses, names and anything else that describes my network, on purpose. The incidents above are as reported in the last week of November 2026; details may have moved since.*

---

## What moving home does and doesn't buy

I want to be careful here, because this is easy to oversell. Moving home does not fix the problem at the top of this post. Nothing I can do at home fixes it. What it does is limit my exposure, in two specific ways.

**I'm not in the sweep.** The tools in those incidents work by sweeping the internet for exposed services and trying whatever they find. Nothing in this build faces the internet, so there is nothing here for a sweep to find. Japan's Fugaku supercomputer was [entered this month](https://www.japantimes.co.jp/news/2026/11/17/japan/fugaku-unauthorized-access/) through a public page that showed its operating status. One public page was enough.

**I know what's running.** Everything here is a short list of tools I chose, read about and set up myself. When something changes, it's because I changed it. In the cloud, my data sat behind services and vendors I couldn't have listed if you'd asked me, and a breach at any of them was a breach of my data whatever I did.

That's the whole claim: fewer ways in, and a list I can actually hold in my head. Here is what it does not cover.

- **My own devices are now the way in.** A phished laptop or a compromised phone can reach everything I can.
- **I patch slower than a cloud provider.** A box in my house is not better run than theirs. Their security team is better than mine, because mine is me.
- **Most attacks on people don't go after storage.** Phishing and account takeover target email and banking, and those are still in the cloud for me like everyone else.
- **Losing the data is now a bigger risk than someone stealing it.** More on that under costs.

So: less exposed, not safe. And in exchange I become the operations team. Most of this post is about making that job small.

---

## One rule

Before any software, one sentence:

**Document content does not leave the local network.**

Not the files, not pieces of them, not the questions I ask about them. Metadata about the services may leave: a DNS lookup, a certificate request, an alert that something is down. Backups may leave only if they're encrypted on my side first.

<figure class="fig">
{% include figures/recall--what-leaves.svg %}
<figcaption>Writing the list down made every later decision a lookup instead of a debate.</figcaption>
</figure>

Every tool below was checked against that list before it went in.

---

## The box

<figure class="fig">
{% include figures/homelab--six-jobs.svg %}
<figcaption>The map for the rest of this post: local AI in the middle, and everything it depends on around it.</figcaption>
</figure>

A four-bay NAS with an ARM processor and 8 GB of memory, with the disks arranged so that one can fail without losing data. It runs containers and nothing heavier. No virtual machines, no GPU.

I've come to like the constraint. Eight gigabytes forces you to choose small, focused tools, and to give each one a memory limit so that a misbehaving service can't take the rest down. With everything in this post running, the containers use under 3 GB.

---

## Job 1: Getting in, privately

The first problem with a home server is reaching it when you're not home. The traditional answer is to open a port on your router, which is exactly the "one public page" problem.

I use [Tailscale](https://tailscale.com), a mesh VPN. My phone, laptop and the NAS join a private network that only my devices are on. From a coffee shop the NAS looks like it's in the next room, and from the public internet it doesn't exist. The same tool issues proper HTTPS certificates for the services, so browsers and apps don't complain.

Alongside it runs [AdGuard Home](https://adguard.com/adguard-home.html) as the DNS server for the house. It blocks ad and tracker domains for every device on the network, and sends the lookups it does make over an encrypted channel.

**If you do one thing first, do this.** Everything else is safer once nothing has to face the internet.

---

## Job 2: Passwords

This is the move I'd most encourage, and the one I was most nervous about.

A password vault is the most valuable file most people own. I moved ours from a commercial cloud service to [Vaultwarden](https://github.com/dani-garcia/vaultwarden), a lightweight server that works with the standard Bitwarden apps and browser extensions. Day to day nothing changed: same autofill, same phone app. The vault now lives at home.

What I set up, and would suggest:

- **Import, don't retype.** The export from the old service loaded in one step.
- **A passkey as the second factor.** Something physical, not a code sent by text.
- **Registration closed** once the family's accounts existed. Nobody else can create one.
- **A shared family collection** for the logins everyone needs, with personal vaults kept separate.

The fair worry is: what if the box is off? The apps keep an encrypted copy of the vault on each device, so passwords still fill in when the server is unreachable. You can't save changes until it's back. For a household, that's a fine trade.

---

## Job 3: Documents

Paper and PDFs go into [Paperless-ngx](https://docs.paperless-ngx.com). Drop a scan in a folder; it reads the text, tags it, files it, and makes it searchable. I use it for everything arriving from now on, and left the older archive where it was rather than re-filing a decade of folders.

---

## Job 4: Photos and video

For most families this is the biggest thing they keep in someone else's cloud, and the most personal.

<figure class="fig">
{% include figures/homelab--photos.svg %}
</figure>

My NAS came with its own photos app, and it does the job. The phone app backs up every photo and video to the box automatically, the way the cloud services do. Face recognition and object recognition run on the NAS itself, so I can search for a person or for "beach" and get results without a single image leaving the house. That's the same rule as everywhere else in this post: the recognition is useful, and it happens here.

If your NAS doesn't include a photos app, or you're building on a plain mini PC, [Immich](https://immich.app) is the open-source alternative. It has phone backup, face recognition and search by content, and it's the one most self-hosters reach for.

One caution: photos are the data you can least afford to lose, so this job raises the stakes on backup more than any other. More on that below.

---

## Job 5: Watching it

If I'm the operations team, I need to know when something breaks before my family tells me.

<figure class="fig">
{% include figures/homelab--watching.svg %}
</figure>

I write a lot about observability at work, so I'll be precise: this is monitoring, not observability. There's no metrics store and no tracing. On 8 GB that would cost more memory than the things being watched. What I have answers three questions, which turn out to be enough for a house.

**Is it up?** [Uptime Kuma](https://github.com/louislam/uptime-kuma) checks every container, and separately loads the password vault's web page the way a browser would, because "the container is running" and "the page works" are different facts.

**Will I find out?** When a check fails, a message goes to my phone through a Telegram bot. I tested it by stopping a service on purpose. An alert you've never seen fire is a hope, not an alert.

**Is anything growing?** Every container has a memory cap, and I look at the totals now and then.

The services that do real work also report on themselves. The document indexer (below) has a status page showing progress, what it skipped and why, and its recent log. That page has saved me more time than any dashboard would have.

One known gap: a monitor that runs on the box can't tell you the box itself is off.

---

## How it's kept: files, not clicks

Every service is defined in a Docker Compose file, and those files live in a git repository, hosted on the NAS itself with [Gitea](https://about.gitea.com). A small automated check validates the files on every change.

The rule I follow: **edit on the laptop, never on the box.** I learned it the usual way. I changed something directly on the NAS once, and a later deploy quietly put the old version back, undoing a security setting I thought was locked. Now there is one source of truth, and the box is a copy of it.

This matters most on the day the hardware dies. Rebuilding is: new box, restore the data, run the same files.

---

## Job 6: Local AI

This is the part I enjoy most, and the part where the rule does the most work.

<figure class="fig">
{% include figures/recall--two-boxes.svg %}
<figcaption>The NAS remembers. The laptop thinks. Document text never crosses the dashed line.</figcaption>
</figure>

The NAS can't run a useful language model, and I stopped trying to make it. So the work is split. The NAS holds the memory: documents, an embedding model, a search index. The laptop does the thinking: a chat app and a language model in the 7-billion-parameter class.

**An embedding service.** [Ollama](https://ollama.com) on the NAS runs one small model, nomic-embed-text, which turns a piece of text into a list of numbers that captures roughly what it's about. On this hardware that takes about 80 milliseconds. It's a shared utility: anything on the network that needs "find things similar to this" can call it.

**A search index over my documents.** A nightly job reads each file where it sits (read-only, no second copy), cuts the text into chunks, embeds them, and stores them in Postgres with the pgvector extension. Search combines meaning with exact keywords, because personal paperwork is full of reference numbers and names that only an exact match will find. 1,278 files became 14,707 chunks, and the whole index is 134 MB.

**A private assistant.** I call it Recall. The chat app sends my question to the NAS, gets back the ten most relevant passages with their file names, and gives them to the local model with one instruction: answer only from these, and say which. About two seconds once the model is warm.

**A guard.** My first version used a hosted model, and it worked. Then I looked at the request. Retrieval pastes the relevant passages into the prompt, so a "local" index with a hosted model still ships your documents out, one question at a time. The chat app now refuses any model address that isn't local unless I override it by hand. A rule that lives in my intentions is a rule I'll break on a tired evening.

What's next, all under the same rule: reading the scanned pages (29 percent of my files turned out to be images with no text the index can see), speech-to-text for recordings, a small MCP tool so other local tools can use the same search, and an always-on compute box so the assistant doesn't depend on my laptop being awake.

**An agent, carefully.** I'm also planning to run [OpenClaw](https://openclaw.ai), the open-source personal agent, on a local model. An assistant that answers questions is one thing. An agent that keeps running and can take actions is another, and after the opening of this post I'd be a hypocrite to treat it casually. Small local models are easier to talk into things than large ones, so the plan is the same one I'd give at work: a sandbox, a short list of tools, no reach into the password vault or the document folders until it has earned it, and no path to the internet it doesn't need. I'll write that up separately once it's running.

---

## What it costs, in honesty

**You are the help desk.** Budget an evening a month.

**Small models are small.** A laptop model is good at "find it and quote it" and weaker at reasoning across many documents. When an answer is wrong, it's almost always because the right passage wasn't retrieved.

**Redundant disks are not a backup.** A fire or a theft takes all four bays, and now that includes the family photos. An off-site copy, encrypted before it leaves, is the next thing on my list, ahead of every new feature. Don't copy my order on this one. Do it earlier.

**It's not free.** The box and disks are real money up front. I'm trading a monthly bill for a purchase and some of my time.

---

## If you want to build one

<figure class="fig">
{% include figures/homelab--build-order.svg %}
</figure>

The order I'd suggest, each step useful by itself:

1. **Write your rule.** One sentence about what may leave your network.
2. **Private access.** A mesh VPN, so nothing ever needs an open port.
3. **Passwords.** The highest-value move, and the apps make it painless.
4. **Monitoring with a phone alert.** Before you depend on anything.
5. **Put the config in git.** While there's still only a little of it.
6. **Encrypted off-site backup.** Earlier than I did.
7. **Photos, documents, then AI.** The parts your family will notice, built on everything above.

You don't need my hardware. An old laptop or a mini PC will run steps two through five this weekend.

---

## The same shape as the big one

Scaled up a few thousand times, this is the conversation every enterprise is having: what may reach which model, what faces the internet, who gets paged, and whether you could rebuild it from what's written down. The home version has one user and no committee, which makes the shape easy to see.

The cloud isn't going away, and I still use plenty of it. None of this makes me safe, and I'd distrust anyone who said a box in a closet could. But the things I can't afford to lose, or to have read, are now behind a short list of tools I understand, and out of reach of anything sweeping the internet for an open door. That's a smaller claim than "secure." It's also one I can stand behind.

<!--
LinkedIn blurb (paste above the link card after using the site's Share button):

This November the FBI warned that attackers are using a free, open-source AI agent framework to run break-ins end to end. It has been tied to an attack on the European Commission, to data theft at South Korean financial institutions, to sweeps of self-hosted AI tools for API keys, and, reportedly, to a breach at the CIA.

It's the same architecture I build with, pointed the other way. When breaking in gets cheap, being too small to bother with stops being a defense.

So I finished a project I'd been putting off: my photos, videos, key documents and AI tools now run on one small box at home, with nothing facing the public internet.

It doesn't fix the problem. It limits my exposure: nothing for an internet sweep to find, and a short list of tools I chose and understand.

Six jobs on 8 GB of memory:
- Private access over a mesh VPN, no open ports
- A self-hosted family password vault
- Scan-and-file for documents
- Phone photo and video backup, with face and object search that runs at home
- Uptime checks with phone alerts
- Local AI: embeddings, search, and an assistant that answers from my own documents without their text leaving the house

I wrote up what runs, which open-source tools I used, what it costs, and the order I'd build it in if you want to do the same.

Opinions here are my own and don't represent my employer.

#SelfHosting #Homelab #LocalAI #Privacy #RAG #CyberSecurity
-->
