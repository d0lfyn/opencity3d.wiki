The following guide assumes the 500v1 standard. To follow this guide, you will need:

- a design to print
- a 3d printer

## Scaling designs

Each version of the oc3d standard specifies a scale for modeling relative to real buildings. For instance, a miniature measuring 75mm tall would represent a 37.5m tall building in real life, per the 500 standard.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/37fa2982-14ab-4875-a228-0adc72a8e856" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/37fa2982-14ab-4875-a228-0adc72a8e856)

With this information in hand, an existing design can be scaled to size in any 3d modeling software.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/695f5c14-bf0a-44ed-8ace-e36bb6f3ce79" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/695f5c14-bf0a-44ed-8ace-e36bb6f3ce79)

## Choosing connectors

Each oc3d standard version folder contains printable 3D model files that are already scaled for your convenience. To begin, choose a base that is equal to or larger than the footprint of your scaled design, from the (VERSION)/prints/bases folder.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/e069e38b-4551-4b8f-a1d7-ae073582c623" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/e069e38b-4551-4b8f-a1d7-ae073582c623)

Next, from (VERSION)/prints/adapters, choose the adapter whose size matches the aforesaid base.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/1b6f7f8c-41da-4d3a-8a03-78ce0f1d38e7" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/1b6f7f8c-41da-4d3a-8a03-78ce0f1d38e7)

Finally, from (VERSION)/prints/grids, choose a grid large enough to mount the building and adapter assembly.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/83cda029-0af6-445b-ae4b-a30ecb8e5543" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/83cda029-0af6-445b-ae4b-a30ecb8e5543)

## Merging meshes

Open the base you have chosen in your choice of 3d modeling software, and merge it underneath your design. Ensure the design touches the base.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/8efbf967-2b8f-43f2-8e82-af44f040c554" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/8efbf967-2b8f-43f2-8e82-af44f040c554)

## Configuring prints

Prepare each file for 3d printing in your choice of slicer software. Depending on myriad factors, the same printer can produce different results. Furthermore, what works for one setup might not work for another. As it is not an exact science, experimentation is key. Printer configurations are not part of the standard.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/24770dbd-636c-44bb-8a3f-75002258d040" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/24770dbd-636c-44bb-8a3f-75002258d040)

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/c3ee73cc-01e3-4ba9-a39f-506f36657c8f" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/c3ee73cc-01e3-4ba9-a39f-506f36657c8f)

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/11060e0a-9b6e-44bc-9520-930f17208d83" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/11060e0a-9b6e-44bc-9520-930f17208d83)

To save resources in your experiments, it is recommended to begin by correcting tolerances on adapters, and thence grids. Re-printing a design can be costly, and efforts have been made to obviate that avenue of experimentation. Efforts have also been made to make all connectors printable without supports. (E.g. adapters can be printed upside-down.)

## Printing

The following considerations pertain to printing buildings:

- Extended cantilevers require supports
- Supports leave cosmetic imperfections and dimensional inaccuracies

Printing practices can be shared in the opencity3d GitHub Discussions. (I personally print flat on my build plate with no supports whatsoever. This is facilitated by flexible build plates.)