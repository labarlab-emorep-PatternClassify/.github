## Neurocomputational Approaches to Emotion Representation (EmoRep)
Codebase for: "Representational similarity and pattern classification of fifteen emotional states induced by movie clips and text scenarios"
Supporting NIMH Grant : R01-MH124112-01

<!--

TODO:
- Introduction
- Description of project
- Links to papers
- Description of workflow-repository mapping

-->

### Basic workflow:

1. Collect simultaneous fMRI and physio data during task presentation : (See Experiments tab for [NDAR Collection](https://nda.nih.gov/edit_collection.html?id=3639))
1. Build BIDS rawdata data structures from acquired sourcedata and NKI archive: [build_rawdata](https://github.com/labarlab-emorep-PatternClassify/build_rawdata)
1. Check data quality: [func_mriqc](https://github.com/labarlab-emorep-PatternClassify/func_mriqc)
1. Pre-process MRI data: [func_preprocess](https://github.com/labarlab-emorep-PatternClassify/func_preprocess)
1. Model functional MRI data: [func_model](https://github.com/labarlab-emorep-PatternClassify/func_model)
1. Classify functional MRI data: *classify_func*
