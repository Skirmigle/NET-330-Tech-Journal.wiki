## Summary:

The first week was largely review of what was learned in the NET-215 course, mainly Subnetting and using devices terminals. Additionally, the syllabus was read, and class expectations were discussed.

## Assignments:

- ### Lab 2-1:
This lab encompassed how to configure devices using console commands as opposed to the Cisco interface, the following are some examples.

- There are several commands which can be used to navigate different modes on a switch or router. The two used in this lab are Interface Configuration and VLAN Configuration, these can be activated using `interface <type> <num>` and `VLAN <VLAN ID>` respectively. Interface Configuration allows you to control a specified interface or interfaces, in this labs case setting the port for multiple FastEthernet connections. VLAN configuration allows you to configure VLAN parameters. You can tell what the current configuration interface is via the short prompt at the beginning of the command line (e.g Switch(config)#).

- VLAN configuration is used to create VLANs on a switch, the exact command is `VLAN <VLAN ID> <VLAN NAME>` from the configuration terminal.

- As mentioned in the first bullet, Interface Configuration can be used to configure multiple interfaces at once, this is done using ranges. Ranges allow you to edit a range of interfaces, an example of this command in action is `interface range FastEthernet 0/1-20` will make the following configuration commands affect FastEthernet ports 1 through 20.

- The command to switch a port from one mode to another is `switchport mode <Mode>` this can be followed by the port of the VLAN you want to set the connection to.

## Research References:

- No references used.

## Important concepts and tools:

- `Cisco Packet Tracer`: Cisco Packet tracer is a tool which allows you to digitally simulate a computer network and track how the systems computers interact with each other when used in certain ways.

## Important URLs:

- No important URLs