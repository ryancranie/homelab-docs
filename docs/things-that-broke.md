# Things that broke

All real, all from my own lab. I've left out names and addresses, but not the mistakes.

## The box that thought it was last year

One day nothing at home could look up a name, and remote access was dead too. Both ran on the same little always-on computer, which was switched on and apparently fine.

Its log had the answer:

```
certificate has expired or is not yet valid
```

*Not yet valid* is the good bit. Small boards like this often have no battery for their clock. This one had rebooted, picked up an old saved date from months earlier, and had nothing installed to correct it. That was harmless until the certificates it relied on were renewed. From its point of view, the new ones had been issued in the future. It refused to trust any of them.

It couldn't rescue itself either. To fix its connection it had to look up a name, and the server it asked for names passed the question straight back to it.

**The fix** was to set the clock, install something to keep it set, and give the box a way to look up names that doesn't depend on itself.

**What I took from it:** time is a dependency. So is whatever your DNS server uses for DNS.

## Three nights of nothing

Backups worked when I tested them. They worked the next two nights as well. Then they didn't run for three nights in a row, and I only found out by reading a log.

I had replaced an old backup script with a better one and given it a proper schedule. What I hadn't done was remove the old schedule, so the new script was also being started by the old job, in a much barer environment. That environment couldn't find the command that wakes the backup server.

The first two nights had only worked because the server happened to be on already. The test passed by luck.

**The fix** was to delete the old job, make the script set up its own environment, and have every run report to my phone whether it worked or not.

**What I took from it:** when you replace something, remove the old one in the same change. And silence isn't success.

## The network card that gave up

I copied a big file to one of the servers, started using it, and the whole machine dropped off the network. No ping, no remote login, nothing. It hadn't crashed, though. It was sitting there running perfectly well with nobody to talk to.

After a power cycle, the log from before the restart was full of this:

```
Detected Hardware Unit Hang
```

Some Intel network cards have a known problem under sustained load. To save the processor some work, the card is handed big chunks of data to slice into packets itself, and now and then it gets stuck doing it.

**The fix** was one setting that hands the slicing back to the processor. The other servers had the same family of card, so they got it too. Then I pushed about 370 GB through at nearly full speed to see if it would do it again. It didn't.

**What I took from it:** "the server is down" and "the server is unreachable" are different problems. If one machine has the fault, check its siblings before they show you.

## A full disk, then a lost address

An app filled its own disk with temporary files and died. Annoying, but simple: give it more space and start it again.

It started, with no network. During the crashing and restarting, the address it always uses had been marked as already taken, most likely because the container ran into its own old address and complained about it. So now the network was refusing to hand that address to anyone, including its rightful owner.

I set the address by hand inside the container, which worked right up until the next restart wiped it.

**The fix** was to set the address in the place that actually owns it, and move the temporary files to their own space with a limit, so they can only ever fill themselves up.

**What I took from it:** the second problem is often caused by the first one's restarts. And if a fix disappears after a reboot, it was in the wrong place.

## The safety net nobody heard

One update failed its health check, so the lab did exactly what I built it to do. It put the old version back and stopped taking new changes until I'd had a look.

It just never told me. The setting for where to send the alert was empty on that one machine, so it sat there for days, being very safe and completely out of date.

**The fix** was to fill in the setting, then break something on purpose and wait for my phone to buzz.

**What I took from it:** test the alarm, not just the thing it's watching.

---

[How it works](how-it-works.md) · [Studying on it](studying-on-it.md) · [Back to the start](../README.md)
