# How it works

## One house, several networks

A cheap smart plug and the server holding my files shouldn't be neighbours. At most houses they are, because everything joins the same Wi-Fi and can see everything else.

Here the house is cut into zones by how much I trust what's in them. Servers, personal devices, smart devices, experiments and the controls for the network itself are all kept apart, and the firewall is the only way between them. The starting answer is no. A zone gets the few things it needs, and each of those is something I decided on.

The least trusted zone is built on the assumption that something in it will go wrong one day. The question I design for is what it could reach if it did, and the answer should be nothing interesting.

It's more work. You find out how chatty your devices are, and sooner or later you'll lock yourself out, so have a way back in before you need one.

## The server that goes to bed

The machine with the big disks doesn't need to run all day, so it doesn't. Every few minutes it asks itself whether anyone is using it. After about half an hour of nobody, it warns my phone and shuts down.

The hard part was working out what "using it" means. Someone with an app open counts. So does a backup in progress, an open admin session, or a practice lab left running. My own monitoring doesn't, and that's the easy one to miss: it pokes the apps all day long, so a simple check would see constant activity and never let the machine sleep.

It gets woken up again when there's work waiting, or for the weekly backup.

## Changes go through Git

Most of the lab is described in files: what runs, where, and with which settings. To change something I change the file, and the change gets reviewed before it goes in.

For a lot of it, merging is the deployment. The machine notices the new version, builds it and checks that it answers. If it doesn't, the previous version goes back without me touching anything.

The best part is months later, when I want to know why something is set up in a strange way. There's usually a note explaining it.

## Backups you've actually restored

Once a week, one small box runs the show. It wakes whatever is asleep, backs up the virtual machines and containers, copies the data I can't replace to a separate machine, installs updates, checks everything over and turns off what it woke. Then it sends me one message.

I've also done the boring half and restored from them: a whole container brought back under a different number, and a single file checked to make sure it matched the original exactly. Until you've done that, you have a hope, not a backup.

## Keeping an eye on it

Graphs, logs and disk health all end up in one place. Well over a hundred checks run every week, from "is the clock right" to "is a disk filling up", and the results are written up automatically, so the lab keeps its own health record.

Problems go to my phone. So does the good news once a week, because hearing nothing should never be how I find out that something stopped.

## AI on a short lead

An AI agent does a fair bit of the typing. It reads the setup, suggests changes, writes tests and keeps the notes tidy. It works on its own branch like anybody else would, can't merge its own work, and nothing goes live until I say so.

The rule that makes it useful is that it has to show evidence. "Should be working" doesn't go in the notes. The output that proves it does.

---

[Things that broke](things-that-broke.md) · [Studying on it](studying-on-it.md) · [Back to the start](../README.md)
