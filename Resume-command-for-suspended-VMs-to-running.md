##### Verify command to resume VMs
The command will first try a multiselect request to the /configurations/{id}.json end point. If any failures occur in resuming VMs, the unsuccessful VMs will be singly submitted using the /vms/{id}.json end point, and errors reported if they are detected.

Example:
```
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c resume
6038960 - Environment for Aaron Pailthorp:
        15:58:34.490825   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        15:58:34.490859   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:34.490872   7518448     Ubuntu Desktop 13.04 64 bit 2                           suspended
--------------------------------------------
        15:58:37.863311   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:37.863349   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:37.863360   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:39.916307   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:39.916342   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:39.916365   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:41.760994   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:41.761038   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:41.761051   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:43.424541   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:43.424582   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:43.424593   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:45.241120   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:45.241171   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:45.241188   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:47.085336   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:47.085386   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:47.085402   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:48.724673   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:48.724725   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:48.724750   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:50.394264   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:50.394308   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:50.394321   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:52.204724   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:52.204768   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:52.204781   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:54.049386   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:54.049428   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:54.049441   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:55.834471   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:55.834526   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:55.834551   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:57.633678   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:57.633730   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:57.633747   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:58:59.474612   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:58:59.474652   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:58:59.474665   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:01.340285   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:01.340336   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:01.340353   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:03.777325   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:03.777363   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:03.777374   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:05.621443   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:05.621501   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:05.621524   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:07.873694   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:07.873737   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:07.873751   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:09.819444   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:09.819497   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:09.819513   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:11.457499   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:11.457537   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:11.457549   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:13.422230   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:13.422269   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:13.422281   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:15.583173   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:15.583214   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:15.583226   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:17.703128   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:17.703169   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:17.703181   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:20.469854   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:20.469893   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:20.469905   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:22.184838   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:22.184879   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:22.184892   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:24.461052   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:24.461093   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:24.461105   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:26.063848   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:26.063889   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:26.063901   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:28.147621   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:28.147671   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:28.147687   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:29.992831   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:29.992883   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:29.992899   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:31.733954   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:31.734006   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:31.734022   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:33.474994   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:33.475049   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:33.475075   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:35.215272   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:35.215322   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:35.215339   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:36.954823   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:36.954863   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:36.954875   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:39.309832   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:39.309872   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:39.309884   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:41.256163   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:41.256202   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:41.256213   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:43.098424   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:43.098464   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:43.098476   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:44.829176   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:44.829228   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:44.829245   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:46.496214   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:46.496266   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:46.496282   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:48.321462   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:48.321513   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:48.321530   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:49.958828   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:49.958866   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:49.958877   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:51.701994   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:51.702037   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:51.702050   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:53.339678   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:53.339729   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:53.339746   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:55.081629   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:55.081673   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:55.081686   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:56.812733   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:56.812771   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:56.812782   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        15:59:58.663686   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        15:59:58.663727   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        15:59:58.663738   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:01.428707   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:01.428751   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:01.428764   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:03.374840   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:03.374878   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:03.374889   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:05.629291   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:05.629342   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:05.629358   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:07.455125   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:07.455164   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:07.455175   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:09.621207   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:09.621246   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:09.621257   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:12.285099   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:12.285145   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:12.285158   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:14.946985   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:14.947026   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:14.947038   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:17.300979   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:17.301018   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:17.301029   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:19.451594   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:19.451634   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:19.451651   7518448     Ubuntu Desktop 13.04 64 bit 2                                busy
--------------------------------------------
        16:00:22.060933   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:00:22.060979   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:00:22.060992   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
--------------------------------------------
ERROR: Not all VMs set as requested in multirequest, trying single requests
Attempting to set VM 7513002 to runstate: running
        16:00:22.830754   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:00:26.109316   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:00:28.061380   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:29.795714   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:31.290954   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:32.865850   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:34.527309   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:36.452048   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:37.926850   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:39.625156   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:41.368568   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:43.079422   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:44.949233   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:46.690960   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:48.433337   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:50.071450   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:51.709813   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:53.369493   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:55.190174   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:56.932486   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:00:58.878571   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:00.612180   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:02.665781   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:04.508976   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:07.405867   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:10.791424   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:13.212849   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:15.260198   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:17.208673   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:18.949231   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:21.294755   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:23.862242   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:25.546966   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:27.713034   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:29.290108   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:31.032830   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:32.773783   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:34.513922   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:36.254886   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:37.925143   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:39.634213   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:41.270125   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:43.013383   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:44.753757   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:46.495625   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:48.235743   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:49.976995   7513002     Ubuntu Desktop 13.04 64 bit                                  busy
        16:01:51.718105   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
ERROR setting 7513002 to runstate=running
Attempting to set VM 7518448 to runstate: running
        16:01:52.335063   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
VM 7518448 is in runstate running. Have a nice day.
        16:01:53.560737   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:01:54.174203   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c list
6038960 - Environment for Aaron Pailthorp:
        16:13:25.150198   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        16:13:25.150222   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        16:13:25.150230   7518448     Ubuntu Desktop 13.04 64 bit 2                             running
--------------------------------------------
$
```