Welcome to the SkyTap01 doEnv.py python script wiki!

The doEnv.py script codes some example REST calls to operate on VMs in a SkyTap environment.

###[[Test Scenarios]]

This is the help for the script:
```
$ python envDo.py -h
usage: envDo.py [-h] -u [USERNAME] -t [TOKEN] [-e [ENVS [ENVS ...]]]
                [-c [COMMAND]]

    Sample code to execute REST calls against SkyTap APIs.
    Example call:
        python envDo.py -u myUserName -t myAPISecurityToken
    Check the My Account tab to find a current API Security Token value.
    Commands are executed first multi, then per VM for any failures:
        list - show all VMs (default command)
        start - start to running any stopped VMs
        suspend - suspend to suspended any running VMs
        resume - resume to running any suspended VMs
        stop - stop to stopped any running VMs
        halt - halt to stopped any running or suspended VMs
        resumeall - resume or start to running any stopped or suspended VMs
        restart - (BETA, single running only) restart to running any running VMs (not working)
    

flag arguments:
  -h, --help            show this help message and exit
  -u [USERNAME], --username [USERNAME]
                        User name for your SkyTap account.
  -t [TOKEN], --token [TOKEN]
                        The API Security Token to access your SkyTap account
  -e [ENVS [ENVS ...]], --environment [ENVS [ENVS ...]]
                        The environment ID(s) to operate against
  -c [COMMAND], --command [COMMAND]
                        Commands are: halt, list, restart, resume, resumeall, start, stop, suspend
$
```

* The script is easy to use, although chatty and aggressive.
* By default, it will operate on all environments for a user. You can pass in a list of one or more specific environments. Be careful, data loss can occur.
* It should have better logging than print to the console, but that is what it uses now. The next version should use a logging module.
* It will actually operate on multiple environments if you have them. You can also limit it to a list of environments. It will try runstate change operations first on a list of VMs, including just one VM, using the /configurationsn/{id}.json end point. 
* If that fails, the script will try again one VM id at a time using the /vms/{id}.json end point. 
* That can take a while, and is something else that could be reworked on the script. 
