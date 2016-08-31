# Hub Goals
* Simple, Standard Protocol
* Data Agnostic
* Time Ordered Data
* Ease of Access
* Simple Queries
* Modular Design
* Fault Tolerance
* Decentralized
* Distributed Parallel Clients

## Simple, Standard Protocol

All interactions with the hub use HTTP.
Clients can be written in any language.
Using an industry standard means we can leverage existing expertise with proxies, load balancers and authentication. 

## Data Agnostic

Users can store any type of data in the hub, from plain text to binary files.
[Content-type](https://github.com/flightstats/hub#insert-content-into-channel) is used by data producers to indicate data type.

## Time Ordered Data

All data in the hub is indexed by time, and items have consistent ordering.
* [Sequential Write Use Case](Sequential-Write-Use-Case)

## Ease of Access

We want to make sharing data between teams as easy as possible.
The data a hub contains is easily discovered and used.
Channels are used to separate data from different sources.
Tags are used to group multiple related channels together.

## Simple Queries

The Hub can answer the following questions about a channel
    * What is the oldest item?
    * What is the most recent item?
    * What items where written during a time period (day, hour, minute, second)?
    * What are the next or previous items relative to a specific time or item?
All of these questions can be answered by using the union of all available data sources, which simplifies adding 
additional data sources.

## Modular Design
The simple queries lead to a modular design. 
Since the initial release, we have added additional features to expand the usefulness of the hub, while adding small amounts of complexity.   
* [Global-Hub](Global-Hub)
* [Historical-Channel](Historical-Channel)

## Fault Tolerance
## Decentralized
## Distributed Parallel Clients
