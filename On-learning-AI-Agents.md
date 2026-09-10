On learning AI Agents

Got Openwebui on my homelab
setup hermes agent, but had to rebuild 3 times total
tried to connect the two, but ran into some web/docker issue with homelab
-The issue was an server api key that was persisting. The easiest way to fix was to just wipe and reload
Was able to resolve by rebuilding hermes agent (with the correct key that I wanted to use this time), put both the hermes agent and openwebui on the same hermes agent network that was built with docker compose and life was good!

<br>
