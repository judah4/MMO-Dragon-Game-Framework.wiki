Here are some concepts that need to be known. 

# Servers

The server system is made of the main server and server workers for distributed world computing.

## Workers

The game world is processed by 1 to many workers, currently built from the unity editor like the client. Technically, the server worker and client are both different types of workers.

# Entities

Entities are the dynamic mobiles made of component data. These are Player characters, NPCs, spawned resource nodes, or anything clients should know about or server workers should process.

# Components

Components are units of data that are synced for an Entity for the client and server worker. Components can be anything you want to sync, including position, rotation, velocity, health, inventory, and more.

## Events

Events are one of actions to send from the server to the client. For the demo game, we fire events to display when a cannon is firing.

## Commands

Commands are messages that can be sent from the client to the server, much like RPCs. Commands should only be allowed to be used from workers that control that entity component, like if a player wants to send a signal to attack or fire a cannon.

# Authority

Authority is controlled by the worker interest area for distributed compute or for a client owning the player entity.

