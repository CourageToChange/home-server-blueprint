# How my home server keeps private data and public demos apart

One small home server that does two jobs. It stores a family's photos, documents and media, and
it also serves websites and demos to the public.

This is for anyone who runs a server at home, or is thinking about it. It explains the reasons
behind each choice. There are no install commands, because those go out of date within a release
or two.

It all runs on one small desktop machine with six cores and 16 GB of RAM.

## The short version

- Every container is unprivileged.
- The websites need no open port on my router. Plex is the one exception.
- The public demos live on their own guest, which is blocked from my private services.
- Backups are checked for freshness, because a backup job that stopped looks like one that works.
- Most of the real problems were safeguards that had quietly stopped working.

**Jump to:** [the shape](#the-shape) · [decisions](#the-decisions-worth-copying) ·
[backups](#backups-and-the-part-people-get-wrong) · [traps](#traps-each-of-which-cost-me-a-real-evening)

## The shape

There is one hypervisor. Most services get an unprivileged container of their own, though a few of
the apps I build share one. I use a full virtual machine where a container is not a hard enough
boundary, or where the software only ships as a whole appliance.

The websites and demos are reached through an **outbound-only tunnel**. None of them needs a
forwarded port, and no DNS record for them points at the home IP address.

**One port is forwarded on the router**: 32400, so Plex can stream outside the house.

```
        internet
            │
    ┌───────┴────────┐
    │  CDN / tunnel  │   outbound connection, initiated from inside
    └───────┬────────┘   the only way in for the websites
            │
    ┌───────┴────────────────────────────────┐
    │  tunnel connector container            │
    │  routes each hostname to its service   │
    └───┬────────────────────────────┬───────┘
        │                            │
   ┌────┴─────────┐            ┌─────┴──────────────┐
   │ PRIVATE      │            │ PUBLIC             │
   │ my apps      │            │ demos              │
   │ e-books      │            │                    │
   │              │            │ own guest          │
   │ login needed │            │ blocked from my    │
   │              │            │ private services   │
   └──────────────┘            └────────────────────┘

   not behind the tunnel at all:
   photos, documents   home network only
   media (Plex)        router forward, port 32400
```

**The demos live on their own guest, blocked from the private ones.** The only thing it can reach on
my home network is the DNS server, to look up names. I tested that after a reboot.

**Not everything public sits behind that boundary, though.** My portfolio is a static site with no
data of its own, so it is a much smaller prize than a photo library. It ended up where it was
convenient, in the same container as some of my apps.

If you draw a diagram like this for your own setup, draw what it does today, even where that is less
tidy than what you meant.

## The decisions worth copying

### Every container is unprivileged

Root inside the container is not root on the host. This is the default in modern hypervisors and
should stay that way even when it is inconvenient. It will be, because file ownership stops being
obvious.

**What it costs you:** a directory created by the *host's* root is not writable from inside a
container. Every operation returns "permission denied" while the process otherwise looks like it is
running normally. A batch job can fail on all of its work and still exit cleanly.

**The fix is to match a directory that already works.** Do not try to reason out the id mapping
from first principles. Look at how an existing shared folder is owned and copy it.

### No inbound ports for the websites

The tunnel connects outward from the server to the edge. No website has a port forward, there is no
dynamic DNS pointing at the house, and none of them listens on the internet.

This costs almost nothing and removes an entire category of attack. It also means a misconfigured
service cannot accidentally become world-reachable through the router.

**The one exception is Plex.** Remote streaming needs a forward on port 32400, so that service is
reachable from the internet directly. It is the one deliberate hole in this design, and it is
written down here so nobody mistakes it for an accident.

**The tunnel has a risk of its own, and it caught me out.** A container with no published port at
all can still be reached by the whole world, because the tunnel does not care about the container's
port mapping. It reaches the service by name on the internal network.

If you check exposure by looking at published ports, you will conclude something is private when it
is not. **Check the tunnel's routing table.**

### The public workloads cannot reach the private network

A game or a demo has no legitimate reason to talk to the photo library. So it is blocked at the
network layer, and the rule persists across a reboot.

**A rule like this will look, later, like an oversight.** Before relaxing one, find out what it
protects.

<details>
<summary>The two public guests have different rules, on purpose</summary>

On one of them the app's container is almost cut off: it can look up names and make HTTPS calls to
Google, to check a sign-in, and nothing else. Someone will find that it cannot download its own
dependencies and will be tempted to "fix" the firewall. It is not broken.

That container's images are built on a trusted machine and shipped in as finished artifacts, so it
never needs to reach a package registry. The machine around it still reaches the internet on the
web ports and the tunnel's own port, for its own updates and its tunnel, and never a private address.

The other is allowed out to ports 80 and 443 on purpose, because it does pull packages at build
time, and its firewall comment says so in as many words. The one private address it can reach is my
DNS server.

I checked that by probing it instead of reading the rules. It reaches `1.1.1.1` on both ports, and
the photo library, the hypervisor interface and the sibling container are all refused.

So both are kept away from my private services, but what each may reach outside is different. Treating them
as the same is how a true sentence about one machine ends up describing the wrong one.

</details>

### Storage is split by what the loss would mean

| Tier | Example | If it is lost |
|---|---|---|
| Irreplaceable | photos, documents | gone forever, no substitute |
| Expensive | a media library | re-obtainable, but slowly |
| Regenerable | container images, caches | rebuild in minutes |

Only the first tier justifies real backup effort. Backing up the second at multi-terabyte scale is
usually not worth it.

There is a catch. If you have put work *into* those files (transcoding, embedded subtitles,
metadata), that work is irreplaceable even though the files are not.

## Backups, and the part people get wrong

Scheduled backups are the easy half. The hard half is these three questions.

### 1. Is the job still running?

**A backup job that silently stopped looks exactly like one that works**, because the destination is
still full of last month's files. Nothing errors. The folder is the right size.

**Check freshness, not existence.** Walk each destination, find the newest file, and compare its
age against the schedule. Do it on a timer, and make it complain.

### 2. Does the backup contain what you think?

Hypervisor-level guest backups capture the guest's own filesystem. They typically **do not** capture
data that is bind-mounted in from the host, which is exactly where the large and important data
usually lives.

**So the guest backup for a photo service can contain zero photos**, and it will restore perfectly
and look fine until someone opens the app. Know which of your data is inside the guest image and
which is covered by a separate job.

### 3. Where do the copies physically live?

Redundancy inside one machine is not the same as a second copy. Mirrored disks, a RAID array, a
scheduled dump to a second drive in the same chassis: every one of those is a plan for a dead disk.
A fire, a flood, a theft or a power event takes the machine, and everything inside it goes at the
same moment.

**So ask it of your own setup: how many separate buildings hold this data?** If the answer is one,
your backups protect you from a dead disk and nothing else. That can be a perfectly reasonable
decision, as long as you made it on purpose.

**Check the parts that are not the server too.** People routinely conclude a data set is unprotected
because the server does not back it up, while a phone has been quietly syncing most of it to a cloud service for years.

The reverse trap is worse: assuming that sync covers everything, when it only ever covered what the
phone itself produced.
**Enumerate what is in the set and where each part came from**, then answer.

## Traps, each of which cost me a real evening

- **A green exit code proves the command returned, and nothing else.** A file transfer here reported
  success while moving zero bytes. A container build cached a broken layer, exited 0, and left empty
  dependency directories that a file count walked straight past. Check the far end, not the status.
- **A ledger is a resume mechanism.** It records that a step ran. It does not record that the
  result was right. Feed it the wrong input and it will report, accurately, that the wrong thing
  was completed. Go and re-derive the current state.
- **Zero problems found and a crash on the first line print the same thing: nothing.** Store those as
  two different values rather than one blank, and put the zero on the screen where someone sees it.
- **A review tool wired to one kind of output will never examine any other kind, and will not say
  so.** Confirm it opened the artifact. Configured for it is not enough. Silence from a
  checker is the easiest thing in this whole document to mistake for approval.
- **There may be two firewalls.** If a guest cannot reach the network, the hypervisor may be
  dropping the packets before the guest ever sees them, so the guest's own counters read zero drops
  and look innocent.
- **Treat downloaded media as hostile input.** You did not write those filenames, and admin scripts
  often run as root from a scheduler. **Pass arguments as a list, never build a shell string.** A
  filename containing `$(...)` executes inside double quotes.

## What this is not

It is not high availability. One machine, one power supply, one location. Services go down when it
reboots, and that is an accepted trade for simplicity and cost.

You don't need to copy my setup either. Take the questions:

- What would losing this mean?
- What can reach what?
- Who can open the door?
- How would you find out if a safeguard had quietly stopped working?

**The last one matters most.** Almost every real problem here was a safeguard that had stopped
working while continuing to report success.
