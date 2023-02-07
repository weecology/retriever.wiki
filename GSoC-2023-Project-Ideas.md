**Please ask questions through issues on the respective project's repo.** 

Tags available @henrykironde, @MarconiS, @bw4sz, @juniperlsimonis, @ethanwhite, 

* Preferred names `(Henry, Sergio, Ben, Juniper, Ethan)`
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

## portalcasting: Implement Ecological Forecasting Initiative schema for forecast output and metadata artifacts

The portalcasting package provides a model development, deployment, and evaluation system for forecasting how ecological systems change through time, with a focus on a widely used long-term study of mammal population and community dynamics, the [Portal Project](https://portal.weecology.org/). The goal of this project is to implement a new output standard for sharing and archiving the forecasting artifacts using the Ecological Forecasting Initiative community conventions for forecast file formats, forecast metadata, and forecast archiving. The EFI community conventions specification is defined in the article https://doi.org/10.32942/osf.io/9dgtq. The project will involve multiple open source code bases and an open data repository. 

Source Code: https://github.com/weecology/portalPredictions

Associated Code: https://github.com/weecology/portalcasting, https://github.com/weecology/portalr, https://github.com/weecology/PortalData

#### Degree of difficulty
* Intermediate, long (350 hours)

#### Skills:

* R
* git/GitHub

#### Expected outcomes

* Formal EFI specified format for forecast output files, forecast metadata, input and forecasted variables.

### Mentors
* @henrysenyondo
* @ethanwhite


## Multi-class training and prediction in DeepForest

#### Approach
DeepForest is an open source Python package for detecting trees (and other organisms) in remote sensing (RGB) imagery from airplanes and drones. The underlying model structure allows for classification as well as detection, allowing DeepForest to be used for identifying trees to species or distinguishing between alive and dead trees, but support for the multi-class aspects of the package need further development. This project would involve a combination of software engineering to improve the UI for working with multi-class models and developing models that are pre-trained to provide features that are useful for transfer learning for species classification and alive/dead classification.

Source Code: https://github.com/weecology/DeepForest

#### Degree of difficulty
* Intermediate, long (350 hours)
#### Skills:

* Python
* Deep learning using Pytorch
* git/GitHub

#### Expected outcomes
* An improved UI for working with multi-class models and developing models that are pre-trained to provide features that are useful for transfer learning for species classification and alive/dead classification.
### Mentors
* @henrysenyondo
* @MarconiS
* @bw4sz
* @ethanwhite


## High-performance parallel computing for model fitting and prediction in Portalcasting
#### Approach
Portalcasting is an open source R package that supports ecological forecasting of biodiversity for a long-term ecological research program that has been studying desert biodiversity for 45 years. The package provides automated data integration and modular models to produce forecasts for a range of ecological outcomes. While the forecasting system makes large numbers of forecasts it currently does this sequentially instead of in parallel. This project would involve the parallelization of the code base to allow for running on multiple cores both on individual machines and HPCs.

Source Code: https://github.com/weecology/portalcasting

#### Degree of difficulty
* Intermediate, short (175 hours)

#### Skills:
* R
* Parallel programming for embarrassingly parallel problems (i.e., the simple end of parallel programming)
* git/GitHub

#### Expected outcomes
* A parallelized program which will reduce the runtime.
### Mentors

* @henrysenyondo
* @juniperlsimonis
* @ethanwhite


