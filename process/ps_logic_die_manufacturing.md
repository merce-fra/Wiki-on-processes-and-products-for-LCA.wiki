# Process: ps_logic_die_manufacturing



## Characteristics



## Parameters

  * area 
  * fab_location
  * masks


## Model

  * amount: 1/pow((1-exp(-defect_density*area))/(defect_density*area), 2)


## Technosphere Flow



### Production



### Consumption

Process:
* [ps_logic_wafer_manufacturing](ps_logic_wafer_manufacturing) - parameters: fab_location, masks - Quantity: None - Database: Not specified

Chimaera (to be classified - put in process by default):


## Biosphere Flow



## Information

  * Added by: Vincent Corlay
  * From reference: https://appalca.github.io/in_depth/appa_build_in_depth.html