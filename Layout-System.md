The goal of the Cockpit Layout system is to support layout of 2.5D UI elements in a way that can adapt to different spatial topologies. The standard example would be a 2D box layout. However in VR environments we may instead wish to organize UI elements on a cylinder or sphere around the user, or at fixed spatial locations.

At the top level, multiple instances of **ILayoutEngine** can be registered with a **Cockpit**. The basic strategy is that you construct a LayoutEngine, and then add **SceneUIElement**s to it, with constraints, and they will be managed automatically.

There are currently three top-level layout engines: 