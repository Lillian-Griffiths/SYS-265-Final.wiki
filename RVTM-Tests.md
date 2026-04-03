## Test 1  - Redundant ADDS and DNS

To test redundant ADDS services, follow the steps below:  
1. Turn off DC1, and attempt to log into a domain joined machine. The expected result is that the login will be successful.  
2. Log out of the domain joined machine, turn on DC1, turn off DC2, and log into the machine again. The expected result is that the login will be successful.  

To test for redundant DNS services, repeat the above steps, but rather than logging in, flush the DNS cache and ping a hostname or run an nslookup to validate DNS.