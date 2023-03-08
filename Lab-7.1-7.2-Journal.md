These labs gave me a headache. I had a really hard time figuring out how to configure my initially. I felt like I knew what I was doing when I created my table, only to come to find out I did that wrong. After doing some research, I deleted my network and my table and started from scratch. At this point I was able to work through the lab correctly. I had the biggest issue when trying to figure out why I couldn't ping from the computes in America to the computers in Mumbai. As it turns out I needed to swap the rip version to version using the following commands:
conf t
router rip
version 2
network  x.x.x.x (adds the network to rip)
This resolved my issues and I was able to ping successfully from the various servers. As far as takeaways, I think I should email my professor earlier than assuming that I did everything wrong and spend hours trying to diagnose the issue.
