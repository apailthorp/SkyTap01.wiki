### Not working at this time
Making the REST PUT request to set the runstate of the VM to restarted gets a 200 response and does not generate a 422 "Invalid value for runstate" response, but nothing seems to happen after that.

Example:
```
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c restart
6038960 - Environment for Aaron Pailthorp:
        16:52:00.207527   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:52:00.207551   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:52:00.207561   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
--------------------------------------------
Attempting to set VM 7518448 to runstate: restarted
        16:52:01.410935   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
VM 7518448 is in runstate running. Have a nice day.
        16:52:06.559682   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
$
```