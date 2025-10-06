{
  "id": "pd_livebox_6",
  "type": "product",
  "title": "Product: pd_livebox_6",
  "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product\\pd_livebox_6.md",
  "children": [
    {
      "rel": "produced_by",
      "source": "pd_livebox_6",
      "target": "ps_livebox_6_production",
      "quantity": null,
      "unit": null,
      "database": null,
      "child": {
        "id": "ps_livebox_6_production",
        "type": "process",
        "title": "Process: ps_livebox_6_production",
        "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process\\ps_livebox_6_production.md",
        "children": [
          {
            "rel": "produces",
            "source": "ps_livebox_6_production",
            "target": "pd_livebox_6",
            "quantity": null,
            "unit": null,
            "database": null,
            "child": {
              "id": "pd_livebox_6",
              "type": "product",
              "title": "Product: pd_livebox_6",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product\\pd_livebox_6.md",
              "children": [],
              "cycle": true
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_livebox_6_production",
            "target": "pd_Livebox_6_Connectivity_components",
            "quantity": 1.0,
            "unit": "unit",
            "database": "Deux Ex Silicium",
            "child": {
              "id": "pd_Livebox_6_Connectivity_components",
              "type": "product",
              "title": "pd_Livebox_6_Connectivity_components",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_livebox_6_production",
            "target": "pd_Livebox_6_User_interface",
            "quantity": 1.0,
            "unit": "unit",
            "database": "Deux Ex Silicium",
            "child": {
              "id": "pd_Livebox_6_User_interface",
              "type": "product",
              "title": "pd_Livebox_6_User_interface",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_livebox_6_production",
            "target": "pd_Livebox_6_Connectivity_components",
            "quantity": 1.0,
            "unit": "unit",
            "database": "Deux Ex Silicium",
            "child": {
              "id": "pd_Livebox_6_Connectivity_components",
              "type": "product",
              "title": "pd_Livebox_6_Connectivity_components",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_livebox_6_production",
            "target": "pd_Livebox_6_Thermal_dissipation_components",
            "quantity": 1.0,
            "unit": "unit",
            "database": "Deux Ex Silicium",
            "child": {
              "id": "pd_Livebox_6_Thermal_dissipation_components",
              "type": "product",
              "title": "pd_Livebox_6_Thermal_dissipation_components",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_livebox_6_production",
            "target": "pd_Livebox_6_Electronics_and_circuits_components",
            "quantity": 1.0,
            "unit": "unit",
            "database": "Deux Ex Silicium",
            "child": {
              "id": "pd_Livebox_6_Electronics_and_circuits_components",
              "type": "product",
              "title": "pd_Livebox_6_Electronics_and_circuits_components",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_livebox_6_production",
            "target": "pd_Livebox_6_Power_and_energy_management",
            "quantity": 1.0,
            "unit": "unit",
            "database": "Deux Ex Silicium",
            "child": {
              "id": "pd_Livebox_6_Power_and_energy_management",
              "type": "product",
              "title": "pd_Livebox_6_Power_and_energy_management",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_livebox_6_production",
            "target": "pd_Livebox_6_optical_components",
            "quantity": 1.0,
            "unit": "unit",
            "database": "Deux Ex Silicium",
            "child": {
              "id": "pd_Livebox_6_optical_components",
              "type": "product",
              "title": "pd_Livebox_6_optical_components",
              "path": null,
              "children": []
            }
          }
        ]
      }
    }
  ]
}