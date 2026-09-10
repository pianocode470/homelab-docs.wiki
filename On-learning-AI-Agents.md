Intro

In my studies of Artificial Intelligence, I have learned a lot of things about AI.

AI is basically a statistical math model that tries to guess the next word based off of context (the data you provide it)

AI is trained using input datasets

Tokens are chopped up bits of words (language) that the AI uses gets information to you.

AI can "reason" or iterate on ideas to figure out what you are looking at

AI really likes to please you (even if it has to lie to you)

All of this said, I understand the concept of agents (bots that, basically, use a large (or small) language model as a brain and a harness to go out and do things), but I've not really built or used one. So, this project is just that. Let's build an agent.

Project Idea

There are many ideas that I can use an agent for, but those ideas have to be goal oriented. I need to do something that doesn't have a set path but does have a tangible ending. So, I decided to make a attempt to make an agent that monitors my network and suggests improvements. I am wanting to do this with a human-in-the-loop mindset so that I am in control of the decisions while the agent goes forth and does the things.

Tools

I want to use/am using the following tools:

Hermes Agent

Open WebUI to talk to the agent (I liked the interface and it was friendlier to work with in case I make an agent for family members )

Claude Opus for learning and troubleshooting

Progress

After a little bit of time and working with Claude for troubleshooting, I ran into the following issues/accomplish the following things:

I got Open WebUI installed as a container on my home lab's OS

I setup Hermes Agent, but had to rebuild 3 times total due to configuration errors on my part

I ran into an issue where a server API key that was persisting and they wouldn't talk to each other. 

I was able to resolve by rebuilding Hermes Agent (with the correct key that I wanted to use this time) but this racked up my third rebuild

I ran into an issue where Hermes Agent and Open WebUI would talk to each other.

I was able to resolve this by putting both the Hermes Agent and Open WebUI on the same user defined network (called the Hermes Agent network...original I know) that was built with docker compose. This got everyone talking.

Future Goals

I need to create the infrastructure to now monitor my network first. Claude helped me think through this and outlined this project into 3 phases.

Tier 1 — polling and rules.  Network polling software → Prometheus → Grafana stack to collect network data.

Tier 2 — agent investigation. Configure Alertmanager to fire on a threshold where the agent gathers context across writes up what it found.

Tier 3 — periodic review.

Let's see what we can build.