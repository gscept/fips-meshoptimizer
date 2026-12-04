# fips-meshoptimizer

fips wrapper for [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT), pinned to tag v1.3 via the `meshoptimizer` submodule.

Builds the library statically as `meshoptimizer`. Include it with `#include "meshoptimizer.h"` and link with `fips_deps(meshoptimizer)`.

Nebula uses it only in the toolkit (mesh optimization and LOD generation during import).

## License

meshoptimizer is published under the MIT license, see [meshoptimizer/LICENSE.md](meshoptimizer/LICENSE.md).
