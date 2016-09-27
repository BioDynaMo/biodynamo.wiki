
## 1 Introduction

To simulate very large networks with acceptable time and memory requirements, NEST uses a hybrid strategy, combining distributed simulation across cluster nodes(MPI) with thread-based simulation on each computer. Benchmark simulations of a computationally hard biological neuronal network model demonstrate that hybrid parallelization yields significant performance benefits on clusters of multi-core computers, compared to purely MPI-based distributed simulation.


## 2 Network Representation

NEST distributes a network model over N<sub>VP</sub> *virtual processes*. A virtual process is a POSIX thread that lives in one of N<sub>MPI</sub> MPI processes. The total number of virtual processes N<sub>VP</sub> is the number of MPI processes times the number of threads per process: 

N<sub>VP</sub> = N<sub>MPI</sub> × N<sub>Thrd</sub> . 

NEST ensures that for a given number of virtual processes N<sub>VP</sub>, all simulations of a model yield identical results, independent of the combination of N<sub>MPI</sub> and N<sub>Thrd</sub>. Neuron models are often stochastic, consuming many random numbers. To distribute the load of random number generation while obtaining identical simulation results for different combinations of N<sub>MPI</sub> and N<sub>Thrd</sub> on N<sub>VP</sub> = const virtual processes, we give each virtual process its own random number generator. By default we use a lagged Fibonacci generator, because it can be seeded to produce non-overlapping sequences of random numbers.

### 2.1 Nodes and Proxies

In a network with *n* nodes, each node is given a unique integer **gid** in order of creation, and is assigned to a virtual process such that 

**vid** = **gid** mod N<sub>VP</sub> .

Each virtual process manages the memory for its nodes. In addition, each virtual process has a vector of size *n*, called *node list*, with pointers to its own nodes and pointers to proxies for nodes that belong to other virtual process. Within an MPI process, we can collapse the node lists of all its virtual processes into a single list to conserve memory, as illustrated in figure 1.

<table>
 <tr>
   <td width="60%">
     <img src="http://gdurl.com/kPer"/>
   <td>
<b>Fig. 1.</b> Distributed and multi-threaded network representation. (A) The network as a directed graph. (B) Sketch of the distribution of four virtual processes onto two MPI processes, P<sub>0</sub> and P<sub>1</sub> . (C) Collapsed node lists of the two MPI processes containing the nodes of two VPs each. The first column shows the node’s <b>gid</b>, the second contains the VP a node is assigned to; ’-’ indicates that a node is created for each VP. The third column contains the node type: <b>pg</b>, Poisson spike generator device; <b>vm</b>, voltmeter device; <b>iaf</b>, integrate-and-fire model neurons.
</table>

This representation has the following advantages: (i) we can access each node directly with its **gid** as index to the node list on any virtual process; (ii) each virtual process knows the type of each node in the network; (iii) there is no memory overhead for pure multi-threaded simulations.

For a network of n nodes, each requiring S<sub>N</sub> bytes of memory, and proxy nodes requiring S<sub>P</sub> bytes, the required memory is given by:

<div align="center">
  <img src="http://gdurl.com/baHA" width="60%"/>
</div>

Typical values are S<sub>N</sub> = 480 bytes and S<sub>P</sub> = 56 bytes. Thus, for 10 and more MPI processes, more than half of all memory occupied by objects is occupied by proxy nodes, and more than 90% for more than 80 MPI processes. In absolute numbers, though, M<sub>nodes</sub> is only around 70 MB for a network of 10<sup>6</sup> nodes distributed across 100 processes, which is negligible compared to the memory required for the connections in the network, cf. sec. 2.2. From a performance aspect, a node list filled with mostly proxies could become suboptimal if the
node list became so large that it could no longer be cached efficiently. In this case, a fast hashing lookup may become more efficient.

**Devices.** So far we assumed that nodes correspond to neurons. We will now discuss nodes representing devices, such as spike injectors and recorders. There are two types of devices: recording devices and stimulation devices. Recording devices measure the state of one or more neurons and write the data to disk. If nodes on different virtual processes are assigned to the same device, each of the virtual processes gets its own instance of the recording device. This has two advantages: (i) the measured data need not be transmitted between virtual processes; (ii) each device instance can write to its own local disk. Stimulation devices supply signals to one or more neurons, thereby manipulating their state. Again, each virtual process has its own instance of a given stimulation device to reduce the amount of data that must be exchanged between virtual processes. For some stimulation devices which produce random signals we must ensure that all instances in different virtual processes produce identical signals. Thus, these devices cannot use the random number generator of the virtual process, but have their own random number generators, initialized with identical seeds.

### 2.2 Connections

A connection between two nodes is defined by at least four numbers: the **gid** of the sending node, the **gid** of the receiving node, a weight, and a delay. More complicated connections have weights that change, depending on the activity of the connected nodes. 

Different types of connections can be implemented by classes that derive from the abstract base class **Connector**. These can implement arbitrarily complex dynamics, provided they only depend on the previous state, the time since the last event, and information available from the target node. The most important applications are synaptic depression and spike-timing dependent plasticity (STDP). An algorithm for STDP suitable for distributed computing can be found in.

Because the connections dominate the memory requirements of large networks, NEST splits them up such that each virtual process only stores the incoming connections to its own nodes. A vector inside each **Connector** contains pointers to all local target nodes, along with the delay (integer), and weight (double). The memory required for connections per MPI process is:

<div align="center">
  <img src="http://gdurl.com/oN_h" width="50%"/> (2)
</div>

where c is the number of outgoing connections per node and S<sub>C</sub> the memory per connection. For connections with constant weight and delay, S<sub>C</sub> = 32 bytes; plastic synapses require more memory. A network of 10<sup>6</sup> nodes with 10<sup>4</sup> connections each thus requires 32 GB connection memory per process if distributed across 10 MPI processes, but only 3.2 GB per process if distributed across 100
processes.

A **ConnectionManager** stores the connections to all virtual processes of an MPI process in a three-dimensional data-structure. The first dimension is the thread number (virtual process) of the target node. The second dimension is the **gid** of the source node, and the third dimension is the index of the connection type. This memory layout has two advantages: (i) we can construct networks with heterogeneous synaptic dynamics; (ii) it is optimal for multi-threaded event delivery (cf. sec. 3.2) and the efficient implementation of synaptic dynamics.

## 3 Network Update and Event Exchange

Conceptually, NEST evaluates the network model on an evenly spaced time-grid t<sub>i</sub> := i · Δ and at each point, the network is in a well-defined state S<sub>i</sub> . Starting at an initial state S<sub>0</sub> , a global state transfer function U(S) propagates the system from one state to the next, such that S<sub>t+Δ</sub> ← U(S<sub>t</sub> , Δ). As a side effect of U(S<sub>t</sub>), nodes create events that must be delivered to the target nodes after a delay that depends on the connection.

NEST evaluates a network model using the following algorithm:

```
1: T ← 0
2: while T < T stop do
3:   parallel on all vp ∈ N VP do
4:     deliver all events due
5:     call U(S T ) for all nodes
6:   end parallel
7:   exchange events between VPs
8:   increment network time: T ← T + Δ
9: end while
```

The N<sub>VP</sub> virtual processes evaluate steps 4 and 5 in parallel, and in step 6 they synchronize to exchange their events in step 7.

Although NEST uses a discrete event framework, it does not use a global event-driven update. Event-driven simulation assumes that the communication between nodes is rare and the update of a node is expensive. This does not hold for biological networks, however: If a typical cortical neuron receives spikes from ∼ 10<sup>4</sup> other neurons at a rate of ∼ 10 Hz, the average interval between spike arrivals is ∼ 0.01 ms. However, for most neuron models integration steps of h ∼ 0.1 ms are sufficient. Thus event-driven update would need one order of magnitude more updates than time-driven update; see [11] for details. In the following we describe in more detail (i) how to maximize the time increment Δ and (ii) how to collect, exchange, and deliver events between virtual processes.

### 3.1 Exploiting Delays for Cache-Efficient Update

Nodes affect each other by exchanging events that arrive at their destination with a delay d<sub>ij</sub> > 0. The time period Δ is the largest permissible temporal desynchronization between any two nodes in the network. Δ may be increased as long as this does not change the order of events. This is equivalent to a system of distributed clocks that synchronize each other with events. Lamport showed that the smallest transmission delay d<sub>min</sub> defines the interval at which clocks must be synchronized to maintain the order of events. Accordingly, NEST sets Δ to d<sub>min</sub> . During this period, all nodes are effectively decoupled. 

Most neural simulators use the integration step h of the neuron dynamics as the time increment. Maximizing Δ, typically to ∼ 1 ms, i.e. about 10 times larger than h, has two advantages: (i) the virtual processes can run independently for a longer time, thereby reducing the number of synchronizations and thus the communication overhead; (ii) the state-update of each node can run a few tens of integration steps en bloc, keeping all required data in the CPU’s L1 cache.

### 3.2 Global Event Exchange

NEST does not transmit individual events between virtual processes, as there are far too many. Instead, for each node that produced an event, the following information is transmitted: the gid of the sending node and the time at which the event occurred. All other connection parameters, such as the list of weights, delays and targets, are available at each virtual process. With this information, the virtual processes reconstruct the actual events and deliver them to their destinations. We describe below the buffering and transmission of spike events constrained to a discrete time grid *t<sub>n</sub> = nh*. This scheme is easily extended to spikes at
arbitrary times.

**Spike Exchange and Delivery.** Before spikes are exchanged between MPI processes, they are copied from the spike register to a communication buffer as follows: their **gids** are written to the buffer, ordered by the integration time step at which the spikes were generated. Sentinels separate spikes generated during different steps. Since the number of integration steps per update cycle is fixed, the receiver can reconstruct the spike time from the sentinels. Each process also maintains buffers to receive the **gids** from other processes. Once all buffers are set up, the spike buffers are exchanged between MPI processes by simultaneous
pairwise exchange using CPEX. Each virtual process delivers the spikes to its nodes in the parallel step 4 of the update algorithm (sec. 3). For each entry of the communication buffer, which now contains both local and remote spikes, it executes the following algorithm.

```
 1: n sentinels ← 0
 2: if entry is sentinel then
 3:   n sentinels ← n sentinels + 1
 4: else
 5:   calculate t spike from network time and n sentinels
 6:   for all tgt ∈ local targets do
 7:     send spike time, weight, delay to tgt
 8:     tgt stores spike in its ring buffer according to delay [14].
 9:   end for
10: end if
```