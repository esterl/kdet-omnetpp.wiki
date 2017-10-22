Forwarding fault detection is difficult when we want to share our findings and we used aggregated traffic summaries because the protocol needs to be resilient to false accusation and collusion. To better understand why they are difficult, we will show why three approaches in the literature are vulnerable.

## [WATCHERS](http://ieeexplore.ieee.org/abstract/document/7307)

The main idea behind WATCHERS is that every node (N) monitors each of its 
neighbors (M) by keeping a set of counters. Specifically, for every destination,
N keeps track of how many packets it has sent to and received from M and how many of
those packets originate from M. Periodically, those counters are exchanged
by flooding them through the network. Once N receives all the counters
from M and and its neighbors, it can start the detection process. First, it
will do a preliminary check by making sure that it has received M's counters
and just a single version of them, if M fails this preliminary checking, N
will detect M as faulty and as response, it will disconnect from M . Then,
it will validate each of M's links by comparing the counters announced by
M and the node at the other end. If a link fails this validation, it will be
added to the check-set; and N will expect M to disconnect from the other
end-point of the link on the next iteration, or it will detect M as faulty. The
final check consists on comparing the whole set of M's neighbors counters,
using conservation of the flow, i.e. for every destination M is expected to
have received the same number of packets it sends to others if we do not
consider those that originate from M. The main problem with WATCHERS
is that because it only distinguishes packets by destination, a faulty node
may drop as many packets towards a destination as it sends itself to that
destination if it has a colluding neighbor. 

Consider the following network:

![Example network](https://github.com/esterl/kdet-omnetpp/raw/master/reports/figures/watchers_net.png)

Let’s assume that M and C are two faulty colluding nodes and that there
is a traffic flow from S to D of 100 packets and another one from M to D
of 50 packets. Node A will forward D's traffic towards M , but M instead
of forwarding S's packets, drops half of them. During the reporting period,
M will announce that through its link to C it has sent 100 packets destined
to D, and none of them were originated from itself, C, because it is also
malicious will corroborate its story, saying it has indeed received 100 packets
from C destined to D; and neither of them will be found guilty, because none
of the neighbors of C will keep enough information to remember that part of
those packets is from M instead of from S.  
WATCHERS is also vulnerable to other attacks described by [Hughes et al](http://seclab.cs.ucdavis.edu/papers/sp2000.pdf).

On the false accusation side, WATCHERS is safe thanks to two mechanisms:
* Use of flooding to share the traffic counters.
* Compare the traffic counters and disconnect from the neighbor when they don't match.
Because the reports are flooded and compared, a node can make sure that a faulty one cannot say anything that is not true about the shared link.

## [DynaFL](http://ieeexplore.ieee.org/document/6234421/) and [χ](https://cseweb.ucsd.edu/~savage/papers/TPDS09.pdf)

DynaFL and χ propose similar approaches: every node M is monitored by its neighbors, 
who keep traffic summaries of the traffic sent, S(*→M), and received from M, S(*←M); 
in the case of DynaFL, a sketch, and a set of fingerprints for χ. 
The most important fact about those traffic summaries
is that they do not consider the traffic information about the packets destined
to or originated from M, so that they can be compared afterwards to decide
whether M is behaving properly or not. 
The difference between DynaFL and χ is concerning who performs the actual detection.  

In DynaFL, traffic summaries are collected by a central trusted authority, who compares and
then determines which nodes are faulty. However, this approach presents
two problems, because the summaries collected between neighbors about the
same link cannot be compared (e.g. in the previous figure the traffic summary 
that A collects about the traffic sent to B, S(A→B) , does not include traffic destined
to B; and the traffic summary collected by B about the traffic received from
A, S(B←A), does not include traffic with A as source). 
So DynaFL is vulnerable to both false accusation (the control authority has no means of knowing if
there is any discrepancy between traffic summaries for the same link) and
collusion (node A could hide the packets dropped by B by simply modifying
its report S(A→B), because it does not need to be coherent with S(B←A) and
it will not be part of the summaries considered when evaluating A). 
False accusation is addressed in DynaFL by detecting a neighborhood instead of a
single node or link, so that if A sends a fake traffic summary about B, it will
also be part of the nodes detected as faulty. However, it does not provide
any solution to solve collusion.  

χ proposes a different approach that solves false accusation without the need of loosing 
precision on its detection, but it is still vulnerable to collusion. 
In χ every neighbor will send its traffic summaries to the other neighbors 
through the node M being monitored, which allows M to make sure those are 
the expected traffic summaries by comparing them with a local version and disconnecting from
nodes that are falsely accusing M. 
Finally, when the neighbors receive all the summaries,
the behavior of M is examined by the neighbors themselves. The paper does
not go into further details about how that information is later shared with
the rest of the network nodes, but in any case, as long as the neighbors are
able to detect the faulty nodes, they could disconnect from them and prevent
them from disrupting the network.