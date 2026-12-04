#
# project: fips-meshoptimizer
#
# Builds meshoptimizer (https://github.com/zeux/meshoptimizer) as a static
# fips library. The upstream CMake project is not used, the sources are listed
# directly so the lib picks up the fips toolchain settings.
#

if (NOT FIPS_IMPORT)
    cmake_minimum_required(VERSION 3.16)
    project(fips-meshoptimizer)
    get_filename_component(FIPS_ROOT_DIR "../fips" ABSOLUTE)
    include("${FIPS_ROOT_DIR}/cmake/fips.cmake")
    fips_setup()
endif()

fips_begin_lib(meshoptimizer)
    fips_files_ex(meshoptimizer/src/ *.cpp *.h NO_RECURSE GROUP meshoptimizer)
fips_end_lib()
