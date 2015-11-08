##### Verify command to stop VMs

##### Verify command to stop VMs
The command will first try a multiselect request to the /configurations/{id}.json end point. If any failures occur in starting VMs, the unsuccessful VMs will be singly submitted using the /vms/{id}.json end point, and errors reported if they are detected.

Example:
```
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c stop
6038960 - Environment for Aaron Pailthorp:
        15:41:51.249853   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:41:51.249917   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:41:51.250008   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
--------------------------------------------
        15:41:54.937856   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:41:54.937914   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:41:54.937924   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:41:56.986056   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:41:56.986098   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:41:56.986109   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:41:58.827310   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:41:58.827351   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:41:58.827362   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:00.466765   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:00.466804   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:00.466815   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:02.482005   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:02.482044   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:02.482054   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:04.111727   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:04.111777   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:04.111793   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:05.995351   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:05.995401   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:05.995416   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:08.205333   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:08.205383   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:08.205398   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:10.288845   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:10.288897   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:10.288918   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:12.138392   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:12.138432   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:12.138444   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:13.983023   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:13.983074   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:13.983090   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:16.032716   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:16.032762   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:16.032775   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:18.080542   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:18.080592   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:18.080608   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:20.125124   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:20.125155   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:20.125178   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:21.857427   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:21.857478   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:21.857493   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:23.610400   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:23.610444   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:23.610457   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:25.453788   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:25.453826   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:25.453837   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:27.125138   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:27.125189   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:27.125204   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:28.936910   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:28.936962   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:28.936977   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:31.189192   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:31.189239   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:31.189251   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:42:33.029447   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:42:33.029485   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:42:33.029496   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
--------------------------------------------
        15:42:33.848791   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
$
```