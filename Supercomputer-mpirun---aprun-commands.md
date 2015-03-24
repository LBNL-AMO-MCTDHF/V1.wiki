
Lawrencium 

Option 1)

WITHOUT setting OMP_NUM_THREADS

(openmp runs a little bit faster)

mpirun  -n 25 -npernode 2 --bind-to-core --bysocket --cpus-per-proc 9 --report-bindings chmctdhf_sinc.openmp Inp=myinp.inp Debug=42

mpirun  -n 25 -npernode 2 --bind-to-core --bysocket --cpus-per-proc 9 --report-bindings chmctdhf_sinc Inp=myinp.inp Debug=42

better than

mpirun  -n 225 -npernode 18 --bind-to-core --bysocket --cpus-per-proc 1 --report-bindings chmctdhf_sinc Inp=myinp.inp Debug=42

due to MPI time





