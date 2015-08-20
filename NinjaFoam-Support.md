## Platform support

### Using OpenFOAM built from source

#### Ubuntu 12.04

2.2.0 :white_check_mark:

2.3.0 :white_check_mark:


#### Ubuntu 14.04

2.2.0 :warning:

There is some issue with `simpleFoam` when `refineWallLayer` is used. The solver starts normally, but then diverges for some unapparent reason. Simulations run normally if `refineWallLayer` is not used.

2.3.1 :white_circle:

2.4.0 :red_circle: 

Edit `~/OpenFOAM-2.4.0/etc/bashrc` to use the packaged MPI (not the system one):

    #export WM_MPLIB=SYSTEMMPI
    export WM_MPLIB=OPENMPI

There was a change in `refineWallLayer.C`. See [here](http://fossies.org/diffs/OpenFOAM/2.3.1_vs_2.4.0/applications/utilities/mesh/advanced/refineWallLayer/refineWallLayer.C-diff.html) for changes and new usage.

If building Paraview, you might need to first turn off CUDA support:

    cd $WM_THIRD_PARTY_DIR
    sed -i -e 's=CUDA_FOUND=OFF=g' ParaView-4.1.0/Plugins/SciberQuestToolKit/SciberQuest/CMakeLists.txt

***

### Using OpenCFD debian packages

#### Ubuntu 12.04.5

2.1.1 :white_circle:

2.2.0 :white_circle:

2.2.1 :white_circle:

2.2.2 :white_check_mark:

2.3.0 :white_check_mark:

#### Ubuntu 14.04.2

2.3.1 :red_circle:

It is unclear when exactly the foam-apt-fix branch is needed.  I cannot recreate the issue any more.  I will investigate further.