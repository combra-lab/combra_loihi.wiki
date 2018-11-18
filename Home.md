Welcome to the **combra_loihi** wiki! 

**combra_loihi** is a neuromorphic computing library for **Computational Astrocyte** and more developed specifically for Intel's Loihi neuromorphic processor. The library is developed by [Computational Brain Lab](http://combra.cs.rutgers.edu/) (ComBra) at Rutgers University.

### [Version 0.1 (11/2018)](https://github.com/michaelgzt/combra_loihi/tree/v0.1)

### Prerequisites:
* python 3.5.2
* NxSDK 0.7

Download **combra_loihi** from GitHub and unzip the folder in any directory. Following is an example to import our library api in python.

```python
import sys
sys.path.append("directory to combra_loihi")
import combra_loihi.api as combra
```
Before using any module or function in the library, a NxNet object needs to be created. We can create an **Astrocyte** object by giving the NxNet and other parameters. [More information about Astrocyte module in **combra_loihi** library can be found here.](https://github.com/michaelgzt/combra_loihi/wiki/Astrocyte)

```python
import nxsdk.api.n2a as nx

net = nx.NxNet()
astro = combra.Astrocyte(net, other parameters)
```

The **Astrocyte** object can be added to a Spiking Neural Network defined on Loihi without any requirement or modification on the network. We only need to define the input compartments connect to astrocyte and the output compartments astrocyte connects to.

```python
astro.connectInputNeurons(presyn_compartments, number, connectionMask, weight)
astro.connectOutputNeurons(postsyn_compartments, number, connectionMask, weight)
```

Our library also supports predefined Neural Astrocytic Networks (NAN). We can create an simple feedforward NAN by giving the NxNet and other parameters. [More information about NAN module in **combra_loihi** library can be found here.](https://github.com/michaelgzt/combra_loihi/wiki/Neural-Astrocytic-Network)

```python
nan = combra.FeedforwardNAN(net, other parameters)
```

After the network is created, run the network on Loihi by giving a simulation time. Then disconnect the network to release it from the hardware.

```python
net.run(simulation time)
net.disconnect()
```

Our library supports many plotting functions help to show and interpret the Spiking Neural Network on Loihi. [More information about these plot helpers can be found here.](https://github.com/michaelgzt/combra_loihi/wiki/Plot-Helper)

We also give more detailed examples on how to use **combra_loihi**. [More information about these examples can be found here.](https://github.com/michaelgzt/combra_loihi/wiki/Examples)
