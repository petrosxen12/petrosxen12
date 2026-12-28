Hi, I'm Petros 👋

I'm an infrastructure and software engineer in London. Most of my side projects start with a question I can't leave alone, usually about systems, performance or security. Then I build something to find out.

These are some of my projects, I have interactive examples at  [petrosxen.com](https://www.petrosxen.com) so feel free to play around :) 

The questions and projects I've come up with to solve them are roughly the following, with more coming soon:

**Why didn't they just use FUSE?**<br>
XTX Markets wrote their own filesystem, and I didn't know FUSE well enough to say why they passed on it. So I wrote a small one in Go, [PeteFS](https://github.com/petrosxen12/petefs). Along the way I learned that a disk can run out of inodes with space still free, and that a "finished" write might not be on the disk yet.

**When should an AI be allowed to press the button?**<br>
[sre-ai-agent](https://github.com/siloed-project/sre-ai-agent) pokes around my Kubernetes cluster when I ask it what's broken on Telegram. It can suggest a fix, but it has to wait for my tap.

**Could I be a tiny cloud provider for my friends?**<br>
A friend kept running out of GitHub runner minutes, so I built some runners in my home lab. Every job gets a fresh one that's deleted afterwards, and a firewall keeps it out of the rest of my network.

**Why leave the terminal just to change a song?**<br>
[spotui](https://github.com/petrosxen12/spotui) is a Spotify player with slash commands and Neovim-inspired keys.

**How little energy can a menu bar app use?**<br>
[tiny_menu_bar](https://github.com/petrosxen12/tiny_menu_bar) shows CPU and memory on Linux. My last round of fixes cut its own CPU time by about a third.

**Can software parallelise itself?**<br>
That one was my MEng dissertation at UCL.

Right now I'm playing with local AI models, taking harnesses apart and building up node resiliency in my home lab. 
