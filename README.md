# npRmpi

Forked from [npRmpi](https://github.com/cran/npRmpi), which is written and maintained by Jeffrey S. Racine (<racinej@mcmaster.ca>) and co-authored by Tristen Hayfield (<tristen.hayfield@gmail.com>).

This fork adds support for R versions 4.0 and above, both on Linux and Windows.

## Install from Source

### Linux

```bash
# Install R and R development package
sudo apt-get install r-base r-base-dev
# Install OpenMPI with dev headers
sudo apt-get install openmpi-bin libopenmpi-dev
# Install npRmpi from source with OpenMPI configuration
sudo R CMD INSTALL --configure-args='--with-Rmpi-type=OPENMPI --with-Rmpi-include=/usr/lib/x86_64-linux-gnu/openmpi/include --with-Rmpi-libpath=/usr/lib/x86_64-linux-gnu/openmpi/lib' .
# run on single node with 4 processes
/usr/bin/mpiexec -n 4 R --no-save -q < xxx.R > xxx.out
# run on multiple nodes
/usr/bin/mpiexec --hostfile hosts_file -n numofprocess R --no-save -q < xxx.R > xxx.out
# hosts file format:
# node1 slots=4
# node2 slots=8
```

### Windows

Install [Microsoft MPI (MS-MPI)](https://learn.microsoft.com/en-us/message-passing-interface/microsoft-mpi) (both executable and SDK), R and Rtools. Then run the following command in PWSH shell:

```pwsh
$env:Path="C:\rtools45\x86_64-w64-mingw32.static.posix\bin;" + $env:Path
R.exe CMD INSTALL .
```

To run npRmpi code, use the following command in Command Prompt or PWSH shell:

```bat
mpiexec -n numofprocess R --no-save -q -f xxx.R > xxx.out
```
