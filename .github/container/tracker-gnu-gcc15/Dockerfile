#***********************************************************************
#*                   GNU Lesser General Public License
#*
#* This file is part of the GFDL Flexible Modeling System (FMS).
#*
#* FMS is free software: you can redistribute it and/or modify it under
#* the terms of the GNU Lesser General Public License as published by
#* the Free Software Foundation, either version 3 of the License, or (at
#* your option) any later version.
#*
#* FMS is distributed in the hope that it will be useful, but WITHOUT
#* ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or
#* FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License
#* for more details.
#*
#* You should have received a copy of the GNU Lesser General Public
#* License along with FMS.  If not, see <http://www.gnu.org/licenses/>.
#***********************************************************************
# Build stage with Spack pre-installed and ready to be used
FROM spack/rockylinux9:1.2.2 AS builder

# Install OS packages needed to build the software
RUN dnf update -y && dnf install -y epel-release && dnf update -y \
 && dnf install -y gcc-toolset-15-gcc gcc-toolset-15-gcc-c++ gcc-toolset-15-gcc-gfortran \
 && rm -rf /var/cache/dnf && dnf clean all

# What we want to install and how we want to install it
# is specified in a manifest file (spack.yaml)
RUN mkdir -p /opt/spack-environment && \
set -o noclobber \
&&  (echo spack: \
&&   echo '  specs:' \
&&   echo '  - mpich' \
&&   echo '  - bacio' \
&&   echo '  - cmake' \
&&   echo '  - g2' \
&&   echo '  - g2tmpl' \
&&   echo '  - hdf5 ^mpich' \
&&   echo '  - jasper' \
&&   echo '  - libpng' \
&&   echo '  - netcdf-c ^hdf5' \
&&   echo '  - netcdf-fortran ^hdf5' \
&&   echo '  - w3emc' \
&&   echo '  - zlib' \
&&   echo '  - libyaml' \
&&   echo '  - grib-util' \
&&   echo '  - wgrib2' \
&&   echo '  - nco' \
&&   echo '  - cdo' \
&&   echo '  concretizer:' \
&&   echo '    unify: true' \
&&   echo '  packages:' \
&&   echo '    all:' \
&&   echo '      # Build for a generic CPU instead of the exact CPU of the build machine,' \
&&   echo '      # so the image runs on any recent machine of that architecture.' \
&&   echo '      # Spack uses the first entry the build machine supports:' \
&&   echo '      # x86_64_v3 (AVX2-era x86) on amd64, plain aarch64 on arm64.' \
&&   echo '      target: [x86_64_v3, aarch64]' \
&&   echo '    # Require GCC 15 for every C, C++ and Fortran package' \
&&   echo '    c:' \
&&   echo '      require: [gcc@15]' \
&&   echo '    cxx:' \
&&   echo '      require: [gcc@15]' \
&&   echo '    fortran:' \
&&   echo '      require: [gcc@15]' \
&&   echo '    # GCC 15 comes from Rocky'"'"'s gcc-toolset-15 packages (installed below in' \
&&   echo '    # os_packages), so Spack uses it as-is and never compiles GCC itself.' \
&&   echo '    gcc:' \
&&   echo '      buildable: false' \
&&   echo '      externals:' \
&&   echo '      - spec: gcc@15.2.1 languages='"'"'c,c++,fortran'"'"'' \
&&   echo '        prefix: /opt/rh/gcc-toolset-15/root/usr' \
&&   echo '        extra_attributes:' \
&&   echo '          compilers:' \
&&   echo '            c: /opt/rh/gcc-toolset-15/root/usr/bin/gcc' \
&&   echo '            cxx: /opt/rh/gcc-toolset-15/root/usr/bin/g++' \
&&   echo '            fortran: /opt/rh/gcc-toolset-15/root/usr/bin/gfortran' \
&&   echo '    # GCC 15 compiles C as C23 by default, which breaks some older C code' \
&&   echo '    # (custom bool/true/false, old-style "()" function declarations). If a' \
&&   echo '    # package fails to build for that reason, pin just that package to the' \
&&   echo '    # older C standard, for example:' \
&&   echo '    # wgrib2:' \
&&   echo '    #   require: ["cflags='"'"'-std=gnu17'"'"'"]' \
&&   echo '    # c-blosc defines its own `bool` type, which C23 (GCC 15'"'"'s default) forbids.' \
&&   echo '    c-blosc:' \
&&   echo '      require: [cflags='"'"'-std=gnu17'"'"']' \
&&   echo '    # nco'"'"'s ncks uses feclearexcept from the math library (libm) but its build' \
&&   echo '    # doesn'"'"'t link libm, so the link fails with "DSO missing from command line".' \
&&   echo '    # Adding -lm to nco'"'"'s link step fixes it.' \
&&   echo '    nco:' \
&&   echo '      require: [ldlibs='"'"'-lm'"'"']' \
&&   echo ' # template file for any extra steps' \
&&   echo '  config:' \
&&   echo '    template_dirs:' \
&&   echo '    - ./' \
&&   echo '    install_tree:' \
&&   echo '      root: /opt/software' \
&&   echo '  view: /opt/views/view') > /opt/spack-environment/spack.yaml

# Install the software, remove unnecessary deps
RUN cd /opt/spack-environment && spack env activate . && spack concretize && spack env depfile -o Makefile && make -j $(nproc) && spack gc -y

# Modifications to the environment that are necessary to run
RUN cd /opt/spack-environment && \
    spack env activate --sh -d . > activate.sh



# Bare OS image to run the installed executables
FROM docker.io/rockylinux:9

COPY --from=builder /opt/spack-environment /opt/spack-environment
COPY --from=builder /opt/software /opt/software
COPY --from=builder /opt/views /opt/views

RUN { \
      echo '#!/bin/sh' \
      && echo '.' /opt/spack-environment/activate.sh \
      && echo 'exec "$@"'; \
    } > /entrypoint.sh \
&& chmod a+x /entrypoint.sh \
&& ln -s /opt/views/view /opt/view


RUN dnf update -y && dnf install -y epel-release && dnf update -y \
 && dnf install -y gcc-toolset-15-gcc gcc-toolset-15-gcc-c++ gcc-toolset-15-gcc-gfortran m4 libtool pkg-config zip diffutils git git-lfs libgomp cmake \
 && rm -rf /var/cache/dnf && dnf clean all

# Fail the image build if the GCC 15 compilers aren't where Spack and CI expect them
RUN /opt/rh/gcc-toolset-15/root/usr/bin/gcc --version \
 && /opt/rh/gcc-toolset-15/root/usr/bin/gfortran --version
# Spack's activate.sh (run by the entrypoint for `docker run`) sets PATH to a fixed
# value from the build stage, which drops gcc-toolset-15. Put it back in front.
RUN echo 'export PATH=/opt/rh/gcc-toolset-15/root/usr/bin:$PATH;' >> /opt/spack-environment/activate.sh
# git and git-lfs must both be present so actions/checkout does a real clone
# and can pull LFS test data (lfs: true). Fail the image build if either is missing.
RUN git --version && git lfs version
# Any env vars needed, most of these are also set by the entrypoint but it is not run for github actions
# mpifort/mpicc wrap the gcc-toolset-15 compilers
ENV MPICH_FC=/opt/rh/gcc-toolset-15/root/usr/bin/gfortran
ENV MPICH_CC=/opt/rh/gcc-toolset-15/root/usr/bin/gcc
ENV FC=/opt/views/view/bin/mpifort
ENV CC=/opt/views/view/bin/mpicc
ENV FCFLAGS="-I/opt/views/view/include"
ENV CFLAGS="-I/opt/views/view/include"
ENV LDFLAGS="-L/opt/views/view/lib"
ENV LD_LIBRARY_PATH="/opt/views/view/lib64:/opt/views/view/lib:/opt/rh/gcc-toolset-15/root/usr/lib64"
ENV PATH="/opt/rh/gcc-toolset-15/root/usr/bin:/root/.local/bin:/root/bin:/opt/views/view/bin:/opt/spack/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
LABEL "maintainer"="Caitlyn Mcallister <Caitlyn.Mcallister@noaa.gov>"
LABEL "copyright"="2025 GFDL"
LABEL "license"="LGPL v3+"
LABEL "gov.noaa.gfdl.version"="1.0.0"
LABEL "vendor"="Geophysical Fluid Dynamics Laboratory"
LABEL "gov.noaa.gfdl.release-date"="2025-02-06"
ENTRYPOINT [ "/entrypoint.sh" ]
CMD [ "/bin/bash" ]

