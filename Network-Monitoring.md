# On Network Monitoring

## Intro

This project is a sub-project of my AI agents project. I am making a monitoring space of my home network. This space will be eventually used by a AI agent to help detect and optimize the network. I am no network engineer, but I do understand networking enough to make several segmented networks with custom firewall rules and a custom default deny rule (for some reason, the makers of the OS for my SD-WAN decided not to make that as intuitive as it should be). Here is what I am using to make the monitoring happen. Do note that I am not going into super specifics detailing every part of my network...I am a security guy after all. 

## Tools

I am using docker containers on my home lab OS as they are easy to spin up and purpose built.

1. Grafana
2. Prometheus
3. SD-WAN polling software
4. Claude Opus 5 (extra reasoning) for troubleshooting and learning (not in a container)

## Architecture

The tools follow this architecture:

SD-WAN polling software -> Prometheus -> Grafana

### Flow Defined (How I understand it...short and sweet)

The polling software connects to my network controller via a read-only user. The polling software's job is to send out as many metrics and data points from my network to Prometheus. At a given interval, Prometheus scrapes the data from the polling container and stores it in a database. Grafana connects to the database and queries the database for data (go figure). From there, the data can be turned into charts, graphs and we can setup alerting on the data (coming soon after I have sufficient data in Grafana and can update this space). All of these tools are on a user defined network in my home lab software. 

## Problems that I've run into

I've run into two big problems thus far (which were really wild goose chases and where really one big problem appearing in two ways).

1.  I was not getting the confirmations that the documentation said I should have been getting.
    * Solution: Initially, I downloaded the dashboards that the polling software was saying I needed. After installing them, no data was being visualized. After spending my wheels and burning tokens in my troubleshooting session with Claude, I was able to discover that there was a mismatch on the namespaces between that were being collected by Prometheus and what was ultimately hitting Grafana. The main thing in all of this was that all of the data was hitting and flowing correctly, but not showing due to this namespace issue. I assumed that since I wasn't getting the confirmations as noted in the documentation that nothing was flowing and something was off. However, upon exploring the metrics in Grafana of what was being received, I could see all the data was arriving, but just not displaying. As soon as I changed the namespace in the polling software from what I had put in the config file to what Grafana was expecting, data became visual.

## More to Come

There will be updates to this as it takes shape, but I wanted to post this for now as documentation of what I am working on.