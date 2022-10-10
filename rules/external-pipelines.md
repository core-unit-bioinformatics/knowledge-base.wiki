author | date | tags
--- | --- | ---
KH | 2022-10-10 | cubi, internal, workflow, pipeline, extern, standard, criteria

# Usage of external Workflows

For frequently used and standardized bioinformatic analyses there are often already available workflows.
Using those workflows may save resources as development time, may provide a helpful community for bug-fixing and support and have regular updates.
Also these can ensure reproducible results across institutions around the world.  

## Criteria for CUBI use

These external workflows should fulfil some criteria for running, maintaining and ensuring reproducible results within the CUBI:  

1. **Fitting your project and data**  
The probably most important requirement. The workflow should produce the needed output with methods that are suited for your data. For example, if your data includes unique molecular identifiers (UMIs), the workflow should also account for that.
2. **Running on local infrastructure**  
This includes infrastructure requirements as, e.g., execution on high-perofmrance clusters, restricted use of Internet sources, available software, etc.
3. **Usability**  
The Installation and configuration should not be too complex. As a guideline these workflows should be usable and understandable by other CUBI members without special knowledge, e.g., it should not contain cryptic code for configuration or configuration files with own complex syntax and language.  
There should also be proper documentation that enables fast and easy configuration and debugging.
Also consider that sometimes these workflows need be be executed by non-bioinformaticians as biologists, technicians, etc. that face other limitations than a bioinformatician.
4. **Reporting and quality control**  
The workflow should provide comprehensive quality control and results reporting. The reports should give information about the processing, the created output and its quality. The workflow steps and output should be transparent and not represent a 'black box'.  
5. **Flexibility**   
Integration within the infrastructure and adaptation towards yopur project should be possible and easy. For example, if you need to use another reference genome this should be as simple as one change in the configuration file.
This should also be the case for updates from the external workflow into your running system.
6. **Reproducibility**  
The workflow should produce stable versions and should properly document changes between different versions. 
7. **Open Access**  
Of course, the workflow and all its code should be completely transparent and open-access, following the principles of open science.
The used programs and dependencies should also be non-proprietary and usable within their license agreements.

When evaluating whether to use an external workflow, you can ask yourself the following:
- How many project-specific adaptation do I need?
- If some steps are missing or not suited: Can I Integrate adaptations as valuable contributions to the external workflow?
- Is it more reasonable to choose another or create your own workflow?
