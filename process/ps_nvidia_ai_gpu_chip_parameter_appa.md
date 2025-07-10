# Process: ps_nvidia_ai_gpu_chip_parameter_appa



## Characteristics



## Parameters

  * cuda_core
  * architecture
  * energy_per_inference
  * inference_per_day
  * lifespan
  * usage_location


## Global Models (used by several process)



## Technosphere Flow



### Production

* [pd_gpu](pd_gpu) - Quantity: None unit


### Consumption


Process:
* [ps_ai_use_phase](ps_ai_use_phase) 
    * Local model: 
      * inference = f(inference_per_day,lifespan)
    * Parameters: energy_per_inference, inference, usage_location 
    * Quantity: None 
    * Database: Not specified
* [ps_nvidia_gpu_chip_manufacturing](ps_nvidia_gpu_chip_manufacturing) - parameters: architecture, cuda_core - Quantity: None - Database: Not specified
  

Chimaera (to be classified - put in process by default):


## Biosphere Flow



## Information

  * Added by: Vincent Corlay
  * From reference: https://appalca.github.io/in_depth/appa_build_in_depth.html