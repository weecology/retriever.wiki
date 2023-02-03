**Please ask questions through issues on the respective project's repo.** 

Tags available @henrykironde,...

* Preferred names `(Henry,...)`
* Preferred_greeting `(Hi|Hello|Dear|Thanks|Thank you [First_name])`

[![Join the chat at https://gitter.im/weecology/retriever](https://badges.gitter.im/weecology/retriever.svg)](https://gitter.im/weecology/retriever?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

The [code of conduct](https://retriever.readthedocs.io/en/latest/code_of_conduct.html) should be your first read.


## Tree health and mortality from NEON data

### Rationale
The National Ecological Observatory Network (NEON) collects and provides long-term, open-access ecological data. The NEON Data API provides access to this data. Users must query the data in an optimal way. The NeonVegWrangleR helps in retrieving a targeted sample of this data, clean it and provide researchers in a format ready for ecological analyses.

### Approach
Monitoring where and why trees die is key to quickly enact conservation of forest ecosystems. Integrating open data from the National Ecological Observatory Network (NEON), it is possible to link ground-truth data from sick/dead trees to airborne remote sensing data (RGB or hyperspectral). This project aims at building a baseline model to detect sick or dead trees either at the pixel or at the individual tree level. Field and imagery data will be extracted using the neonwranglerpy package. Individual tree coordinates are provided for the field data, as stem location. Individual tree crowns can be detected using the DeepForest  package, or any other approach the student finds best suited. The student has full flexibility in choosing the baseline model (perspective deliverable), as long as it fits with the scope of the problem (multi-class classification).

Source Code: [neonwranglerpy](https://github.com/weecology/neonwranglerpy)

#### Degree of difficulty
* Intermediate, long (350 hours)
#### Skills:
* Python and Python package deployment
* git/GitHub
* Machine learning 
* Software testing

#### Expected outcomes
* A baseline model that integrates NEON field data with airborne remote sensing for classifying pixels (or individual tree objects) that are dead, sick, or healthy  according to the plantStatus classes provided by NEON data.

### Mentors
* @MarconiS
* @henrysenyondo
* @ethanwhite