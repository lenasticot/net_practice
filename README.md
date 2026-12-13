_This project has been created as part of the 42 curriculum by leodum._

# NetPractice

## Final check

- _The per-level `.json` filenames and the folder layout of your repository are not known, so Instructions step 3 is generic._

## Description

NetPractice is a networking exercise from the 42 curriculum. It has 10 levels, each one a small simulated network (hosts, switches, routers and an Internet node) that has to be configured by hand so that a list of goals ("host A must reach host B", "host C must reach the Internet") all turn OK. Only the fields the simulator leaves editable can be changed: interface IPs, interface masks and routing table rows.

The project teaches how IPv4 addressing, subnet masks (CIDR), switches, routers and routing tables work together, and how to reason about a network on paper before typing anything into the simulator.

Each level has a configuration exported with the simulator's "Get my config" button, stored in this repository as one `.json` file per level (see Instructions).

## Instructions

1. Unpack the project and serve the simulator files from the project folder, for example:
   ```
   python3 -m http.server <port>
   ```
   Then open `http://localhost:<port>` in a browser and pick a level.
2. Edit the white fields of the level. Click "Check again" after each change and read the log on the right of the page: it traces every goal, forward and reverse.
3. When all goals are OK, click "Get my config" and save the downloaded file as the level's `.json` in the repository.
4. The defence uses randomly chosen levels in evaluation mode, in limited time and without external tools. The values change from one generated level to another, so the method below matters more than the numbers.

## Concepts used

- **Address and mask.** An IPv4 address has 4 octets. The mask (255.255.255.192, or /26) says which leading bits are the network part. Valid masks only have the values 128, 192, 224, 240, 248, 252 and 254 in the octet where the mask changes.
- **Blocks.** Block size = 256 minus the mask value in the changing octet (for example 256 − 192 = 64). Blocks start at multiples of the block size. In a block the first address is the network and the last is the broadcast, so usable hosts = size − 2. For masks like /18 the changing octet is the third one: 255.255.192.0 gives blocks of 64 in the third octet. Number of blocks in an area = area size ÷ block size.
- **Same subnet.** Two interfaces on the same link need the same mask and addresses in the same block. Every link uses its own block, and the blocks on one router must not overlap (otherwise the log shows `multiple interface match`).
- **Routing.** A route is `destination network/prefix => next hop`. The destination is written with all four octets and starts on a real block boundary (`135.145.140.0/26`, not `135.145.140/26`). The next hop is an address on a link the device is directly attached to. `0.0.0.0/0` (also written `default`) matches everything. The most specific matching route wins.
- **Both directions.** Every goal is checked forward and in reverse, so each device needs a route on the way out and on the way back.
- **Private and public addresses.** 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16 are not routed over the simulated Internet (`private subnets not routed over internet`). A goal that ends at the Internet needs public addresses and an Internet row that covers them.

## Method used for every level

1. Read the greyed-out (fixed) fields first. Fixed masks, fixed IPs and fixed next hops constrain the whole design.
2. Work out the address area and the block size, then the number of blocks, and give each link one block.
3. Set the same mask on both ends of each link, then choose unique IPs strictly inside each block (never the first or last).
4. Give every host a default route to its own router's interface.
5. Give each router a route for every network behind its neighbour, and a default route outward.
6. Give the Internet one row covering all the public addresses of the network, with the router's Internet-side interface as next hop.
7. Trace every goal forward and in reverse in the log, then fix any `invalid IP address`, `no interface for gateway` or `loop` line.

## Resources

- IP Addreesses, Subnets, and CIDR Notation Explained https://www.digitalocean.com/community/tutorials/understanding-ip-addresses-subnets-and-cidr-notation-for-networking#what-is-a-subnet-mask
- Subnetting IP Addresses https://github.com/djcurtin/guides/blob/master/subnetting.md
- Introduction to TCP/IP protocol https://www.internalpointers.com/post/introduction-tcp-ip-protocol
- Free CCNA | Subnetting : Day 3 (PM) | 200-301 | Cisco Training 2020 https://www.youtube.com/watch?v=Ct4PU6CyvTQ&list=PLFCq6o5J308U
- Subnet Mask - Explained https://www.youtube.com/watch?v=s_Ntt6eTn94&list=PLFCq6o5J308U&index=4
- Default Gateway Explained https://www.youtube.com/watch?v=pCcJFdYNamc&list=PLFCq6o5J308U&index=3

### Networking concepts studied

- **TCP/IP addressing.** IPv4 addresses (4 octets, 32 bits), converting addresses and masks to binary, network address, broadcast address and usable host range, the loopback range 127.0.0.0/8, private ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) versus public addresses.
- **Subnet masks and CIDR.** Mask notation (255.255.255.192 and /26), valid mask values, block size and block boundaries, number of blocks in an area, why two interfaces on a link must share the same block and mask, and why blocks on one router must not overlap.
- **Default gateways.** The router interface a host sends to for any destination that is not on its own network, and how it is written as a default route (`0.0.0.0/0` or `default`).
- **Routers and routing tables.** Routing table rows (destination/prefix and next hop), directly connected networks, next-hop rules, longest-prefix match, default routes, routes for networks behind a neighbouring router, and forward and reverse paths.
- **Switches.** A switch connects the devices of one network segment and passes traffic to all its connections without using IP addresses or routes.
- **OSI layers.** The seven-layer model and where this project sits in it: switches work at layer 2 (data link), while IP addressing, masks and routing are layer 3 (network). Layers 4 to 7 (TCP, UDP and applications) are not part of the simulator.

## Use of AI

An AI assistant (Claude) was used to explain networking concepts, to explain the simulator's log messages on levels I had already configured, and to write a study guide and this README from my own notes and configs. The configurations submitted were entered and checked by me in the simulator.
