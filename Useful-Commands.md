`(>) Enable`: This command begins the interaction with the CLI terminal.


`(#) Config t`: This command opens the configuration terminal.


`(Config#) interface <type> <Identifier>`: This command enables the user to enter the configuration of a specific function or datapoint of the device.

`<type> options`: -VLAN -FastEthernet -GigabitEthernet

`<Identifier> options` -<VLAN Port Number> -<connection Port Identifier (i.e 0/1)>


`(Config#) ip routing` This command enables the partial routing function of a multi-level-switch.


`(Config-if#) ip nat <translation> source static <local IP> <global IP>` defines NAT interface

`<translation> options`: inside, outside, enable

example 1: `ip nat inside` - This sets the current interface as the inside NAT

Example 2: `ip nat inside source static 10.0.0.2 50.0.0.2` - This creates a permanent one-to-one static NAT mapping between the inside host 10.0.0.2 and the public address 50.0.0.2.