Configuring your tip changer can be complex if it is not the simple 4 position style passive changer. OpenPNP provides the ability to create complex control with simple actuators. First lets look at the available tools we have in the interface:
Event scripts NozzleTip.BeforeLoad and NozzleTip.BeforeUnload.
These scripts are called when a tip load or unload is first started.
Next thing is a series of moves (4 in total) and actuator calls (3 in total)
Last there are event scripts NozzleTip.loaded and NozzleTip.Unloaded.

In my case I needed to be able to make these actions:

    Load                        Unload
position above pocket       Position above pocket
Raise tip bank                Raise tip bank
                               open cover
Lower nozzle                  lower nozzle
open cover                     close cover
raise nozzle                  raise nozzle
close cover                     
lower bank                     lower bank

So those are the steps I needed to achieve either load or unload.