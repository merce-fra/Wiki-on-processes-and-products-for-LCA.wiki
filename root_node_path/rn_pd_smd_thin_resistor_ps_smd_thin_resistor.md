{
  "id": "pd_smd_thin_resistor",
  "type": "product",
  "title": "Product: pd_smd_thin_resistor",
  "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
  "children": [
    {
      "rel": "produced_by",
      "source": "pd_smd_thin_resistor",
      "target": "ps_smd_thin_resistor_production",
      "quantity": null,
      "unit": null,
      "database": null,
      "child": {
        "id": "ps_smd_thin_resistor_production",
        "type": "process",
        "title": "Process: ps_smd_thin_resistor_production",
        "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_smd_thin_resistor_production.md",
        "children": [
          {
            "rel": "produces",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_smd_thin_resistor",
            "quantity": null,
            "unit": null,
            "database": null,
            "child": {
              "id": "pd_smd_thin_resistor",
              "type": "product",
              "title": "Product: pd_smd_thin_resistor",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
              "children": [],
              "cycle": true
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_substrate",
            "quantity": 0.68,
            "unit": "kilogram",
            "database": "components",
            "child": {
              "id": "pd_substrate",
              "type": "product",
              "title": "Product: pd_substrate",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_substrate.md",
              "children": [
                {
                  "rel": "produced_by",
                  "source": "pd_substrate",
                  "target": "ps_substrate_production",
                  "quantity": null,
                  "unit": null,
                  "database": null,
                  "child": {
                    "id": "ps_substrate_production",
                    "type": "process",
                    "title": "Process: ps_substrate_production",
                    "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_substrate_production.md",
                    "children": [
                      {
                        "rel": "produces",
                        "source": "ps_substrate_production",
                        "target": "pd_substrate",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_substrate",
                          "type": "product",
                          "title": "Product: pd_substrate",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_substrate.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_substrate_production",
                        "target": "pd_barium_titanate",
                        "quantity": 0.3,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_barium_titanate",
                          "type": "product",
                          "title": "Product: pd_barium_titanate",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_barium_titanate.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_barium_titanate",
                              "target": "ps_barium_titanate_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_barium_titanate_production",
                                "type": "process",
                                "title": "Process: ps_barium_titanate_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_barium_titanate_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_barium_titanate_production",
                                    "target": "pd_barium_titanate",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_barium_titanate",
                                      "type": "product",
                                      "title": "Product: pd_barium_titanate",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_barium_titanate.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_barium_titanate_production",
                                    "target": "pd_titanium_dioxide",
                                    "quantity": 0.343,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_titanium_dioxide",
                                      "type": "product",
                                      "title": "pd_titanium_dioxide",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_barium_titanate_production",
                                    "target": "pd_barium_carbonate",
                                    "quantity": 0.846,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_barium_carbonate",
                                      "type": "product",
                                      "title": "pd_barium_carbonate",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_barium_titanate_production",
                                    "target": "pd_potassium_fluoride",
                                    "quantity": 0.1,
                                    "unit": "kilogram",
                                    "database": "components",
                                    "child": {
                                      "id": "pd_potassium_fluoride",
                                      "type": "product",
                                      "title": "Product: pd_potassium_fluoride",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_potassium_fluoride.md",
                                      "children": [
                                        {
                                          "rel": "produced_by",
                                          "source": "pd_potassium_fluoride",
                                          "target": "ps_potassium_fluoride_production",
                                          "quantity": null,
                                          "unit": null,
                                          "database": null,
                                          "child": {
                                            "id": "ps_potassium_fluoride_production",
                                            "type": "process",
                                            "title": "Process: ps_potassium_fluoride_production",
                                            "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_potassium_fluoride_production.md",
                                            "children": [
                                              {
                                                "rel": "produces",
                                                "source": "ps_potassium_fluoride_production",
                                                "target": "pd_potassium_fluoride",
                                                "quantity": null,
                                                "unit": null,
                                                "database": null,
                                                "child": {
                                                  "id": "pd_potassium_fluoride",
                                                  "type": "product",
                                                  "title": "Product: pd_potassium_fluoride",
                                                  "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_potassium_fluoride.md",
                                                  "children": [],
                                                  "cycle": true
                                                }
                                              },
                                              {
                                                "rel": "consumes_product",
                                                "source": "ps_potassium_fluoride_production",
                                                "target": "pd_potassium_carbonate",
                                                "quantity": 0.633302,
                                                "unit": "kilogram",
                                                "database": "ecoinvent",
                                                "child": {
                                                  "id": "pd_potassium_carbonate",
                                                  "type": "product",
                                                  "title": "pd_potassium_carbonate",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "consumes_product",
                                                "source": "ps_potassium_fluoride_production",
                                                "target": "pd_water,_ultrapure",
                                                "quantity": 0.660401,
                                                "unit": "kilogram",
                                                "database": "ecoinvent",
                                                "child": {
                                                  "id": "pd_water,_ultrapure",
                                                  "type": "product",
                                                  "title": "pd_water,_ultrapure",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "consumes_product",
                                                "source": "ps_potassium_fluoride_production",
                                                "target": "pd_electricity,_low_voltage",
                                                "quantity": 0.1,
                                                "unit": "kilowatt hour",
                                                "database": "ecoinvent",
                                                "child": {
                                                  "id": "pd_electricity,_low_voltage",
                                                  "type": "product",
                                                  "title": "pd_electricity,_low_voltage",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "references",
                                                "source": "ps_potassium_fluoride_production",
                                                "target": "bp_market_for_hydrogen_fluoride",
                                                "quantity": 0.366694,
                                                "unit": "kilogram",
                                                "database": null,
                                                "child": {
                                                  "id": "bp_market_for_hydrogen_fluoride",
                                                  "type": "unknown",
                                                  "title": "bp_market_for_hydrogen_fluoride",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "references",
                                                "source": "ps_potassium_fluoride_production",
                                                "target": "pd_smd_thin_resistor",
                                                "quantity": null,
                                                "unit": null,
                                                "database": null,
                                                "child": {
                                                  "id": "pd_smd_thin_resistor",
                                                  "type": "product",
                                                  "title": "Product: pd_smd_thin_resistor",
                                                  "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                                  "children": [],
                                                  "cycle": true
                                                }
                                              },
                                              {
                                                "rel": "references",
                                                "source": "ps_potassium_fluoride_production",
                                                "target": "ps_smd_thin_resistor",
                                                "quantity": null,
                                                "unit": null,
                                                "database": null,
                                                "child": {
                                                  "id": "ps_smd_thin_resistor",
                                                  "type": "process",
                                                  "title": "ps_smd_thin_resistor",
                                                  "path": null,
                                                  "children": []
                                                }
                                              }
                                            ]
                                          }
                                        }
                                      ]
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_barium_titanate_production",
                                    "target": "pd_water,_ultrapure",
                                    "quantity": 1.0,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_water,_ultrapure",
                                      "type": "product",
                                      "title": "pd_water,_ultrapure",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_barium_titanate_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 0.1,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_barium_titanate_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_barium_titanate_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_substrate_production",
                        "target": "pd_boron_nitride",
                        "quantity": 0.2,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_boron_nitride",
                          "type": "product",
                          "title": "Product: pd_boron_nitride",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_boron_nitride.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_boron_nitride",
                              "target": "ps_boron_nitride_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_boron_nitride_production",
                                "type": "process",
                                "title": "Process: ps_boron_nitride_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_boron_nitride_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_boron_nitride_production",
                                    "target": "pd_boron_nitride",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_boron_nitride",
                                      "type": "product",
                                      "title": "Product: pd_boron_nitride",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_boron_nitride.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_boron_nitride_production",
                                    "target": "pd_boric_acid,_anhydrous,_powder",
                                    "quantity": 2.49,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_boric_acid,_anhydrous,_powder",
                                      "type": "product",
                                      "title": "pd_boric_acid,_anhydrous,_powder",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_boron_nitride_production",
                                    "target": "pd_ammonia,_anhydrous,_liquid",
                                    "quantity": 0.69,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_ammonia,_anhydrous,_liquid",
                                      "type": "product",
                                      "title": "pd_ammonia,_anhydrous,_liquid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_boron_nitride_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 0.25,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_boron_nitride_production",
                                    "target": "bp_market_for_nitrogen,_liquid",
                                    "quantity": 0.2,
                                    "unit": "kilogram",
                                    "database": null,
                                    "child": {
                                      "id": "bp_market_for_nitrogen,_liquid",
                                      "type": "unknown",
                                      "title": "bp_market_for_nitrogen,_liquid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_boron_nitride_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_boron_nitride_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_substrate_production",
                        "target": "pd_aluminium_nitride",
                        "quantity": 0.1,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_aluminium_nitride",
                          "type": "product",
                          "title": "Product: pd_aluminium_nitride",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_aluminium_nitride.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_aluminium_nitride",
                              "target": "ps_aluminium_nitride_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_aluminium_nitride_production",
                                "type": "process",
                                "title": "Process: ps_aluminium_nitride_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_aluminium_nitride_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "pd_aluminium_nitride",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_aluminium_nitride",
                                      "type": "product",
                                      "title": "Product: pd_aluminium_nitride",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_aluminium_nitride.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "pd_aluminium_oxide,_metallurgical",
                                    "quantity": 1.243,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_aluminium_oxide,_metallurgical",
                                      "type": "product",
                                      "title": "pd_aluminium_oxide,_metallurgical",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "pd_yttrium_oxide",
                                    "quantity": 0.02,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_yttrium_oxide",
                                      "type": "product",
                                      "title": "pd_yttrium_oxide",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "pd_carbon_black",
                                    "quantity": 0.01,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_carbon_black",
                                      "type": "product",
                                      "title": "pd_carbon_black",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "pd_natural_gas,_liquefied",
                                    "quantity": 0.1,
                                    "unit": "cubic meter",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_natural_gas,_liquefied",
                                      "type": "product",
                                      "title": "pd_natural_gas,_liquefied",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 0.25,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "bp_market_for_nitrogen,_liquid",
                                    "quantity": 0.341,
                                    "unit": "kilogram",
                                    "database": null,
                                    "child": {
                                      "id": "bp_market_for_nitrogen,_liquid",
                                      "type": "unknown",
                                      "title": "bp_market_for_nitrogen,_liquid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_aluminium_nitride_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_substrate_production",
                        "target": "pd_aluminium_oxide,_non-metallurgical",
                        "quantity": 0.4,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_aluminium_oxide,_non-metallurgical",
                          "type": "product",
                          "title": "pd_aluminium_oxide,_non-metallurgical",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_substrate_production",
                        "target": "pd_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_smd_thin_resistor",
                          "type": "product",
                          "title": "Product: pd_smd_thin_resistor",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_substrate_production",
                        "target": "ps_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "ps_smd_thin_resistor",
                          "type": "process",
                          "title": "ps_smd_thin_resistor",
                          "path": null,
                          "children": []
                        }
                      }
                    ]
                  }
                }
              ]
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_connector",
            "quantity": 0.16,
            "unit": "kilogram",
            "database": "components",
            "child": {
              "id": "pd_connector",
              "type": "product",
              "title": "Product: pd_connector",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_connector.md",
              "children": [
                {
                  "rel": "produced_by",
                  "source": "pd_connector",
                  "target": "ps_connector_production",
                  "quantity": null,
                  "unit": null,
                  "database": null,
                  "child": {
                    "id": "ps_connector_production",
                    "type": "process",
                    "title": "Process: ps_connector_production",
                    "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_connector_production.md",
                    "children": [
                      {
                        "rel": "produces",
                        "source": "ps_connector_production",
                        "target": "pd_connector",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_connector",
                          "type": "product",
                          "title": "Product: pd_connector",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_connector.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_nickel,_class_1",
                        "quantity": 0.51,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_nickel,_class_1",
                          "type": "product",
                          "title": "pd_nickel,_class_1",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_dihydroterpineol",
                        "quantity": 0.12,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_dihydroterpineol",
                          "type": "product",
                          "title": "Product: pd_dihydroterpineol",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_dihydroterpineol.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_dihydroterpineol",
                              "target": "ps_dihydroterpineol_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_dihydroterpineol_production",
                                "type": "process",
                                "title": "Process: ps_dihydroterpineol_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_dihydroterpineol_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_dihydroterpineol_production",
                                    "target": "pd_dihydroterpineol",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_dihydroterpineol",
                                      "type": "product",
                                      "title": "Product: pd_dihydroterpineol",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_dihydroterpineol.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_dihydroterpineol_production",
                                    "target": "pd_glucose",
                                    "quantity": 55.0,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_glucose",
                                      "type": "product",
                                      "title": "pd_glucose",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_dihydroterpineol_production",
                                    "target": "pd_xylose",
                                    "quantity": 200.0,
                                    "unit": "kilogram",
                                    "database": "components",
                                    "child": {
                                      "id": "pd_xylose",
                                      "type": "product",
                                      "title": "Product: pd_xylose",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_xylose.md",
                                      "children": [
                                        {
                                          "rel": "produced_by",
                                          "source": "pd_xylose",
                                          "target": "ps_xylose_production",
                                          "quantity": null,
                                          "unit": null,
                                          "database": null,
                                          "child": {
                                            "id": "ps_xylose_production",
                                            "type": "process",
                                            "title": "Process: ps_xylose_production",
                                            "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_xylose_production.md",
                                            "children": [
                                              {
                                                "rel": "produces",
                                                "source": "ps_xylose_production",
                                                "target": "pd_xylose",
                                                "quantity": null,
                                                "unit": null,
                                                "database": null,
                                                "child": {
                                                  "id": "pd_xylose",
                                                  "type": "product",
                                                  "title": "Product: pd_xylose",
                                                  "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_xylose.md",
                                                  "children": [],
                                                  "cycle": true
                                                }
                                              },
                                              {
                                                "rel": "consumes_product",
                                                "source": "ps_xylose_production",
                                                "target": "pd_lime",
                                                "quantity": 0.451,
                                                "unit": "kilogram",
                                                "database": "ecoinvent",
                                                "child": {
                                                  "id": "pd_lime",
                                                  "type": "product",
                                                  "title": "pd_lime",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "consumes_product",
                                                "source": "ps_xylose_production",
                                                "target": "pd_sulfuric_acid",
                                                "quantity": 0.597,
                                                "unit": "kilogram",
                                                "database": "ecoinvent",
                                                "child": {
                                                  "id": "pd_sulfuric_acid",
                                                  "type": "product",
                                                  "title": "pd_sulfuric_acid",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "consumes_product",
                                                "source": "ps_xylose_production",
                                                "target": "pd_tap_water",
                                                "quantity": 41.63,
                                                "unit": "kilogram",
                                                "database": "ecoinvent",
                                                "child": {
                                                  "id": "pd_tap_water",
                                                  "type": "product",
                                                  "title": "Product: pd_tap_water",
                                                  "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product\\pd_tap_water.md",
                                                  "children": [
                                                    {
                                                      "rel": "produced_by",
                                                      "source": "pd_tap_water",
                                                      "target": "ps_ecoinvent__market_for_tap_water___row",
                                                      "quantity": null,
                                                      "unit": null,
                                                      "database": null,
                                                      "child": {
                                                        "id": "ps_ecoinvent__market_for_tap_water___row",
                                                        "type": "process",
                                                        "title": "ps_ecoinvent__market_for_tap_water___row",
                                                        "path": null,
                                                        "children": []
                                                      }
                                                    }
                                                  ]
                                                }
                                              },
                                              {
                                                "rel": "consumes_product",
                                                "source": "ps_xylose_production",
                                                "target": "pd_electricity,_low_voltage",
                                                "quantity": 10.0,
                                                "unit": "kilowatt hour",
                                                "database": "ecoinvent",
                                                "child": {
                                                  "id": "pd_electricity,_low_voltage",
                                                  "type": "product",
                                                  "title": "pd_electricity,_low_voltage",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "references",
                                                "source": "ps_xylose_production",
                                                "target": "bp_market_for_wood_chips,_wet,_measured_as_dry_mass",
                                                "quantity": 6.64,
                                                "unit": "kilogram",
                                                "database": null,
                                                "child": {
                                                  "id": "bp_market_for_wood_chips,_wet,_measured_as_dry_mass",
                                                  "type": "unknown",
                                                  "title": "bp_market_for_wood_chips,_wet,_measured_as_dry_mass",
                                                  "path": null,
                                                  "children": []
                                                }
                                              },
                                              {
                                                "rel": "references",
                                                "source": "ps_xylose_production",
                                                "target": "pd_smd_thin_resistor",
                                                "quantity": null,
                                                "unit": null,
                                                "database": null,
                                                "child": {
                                                  "id": "pd_smd_thin_resistor",
                                                  "type": "product",
                                                  "title": "Product: pd_smd_thin_resistor",
                                                  "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                                  "children": [],
                                                  "cycle": true
                                                }
                                              },
                                              {
                                                "rel": "references",
                                                "source": "ps_xylose_production",
                                                "target": "ps_smd_thin_resistor",
                                                "quantity": null,
                                                "unit": null,
                                                "database": null,
                                                "child": {
                                                  "id": "ps_smd_thin_resistor",
                                                  "type": "process",
                                                  "title": "ps_smd_thin_resistor",
                                                  "path": null,
                                                  "children": []
                                                }
                                              }
                                            ]
                                          }
                                        }
                                      ]
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_dihydroterpineol_production",
                                    "target": "pd_water,_ultrapure",
                                    "quantity": 10200.0,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_water,_ultrapure",
                                      "type": "product",
                                      "title": "pd_water,_ultrapure",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_dihydroterpineol_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 10.0,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_dihydroterpineol_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_dihydroterpineol_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_Oleoylsarcosine",
                        "quantity": 0.03,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_Oleoylsarcosine",
                          "type": "product",
                          "title": "pd_Oleoylsarcosine",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_Acrylic_resin",
                        "quantity": 0.33,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_Acrylic_resin",
                          "type": "product",
                          "title": "pd_Acrylic_resin",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_oxalic_acid",
                        "quantity": 0.005,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_oxalic_acid",
                          "type": "product",
                          "title": "pd_oxalic_acid",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_acetone,_liquid",
                        "quantity": 1.0,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_acetone,_liquid",
                          "type": "product",
                          "title": "pd_acetone,_liquid",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_water,_ultrapure",
                        "quantity": 0.8,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_water,_ultrapure",
                          "type": "product",
                          "title": "pd_water,_ultrapure",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_connector_production",
                        "target": "pd_electricity,_low_voltage",
                        "quantity": 0.5,
                        "unit": "kilowatt hour",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_electricity,_low_voltage",
                          "type": "product",
                          "title": "pd_electricity,_low_voltage",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_connector_production",
                        "target": "pd_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_smd_thin_resistor",
                          "type": "product",
                          "title": "Product: pd_smd_thin_resistor",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_connector_production",
                        "target": "ps_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "ps_smd_thin_resistor",
                          "type": "process",
                          "title": "ps_smd_thin_resistor",
                          "path": null,
                          "children": []
                        }
                      }
                    ]
                  }
                }
              ]
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_resistance",
            "quantity": 0.02,
            "unit": "kilogram",
            "database": "components",
            "child": {
              "id": "pd_resistance",
              "type": "product",
              "title": "Product: pd_resistance",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_resistance.md",
              "children": [
                {
                  "rel": "produced_by",
                  "source": "pd_resistance",
                  "target": "ps_resistance_production",
                  "quantity": null,
                  "unit": null,
                  "database": null,
                  "child": {
                    "id": "ps_resistance_production",
                    "type": "process",
                    "title": "Process: ps_resistance_production",
                    "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_resistance_production.md",
                    "children": [
                      {
                        "rel": "produces",
                        "source": "ps_resistance_production",
                        "target": "pd_resistance",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_resistance",
                          "type": "product",
                          "title": "Product: pd_resistance",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_resistance.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_resistance_production",
                        "target": "pd_cermet_(carbide-nickel",
                        "quantity": 0.3,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_cermet_(carbide-nickel",
                          "type": "product",
                          "title": "pd_cermet_(carbide-nickel",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_resistance_production",
                        "target": "pd_tantalum_nitride",
                        "quantity": 0.1,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_tantalum_nitride",
                          "type": "product",
                          "title": "Product: pd_tantalum_nitride",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_tantalum_nitride.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_tantalum_nitride",
                              "target": "ps_tantalum_nitride_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_tantalum_nitride_production",
                                "type": "process",
                                "title": "Process: ps_tantalum_nitride_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_tantalum_nitride_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_tantalum_nitride_production",
                                    "target": "pd_tantalum_nitride",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_tantalum_nitride",
                                      "type": "product",
                                      "title": "Product: pd_tantalum_nitride",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_tantalum_nitride.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_tantalum_nitride_production",
                                    "target": "pd_tantalum_powder,_capacitor-grade",
                                    "quantity": 0.928,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_tantalum_powder,_capacitor-grade",
                                      "type": "product",
                                      "title": "pd_tantalum_powder,_capacitor-grade",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_tantalum_nitride_production",
                                    "target": "pd_nitrogen,_liquid",
                                    "quantity": 0.072,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_nitrogen,_liquid",
                                      "type": "product",
                                      "title": "pd_nitrogen,_liquid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_tantalum_nitride_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 30.0,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_tantalum_nitride_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_tantalum_nitride_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_resistance_production",
                        "target": "pd_tin_dioxide",
                        "quantity": 0.2,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_tin_dioxide",
                          "type": "product",
                          "title": "pd_tin_dioxide",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_resistance_production",
                        "target": "pd_palladium",
                        "quantity": 0.05,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_palladium",
                          "type": "product",
                          "title": "pd_palladium",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_resistance_production",
                        "target": "pd_platinum",
                        "quantity": 0.05,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_platinum",
                          "type": "product",
                          "title": "pd_platinum",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_resistance_production",
                        "target": "pd_NiChrome",
                        "quantity": 0.3,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_NiChrome",
                          "type": "product",
                          "title": "pd_NiChrome",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_resistance_production",
                        "target": "pd_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_smd_thin_resistor",
                          "type": "product",
                          "title": "Product: pd_smd_thin_resistor",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_resistance_production",
                        "target": "ps_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "ps_smd_thin_resistor",
                          "type": "process",
                          "title": "ps_smd_thin_resistor",
                          "path": null,
                          "children": []
                        }
                      }
                    ]
                  }
                }
              ]
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_insulant_glass",
            "quantity": 0.0,
            "unit": "kilogram",
            "database": "components",
            "child": {
              "id": "pd_insulant_glass",
              "type": "product",
              "title": "Product: pd_insulant_glass",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_insulant_glass.md",
              "children": [
                {
                  "rel": "produced_by",
                  "source": "pd_insulant_glass",
                  "target": "ps_insulant_glass_production",
                  "quantity": null,
                  "unit": null,
                  "database": null,
                  "child": {
                    "id": "ps_insulant_glass_production",
                    "type": "process",
                    "title": "Process: ps_insulant_glass_production",
                    "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_insulant_glass_production.md",
                    "children": [
                      {
                        "rel": "produces",
                        "source": "ps_insulant_glass_production",
                        "target": "pd_insulant_glass",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_insulant_glass",
                          "type": "product",
                          "title": "Product: pd_insulant_glass",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_insulant_glass.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_insulant_glass_production",
                        "target": "pd_glass_cullet,_sorted",
                        "quantity": 0.88,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_glass_cullet,_sorted",
                          "type": "product",
                          "title": "pd_glass_cullet,_sorted",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_insulant_glass_production",
                        "target": "pd_ethylene_carbonate",
                        "quantity": 0.05,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_ethylene_carbonate",
                          "type": "product",
                          "title": "pd_ethylene_carbonate",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_insulant_glass_production",
                        "target": "pd_polypropylene_carbonate",
                        "quantity": 0.05,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_polypropylene_carbonate",
                          "type": "product",
                          "title": "Product: pd_polypropylene_carbonate",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_polypropylene_carbonate.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_polypropylene_carbonate",
                              "target": "ps_polypropylene_carbonate_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_polypropylene_carbonate_production",
                                "type": "process",
                                "title": "Process: ps_polypropylene_carbonate_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_polypropylene_carbonate_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_polypropylene_carbonate_production",
                                    "target": "pd_polypropylene_carbonate",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_polypropylene_carbonate",
                                      "type": "product",
                                      "title": "Product: pd_polypropylene_carbonate",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_polypropylene_carbonate.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_polypropylene_carbonate_production",
                                    "target": "pd_propylene_oxide,_liquid",
                                    "quantity": 0.845,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_propylene_oxide,_liquid",
                                      "type": "product",
                                      "title": "pd_propylene_oxide,_liquid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_polypropylene_carbonate_production",
                                    "target": "pd_carbon_dioxide,_liquid",
                                    "quantity": 0.489,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_carbon_dioxide,_liquid",
                                      "type": "product",
                                      "title": "pd_carbon_dioxide,_liquid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_polypropylene_carbonate_production",
                                    "target": "pd_Zinc_glutarate",
                                    "quantity": 0.1,
                                    "unit": "kilogram",
                                    "database": "components",
                                    "child": {
                                      "id": "pd_Zinc_glutarate",
                                      "type": "product",
                                      "title": "pd_Zinc_glutarate",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_polypropylene_carbonate_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_polypropylene_carbonate_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_insulant_glass_production",
                        "target": "pd_aluminium_oxide,_non-metallurgical",
                        "quantity": 0.02,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_aluminium_oxide,_non-metallurgical",
                          "type": "product",
                          "title": "pd_aluminium_oxide,_non-metallurgical",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_insulant_glass_production",
                        "target": "pd_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_smd_thin_resistor",
                          "type": "product",
                          "title": "Product: pd_smd_thin_resistor",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_insulant_glass_production",
                        "target": "ps_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "ps_smd_thin_resistor",
                          "type": "process",
                          "title": "ps_smd_thin_resistor",
                          "path": null,
                          "children": []
                        }
                      }
                    ]
                  }
                }
              ]
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_coating",
            "quantity": 0.1,
            "unit": "kilogram",
            "database": "components",
            "child": {
              "id": "pd_coating",
              "type": "product",
              "title": "Product: pd_coating",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_coating.md",
              "children": [
                {
                  "rel": "produced_by",
                  "source": "pd_coating",
                  "target": "ps_coating_production",
                  "quantity": null,
                  "unit": null,
                  "database": null,
                  "child": {
                    "id": "ps_coating_production",
                    "type": "process",
                    "title": "Process: ps_coating_production",
                    "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_coating_production.md",
                    "children": [
                      {
                        "rel": "produces",
                        "source": "ps_coating_production",
                        "target": "pd_coating",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_coating",
                          "type": "product",
                          "title": "Product: pd_coating",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_coating.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_coating_production",
                        "target": "pd_acrylic_resin",
                        "quantity": 0.2,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_acrylic_resin",
                          "type": "product",
                          "title": "Product: pd_acrylic_resin",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_acrylic_resin.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_acrylic_resin",
                              "target": "ps_acrylic_resin_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_acrylic_resin_production",
                                "type": "process",
                                "title": "Process: ps_acrylic_resin_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_acrylic_resin_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_acrylic_resin",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_acrylic_resin",
                                      "type": "product",
                                      "title": "Product: pd_acrylic_resin",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_acrylic_resin.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_acrylic_acid",
                                    "quantity": 0.184553,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_acrylic_acid",
                                      "type": "product",
                                      "title": "pd_acrylic_acid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_methacrylic_acid",
                                    "quantity": 0.220476,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_methacrylic_acid",
                                      "type": "product",
                                      "title": "pd_methacrylic_acid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_styrene",
                                    "quantity": 0.266725,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_styrene",
                                      "type": "product",
                                      "title": "pd_styrene",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_butyl_acrylate",
                                    "quantity": 0.328245,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_butyl_acrylate",
                                      "type": "product",
                                      "title": "pd_butyl_acrylate",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_butyl_Acetate",
                                    "quantity": 0.05,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_butyl_Acetate",
                                      "type": "product",
                                      "title": "pd_butyl_Acetate",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_xylene",
                                    "quantity": 0.05,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_xylene",
                                      "type": "product",
                                      "title": "pd_xylene",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_water,_ultrapure",
                                    "quantity": 0.5,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_water,_ultrapure",
                                      "type": "product",
                                      "title": "pd_water,_ultrapure",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 0.25,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_acrylic_resin_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_coating_production",
                        "target": "pd_epoxy_resin,_liquid",
                        "quantity": 0.2,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_epoxy_resin,_liquid",
                          "type": "product",
                          "title": "pd_epoxy_resin,_liquid",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_coating_production",
                        "target": "pd_silicone_resin",
                        "quantity": 0.1,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_silicone_resin",
                          "type": "product",
                          "title": "Product: pd_silicone_resin",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_silicone_resin.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_silicone_resin",
                              "target": "ps_silicone_resin_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_silicone_resin_production",
                                "type": "process",
                                "title": "Process: ps_silicone_resin_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_silicone_resin_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_silicone_resin",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_silicone_resin",
                                      "type": "product",
                                      "title": "Product: pd_silicone_resin",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_silicone_resin.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_hexamethyldisilazane",
                                    "quantity": 1.108125,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_hexamethyldisilazane",
                                      "type": "product",
                                      "title": "pd_hexamethyldisilazane",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_sodium_metasilicate_pentahydrate,_58%_active_substance,_powder",
                                    "quantity": 1.410694,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_sodium_metasilicate_pentahydrate,_58%_active_substance,_powder",
                                      "type": "product",
                                      "title": "pd_sodium_metasilicate_pentahydrate,_58%_active_substance,_powder",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_hydrochloric_acid,_without_water,_in_30%_solution_state",
                                    "quantity": 0.81468,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_hydrochloric_acid,_without_water,_in_30%_solution_state",
                                      "type": "product",
                                      "title": "pd_hydrochloric_acid,_without_water,_in_30%_solution_state",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_isopropanol",
                                    "quantity": 0.5,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_isopropanol",
                                      "type": "product",
                                      "title": "pd_isopropanol",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_water,_ultrapure",
                                    "quantity": 10.0,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_water,_ultrapure",
                                      "type": "product",
                                      "title": "pd_water,_ultrapure",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_toluene,_liquid",
                                    "quantity": 0.25,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_toluene,_liquid",
                                      "type": "product",
                                      "title": "pd_toluene,_liquid",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 10.0,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_silicone_resin_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_silicone_resin_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_coating_production",
                        "target": "pd_polyurethane,_rigid_foam",
                        "quantity": 0.3,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_polyurethane,_rigid_foam",
                          "type": "product",
                          "title": "pd_polyurethane,_rigid_foam",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_coating_production",
                        "target": "pd_paraxylylene",
                        "quantity": 0.1,
                        "unit": "kilogram",
                        "database": "components",
                        "child": {
                          "id": "pd_paraxylylene",
                          "type": "product",
                          "title": "Product: pd_paraxylylene",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_paraxylylene.md",
                          "children": [
                            {
                              "rel": "produced_by",
                              "source": "pd_paraxylylene",
                              "target": "ps_paraxylylene_production",
                              "quantity": null,
                              "unit": null,
                              "database": null,
                              "child": {
                                "id": "ps_paraxylylene_production",
                                "type": "process",
                                "title": "Process: ps_paraxylylene_production",
                                "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_paraxylylene_production.md",
                                "children": [
                                  {
                                    "rel": "produces",
                                    "source": "ps_paraxylylene_production",
                                    "target": "pd_paraxylylene",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_paraxylylene",
                                      "type": "product",
                                      "title": "Product: pd_paraxylylene",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_paraxylylene.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_paraxylylene_production",
                                    "target": "pd_xylene",
                                    "quantity": 2.911,
                                    "unit": "kilogram",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_xylene",
                                      "type": "product",
                                      "title": "pd_xylene",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "consumes_product",
                                    "source": "ps_paraxylylene_production",
                                    "target": "pd_electricity,_low_voltage",
                                    "quantity": 30.0,
                                    "unit": "kilowatt hour",
                                    "database": "ecoinvent",
                                    "child": {
                                      "id": "pd_electricity,_low_voltage",
                                      "type": "product",
                                      "title": "pd_electricity,_low_voltage",
                                      "path": null,
                                      "children": []
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_paraxylylene_production",
                                    "target": "pd_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "pd_smd_thin_resistor",
                                      "type": "product",
                                      "title": "Product: pd_smd_thin_resistor",
                                      "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                                      "children": [],
                                      "cycle": true
                                    }
                                  },
                                  {
                                    "rel": "references",
                                    "source": "ps_paraxylylene_production",
                                    "target": "ps_smd_thin_resistor",
                                    "quantity": null,
                                    "unit": null,
                                    "database": null,
                                    "child": {
                                      "id": "ps_smd_thin_resistor",
                                      "type": "process",
                                      "title": "ps_smd_thin_resistor",
                                      "path": null,
                                      "children": []
                                    }
                                  }
                                ]
                              }
                            }
                          ]
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_coating_production",
                        "target": "pd_styrene-acrylonitrile_copolymer",
                        "quantity": 0.1,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_styrene-acrylonitrile_copolymer",
                          "type": "product",
                          "title": "pd_styrene-acrylonitrile_copolymer",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_coating_production",
                        "target": "pd_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_smd_thin_resistor",
                          "type": "product",
                          "title": "Product: pd_smd_thin_resistor",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_coating_production",
                        "target": "ps_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "ps_smd_thin_resistor",
                          "type": "process",
                          "title": "ps_smd_thin_resistor",
                          "path": null,
                          "children": []
                        }
                      }
                    ]
                  }
                }
              ]
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_marking",
            "quantity": 0.04,
            "unit": "kilogram",
            "database": "components",
            "child": {
              "id": "pd_marking",
              "type": "product",
              "title": "Product: pd_marking",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_marking.md",
              "children": [
                {
                  "rel": "produced_by",
                  "source": "pd_marking",
                  "target": "ps_marking_production",
                  "quantity": null,
                  "unit": null,
                  "database": null,
                  "child": {
                    "id": "ps_marking_production",
                    "type": "process",
                    "title": "Process: ps_marking_production",
                    "path": "Wiki-on-processes-and-products-for-LCA.wiki\\process_new\\ps_marking_production.md",
                    "children": [
                      {
                        "rel": "produces",
                        "source": "ps_marking_production",
                        "target": "pd_marking",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_marking",
                          "type": "product",
                          "title": "Product: pd_marking",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_marking.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_marking_production",
                        "target": "pd_printing_ink,_rotogravure,_without_solvent,_in_55%_toluene_solution_state",
                        "quantity": 1.0,
                        "unit": "kilogram",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_printing_ink,_rotogravure,_without_solvent,_in_55%_toluene_solution_state",
                          "type": "product",
                          "title": "pd_printing_ink,_rotogravure,_without_solvent,_in_55%_toluene_solution_state",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "consumes_product",
                        "source": "ps_marking_production",
                        "target": "pd_electricity,_low_voltage",
                        "quantity": 64.0,
                        "unit": "kilowatt hour",
                        "database": "ecoinvent",
                        "child": {
                          "id": "pd_electricity,_low_voltage",
                          "type": "product",
                          "title": "pd_electricity,_low_voltage",
                          "path": null,
                          "children": []
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_marking_production",
                        "target": "pd_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "pd_smd_thin_resistor",
                          "type": "product",
                          "title": "Product: pd_smd_thin_resistor",
                          "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
                          "children": [],
                          "cycle": true
                        }
                      },
                      {
                        "rel": "references",
                        "source": "ps_marking_production",
                        "target": "ps_smd_thin_resistor",
                        "quantity": null,
                        "unit": null,
                        "database": null,
                        "child": {
                          "id": "ps_smd_thin_resistor",
                          "type": "process",
                          "title": "ps_smd_thin_resistor",
                          "path": null,
                          "children": []
                        }
                      }
                    ]
                  }
                }
              ]
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_water,_ultrapure",
            "quantity": 0.1,
            "unit": "kilogram",
            "database": "ecoinvent",
            "child": {
              "id": "pd_water,_ultrapure",
              "type": "product",
              "title": "pd_water,_ultrapure",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "consumes_product",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_electricity,_low_voltage",
            "quantity": 1.0,
            "unit": "kilowatt hour",
            "database": "ecoinvent",
            "child": {
              "id": "pd_electricity,_low_voltage",
              "type": "product",
              "title": "pd_electricity,_low_voltage",
              "path": null,
              "children": []
            }
          },
          {
            "rel": "references",
            "source": "ps_smd_thin_resistor_production",
            "target": "pd_smd_thin_resistor",
            "quantity": null,
            "unit": null,
            "database": null,
            "child": {
              "id": "pd_smd_thin_resistor",
              "type": "product",
              "title": "Product: pd_smd_thin_resistor",
              "path": "Wiki-on-processes-and-products-for-LCA.wiki\\product_new\\pd_smd_thin_resistor.md",
              "children": [],
              "cycle": true
            }
          },
          {
            "rel": "references",
            "source": "ps_smd_thin_resistor_production",
            "target": "ps_smd_thin_resistor",
            "quantity": null,
            "unit": null,
            "database": null,
            "child": {
              "id": "ps_smd_thin_resistor",
              "type": "process",
              "title": "ps_smd_thin_resistor",
              "path": null,
              "children": []
            }
          }
        ]
      }
    },
    {
      "rel": "produced_by",
      "source": "pd_smd_thin_resistor",
      "target": "ps_original_process_for_product_as_root_node_",
      "quantity": null,
      "unit": null,
      "database": null,
      "child": {
        "id": "ps_original_process_for_product_as_root_node_",
        "type": "process",
        "title": "ps_original_process_for_product_as_root_node_",
        "path": null,
        "children": []
      }
    },
    {
      "rel": "produced_by",
      "source": "pd_smd_thin_resistor",
      "target": "ps_original_lci_scope__inventory_of_a_smd_resistor_",
      "quantity": null,
      "unit": null,
      "database": null,
      "child": {
        "id": "ps_original_lci_scope__inventory_of_a_smd_resistor_",
        "type": "process",
        "title": "ps_original_lci_scope__inventory_of_a_smd_resistor_",
        "path": null,
        "children": []
      }
    },
    {
      "rel": "produced_by",
      "source": "pd_smd_thin_resistor",
      "target": "TREE_PATH_PLACEHOLDER",
      "quantity": null,
      "unit": null,
      "database": null,
      "child": {
        "id": "TREE_PATH_PLACEHOLDER",
        "type": "unknown",
        "title": "TREE_PATH_PLACEHOLDER",
        "path": null,
        "children": []
      }
    }
  ]
}