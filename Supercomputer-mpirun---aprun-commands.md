
Advice - set OMP_NUM_THREADS and use process/thread affinity options if available.

Examples:

#lawrencium 3 nodes

EXPORT OMP_NUM_THREADS=10

mpirun -n 6 -npernode 2 --bind-to-core --bysocket --cpus-per-proc 10 --report-bindings chmctdhf_atom Inp=Input.Inp.Pulse.z |tee Outs/Out.pulse.z

# cori 4 nodes

EXPORT OMP_NUM_THREADS=16

srun -n 15 -c 16 chmctdhf_atom Inp=Input.Inp.Pulse.z |tee Outs/Out.pulse.z

