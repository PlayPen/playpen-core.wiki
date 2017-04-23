# Packages

Packages are what define a service to PlayPen. They contain a package.json metadata file which defines how a package works, and additional files which make up the service.

Packages have the extension `.p3` but are just normal zip archives. When creating a package, it is recommended to use the `playpen-p3` tool as it will validate the package in addition to creating the archive.

Packages are uploaded via `playpen-cli upload` to the network coordinator (see below), which then acts as a package repository. They are downloaded by local coordinators as needed.

Packages may have dependencies on other packages, allowing you to split out reusable parts of services and configuration. You can then use [StringTemplate](http://www.stringtemplate.org/) to adjust configuration based on either parameters or the package metadata.

# Network Architecture

A PlayPen network is made up of three primary components:

* The network coordinator (NC) - 1 per network
* Local coordinators (LC) - any # per network
* Clients - any # per network

## Network Coordinator

The network coordinator is the heart of a playpen network. The NC controls everything about the network and gives instructions to LCs on what to do. All client communication is also done through the NC. Finally, the NC acts as the package repository for the network.

The NC __must__ be running in order to make any changes to the network state (such as provisioning/deprovisioning services). That said, services will run just fine if they have already been provisioned and the NC is down. Restarting the NC or even taking it down for a few hours is a safe operation.

## Local Coordinator

Local coordinators do the dirty work and actually run the services. They connect to the NC and receive instructions from it.

## Clients

Clients are actually a special case of a local coordinator. They connect to the NC and act just like a LC, but their connections are generally short-lived and usually invoke only client-specific commands.