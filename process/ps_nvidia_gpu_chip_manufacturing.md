# Process: ps_nvidia_gpu_chip_manufacturing



## Characteristics



## Parameters

  * cuda_core
  * architecture


## Global Models (used by several process)



## Technosphere Flow



### Production



### Consumption

Process:
* [ps_nvidia_gpu_die_manufacturing](ps_nvidia_gpu_die_manufacturing) - Parameters: architecture, cuda_core - Quantity: None - Database: Not specified
* [ps_bga_package_manufacturing](ps_bga_package_manufacturing) 
    * Local model:
      * leads = f(cuda_core, architecture)
    * Parameters: leads 
    * Quantity: None 
    * Database: Not specified


Chimaera (to be classified - put in process by default):


## Biosphere Flow



## Information

  * Added by: Vincent Corlay
  * From reference: https://appalca.github.io/in_depth/appa_build_in_depth.html