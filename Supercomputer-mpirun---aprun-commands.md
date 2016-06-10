
Advice - set OMP_NUM_THREADS and use process/thread affinity options if available.

Users, please go ahead and edit this wiki and add to these examples:

#lawrencium 3 nodes

export OMP_NUM_THREADS=5

mpirun -n 12 -npernode 4 --bind-to-core --bysocket --cpus-per-proc 5 --report-bindings chmctdhf_atom Inp=Input.Inp.Pulse |tee Outs/Out.pulse

# cori 4 nodes or edison 5 nodes

export OMP_NUM_THREADS=16

srun -n 15 -c 16 chmctdhf_atom Inp=Input.Inp.Pulse |tee Outs/Out.pulse

