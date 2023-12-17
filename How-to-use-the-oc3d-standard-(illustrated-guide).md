To follow this guide, you will need:

- a design to print
- a 3d printer

## Scaling designs

The OC3D system is scale-agnostic. However, keep in mind that the basic unit of the grid is 10mm by 10mm, so a larger scale would enjoy more granular details but require more grids, whereas a smaller scale would fit more buildings. For instance, a 1:500 scale miniature measuring 75mm tall would represent a 37.5m tall building in real life.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/37fa2982-14ab-4875-a228-0adc72a8e856" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/37fa2982-14ab-4875-a228-0adc72a8e856)

With this information in hand, an existing design can be scaled to size in any 3d modeling software.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/695f5c14-bf0a-44ed-8ace-e36bb6f3ce79" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/695f5c14-bf0a-44ed-8ace-e36bb6f3ce79)

## Choosing connectors

The oc3d ./base folder contains printable 3D model files for standard bases. To begin, choose a base that is equal to or larger than the footprint of your scaled design.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/e069e38b-4551-4b8f-a1d7-ae073582c623" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/e069e38b-4551-4b8f-a1d7-ae073582c623)

## Merging meshes

Open the base you have chosen in your choice of 3d modeling software, and merge it underneath your design. Ensure the design touches the base.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/8efbf967-2b8f-43f2-8e82-af44f040c554" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/8efbf967-2b8f-43f2-8e82-af44f040c554)

## Configuring prints

Prepare the file for 3d printing in your choice of slicer software. Printer configurations are not part of the standard.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/24770dbd-636c-44bb-8a3f-75002258d040" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/24770dbd-636c-44bb-8a3f-75002258d040)

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/c3ee73cc-01e3-4ba9-a39f-506f36657c8f" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/c3ee73cc-01e3-4ba9-a39f-506f36657c8f)

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/1cc3c83f-213e-445e-a0bc-943c3bacdcef" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/1cc3c83f-213e-445e-a0bc-943c3bacdcef)

To save resources in your experiments and to ensure compatibility with other people's work, it is best practice not to change tolerances on bases.

## Printing

The following considerations pertain to printing buildings:

- Extended cantilevers require supports
- Supports leave cosmetic imperfections and dimensional inaccuracies

In light of these considerations, efforts have been made to make all connectors printable without supports/brims.

Printing practices can be shared in the opencity3d GitHub Discussions. (E.g. I personally print flat on my build plate with no supports whatsoever. This is facilitated by flexible build plates.)

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/9cb419be-769b-4281-9e9e-d2a71597e745" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/9cb419be-769b-4281-9e9e-d2a71597e745)

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/d66a45b1-33f9-4aad-9400-cdd304364362" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/d66a45b1-33f9-4aad-9400-cdd304364362)

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/11cca7a1-3931-451a-b465-d3b85a759653" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/11cca7a1-3931-451a-b465-d3b85a759653)

## Assembling

An OC3D adapter can be secured over top of the design/base. The adapter assembly is now ready to be placed on an OC3D grid. Currently, OC3D adapters and grids must be purchased from Pixel Perfect Minis. They are manufactured to a standard tolerance, thereby facilitating exchange and interoperation of designs.

[<img src="https://github.com/d0lfyn/opencity3d/assets/13762069/22dc3150-f695-4780-9e01-fddd789613da" width="256"/>](https://github.com/d0lfyn/opencity3d/assets/13762069/22dc3150-f695-4780-9e01-fddd789613da)