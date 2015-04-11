
RUNNING THE CODE ON SUPERCOMPUTERS: BE SURE TO USE THE ARGUMENTS TO MPIRUN OR APRUN THAT PERTAIN TO PROCESS/THREAD AFFINITY ! ! ! !

Lawrencium 

Option 1)

Is setting OMP_NUM_THREADS necessary?  I do it, but doesn't seem to affect things, with the arguments to mpirun supplied; perhaps redundant.

export OMP_NUM_THREADS=9
mpirun  -n 25 -npernode 2 --bind-to-core --bysocket --cpus-per-proc 9 --report-bindings chmctdhf_sinc Inp=myinp.inp Debug=42

better than

export OMP_NUM_THREADS=1
mpirun  -n 225 -npernode 18 --bind-to-core --bysocket --cpus-per-proc 1 --report-bindings chmctdhf_sinc Inp=myinp.inp Debug=42

due to MPI time



  ********   NERSC   *********

ON NERSC, CODES NOW ARE BACK TO ALL OPENMP (HOPPER, CARVER, EDISON)

I probably don't know how to do either OpenMP or vectorization the best way.  I have not investigated hyperthreading.  However I verified on Hopper and Edison that -openmp definitely helps a lot versus -parallel.  Perhaps this is not surprising, since I don't have any vectorization directives in the code to help the compiler.

see e.g.

https://www.nersc.gov/users/computational-systems/edison/running-jobs/using-openmp-with-mpi/

https://www.nersc.gov/users/computational-systems/hopper/running-jobs/using-openmp-with-mpi/

WHAT DJH IS DOING, for example: setting OMP_NUM_THREADS just in case it matters, haven't checked

HOPPER

export OMP_NUM_THREADS=5

aprun  -n 27 -d 5 -S 1 -ss -cc numa_node chmctdhf_sinc.openmp Inp=Input.Inp.States

EDISON

[edison07 07:18:30 Methane.states.0.098738535.297pts]more RUNME.BAT.EDISON

export OMP_NUM_THREADS=9

aprun  -n 99 -d 9 -S 1 -ss -cc numa_node chmctdhf_sinc Inp=Input.Inp.States |tee Outs/Out.states





