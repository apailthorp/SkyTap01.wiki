##### First command is list, list command is is default
    $ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c list

and

    $ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8

are equivalent

Example:
```
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8 -c list
6038960 - Environment for Aaron Pailthorp:
        14:40:44.149517   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        14:40:44.149553   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        14:40:44.149566   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
--------------------------------------------
$ python envDo.py -u SDET_candidate_b -t 84855c9603368e5f67b1b702686d5d10ff26f1f8
6038960 - Environment for Aaron Pailthorp:
        14:40:51.369744   7513002     Ubuntu Desktop 13.04 64 bit                             suspended
        14:40:51.369777   7513004     Windows Server 2012 R2 Datacenter - Sysprepped            stopped
        14:40:51.369790   7518448     Ubuntu Desktop 13.04 64 bit 2                             stopped
--------------------------------------------
$ 
