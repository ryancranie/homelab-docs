# Studying on it

I'm currently specialising in firewalls and studying for multi-vendor architecture. You can read about that for a long time without learning much, so a good part of the lab exists to practise on.

## A network I'm allowed to wreck

There's a zone set aside for practice, cut off from the rest of the house. Vendor firewalls run in it as virtual machines, so I can build a network, break it and start again without anyone losing the Wi-Fi.

Studying for more than one vendor means working out which ideas are universal and which are just how one company does it. Zones, policies, address translation and tunnels turn up everywhere. The menus don't.

It's also very good at teaching you things the course doesn't. Two favourites so far:

- **A licence login that went round in circles**, with no error at all. It was DNS. It's always worth checking DNS.
- **Two products from the same vendor that refused to talk to each other.** The trial licence on one would only use small encryption keys, and the other wouldn't accept anything that weak. I found that by capturing the traffic and watching the handshake fail, which is a better lesson than it just working.

## A tutor that won't give me the answer

My study setup uses AI, but not to write my notes for me. It finds out what I already know, teaches one step at a time, and asks me something before it moves on. If I get it wrong, it goes back to the bit I missed.

What I miss becomes a flashcard, and the flashcards come back just before I'd forget them. If one keeps catching me out, I can open it up and have that single gap explained, using my own notes and course material.

So the AI does the explaining and the scheduling. I still have to do the remembering.

## A language model at home

I also run a language model on my own hardware, which can search my notes and answer from them. It isn't quick. It writes at the pace of somebody thinking about it.

Whatever I ask that one stays in the house, and running it yourself takes a lot of the mystery out of it. It's a very large file, a lot of memory and a surprising amount of waiting.

---

[Things that broke](things-that-broke.md) · [How it works](how-it-works.md) · [Back to the start](../README.md)
