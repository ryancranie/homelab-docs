# My homelab

<img src="img/lab.png" width="600" alt="The lab drawn as layers from top to bottom: internet, firewall, networks, servers, services">

Where I learn and do everything. It's a cluster at home with a firewall in front of it, a few apps I built myself, and a steady supply of things that broke in interesting ways. Homelabbing is super enjoyable and I recommend it widely.

This is the write-up: how it fits together, why I did it that way, and what went wrong. It isn't a setup guide.

## Start wherever you like

**[Things that broke](docs/things-that-broke.md)**. A clock that went back in time, a network card that gave up under load, and three nights of backups that never ran. Start here if you only read one.

**[How it works](docs/how-it-works.md)**. Splitting one house into several networks, a server that puts itself to bed, and how a change gets in without logging into every machine.

**[Studying on it](docs/studying-on-it.md)**. A network I'm allowed to wreck, an AI tutor that won't just give me the answer, and a language model running at home.

## The two-minute version

Anything crossing from one network to another goes through the firewall. Smart plugs, laptops, servers and experiments each get their own zone, and zones don't get to talk just because they share a house.

Behind that is a Proxmox cluster running virtual machines and containers. Part of it stays on all the time. The hungriest machine only wakes up when there's work to do, then switches itself off once nobody needs it.

The setup lives in Git. I change a file, the change gets reviewed, and the lab picks it up. If the new version doesn't come up healthy, the old one goes back. Once a week the whole place backs itself up, updates itself and runs well over a hundred checks, then tells my phone how it went.

It's mostly Docker, Ansible, Python and Bash, with Prometheus and Grafana keeping an eye on it.

## What I left out

There's no list of every app I run, and no addresses, versions or firewall rules. A list like that is no use to you unless you're trying to get in. Everything here is real, just described by what it does.

More about me at [ryancranie.com](https://ryancranie.com).
