# My OpenSCAD models for 3D printing

[![bulbasaur0 on Printables][printables-profile-badge]][printables-profile]
[![License](https://img.shields.io/github/license/smkent/monoscad)](https://github.com/smkent/monoscad/blob/main/LICENSE)
[![CI](https://github.com/smkent/monoscad/actions/workflows/ci.yaml/badge.svg)](https://github.com/smkent/monoscad/actions/workflows/ci.yaml)
[![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovate&logoColor=white)](https://renovatebot.com)
[![GitHub stars](https://img.shields.io/github/stars/smkent/monoscad?style=social)](https://github.com/smkent/monoscad)

A monorepository for my [OpenSCAD][openscad] models and remixes. Print-ready
models are also [published on Printables][printables-profile].

## Prerequisites

- [**mise**][mise] tool manager: `curl https://mise.run | sh` or
  [alternate installation method][mise-installation]

## Setup

Models in this repository depend on various
[third-party libraries][openscad-libraries], which are provided as
[git submodules][git-submodules] using
[smkent/openscad-libraries][smkent-openscad-libraries].

After cloning this repository, run `mise install` to install submodules, tools,
and git hooks:

```sh
mise install
```

## Rendering models via CLI

Each model has preconfigured renders to be created via the
[OpenSCAD CLI][openscad-cli] using [SCons][scons].
Model STL files published to Printables are rendered this way.

To build the configured model renders for a particular model, change to the
desired model directory and run:

```console
scons -u
```

Rendered models will be placed in a `build` subdirectory within the model
directory.

## Model samples

Click an image to view the corresponding model, or browse subdirectories for all
models.

[![Gridfinity Rugged Storage Box, Parametric and Customizable](gridfinity/rugged-box/images/readme/demo-dimensions.gif)](gridfinity/rugged-box/)
[![Rugged Storage Box](rugged-box/images/readme/demo-dimensions.gif)](rugged-box/)
[![Gridfinity Bins with Lids (parametric remix)](gridfinity/lid-bins/images/readme/demo.gif)](gridfinity/lid-bins/)
[![Segmented Modular Hose](modular-hose/images/readme/demo.png)](modular-hose/)
[![Drill bit clips for Bosch Custom Case / Pick and Click](bosch-custom-case/bit-clips/images/readme/demo-bits-insert.gif)](bosch-custom-case/bit-clips/)
[![SG-1 Stargate](stargate/images/readme/render-stargate.png)](stargate/)

## License

### Models

Each model in this repository is licensed individually, especially for remixes
which must maintain compatible licensing with their original model(s).

See `README.md` and/or any `LICENSE` files within a model's subdirectory for
that model's license.

### Third party libraries

Third party libraries have their own licenses.

### Monorepository

All remaining contents of this repository (i.e. not models or third party
libraries) are licensed under the the Creative Commons Attribution 4.0
International
([`CC-BY-4.0`](https://github.com/smkent/monoscad/blob/main/LICENSE)).

## Project template

This project is based on and maintained with [copier-project][copier-project].

[copier-project]: https://smkent.github.io/copier-project
[git-submodules]: https://git-scm.com/book/en/v2/Git-Tools-Submodules
[license-cc-by-4.0]: http://creativecommons.org/licenses/by/4.0/
[mise-installation]: https://mise.jdx.dev/installing-mise.html
[mise]: https://mise.jdx.dev
[openscad-cli]: https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Using_OpenSCAD_in_a_command_line_environment
[openscad-libraries]: https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Libraries
[openscad]: https://openscad.org
[printables-profile-badge]: /_static/printables-profile-badge.svg
[printables-profile]: https://www.printables.com/@bulbasaur0/models
[scons]: https://scons.org/
[smkent-openscad-libraries]: https://github.com/smkent/openscad-libraries
