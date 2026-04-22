## Redundant DHCP

1. With both DHCP servers active, run `ipconfig /release` and `ipconfig /renew` on a host configured to use DHCP addressing.
2. Turn off one of the DHCP servers, and repeat the commands from step 1.
3. Switch which DHCP server is turned on, and repeat the commands again.
4. The expected result is that the host will receive a DHCP leased IP address in each of the above steps.