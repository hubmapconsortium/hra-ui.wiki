# Application Guides for the Human Reference Atlas
Each application guide organizes learning resources relevant to a specific application:
- Video tutorials and demonstrations
- Standard operating procedures
- Feature maps of applications
- Step-by-step guides to complete workflows

## Table of Contents
Available application guides (listed in alphabetical order):
1. [ASCT+B Reporter](https://github.com/hubmapconsortium/hra-ui/wiki/Application-Guides#asctb-reporter)
2. [Exploration User Interface (EUI)](https://github.com/hubmapconsortium/hra-ui/wiki/Application-Guides#exploration-user-interface)
3. [Registration User Interface (RUI)](https://github.com/hubmapconsortium/hra-ui/wiki/Application-Guides#registration-user-interface)


***

# ASCT+B Reporter
### About
The ASCT+B Reporter is a visualization tool to explore, compare, and construct Anatomical Structures, Cell Types, and Biomarkers (ASCT+B) tables and Organ Mapping Antibody Panel (OMAP) tables.

### Videos
- [ASCT+B Reporter Demo (December 2021)](https://youtu.be/pzUFmDhQEO8?si=Y6RgIAdreUqwh2jd)

## Feature Map
![asctb-reporter-2 14 2024](https://github.com/user-attachments/assets/1b19f8f7-18cb-4360-a717-020640645e9a)


## Application Guide
### How to Add Data for Comparison
The ASCT+B Reporter currently supports comparing:
- ASCT+B Tables to ASCT+B Tables
- ASCT+B Tables to experimental data
- ASCT+B Tables to OMAP Tables

1. In the ASCT+B Reporter application, click the Compare button in top toolbar to open the Compare side panel.
2. Use templates to format data into an ASCT+B Table or an OMAP Compare Table.
2. Add data to compare in two ways:
    1. Upload an ASCT+B Table or OMAP Compare Table CSV or XLSX.
    2. Add the URL of a publicly accessible Google Sheet.
4. Optional: Add a title and description for the dataset.
5. Optional: Select a color for visualizing the data.
6. Optional: Add more datasets by clicking the Add button, then repeat step 1 and step 2 for each additional dataset.
7. Click the Compare button to generate the visualization to start comparing.

#### How to Make a Google Sheet Publicly Accessible
1. Locate and open the Google Sheet for comparison.
2. Click the Share button in the top right toolbar.
3. The Share modal is now visible > Locate the General Access section.
4. In the General Access dropdown, select “Anyone with the link”.
5. In the General Access area, select “Viewer” permissions.
6. Click the Done button.


***

# Exploration User Interface
### About
The Exploration User Interface (EUI) represents data across multiple scales, supporting navigation by multiple coordinate systems, including spatial, physiologic, and organ-based browsing. The first proof-of-concept user interface for the CCF v1.0.0 became available in June 2020. The EUI continues to evolve as more data becomes available. The EUI code is available on [GitHub](https://github.com/hubmapconsortium/ccf-ui).

### Videos
- [EUI 1.7.0 Demo](https://youtu.be/YAHJqvD3Q_8?si=voTdTSMZ_ZZsp0Mi)
- [How to double-check a RUI registration with the EUI](https://youtu.be/UloDIG0S64w?si=0T_bEC47Jk5RY9uy)
- [Tutorial: Using the Exploration User Interface (EUI) on the GTEx Portal](https://youtu.be/CWCGORb2zZ4?si=FueP57LzhOqVQ_7l)
- [Spatial Search in the Exploration User Interface](https://youtu.be/UfxMpzatowE?si=9Xpah4FpncxeF8BY)

## Feature Map
![10 7 2024 - EUI](https://github.com/user-attachments/assets/05cf6ea7-9c84-4ac7-97d5-2087a3d391d0)

## Application Guide
### How to Use the Exploration User Interface
- Select Organ: One can navigate available organs by selecting them from the carousel above the stage or using the ontology on the left.
- Filter: Above the Search is the Filter icon which opens a flyout with many options (e.g. Sex, Assay Types, etc) for refining what tissue data is presented.
- Registered Blocks: It is possible to select a block of tissue samples either using the bodies on stage or the cards in the right column. Color coding helps to identify different selections.
- Data: Using the cards in the right column, click on items to dig deeper into the data.

### How to Use the Spatial Search
1. Start: Click the Add Spatial Search button.
2. Select: Choose a donor sex and an organ to explore.
3. Explore: Use the Probing Sphere to explore the organ in 3D Space by colliding with Tissue Blocks. Data updates on the left side menu as Tissue Block collisions are detected.
4. Run Spatial Search: Click the Run Spatial Search button to use the Spatial Location results as a Filter. Add as many Spatial Searches as needed.
5. Apply Filters: Click the Apply Filters button to analyze your Spatial Locations in the Exploration User Interface.
6. Modify Spatial Locations: In the Filters area, Spatial Location results can be selected or deselected using the checkbox. Spatial Locations can be deleted by clicking the trash can icon. Click the Apply Filters button to analyze modified Spatial Locations in the Exploration User Interface.

#### How to Navigate 3D Space
- Movement Options:
  - Keyboard: Use keys Q, A, W, S, D, and E to move the Probing Sphere.
  - Mouse: Click a Tissue Block to center the Probing Sphere on the block.
- Resize: Increase or decrease the radius size of the Probing Sphere.
- Navigation Speed: Press Shift on the keyboard while pressing any navigation button to increase the navigation speed of the Probing Sphere.
- Zoom: Use the mouse wheel or trackpad to zoom in and out.
- Rotate: Modify the camera view by using the mouse or trackpad to click and drag in the desired direction.
- Reset: Click the Reset Camera View button or the Reset Probing Sphere button to start fresh.


***



# Registration User Interface

### About
The Registration User Interface (RUI) supports the registration of three-dimensional (3D) tissue blocks within 3D organ models. A first beta of the RUI became available in October 2020. Registration data is used in current versions of the Human Reference Atlas and the Exploration User Interface (EUI). The RUI code is available on [GitHub](https://github.com/hubmapconsortium/ccf-ui).

### Standard Operating Procedures
- [Using the CCF Registration User Interface](https://doi.org/10.5281/zenodo.6628366)

### Videos
- [RUI v3.8](https://youtu.be/j4f9_xdBrK0?si=MB6Ob3qP4mqxDe1b)
- [How to double-check a RUI registration with the EUI](https://youtu.be/UloDIG0S64w?si=0T_bEC47Jk5RY9uy)

## Feature Map
![10 7 2024 - RUI](https://github.com/user-attachments/assets/e4f733d8-0ef4-41f1-933e-7566d7f68026)

## Application Guide
### How to Use the Registration User Interface
1. Enter author name and donor name to track data provenance.
2. Select a reference organ.
3. Select a set of common tissue extraction sites.
4. Size the tissue block in three dimensions.
5. Enter information on tissue section thickness.
6. Position and rotate the 3D tissue block so that its placement correctly mirrors the tissue block extraction site.
7. Identify anatomical structure tags via collision detection and manual annotation.
8. Save all registration information into a file for easy uploading to custom templates in REDCap (or other systems) used to keep track of tissue and tissue registration data. If using the RUI integrated into the HuBMAP Ingestion Portal, registration information is automatically saved with the associated tissue block.