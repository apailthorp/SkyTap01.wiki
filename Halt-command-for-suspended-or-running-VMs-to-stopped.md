##### Verify command to halt any running or suspended VMs to stopped

The command will first try a multiselect request to the /configurations/{id}.json end point. If any failures occur in stopping VMs, the unsuccessful VMs will be singly submitted using the /vms/{id}.json end point, and errors reported if they are detected.

Example:
```
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c halt
6038960 - Environment for Aaron Pailthorp:
        16:22:19.424398   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:22:19.424431   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:19.424444   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
--------------------------------------------
        16:22:23.814407   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:23.814460   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:23.814484   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:25.689572   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:25.689609   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:25.689619   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:27.408379   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:27.408429   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:27.408444   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:29.254874   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:29.254924   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:29.254938   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:31.918584   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:31.918635   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:31.918659   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:33.760675   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:33.760725   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:33.760740   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:35.398704   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:35.398754   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:35.398769   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:37.448392   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:37.448439   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:37.448452   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:39.101194   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:39.101243   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:39.101258   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:41.749649   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:41.749698   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:41.749713   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:43.593260   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:43.593310   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:43.593325   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:45.434922   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:45.434971   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:45.434987   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:47.277671   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:47.277720   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:47.277735   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:49.120896   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:49.120946   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:49.120961   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:51.169104   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:51.169154   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:51.169169   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:52.807461   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:52.807510   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:52.807525   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:54.650822   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:54.650872   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:54.650887   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:56.493944   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:56.493994   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:56.494009   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:58.131732   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:58.131783   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:58.131798   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:22:59.884082   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:22:59.884124   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:22:59.884138   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:02.023871   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:02.023925   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:02.023947   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:03.866656   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:03.866730   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:03.866761   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:06.736013   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:06.736064   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:06.736080   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:09.193657   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:09.193705   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:09.193721   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:11.119597   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:11.119647   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:11.119663   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:12.870149   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:12.870187   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:12.870197   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:14.925933   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:14.925974   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:14.925984   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:16.769684   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:16.769732   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:16.769748   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:18.819677   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:18.819727   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:18.819743   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:20.542132   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:20.542182   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:20.542197   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:22.772487   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:22.772537   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:22.772552   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:24.552379   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:24.552429   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:24.552444   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:26.334005   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:26.334055   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:26.334070   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:29.059684   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:29.059733   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:29.059748   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:23:30.901373   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:23:30.901423   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:23:30.901439   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
--------------------------------------------
ERROR: Not all VMs set as requested in multirequest, trying single requests
Attempting to set VM 7513002 to runstate: halted
        16:23:32.538769   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:23:36.021107   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:37.640629   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:39.300064   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:40.938282   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:42.780005   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:44.531721   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:46.468189   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:48.106342   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:49.948184   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:51.792920   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:53.431146   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:55.003556   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:56.602443   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:23:58.346759   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:00.188376   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:02.442816   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:04.708774   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:07.972680   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:10.633552   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:13.092733   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:15.346473   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:18.460241   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:20.668907   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:22.397351   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:24.560227   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:26.404492   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:28.067523   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:30.091165   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:31.729439   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:34.388506   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:36.027977   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:37.655073   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:39.272285   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:24:41.355206   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
ERROR setting 7513002 to runstate=stopped
Attempting to set VM 7518448 to runstate: halted
        16:24:42.171055   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
VM 7518448 is in runstate stopped. Have a nice day.
        16:24:44.428281   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:24:45.627564   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
$
```