# Functional Tissue Unit Explorer - UX Notes for Development

## Functionality Notes
### Website Responsiveness
- Please replicate the responsive resizing of the EUI for the FTU Explorer. The medical illustration module should grow and reduce in size depending on the screen, while the right side FTU Library and the left side areas should stay the same size.
- Small breakpoints (480px and below) must display a [screen size notice modal](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=881%3A69237&t=RxTixpLPrhnIRa4v-4) upon entering the FTU Explorer interface. Two buttons are needed in this dialog modal. Option one in secondary button style: "Proceed to FTU Explorer", routing to the interface. Option two in primary button style: "Human Reference Atlas Portal", routing to the FTU Explorer HRA Portal page.

### General Notes
- All links routing externally need to open in a new tab.

### Landing Page
- Metrics of the Human Reference Atlas should fade in 3 seconds after arriving at the website.
![image](https://user-images.githubusercontent.com/97060856/216379422-0ff621a1-2870-4cc3-b739-516e9320cc6f.png)
- Explore the Medical Illustrations of the Human Reference Atlas should slide/move in from the right side while the user scrolls down.

### FTU Library
- Each FTU library menu item has three states: ready, hover, and selected.
- Only one item can be selected at a time.
- Future versions of the FTU Library need to support a filter feature.
- The FTU Library needs a scrollbar when the browser/view breakpoint is smaller, or when more FTUs are added to the library.

### Web Components
- **Large web component:** Please replicate the responsiveness and the size of the [EUI web component for the GTEx Portal](https://gtexportal.org/home/eui) for the FTU Explorer’s large web component.
- **Small web component:** This is a mini version of the FTU Explorer.

### Interactive Table Functionality
- When a user hovers over a circle in the table, the cell/biomarker information cards pop. Users need to be able to copy text from this region. When their mouse goes into the region, they need to copy the information.

### Styles
- [HuBMAP Style](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=583%3A39390&t=I2qx43KgDmm8EM7B-4)
- [KPMP Style](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=656%3A76112&t=I2qx43KgDmm8EM7B-4)
- [SenNet Style](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=656%3A79739&t=I2qx43KgDmm8EM7B-4)
- [EBI Style](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=656%3A82699&t=I2qx43KgDmm8EM7B-4)
- [GTEx Portal Style](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=662%3A66395&t=I2qx43KgDmm8EM7B-4)
- [Dark Mode](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=658%3A85659&t=I2qx43KgDmm8EM7B-4)

### Medical Illustration Hover Functionality
- While hovering over a region in the medical illustration, the saturation must increase for the region, while the rest of the regions stay the same. This differs from what is shown in the prototype, as we will need to see what’s possible in code. See below for the best example I could prototype:
![607B221C-51F8-4292-A810-7D99C0DECFD5](https://user-images.githubusercontent.com/97060856/215583723-ec78c226-5e84-404a-aa6a-a5508c2fe2db.GIF)
- The cell type label tooltip should appear close to the cursor and follow the cursor around while hovering over all different regions in the medical illustration.
- While hovering over a region in the medical illustration on the website, the cell type row should highlight in #F8F9FA to showcase the connection between the area and the data within the table. See below:
![image](https://user-images.githubusercontent.com/97060856/215586107-2a6403dd-d5ab-4d40-9939-33c38853fef0.png)



## User Stories

### Website responsiveness
- As a user, I want to know if the interface is optimized for certain breakpoints, so I can understand why it looks bad on a mobile device.
- As a user, I want an interface to have responsive resizing, so I can view the interface in different contexts.

### Header
- As a user, I want to click the About button to learn about the FTU Explorer in a new tab on the HRA Portal FTU Explorer page, so that I am educated about the Explorer, and so that my spot within the Explorer is preserved.
- As a user, I want to click on the header logo to go to the landing page, so that I can start fresh or go back to the landing page.

### Landing Page
- As a user, I want sections of the landing page to fade in when I arrive so that the website feels modern.
- As a user, I need to read a brief description of what an FTU is, what data is showcased, and who was involved so that I can understand what I’m exploring.
- As a user, I need to see what an FTU looks like on the landing page, so that I am curious to explore more FTUs.
- As a user, I want the “Explore FTUs” button to take me to the renal corpuscle of the kidney because it is featured in the same section so that I can start exploring this FTU first.
- As a user, I want to see the metrics of the Human Reference Atlas, so that I can understand the greater impact of this project.
- As a user, I want to learn more about the FTU medical illustrations in a new tab, so that I am equipped with knowledge about how the illustrations were produced.

### FTU Library
- As a user, I need to know what FTU is selected, so that I can navigate the library with confidence.

### Medical Illustration
- As a user, I want to see the title of the FTU at the top of the module, so that I can easily learn the name of this FTU.
- As a user, I want the cell type name tooltip to follow my cursor as I hover over regions of the medical illustration so that I can learn these regions.
- As a user, I want cell-type regions to saturate when I hover over them so that I can showcase this region in screenshots for my research paper.
- As a user, I want the cell type row in the biomarker table to highlight so that I learn the connection between the illustration and the data.

### Biomarkers Table
- As a user, I want to hover over the table and see information cards, so that I can be better informed about this cell type by biomarker.
- As a user, I want a “no data” card to appear over the cells without data, so that I can confirm that no biomarker data is associated with this cell type. 
- As a user, I want to have a legend, so that I learn how to interpret the data within the table.
- As a user, I want each part of the legend to display informative hover cards, so that I feel confident about how the above data is calculated.
- As a user, I want to expand the biomarkers table, so that I can better view larger datasets.

### Source Data
- As a user, I want to collapse the source data area, so that I can have a larger view of the biomarkers table.
- As a user, I want to see accurate data set titles and links so that I am certain the data sources are trustworthy.
- As a user, I want to open the source data links in new tabs, so that I can keep exploring the FTU, while also learning more about certain datasets.

### Footer
- As a user, I want the illustration information button to open in a new tab so that I can see the DOI and metadata associated with the illustration.
- As a user, I want to have options to download the illustration and datasets, so I can use these materials as needed.
- As a user, I want the embed button to take me to GitHub so that I can directly access the code I need to embed web components on my website.
- As a user, I want the contact button to open a modal so that I can directly contact the HRA team.
- As a user, I want the HRA Portal button to open in a new tab, so I can explore all Human Reference Atlas options.

### Web Components
- As a user, I want the option to embed a small or large web component on my website, so that I can display the FTU Explorer on my platform.
- As a user, I want to embed the small web component on my webpage, so that I can feature it in my scrollytelling series.
- As a user, I want to embed the large web component on my webpage, so that my users can explore HRA’s interactive FTU Explorer.
- As a user, I want to embed the Medical Illustration on my webpage, so that I can create my own interactive experience with the FTU.

## Resources
- [Figma Design File - FTU Explorer](https://www.figma.com/file/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?node-id=390%3A24677&t=RxTixpLPrhnIRa4v-4)
- [Figma Prototype - FTU Explorer](https://www.figma.com/proto/VlNjSrctLEc0Wyu32FmnZq/Functional-Tissue-Unit-Explorer?page-id=337%3A18682&node-id=670%3A71982&viewport=1009%2C-946%2C0.13&scaling=scale-down&starting-point-node-id=670%3A71982&show-proto-sidebar=1)