# Process: ps_nvidia_gpu_die_manufacturing



## Characteristics



## Parameters

  * area 
  * defect_density
  * fab_location
  * technology_node


## Model

  * amount: "1/pow((1-exp(-defect_density*area))/(defect_density*area), 2)"
  * masks: "137.24 * pow(technology_node, -0.317)"



## Technosphere Flow



### Production



### Consumption

Process:
* [ps_functional_logic_die_manufacturing](ps_functional_logic_die_manufacturing) - parameters: masks, fab_location - Quantity: None - Database: Not specified

Chimaera (to be classified - put in process by default):


## Biosphere Flow



## Information

  * Added by: Vincent Corlay
  * From reference: https://appalca.github.io/in_depth/appa_build_in_depth.html