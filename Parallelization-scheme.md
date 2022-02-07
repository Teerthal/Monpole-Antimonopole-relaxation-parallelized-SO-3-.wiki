The parallelization scheme relies on distributing a physical N^3 lattice corresponding to 3 dimensional space across multiple processors. Therefore the entire lattice is divided into N_cpu(number of cpu cores/total threads) sub-lattices. 

**The problem:**
On the surface this might come across as a trivial parallelization task, however, the relaxation algorithm requires updating the field values across the entire lattice and computing the associated quantities like the spatial derivatives, laplacians and fluxes. Though there are several algorithms and schemes to numerically compute the field derivatives, a common feature is that it requires taking differences of the associated field at neighboring points. This would be trivial to do so in a sub-lattice localized in a single thread, however since neighboring lattices would have a common/adjacent boundaries. Thus the neighboring sub-lattices cannot be resolved across different threads completely independent of each other.

Asynchronous distribution

The solution relies on assigning compute tasks across individual threads in a rolling fashion. To illustrate this scheme, lets take an example of a N^3 lattice and divide it into 8 sub-lattices corresponding to 8 threads. Once the field values and other relevant quantities have been initialized(iteration i=0) across the individual sub-lattices, the first thread(pid=0) would carry out the first iteration step(i=1) for the relaxation and update all the field values on the 1st sublattice(n=1). Once it is done, we will use MPI's send the relevant boundary data to the all the processes that needs the boundary _**buffer**_ data. After sending this data, it would carry out the next iteration(i=2). The process that received the data would carry out the first iteration(i=1) and again, send the data to the relevant threads. Here, we have glossed over the fact that, since we are dealing with a 3-dimensional spatial lattice, the first pid=0 process would need to send its updated values to 3 sub-lattices corresponding to the 3 spatial directions. This is easily accounted for in our algorithm by having a mpi send and receiving command with a message that contains the iteration. This ensures that all the threads that are dealing with the certain step in the iteration only receive the relevant data and send the updated relevant data to the threads that need it. 

Therefore, this scheme is asynchronous since after all the threads are working, only certain pairs of them will be executing tasks for a certain iteration step. To carry this out, there are several ingredients that are needed. 
* A subroutine to send and receive buffer data to and from relevant adjacent sub-lattices.
* Algorithm to convert loop/lattice indices between local sub-lattices and the global lattice.
* Subroutines for printing relevant data: Due to the asynchronous nature of the algorithm, this would require placing barriers in the code or loops where all threads need to finish the computation up to a certain iteration step. For instance, the total energy and the various components would need to be computed via a discrete sum over the lattice.




_Buffer:_
Since a certain amount of data needs to be shared across different processes, to reduce overhead, ever sublattice will have a buffer or lattice points that will be sent to the other processes that need them. For instance, we are using a sixth order differentiation scheme and thus, we would need 12 neighboring points for computing the derivative at any given point.
Therefore, the processes would necessarily need to send over a minimum of 6 lattice points across each spatial dimension(3 in this case).

 