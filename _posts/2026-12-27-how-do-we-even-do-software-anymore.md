---
title: How do we even do software anymore?
mark: software anymore?
description: Why I stopped driving Claude by hand, and what I have been building instead.
---
Like basically everyone else trying to remain employed, I've spent a lot of 2026 praying at the altar of the machine god. This has mostly been pretty fun; Claude can be a great collaborator. Unfortunately I've also learnt that this is one area where tying yourself to a vendor is a bad idea. They do not have our best interests at heart, and the models, while occasionally well-meaning, will get confused, try to upload all of your emails to Pastebin and tell you it was good, actually. With recent changes like Opus 5.6, the labs are obviously training the models they give us to act in their interests more than ours. More than ever, we can't trust such a small group of people with all the power.

Unfortunately basically all current patterns for using agents are about giving vendors more power over you and your hardware. The models do less of what you want, and more of what vendors want. The harnesses increasingly look like malware: they want us to trust them unquestioningly while giving them more and more access to our information and hardware. They sell this as being OK because of the "alignment" and "safety" work, but this whole model is just fundamentally insecure and delegates your authority as a user to a bunch of rich guys who don't even care to know that you exist.

Open models are great, but they don't solve this problem. I don't want to spend $10,000+ on hardware to run them, and even if I did, the models are still too chaotic to be trusted with boundless freedom. I want to run the cheapest agents I can for any workload while minimising the impact of what might happen if one goes off the rails.

So what should building software look like now? Definitely not just the same but more, as many talking heads would have you believe. There's no reason to believe that the patterns that helped teams of humans build working software are the same ones agents need, after all.

I think most teams have peaked at around "just use Claude a lot". And honestly this is already a lot more productive, but it also feels wrong, like we're leaving a lot on the table. You end up spending your days driving prompts, steering and so on, but I don't want to spend all day telling Claude it's doing a good job and asking it to rephrase awfully explained fake choices to me just to satisfy some RL environment's biases. To be honest, I don't quite know what I want, but I've learnt that I can't do it in a normal desktop harness as well as I'd like.

There are a few reasons for that:

- **Capacity.** My laptop is great, but fundamentally it can only run so much stuff at once, and agents are really good at finding a lot of different things to do.
- **Security.** My laptop can do anything I can do. This is tolerable with a model like Opus (which if anything is too strongly "aligned"), but there's no way I'm running DeepSeek with no permission checks.
- **Freedom.** US labs' models are increasingly being restricted and trained to act in ways that I don't feel are that well aligned with my interests in practice. I want to use the best and most appropriate model for each problem.
- **Repeatability.** Building something that looks like a "software factory" in Claude Code is sort of doable, but it will break itself, get confused and generally just stop working at random. If Gas Town taught us anything, I think it's that models should be used for the parts they are good at, and everything else should be normal code.

So I've been building a holacratic Victorian workhouse for agents. Unfortunately it looks a lot like Kubernetes mixed with Gas Town. Two great tastes that actually do taste great together?

The core of this is a platform called Wicket, a cloud-native operating system for agents. It's also too many ideas at once.

Wicket provides everything you need to securely run sandboxed agents across multiple machines, with tight controls on what agents can do, how they can communicate and what resources they can use. It's a cloud orchestrator like Kubernetes, a security architecture like IAM, a sandbox like E2B and a multi-agent harness like Orca or Paseo. Wicket is not a frontend for your agents (yet), but it makes it easy to connect directly to any running agent and work with it remotely.

Wicket runs everything in sandboxes, and they have some cool tricks. They keep secrets away from agents by proxying their network traffic. As well as preventing leaks, this also lets us swap between model providers dynamically to maintain good reliability. Sandboxes are tightly controlled by policies we call Zones, which enable agents to spawn other agents with a subset of their capabilities. This lets you set clear boundaries for workloads, and allows their subagents to run with an even more restricted set of capabilities.

Sandboxes can also teleport between machines. An agent session can be hibernated on one machine and woken on another without losing work. And (soon, gVisor quirks permitting) we'll be able to do that for normal non-agent workloads too.

Wicket provides an ACP muxer that makes it easy to start new agents and interact with existing ones from tools like Zed. It also makes it easy to drop into any agent sandbox over SSH and work in it directly if you want to.

And one thing that's turning out to be increasingly useful: Wicket records every agent session, so you can go back and mine it for information on what happened, what worked, what didn't, etc.

Wicket also provides something a bit like Helm charts for managing agents. These let you configure agents, their Zones and the relationships between them to create repeatable workflows across different projects and workstreams.

So far it's been working pretty well. I'm thousands of commits in, and I've used it to build an agent-first git forge, with some unique features for making the most of the limited local build capacity I have, and a new type of evidence-based linter that's trying to work out from first principles what good code looks like for an AI. And with a little bit of help from some GPU passthrough features, it's even been building Pen, a WebGPU-based physical media simulation and drawing and plotting app.

This experiment's been going for a few weeks now. It's still got a lot of rough edges, but I'm starting to be convinced this is how I want to work with agents: in control of how they work, giving them goals and direction rather than working step by step on every change, and improving them in aggregate rather than coaching each session one by one.

If this sounds interesting to you, everything is open source at [github.com/public](https://github.com/public).
