

### Platform specific nodes

Some nodes, such as Pi GPIO nodes, are platform specific and can only function when deployed to the correct hardware.

Currently the handling of these can vary. For the core Pi GPIO nodes we refuse to load them into the editor when not
running on a Pi. While this helps de-clutter the palette when running on other platforms like Bluemix - it does mean
developers cannot develop a flow for a Pi that requires GPIO unless they are running on a Pi.

As we now have projects and that sharing and team working on flows is a real possibility it would make sense for nodes 
to be present but "not available" - so that flows that do contain these nodes will be loadable, and editable.

This then opens up several possible extra possibilities.

 1. Should nodes tell the runtime they are "unavailable" - such that the editor displays them differently in some manner.

 2. At minimum they should mark their status as `Not Available`.
   - At this level the user can now place, configure and deploy, but **not** test the flow fully.

 3. Output nodes could show `N/A - (status)`.
   - This would allow users to see what the state at the node would be (without an extra debug node). This is
   probably sensible for simple gpio type nodes, but maybe not for more complex nodes where the payload could be 
   significant in size.

 4. Input nodes could "inject state".
   - And show `N/A - (state)`
      - Could show initialised state.
   - Simple nodes (eg GPIO Digital pins) - could use the button (like inject node) - to inject a payload - but
      - This would need to be stateful - ie toggle 0 and 1 - rather than be a push button.
   - Complex Nodes (anything more than two states) 
      - Would not handle more complex inputs  

 5. Nodes could provide a full simulation.
   - Nodes could potentially provide a full simulation of their capabilities. You then get into the necessity of being
   able to switch from one mode to the other (for users who do have the hardware may still wish to simulate before going
   live), and how to best surface that simulation ? embedded web page with widgets ? stand-alone web page ? use the 
   "info/debug" panel on the right ?


### Proposal

Initial proposal is that nodes should do 2) - IE. be shown - but marked as unavailable, and possibly 3.

Also 1) should be investigated - though at first glance it's not obvious what the editor could do that would be common across
all nodes apart from simple UI changes. (IE - could it automatically unhook event handlers and other events such that 
the node could be left as-is but just flagged unavailable)
 
#### Tasks

 - [x] Add `Not Available` to common messages
 - [x] Add `N/A : __value__` to common messages
 - [x] Get list of current platform specific nodes
   - [ ] 36-rpi-gpio
   - [ ] LEDborg
   - [ ] PiFace
   - [ ] PiLcd
   - [ ] PiLiter
   - [ ] PiSrf
   - [ ] Pibrella
   - [ ] mpc3008
   - [ ] neopixel
   - [ ] sensehat
   - [ ] unicorn

