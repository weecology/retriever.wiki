**Please ask questions through issues on the respective project's repo.**#  

Tags available @henrykironde, @bw4sz, jveitchmichaelis @ethanwhite, 

* Preferred names `(Henry, Ben, Josh, Ethan)`
* Preferred_greeting `(Hi|Hello|Dear|Thanks|Thank you [First_name])`

The [code of conduct](https://deepforest.readthedocs.io/en/latest/development/code_of_conduct.html) should be your first read.

### AI Guidelines

Contributors must clearly cite any AI tools used. Make sure you understand each part of the code.
 
Please read Google’s [Guidance for GSoC Contributors using AI tooling in GSoC 2026][AIGUIDE].

---

## Proposal 1: Recovering computer vision annotations from historical airborne imagery for biodiversity monitoring.

### Rationale:

With the rise of artificial intelligence for ecological monitoring, there is a great need for annotated data on animal presence and distribution. There have been many efforts over time to use airborne data to capture animal location, but many of those efforts predated our current understanding of machine learning-ready data formats. In some unfortunate cases, the image data itself was corrupted during the annotation process. This project seeks to develop ways of recovering data and maximizing annotator effort from historical sources. 

### Approach: 

A widespread avian monitoring project was first implemented after the Deepwater Horizon oil spill in 2010. Airborne surveys for animal presence were used across the Gulf of Mexico region. To assess animal response to this environmental disaster, annotators reviewed imagery and counted bird distribution throughout the large image sets. Unfortunately, the counting method overlaid insufficient information to be used for modern machine learning techniques. Using a combination of computer vision, artificial intelligence, and forensic data analysis, we aim to recover the rich data set captured during these surveys. This will act as an example for many projects that seek to harness historical data for modern machine learning approaches. We have screenshots of annotated data locations and numbers of individuals per image, as well as other varied resources that can be used in combination with modern machine learning tools, such as Segment Anything 3, to recover a range of information from these surveys. Additional avenues may be scene captioning and automated habitat description of select image to create additional ecological information from survey scenes.

![alt](https://twi-aviandata.s3.amazonaws.com/avian_monitoring/screenshots/2011/Atchafalaya%20Bay/Skimmer%20Island/17May11Camera1-Card1-0080.jpg)

![alt](https://twi-aviandata.s3.amazonaws.com/avian_monitoring/screenshots/2011/Mississippi%20Sound/Terrapin%20Island/20May11Camera2-Card8-0026.jpg)

### Expected Outcomes:
 
* An approach for recovering dotted locations of individual birds from screenshots and original imagery.
* A dataset of recovered annotations for model training
* A computer vision model for airborne object detection using the recovered image datasets.
* A pull request into the DeepForest python package so that others may benefit from this work
* A blog post describing implementation.

#### Degree of Difficulty:
* Intermediate, long (350 hours)

#### Skills:
* Deep learning
* Git/GitHub
* Machine learning
* Software testing
* Python and Python package deployment

**Source Code:** [DeepForest](https://github.com/weecology/DeepForest)

### Mentors:
* @bw4sz
* @jveitchmichaelis
* @henrysenyondo
* @ethanwhite

---

---

## Proposal 2: Recovering historical image data using automated ortho-registration and image-matching

### Rationale:

The growth of airborne biodiversity monitoring for forest health allows for monitoring at landscape and statewide scales. To develop predictors of forest health and disease, we need well-annotated data sets that connect the location of pest outbreaks and tree death with remote sensing data. Due to airborne collection limitations, there is often significant spatial and temporal gaps between the collection of the airborne annotations and the remote sensing data. It is therefore difficult to align which pixels in the imagery go with the annotations. Using automated template matching and orthorectification approaches, we can recover historical annotations from a large, long-running forest health project run by the U.S. Forest Service. 

There are a range of difficulties and geometries.

<img width="491" height="377" alt="image" src="https://github.com/user-attachments/assets/f37728f2-3046-4a72-9c6f-a22d6f1d7544" />

<img width="462" height="308" alt="image" src="https://github.com/user-attachments/assets/42b40a48-924c-4104-8e6d-9d78cce9ada3" />

<img width="367" height="266" alt="image" src="https://github.com/user-attachments/assets/5dff8710-0146-4948-b412-848c2a431af2" />

### Approach: 

Focusing on Oregon, which has 30cm NAIP data, higher resolution that many other Western States.

https://gis.apfo.usda.gov/arcgis/rest/services/NAIP/USDA_CONUS_PRIME/ImageServer

* Validation dataset of matched airborne polygons and remote sensing data.
* Train a model to predict the affine shift of the polygon from its original to final location. 
* Potential weak augmentation strategy by taking aligned polygons, randomly displacing them and then learning re-alignment.

Potential references

https://pmc.ncbi.nlm.nih.gov/articles/PMC12349225/
https://arxiv.org/html/2602.02154v1
https://pdfs.semanticscholar.org/c5f2/badcbb1b870d2e0e2792ba52aceacce073a4.pdf

### Expected Outcomes:

* An improved approach for connecting DeepForest and NAIP image map servers (https://naip-usdaonline.hub.arcgis.com/) 
* An approach for connecting airborne annotations and NAIP imagery for forest health monitoring.
* An generated weak dataset for model training on tree health in NAIP imagery using predicted locations.
* An computer vision model for airborne object detection of forest health outbreaks using NAIP imagery.
* A blog post outlining work and how others may use it for their own applications.

#### Degree of Difficulty:
* Intermediate, long (350 hours)

#### Skills:
* Deep learning
* Git/GitHub
* Machine learning
* Software testing
* Python and Python package deployment

**Source Code:** [DeepForest](https://github.com/weecology/DeepForest)

### Mentors:
* @bw4sz
* @jveitchmichaelis
* @henrysenyondo
* @ethanwhite

---

## Note about AI agents

We have intentionally selected projects that require creativity, thought and problem-solving. This is not the kind of project that a student can drop into Cursor/Claude and get a solution. You are welcome to use AI agents to help build concepts and speed up development, but blindly following them will yield very little success. We are in a new age of agent-based development and we are still learning to use these new tools. The future of Science and Engineering depends on us getting the mix between AI and human efforts right, we take this seriously, and so should anyone who wants to succeed in this area. 


[AIGUIDE]: https://docs.google.com/document/d/1t9GcIBnNXPNO6klRQvU8pL8-uV6afzLo6JUAM299suA/edit?tab=t.0#heading=h.tgbr0z4x9eg5