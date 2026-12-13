+++
title = "My Own Homeserver"
slug = "homeserver"
date = "2026-09-23"
template = "article.html"

[extra]
lang = "en"
+++

# My Own Homeserver

So, I decided I would like to play around with servers to host some services for my friends and family and to train my linux and sysadmin skills. In today's times of centralized web I also think it is a good idea to slowly move towards a more independent Internet with people like me hosting our personal services.

![Photo of my server](./server.jpg)

## Hardware

### Odroid H5
I bought an Odroid H5 for a little cheaper from a second-hand website. It probably wasn't the best buy for my specific usecase but I'm satisfied with it anyways because it works well and I already had some fun with it.

It has some cool server-like features like IBECC (in band error correction) memory and 10Gbps ethernet. It can also use a new Intel QuickSync which is useful for video transcoding. The N300 CPU is probably one of the best options for getting the most performance for the lowest possible energy consumption, which is <7W only. I also think that the 8 cores are very nice for a small server. It also supports a lot of RAM (although only in a single stick) which is good for future upgrades – for starters I use 16GB.

So the device itself is pretty fine but I don't like the Odroid "ecosystem" that much – the community is relatively small and the wiki takes ages to load – and I also have some other complaints (although most of them are probably mostly my fault):

It only has M.2 slots (but four of them), which wouldn't be a problem a year ago but with the current SSD prices it is not that great. I originally wanted it because I thought I would also use HDDs with using an ASM1066 M.2 to 6x SATA card that I got for free with the Odroid – but I haven't realized that I don't have a way to power the drives (I haven't built a PC in my life yet so this wasn't obvious to me). Yes, I could buy a PSU, but that is a complicated choice if we want to preserve the low idle power consumption. Another thing I have read about these M.2 to SATA cards is that they can be unrealiable at times, so maybe it was for the best that I haven't used this solution.

What I was disappointed about was the Odroid H4+ case I got with it (should be compatible, again included with the Odroid in my case) – the overall build quality is very poor in my opinion and it appears to use HDDs as a structural support which I think is stupid and has to cause vibrations damaging the life of the HDDs (at least I guess), not mentioning I can't build it without the HDDs.

I also got the miniITX kit (again, somewhat poor build quality) with it, so if I want to install it in a miniITX case, which I probably will do some time soon, I can do it, which is nice.

Currently, I have it in a cardboard shoebox with cutouts for the fan and the ports, which is probably a really terrible place to store a server and I should do something about it. But my friend Marek might make me a 3D printed case and he seemed to be pretty enthusiastic about the idea:)

### SSDs
I decided to buy a 2TB SSD (Kioxia EXCERIA Plus G3 NVMe SSD 2TB) for main data storage and a cheaper used 256GB Micron SSD that is used as the boot drives and where logs are stored – in order to minimize wear. If this disposable SSD dies, I just replace it with a different one.

## Operating system
I want to practice stuff, so I decided to do probably slightly pointless virtualization and run Proxmox VE on it. Well, not completely pointless, cause I may, in the future, host some projects of my friends, and now I can give them their own VM/LXC, which is pretty cool:)

I disabled the cluster and HA functions of proxmox in order to reduce logging and so far the amount of logs looks quite managable.

So far, my experience with proxmox is very pleasant and fun, although it took me some time to grasp how the unpriviledged LXC container user remapping works and I had to read some tutorials to be able to correctly do device passthrough – one also has to correctly remap the render and video groups.

## Other Software 

### Drives
 - The smaller run SSD is formatted with LVM-thin and generally the default setup that proxmox gave me.
 - I have the main storage SSD formatted with LVM containing a big storage ext4 there, 
    - It is mounted to the host and selectively bind mounted to the LXCs that might need it.
    
Everything in the storage dir is owned by a storage user and group to make it systematic and make the uid and gid remapping easier.
    
### Services
 - An LXC for nginx and some other podman services (dashboards, etc.)
 - An LXC for jellyfin 
    - I provide there some media that I read from an older NAS my family has
    - My sisters really enjoy this one, which makes me happy about it.
    
It was pretty interesting to configure the automatic NFS mounting of the older NAS to my server using autofs. I didn't want it to be mounted all the time, because the drives in the NAS are pretty old and it is configured to hibernate the drives (it is not really used that much).
- Next, I plan to set up an LXC for NFS+SMB, then a DNS server LXC and also a matrix server.

For the matrix server, I will probably use tuwunel because it doesn't look that resource hungry and it looks well maintained. So I have a never ending source of stuff to play with.

I also learned a lot about networks, especially setting up wireguard for my servers among other things. 

## Conclusion
Despite some initial setbacks, I am pretty proud of my homeserver and I like playing around with it, so it was and is a nice project for me:)
