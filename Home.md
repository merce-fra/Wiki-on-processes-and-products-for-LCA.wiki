# Overview of the wiki

A **product** can have multiple processes (e.g., due to regional or technical differences).
A **process** defines the input and output products (technosphere flows) as well as consumed and emitted biosphere flows. For an electronic device, if no detailed data is available, the process can simply be **the list of its main components** (bill of materials - BOM).

A page is either about a **product** (PD) or a **process** (PS).
* Example of products: [pd_smd_thin_resistor](pd_smd_thin_resistor), [pd_dell_3620_computer](pd_dell_3620_computer), [pd_livebox_6](pd_livebox_6), [pd_26_ghz_transmit-array_antenna](pd_26_ghz_transmit-array_antenna), [pd_raspberry_pi4_revb](pd_raspberry_pi4_revb), [pd_water_bottle](pd_water_bottle), [pd_gpu](pd_gpu), [pd_fairphone4](pd_fairphone4)
* Example of processes: [ps_smd_thin_resistor_production](ps_smd_thin_resistor_production), [ps_dell_3620_computer_loubet](ps_dell_3620_computer_loubet), [ps_livebox_6_production](ps_livebox_6_production), [ps_water_bottle_production](ps_water_bottle_production)

The list of all products and processes can be found at the following pages :
* Products: [pd_db](pd_db)
* Processes: [ps_db](ps_db)

Example of dependency tree:
* See below for the product [pd_dell_3620_computer](pd_dell_3620_computer) generated with the script `build_lca_tree.py` (click [here](out_tree/graph_pd_dell_3620_computer.svg) to see the source image).
* Click [here](root_node_path/rn_pd_smd_thin_resistor_ps_smd_thin_resistor.svg) for the tree of the product [pd_smd_thin_resistor](pd_smd_thin_resistor) generated automatically when importing the data with `import_data_wiki.py`.

![Dependency tree for the product pd_dell_3620_computer](out_tree/graph_pd_dell_3620_computer.svg)