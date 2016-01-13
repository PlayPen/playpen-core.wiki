TODO: Clean all of this up.

# Packages

TODO

# Network Architecture

A PlayPen network is made up of three primary components:

* The network coordinator (NC) - 1 per network
* Local coordinators (LC) - any # per network
* Clients - any # per network

## Network Coordinator

The network coordinator is the heart of a playpen network. The NC controls everything about the network and gives instructions to LCs on what to do. All client communication is also done through the NC. Finally, the NC acts as the package repository for the network.

The NC __must__ be running in order to make any changes to the network state (such as provisioning/deprovisioning services). That said, services will run just fine if they have already been provisioned and the NC is down. Restarting the NC or even taking it down for a few hours is a safe operation.

## Local Coordinator

Local coordinators do the dirty work. I need to finish writing this.