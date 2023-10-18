# Summary

This wiki page here illustrates the SCHISM model and it's BMI dependencies for compilation, step by step instructions for compiling the BMI shared libraries and building the BMI driver unit test for a given SCHISM model setup to test out BMI functionality and model workflow within a theoretical NextGen formulation. Users are advised that this documentation is preliminary and coastal model evaluation as a NextGen formulation within the model engine is underway and initial BMI development stages have been confined to utilizing a SCHISM model setup on only a single thread (serial implementation). Future initiatives will expand BMI capabilities to deal with an MPI communicator long-term to run the SCHISM model on larger meshes. 

# Dependencies to build SCHISM model and BMI 

1.  cmake/3.20.1
2.  intel/2022.3.0
3.  impi/2022.3.0
4.  netcdf-hdf5parallel/4.7.4

* export FC=mpiifort 
* export CXX=mpiicpc
* export CC=mpiicc

# Build the SCHISM model initial modules and libraries to link to BMI based on supercomputer dependencies (example is for RDHPCS Hera cluster)

1. cd schism_NWM_BMI/cmake 

2. Insert/replace the following three lines in the file: "SCHISM.local.build"
  set (OLDIO ON CACHE BOOLEAN "Old nc output (each rank dumps its own data)")
  set (USE_ATMOS ON CACHE BOOLEAN "Coupling with atmospheric model via ESMF")
  set (USE_NWM_BMI ON CACHE BOOLEAN "Use NWM BMI for source and some b.c.")

3. Insert the following lines within CMakeLists.txt in ../src directory to enable BMI compliancy for SCHISM
  ########### SCHISM BMI ADDITIONAL FLAGS TO ENABLE PARMETIS/METIS SHARED LIBRARIES ##########
  set (CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fPIC")
  set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
  set (CMAKE_Fortran_FLAGS "${CMAKE_Fortran_FLAGS} -fPIC")

4. Modify the following lines within CMakeLists.txt in ../src directory to enable BMI compliancy for SCHISM
  define_opt(OLDIO "Old nc output option" ON)
  define_opt(USE_ATMOS "Atmospheric model output option" ON)
  define_opt(USE_NWM_BMI "Use NWM BMI for source and some b.c." ON)

5. To build SCHISM system using cmake version 3.12 or higher:
  mkdir ../build
  cd ../build; rm -rf *
  cmake -C ../cmake/SCHISM.local.build
  make VERBOSE=1 pschism

6. Copy over include and lib SCHISM libraries/modules directory to the SCHISM BMI directory where we will link these shared libraries respectively
  scp -r lib ../SCHISM_BMI/SCHISM_LIB_NWM_BMI
  scp -r include ../SCHISM_BMI/SCHISM_LIB_NWM_BMI

# Compile SCHISM BMI shared libraries and BMI driver that will allow the user to test the SCHISM BMI functionality for a given simulation

1. cd ../SCHISM_BMI/

2. tar -xvf ParMetis-4.0.3.tar.gz ; iso_c_fortran_bmi.tar.gz ; metis-5.1.0.tar.gz

3. mkdir build ; cd build

4. cmake ../  ***note that small tweaks to CMakeLists.txt file may be warranted to configure to you environmental libraries and modules

5. cmake --build . --target testbmifortranmodel

6. cmake --build . --target schism_driver

7. Once these steps are completed, you should see that a "schism_driver" executable has been created. This is linked to the SCHISM BMI shared libraries and should allow you to evaluate a SCHISM model using BMI functionality. 

8. Copy over the "schism_driver" within the "build" directory you've created to your SCHISM model setup. Then, copy over the file within "./SCHISM_BMI/namelist.input" to your SCHISM model setup. The namelist.input is basically the BMI configuration file required to specify SCHISM model dependencies need to execute its BMI shared libaries and a linked BMI driver. 

9. Within your SCHISM model setup directory, you execute the SCHISM BMI model with the following command line that essentially links the intel MPI capabilities to the BMI driver executable: "mpirun -np 1 schism_driver namelist.input"