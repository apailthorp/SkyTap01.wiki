##### Verify command to suspend VMs
The command will first try a multiselect request to the /configurations/{id}.json end point. If any failures occur in suspending VMs, the unsuccessful VMs will be singly submitted using the /vms/{id}.json end point, and errors reported if they are detected.

Example:
```
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c suspend
6038960 - Environment for Aaron Pailthorp:
        15:50:32.889545   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:32.889570   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:32.889579   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
--------------------------------------------
        15:50:36.576118   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:36.576167   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:36.576182   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:39.444345   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:39.444396   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:39.444411   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:41.287167   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:41.287208   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:41.287220   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:42.973170   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:42.973220   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:42.973235   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:44.776251   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:44.776293   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:44.776304   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:46.816129   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:46.816209   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:46.816320   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:48.658864   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:48.658904   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:48.658915   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:50.501697   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:50.501734   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:50.501745   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:52.346425   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:52.346464   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:52.346474   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:53.842372   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:53.842421   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:53.842437   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:50:55.640740   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:50:55.640780   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:50:55.640790   7518448     Ubuntu Desktop 13.04 64 bit 2                           suspended
--------------------------------------------
        15:50:56.260862   7518448     Ubuntu Desktop 13.04 64 bit 2                           suspended
$
```