## BIO 724D Final Project Rubric, Fall 2026

### Key Dates

* Proposal due date: November 3
* Feedback to you by: November 9
* Project workshop / troubleshooting: Nov 19
* Project due date: December 4


**Proposal goal:** Find a figure and the underlying data from the primary literature that you will recreate in R using ggplot or its extensions. Describe how you will go from data to figure.

**Project goal:** Successfully recreate the figure in a Quarto document


### Instructions/Criteria for the Final Project Proposal

* Make sure to include your Name and NetID at the top of your document

* Provide a full citation and a URL or DOI so that we can easily locate the publication. Tell us which figure and panel(s) you plan to reproduce.

* The paper and figure you choose should come from your area of interest, *but not from your own lab or that of collaborators*

* In one paragraph describe what the figure illustrates. If you think the figure could be improved, describe what you would want to change.

* The data required to reproduce the figure should be publicly available (e.g. supplemental data available from the publisher's site or a public repository). Provide a URL or DOI for the data.  If the data in the figure is a sheet in an XLS document, or a specific file in a zip archive (or similar) please specify the specific sheet/file that contains the data for the figure you're recreating.

* Producing the figure or preparing the data for visualization (or both) should be of sufficient complexity as to incorporate key data wrangling or visualization methods we have covered over the course of the semester, but not so challenging as to require inordinate amounts of time to complete (remember this is the equivalent of two problem sets)
	* We will provide feedback on this point if we feel the analysis/visualization challenges are insufficient or too hard
	* Avoid data sets where you're going to have to do a lot of primary analysis (e.g. complex normalization, model fitting, bootstrapping, simulation, etc) prior to visualization. Instead, choose a figure where most of the steps required are similar to what we've covered in class or the readings (e.g. data processing and wrangling, data conversion, grouping and faceting, pivoting, filtering, etc)

* Write a short proposal outlining (bullet points) the steps that will be involved in going from data to final figure.  This outline should be no more than 1 page.
   - Your outline should not focus on specific code or functions, but rather provide a description of the operations needed to restructure the data into a form where it's ready to be passed to ggplot
  - Describe the key geoms your plot is likely to use
  - Identify any particular challenges you anticipate in either the data preparation or the plotting
  - On a scale from 1 to 10 rate how challenging you anticipate the data wrangling steps required will be; similarly on a scale of  1 to 10 rate how hard you anticipate creating the visualization will be.

* Upload your written proposal document to your student GitHub repository.

### Instructions/Criteria for the Final Project

* Submit a readable and professionally presentable Quarto document (and knit HTML) that reproduces the figure(s) proposed

* Having completed the data wrangling and visualization tasks required to produce the figure, re-rate the level of difficulty/challenge relative to your estimates at the proposal stage

* Evaluate and discuss your estimate of the "reproducibility" of the key findings and figures of the paper you chose.  



### Example figures discussed in Data Lunch

* [Slide deck of example figures](https://github.com/Bio724D/Bio724D_2026_2027/blob/main/slides/slides_bio724_fall_final_project_examples.pdf)

* Figure 1 from Tye SP, Fey SB, Gibert JP, Siepielski AM. Predator mass mortality events restructure food webs through trophic decoupling. Nature. 2024 Feb;626(7998):335-340. doi: 10.1038/s41586-023-06931-7. Epub 2024 Jan 17. PMID: 38233526.  

* Figure 4 from Pastor MM, Darnell CL, Vreugdenhil A, Schmid AK. Rapid rewiring of an archaeal transcription factor function via flexible cis-trans interactions. Mol Biol Cell. 2025 Jul 1;36(7):ar86. doi: 10.1091/mbc.E24-11-0505. Epub 2025 May 21. PMID: 40397565; PMCID: PMC12260171.


