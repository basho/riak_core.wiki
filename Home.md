# Riak Core
Riak Core is the framework upon which Riak, Basho's distributed Key/Value datastore, is built.  This Wiki is meant to help you understand the riak core and its source code. 

Core is written in Erlang, using its OTP framework. You will need to understand Erlang and OTP to understand how Riak Core works. [[This page|Erlang/OTP in a Nutshell]] is a good starting point.

# Contents
* [[Dependencies | Home#wiki-dependencies]]
* [[Main concepts | Home#wiki-concepts]]
* [[Supervisor hierarchy | Home#wiki-supervisor]]
* [[Source code documentation | Home#wiki-edoc]]
* [[More info | Home#wiki-more]]

<a id='dependencies'></a>
## Dependencies
For an up to date list of the applications that riak_core depends on, see the [rebar configuration file](https://github.com/basho/riak_core/blob/master/rebar.config)

<a id='concepts'></a>
## Main concepts

### Ring
Information about existing partitions and the virtual nodes responsible to handle them is stored in a data structure called the Ring.  The number of partitions in the ring is decided at installation time and stays fixed. There is current work being done to allow it to change size.  We also store data about buckets in it. This might change in the future as it limits scalability.  Information about ongoing ownership transitions are also stored in the ring, as well as the designated [[Claimant node | Home#wiki-claimant]].
The ring structure is defined in [riak_core_ring](https://github.com/basho/riak_core/blob/master/src/riak_core_ring.erl) (it's the chstate_v2 record). Also see [riak_core_ring_manager](https://github.com/basho/riak_core/blob/master/src/riak_core_ring_manager.erl).
### Virtual nodes
Each virtual node (or vnode) is a worker responsible for a given partition in the ring. A riak_core node will host any number of vnodes, depending on the size of the ring and the number of nodes in the cluster. Basically, around (size of ring) / (number of nodes). What vnodes do will vary per application. In general, they handle commands that need to be executed for the partition they own. See more about their API in the vnode page
### Buckets
Buckets are nothing but namespaces with configuration properties. Your application may use only one, or whatever number works best.
See [riak_core_bucket](https://github.com/basho/riak_core/blob/master/src/riak_core_bucket.erl)
### Gossip
Changes to the ring need to be propagated throughout the cluster. This is what the gossip protocol is for. 
The main module involved is [riak_core_gossip](https://github.com/basho/riak_core/blob/master/src/riak_core_gossip.erl).
### Handoffs
Ownership of a partition may be transferred from one virtual node to another under certain failure scenarios to guarantee high availability. If a node goes down unexpectedly, the partitions owned by the virtual nodes it contained will be temporarily handled by virtual nodes in other physical nodes.  If the original node comes back up, ownership will eventually be transferred back to the original owners, also called primary virtual nodes.  The virtual nodes that took over ownership in that scenario are called secondary virtual nodes. The process by which this ownership is negotiated and any relevant data is transferred to accomplish that is what we call a handoff.  Transfer of ownership may also occur when adding or removing physical nodes to the cluster.  See all the gory details in the [[handoff page| Handoffs]]

<a id='claimant'></a>
### Claimant
At any given point, one node from the cluster is assigned the task of handling ownership changes when other nodes are added or removed from the cluster.  This process also involves keeping the cluster nicely balanced with partitions well spread out among all nodes.

<a id='supervisor'></a>
## Supervisor hierarchy

At the top, we have the [riak_core_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_sup.erl) module.  Underneath that supervisor, we have the following process hierarchy:

* [riak_core_sysmon_minder](https://github.com/basho/riak_core/blob/master/src/riak_core_sysmon_minder.erl)
* [riak_core_vnode_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_vnode_sup.erl)
 * [riak_core_vnode](https://github.com/basho/riak_core/blob/master/src/riak_core_vnode.erl)</li>
   <ul><li>[riak_core_vnode_worker_pool](https://github.com/basho/riak_core/blob/master/src/riak_core_vnode_worker_pool.erl)
   <ul><li>[riak_core_vnode_worker](https://github.com/basho/riak_core/blob/master/src/riak_core_vnode_worker.erl)</li>
    <li> ... (more workers)</li></ul>
 * ... (more vnodes and their workers)
* [riak_core_eventhandler_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_eventhandler_sup.erl)
* [riak_core_ring_events](https://github.com/basho/riak_core/blob/master/src/riak_core_ring_events.erl)
* [riak_core_ring_manager](https://github.com/basho/riak_core/blob/master/src/riak_core_ring_manager.erl)
* [riak_core_vnode_proxy_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_vnode_proxy_sup.erl)
 * [riak_core_vnode_proxy](https://github.com/basho/riak_core/blob/master/src/riak_core_vnode_proxy.erl)
 * ... (more vnode proxies)
* [riak_core_node_watcher_events](https://github.com/basho/riak_core/blob/master/src/riak_core_node_watcher_events.erl)
* [riak_core_node_watcher](https://github.com/basho/riak_core/blob/master/src/riak_core_node_watcher.erl)
* [riak_core_vnode_manager](https://github.com/basho/riak_core/blob/master/src/riak_core_vnode_manager.erl)
* [riak_core_capability](https://github.com/basho/riak_core/blob/master/src/riak_core_capability.erl)
* [riak_core_handoff_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_handoff_sup.erl)
 * [riak_core_handoff_receiver_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_handoff_receiver_sup.erl)
 * [riak_core_handoff_sender_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_handoff_sender_sup.erl)
 * [riak_core_handoff_listener_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_handoff_listener_sup.erl)
 * [riak_core_handoff_manager](https://github.com/basho/riak_core/blob/master/src/riak_core_handoff_manager.erl)
* [riak_core_gossip](https://github.com/basho/riak_core/blob/master/src/riak_core_gossip.erl)
* [riak_core_claimant](https://github.com/basho/riak_core/blob/master/src/riak_core_claimant.erl)
* [riak_core_stat_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_stat_sup.erl)
 * [folsom_sup](https://github.com/boundary/folsom/blob/master/src/folsom_sup.erl)
 * [riak_core_stats_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_stats_sup.erl)
 * [riak_core_stat_calc_sup](https://github.com/basho/riak_core/blob/master/src/riak_core_stat_calc_sup.erl)
 
<a id='edoc'></a>
## Source code documentation
For more detailed information about the modules and functions in the riak_core source code, go to the documentation generated from the source using Erlang's [edoc](http://www.erlang.org/doc/apps/edoc/chapter.html):
* http://basho.github.com/riak_core

<a id='more'></a>
## More information on Riak Core
* Mailing list: http://lists.basho.com/mailman/listinfo/riak-core_lists.basho.com
* http://basho.com/where-to-start-with-riak-core/