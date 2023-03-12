
## KSPVesssel
-------------

### Controlling the Vessel

To use the kspVessel API 

The KSPVessel controls the Vehicle(Ingame) via a list of instructions.
1. Instanciate the KSPVessel. This requires the main Game instance `GameInstance` which can be obtained from the `GameManager.Instance`.
2. Start the set of Instruction via `<YourKSPVessel>.StartControlInstruction()`
3. Set the Instructios e.g `<YourKSPVessel>.SetRollTrim(0.5f)`
4. Execute the Instruction with `<YourKSPVessel>.ExecuteControlInstruction()`

