Welcome to the **combra_loihi** wiki! **combra_loihi** is a neuromorphic computing library developed specifically for Intel's neuromorphic hardware Loihi. The library is developed by Computational Brain Lab (ComBra) at Rutgers University.

### Prerequisites:
* python 3.5.2
* NxSDK 0.7

Download **combra_loihi** from GitHub and put the folder in any directory. Following is an example to import our library api in python.

```python
import sys
sys.path.append("directory to combra_loihi")
import combra_loihi.api as combra
```
Before using any module or function in the library, a NxNet object needs to be created. We can create an **Astrocyte** object by given the NxNet and other parameters. [More information about Astrocyte module in **combra_loihi** library can be found here.](https://github.com/michaelgzt/combra_loihi/wiki/Astrocyte)

```python
import nxsdk.api.n2a as nx

net = nx.NxNet()
astro = combra.Astrocyte(net, other parameters)
```

This **Astrocyte** object can be connected to any spiking neural network defined on Loihi. Here, we only need to define the input compartments connect to astro and the output compartments astro connects to.

```python
astro.connectInputNeurons(presynaptic_compartments, number of compartments, connectionMask, weight)
astro.connectOutputNeurons(postsynaptic_compartments, number of compartments, connectionMask, weight)
```

Our library also supports predefined Neural Astrocytic Networks (NAN). We can create an simple feedforward NAN by given the NxNet and other parameters. [More information about NAN module in **combra_loihi** library can be found here.](https://github.com/michaelgzt/combra_loihi/wiki/Neural-Astrocytic-Network)

```python
nan = combra.FeedforwardNAN(net, other parameters)
```

After the network is created, run the network on Loihi by given a simulation time. Then disconnect the network to release the network from the hardware.

```python
net.run(simulation time)
net.disconnect()
```

2. Support astrocyte

3. Support neural astrocytic networks

4. Support helpful plot functions

5. Examples using the api
