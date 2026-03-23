# Graph-Processing-MPI-OpenMP

This project implements a highly scalable, distributed Label Propagation algorithm for massive graphs using a hybrid MPI and OpenMP approach. It is designed to run on High-Performance Computing (HPC) clusters, utilizing the SLURM workload manager.

## Architecture & Data Preprocessing
To handle large datasets efficiently, the pipeline includes a Python-based preprocessing script. 
* The first time a specific `.mat` graph is processed, the script creates an isolated environment in the `$SCRATCH` folder, extracting and converting the matrix into binary formats and a `.txt` metadata file.
* Subsequent runs bypass this step, loading the binary files directly into memory, significantly reducing I/O overhead.

## Running the Application

The project was tested and optimized on the AUTH "Aristotle" supercomputer (Rome partition). 

1. Navigate to your scratch directory and download a dataset (e.g., from SuiteSparse):
   ```bash
   cd $SCRATCH
   wget [https://suitesparse-collection-website.herokuapp.com/mat/SNAP/com-Friendster.mat](https://suitesparse-collection-website.herokuapp.com/mat/SNAP/com-Friendster.mat)

2. Return to the cloned repository folder and submit the job using SLURM
   ```bash
   cd $HOME/cloned_repository_folder
   sbatch submission-script.sh com-Friendster.mat

   Note: Memory allocation can be adjusted inside submission-script.sh (e.g., 100GB for com_Friendster, 60GB for Kmer_V1r).

# Performance
Important Note on the Accompanying Report Benchmarks: In the initial academic report, the algorithm was benchmarked with a strict communication interval (communicate_after_iterations = 10 and checkin_after_iterations = 20). This was designed as a "catch-all" configuration to support highly localized Road Network graphs, where frequent communication creates severe network bottlenecks.

However, post-deployment profiling revealed that this parameter significantly throttles performance for other graph topologies. For optimal execution, parameters should be adjusted based on the graph type:
* Social Networks (e.g., Friendster): High connectivity and small diameter mean information reaches partition boundaries extremely fast. Waiting too much iterations causes severe stalling.
Optimal Setting: communicate_after_iterations = 2, checkin_after_iterations = 10
* Linear/Large Diameter Graphs (e.g., Kmer_V1r): Information travels slowly along a chain. Infrequent communication acts as a hard wall, blocking the propagation across partition borders.
Optimal Setting: communicate_after_iterations = 2, checkin_after_iterations = 10
* Road Networks (Sparse/Localized): Information propagation is highly localized.
Optimal Setting: communicate_after_iterations = 10, checkin_after_iterations = 20 (Minimizes expensive network communication while local nodes converge).
