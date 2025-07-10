# Process: ps_functional_logic_die_manufacturing



## Characteristics



## Parameters

  * area 
  * defect_density
  * fab_location
  * technology_node


## Global Models (used by several process)

  


## Technosphere Flow



### Production



### Consumption

Process:
* [ps_logic_die_manufacturing](ps_logic_die_manufacturing)  
    * Local model:
      * masks: 137.24 * pow(technology_node, -0.317)
    * parameters: area, fab_location, masks 
    * Quantity: 1/pow((1-exp(-defect_density*area))/(defect_density*area), 2) 
    * Database: Not specified

Chimaera (to be classified - put in process by default):


## Biosphere Flow



## Impact Flow






## Information

  * Added by: Vincent Corlay
  * From reference: https://appalca.github.io/in_depth/appa_build_in_depth.html