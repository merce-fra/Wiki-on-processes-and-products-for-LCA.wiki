# Process: ps_nvidia_gpu_chip_manufacturing



## Characteristics



## Parameters

  * cuda_core
  * architecture


## Model


  * parameter: architecture = Pascal
      parameters_matching:
              defect_density: 0.05
              technology_node: 16 #is actually 14 for 2 chips, and 16 for 4 chips.
              fab_location:
                TW: 1
              area: 0.13184623155305694*cuda_core + 21.707425626610416

  * parameter: architecture = Maxwell
      parameters_matching:
        defect_density: 0.02
        technology_node: 28
        fab_location:
          TW: 1
        area: 0.1889809692866578*cuda_core + 19.47688243064738


## Technosphere Flow



### Production



### Consumption

Process:
* [ps_nvidia_gpu_die_manufacturing](ps_nvidia_gpu_die_manufacturing) - Parameter: area, defect_density, fab_location, technology_node - Quantity: None - Database: Not specified
* [ps_bga_package_manufacturing](ps_bga_package_manufacturing) - Parameter: leads - Quantity: None - Database: Not specified

Chimaera (to be classified - put in process by default):


## Biosphere Flow



## Information

  * Added by: Vincent Corlay
  * From reference: https://appalca.github.io/in_depth/appa_build_in_depth.html