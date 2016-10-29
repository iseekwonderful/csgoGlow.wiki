Here I'll provide a guide to obtain a way to find the writeable memory address for SetViewAngles.

#### What you need for this Guide:
- <https://github.com/zorgiepoo/Bit-Slicer>
- CS:GO
- A small config for your local bot server <https://gist.github.com/aKalisch/4dc704b2da3ce42dc37657b60b45f9e7>

#### Start
- Start CS:GO (optional set it up in window mode)
- Open the CS:GO console and load a map with `map de_dust` for example
- Execute the following command to console after u moved the hack_srv.cfg to ur config folder (/Users/*username*/Library/Application Support/Steam/userdata/*xxx*/730/local/cfg/): `exec hack_srv`
- Tab to Desktop and open Bit Slicer
- Attach the CS:GO (csgo_osx64) to Bit Slicer

#### Find the memory address
- In the CS:GO developer console you execute `setang 45 45 0`
- Tab to Bit Slicer and search for float value `45.000000`
- Tab back to CS:GO and execute in console: `setang -45 45 0`
- Tab to Bit Slicer and search for `-45.000000`

Repeat these Steps until the results are not decreasing.
We know the SetViewAngle function is in engine.dylib. So here's a small Hint to find your Target memory address fast
> Hint: Open new Bit Slicer window (CMD + N), add two new Values to Bit Slicer. In the address column add
> `base("/engine.dylib")` and on the second added value add as address `base("/client.dylib")`. Our SetViewAngle address must be between those two addresses.

#### Finding the right one
This is very easy
- freeze every value (right click -> Freeze value) one by one and Tab into CS:GO
- move ur mouse
- If you can't move ur mouse up or down (it snaps back) you got the right address

#### Finding the pointer to that address
Don't take the provided address as it's a dynamic address.
- Pick the found address of Bit Slicer (let's say 0x114FF4E20)
- Remove the `x` from that address (0114FF4E20)
- Split it in parts with a space every two signs (Byte) (01 14 FF 4E 20)
- Reverse the Bytes (20 4E FF 14 01)
- Add Wildcards to the reversed byte array (?? ?? F? 14 01)
- Search for this byte array in Bit Slicer as byte array
- There might be about 4000 and more results.
- We now look for an entry like `/engine.dylib __DATA (static)` (__DATA is important!!!) (remember my hint? then u might find it faster)

Double click the address and pick the value after `base("/engine.dylib") + `. This is ur pointer to CClientState.

#### Getting the Offset to SetViewAngle
- Transform your Engine Pointer to pointer value (dropdown in the 4th column)
- The value should now be something like `0x114FEC000`
- Open Google in a browser and type the following `0x114FF4E20 - 0x114FEC000` (means ur SetViewAngle Address minus The Address obtained by CClientState pointer)
- Hit enter and google will show u ur Offset (currently it is 0x8E20)

You have now the most important thing to get an aimbot working.

> Hint: I've already provided the memory pattern for CClientState