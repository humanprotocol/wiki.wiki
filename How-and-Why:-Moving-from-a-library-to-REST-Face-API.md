**Why did we change?**
 
A library was sufficient in the earlier phases of HUMAN development. Now that we are expanding the HUMAN Protocol to support new apps and sidechains, we needed an interoperable, scalable, and seamless way to access the Protocol. 
 
In the HUMAN system there are six components that use our HMT escrow library; these include the reputation agent, the payment agent, and each of the oracles. All these components must have matching copies of the library to function. The problem is that, when we want to update the library, we have to go into each component separately. Not only is this time consuming, it would lead to long downtime, and a mismatch of component’s libraries during the switchover.
 
Instead, we have created a server which can contains the library. The components, rather than having the library, call over the network to this server that has the library in it. All we have to do is update the server, and all components update accordingly. In essence, we wrap the library code in an internal web server for the components to pull and push to.
 
This is an essential part of making the HUMAN network multichain compatible. We will have one server per chain, to which the programmes running on those chains can call for the updated libraries. 
 
There can be different classes of the server, too. While one server could be designed to interact with information specific to that chain, there could be another that changes the version of the library across all chains. This saves on downtime. All we have to do is point a component of a blockchain to a new server, as opposed to flipping out libraries, and rebuilding and re-deploying programmes.
 
 
**How we did it**
 
We leveraged the data of our core services and libraries to design a generalist Swagger specification. Using Swagger’s Codegen to provide the scaffolding, we then built out the Rest Interface with new features, including:
 
* Multi-chain support
* A revamped reputation agent and payment agent 
* 3rd party-apps
* Factory based event hooks
