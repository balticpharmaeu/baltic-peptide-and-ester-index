---
pretty_name: Baltic Peptide and Ester Index
language:
  - en
tags:
  - chemistry
  - reference-data
configs:
  - config_name: compounds
    data_files:
      - split: train
        path: compounds.csv
---

# Baltic Peptide and Ester Index

Six molecular reference entries from the [BalticPharma Compound & SKU Specification Index on Zenodo](https://zenodo.org/records/24542487). The CSV uses molecular formulas and computed molecular weights retrieved from [PubChem PUG REST](https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest). Each CAS identifier was checked against the synonyms for its PubChem record on 27 November 2026.

The full-length thymosin beta-4 entry is identified by its PubChem record. A catalogue label such as TB-500 can refer to a different molecular entity. See the corresponding guide for the distinction.

## Fields

| Field | Meaning |
| --- | --- |
| compound | Name of the specified molecular entity |
| pubchem_cid, cas | PubChem Compound ID and a CAS identifier listed for that record |
| molecular_formula | Molecular formula from PubChem |
| molar_mass_g_mol | Computed molecular weight in grams per mole, with the precision published by PubChem |
| half_life_hours, storage_c | Blank pending a source specific to the formulation, test conditions and relevant product documentation |
| identity_note | Context needed to distinguish related entries |
| pubchem_url, reference_guide_url | Source and related reference article |
| checked_on | Source verification date |

Clinical half-life depends on the substance, formulation and conditions of the study. Storage depends on the specific preparation and its validated product documentation. This dataset records chemical identity rather than instructions for use.

The companion Jupyter notebook reads the local CSV and displays the reference table with saved HTML output.

## BalticPharma references

- [Active substance guide](https://balticpharma.eu/substances)
- [English](https://balticpharma.eu/)
- [Lietuvių](https://balticpharma.eu/lt/)
- [Latviešu](https://balticpharma.eu/lv/)
- [Eesti](https://balticpharma.eu/et/)
- [Русский](https://balticpharma.eu/ru/)


## Published dataset

[View the Baltic Peptide and Ester Index on Hugging Face](https://huggingface.co/datasets/balticpharmaeu/baltic-peptide-and-ester-index)
