##### Verify command to start VMs

The command will first try a multiselect request to the /configurations/{id}.json end point. If (when for the test environment) any failures occur in starting VMs, the unsuccessful VMs will be singly submitted using the /vms/{id}.json end point, and errors reported if they are detected.

Example:
```
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c start
6038960 - Environment for Aaron Pailthorp:
        15:24:20.392567   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:24:20.392591   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:24:20.392600   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
--------------------------------------------
        15:24:24.073504   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:24:24.073543   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:24.073554   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:24:26.125527   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:24:26.125561   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:26.125573   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:24:27.768442   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:24:27.768482   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:27.768493   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:24:29.609040   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:24:29.609078   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:29.609087   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:24:31.657449   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:24:31.657487   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:24:31.657496   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
--------------------------------------------
ERROR: Not all VMs set as requested in multirequest, trying single requests
Attempting to set VM 7513004 to runstate: running
        15:24:32.342109   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:24:35.548205   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:37.571799   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:39.234428   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:42.531785   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:44.150106   7513004     Windows Server 2012 R2 Datacenter - Sysprepped               busy
        15:24:45.993232   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
ERROR setting 7513004 to runstate=running
Attempting to set VM 7518448 to runstate: running
        15:24:46.538785   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
        15:24:50.498369   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:24:52.343068   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:24:53.979660   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:24:55.823856   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:24:57.667328   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:24:59.510441   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:02.581947   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:04.528830   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:07.294219   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:10.546385   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:12.618843   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:14.438645   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:16.665203   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:18.557012   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
        15:25:20.927709   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
VM 7518448 is in runstate running. Have a nice day.
        15:25:22.039974   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
$
```