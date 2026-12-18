---
title: 'DIY Video Server Hosting'
subtitle: SaaS is Dead?
description: >-
  How I use Ansible to provision a Jitsi video server on demand for a monthly Elixir meetup.
pubDate: '2026-12-08'
author: Cleaver Barnes
tags:
  - Elixir
  - Jitsi
  - Ansible
featured: false
draft: false
heroImage: /images/2026/12/hero-images/infinity-mirror-effect.jpg
heroCaption: >-
  “Infinity Mirror Effect” by Elsamuko, via Wikimedia Commons.
  CC BY-SA 2.0 (https://creativecommons.org/licenses/by-sa/2.0/).
---

_Photo credit: [Infinity Mirror Effect](https://commons.wikimedia.org/wiki/File:Infinity_Mirror_Effect.jpg) by Elsamuko, licensed under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/)._

If you listen to the noise coming off the internet these days, you've probably heard "SaaS is dead". When you see a [free open-source Slack clone](https://github.com/NYLLON-SOFTWARE/ember) that will run on Cloudflare workers, it's easy to believe the funeral is imminent.

<!-- more -->

I organize an online monthly Elixir meetup and I was paying for a fairly expensive Google Workspace service to host and record the video conference. It worked, but it's a lot to pay for one night a month.

I thought about setting up a replacement using some of the [WebRTC in Elixir](https://elixir-webrtc.org/) tools that look interesting, but I discovered [Jitsi](https://jitsi.org/), a free open-source video conferencing software. It looks good, but running another VPS that is powerful enough for several participants would be a bit expensive considering that it would be used once a month.

If I only need it once a month, there's not really a need to keep the server running. I already use Ansible for server and workstation provisioning and cloud providers have an API, so why not automate setting up and shutting down the server?

By doing this, I'm not exactly replacing SaaS. The product already existed, but by provisioning it on demand I am making this SaaS replacement feasible for my use case.

If you're curious about Jitsi, try out [Brave Talk](https://talk.brave.com/). They built their service on Jitsi.

## Requirements

A typical meetup can be a dozen people or so. We have scheduled speakers who need to share their screen and I need to be able to show a few slides at the start of the meetup. We also record the presentations and put them on Youtube. I don't typically need to kick out anyone, but we need that capability as well.

Jitsi offers a [component to record meetings](https://github.com/jitsi/jibri), but I chose to just run OBS on an old laptop.

## Cloud Provider

The base server requirement is 4 vCPU and 8GB RAM and OVH seems to have some of the best prices for on-demand provisioning. They have a Canadian datacentre as well, so that should be a good location for most of our participants. According to my estimates, I could run for six hours for under $0.50CAD.

## The Hard Part

AI has been a game changer for me as far as infrastructure and devops goes. I never particularly enjoyed setting up servers and configuring software. Writing code is a blank canvas, but infrastructure always felt like paint by numbers where I could never seem to find one of the colours. AI lets me describe the provisioning script or CI I want and it goes and reads the (often shoddy) documentation to get it done.

I used Codex to architect and build the Ansible playbooks for this project.

- Start with the official Jitsi Meet Docker images and use Docker Compose to run the conferencing stack.
- Spin up a Debian VM on OVH, then have Ansible install Docker and configure the services that handle web and call traffic.
- Set up organizer sign-in with Keycloak and a lobby where guests wait for an organizer to let them in.
- Configure DNS to point to the new VM, set up HTTPS using _Let's Encrypt_, and run a smoke test that checks organizer sign-in.
- Tear down the VM after the meetup so it only costs me money while we use the server.

This doesn't sound so bad, but OVH actually has two consoles. There's their own OVHcloud console as well as an OpenStack console for some of the setup. The setup involves both of the consoles and it's not clear which one I should be using at any one time.

I probably could have granted access to the agent to configure all the accounts necessary, but I'm not quite that trusting. When it comes to cloud services, there is a potential to get a huge bill by mistake.

Coding agents like Codex have gotten a lot better at taking instructions from humans, but I found them not so capable at writing instructions for humans to execute. The information and steps to follow were vague and not necessarily in logical order. (Not unlike the source documentation they are working from.)

Pro tip: if your agent writes instructions for you and you find them hard to follow, don't be afraid to ask for a rewrite. Specifically:

- Ask for a glossary or definitions section to explain the terms. ("Key pair", where do I get it? What screen do I put it on?)
- Rewrite to put everything in logical order. Define things up front. Make sure each step is in the order it should be performed.

## Does it Work?

As of writing, the server setup works. I tested it out with three participants and it seems functional and easy to use.

I'll try it out for our next meetup. If it doesn't work, I guess I'll quietly delete this article in shame. Or at least I'll post an update.

## AI-Use Declaration

Beyond creating my provisioning scripts with Codex, I also asked the agent to dump out the process and the moving parts of this solution. The article was written by me.
