# Nonparametric Background Subtraction using Kernel Density Estimation
## KDE Background Subtraction


In video surveillance systems, stationary cameras are typically used to monitor activities at outdoor or indoor sites. Since the cameras are stationary, the detection of moving objects can be achieved by comparing each new frame with a representation of the scene background. This process is called background subtraction and the scene representation is called the background model. Typically, background subtraction forms the first stage in automated visual surveillance systems. Results from background subtraction are used for further processing, such as tracking targets and understanding events.

First introduced in 2000, Nonparametric Background Subtraction using KDE became one of the fundamental and widely used algorithms for background subtraction, specially for outdoor scenarios. The model keeps a sample of intensity values for each pixel in the image and uses this sample to estimate the probability density function of the pixel intensity. The density function is estimated using kernel density estimation technique. Since this approach is quite general, the model can approximate any distribution for the pixel intensity without any assumptions about the underlying distribution shape. The model can handle situations where the background of the scene is cluttered and not completely static but contains small motions that are due to moving tree branches and bushes. The model is updated continuously and therefore adapts to changes in the scene background. The approach runs in real-time.

Details of the algorithm can be accessed at this page: [NPBG subtraction page ](https://www.cs.rutgers.edu/~elgammal/Research/BGS/research_bgs.htm)

Citation:
Elgammal, Ahmed, David Harwood, and Larry Davis. "Non-parametric model for background subtraction." European conference on computer vision. Springer Berlin Heidelberg, 2000.

Bibtex

@inproceedings{elgammal2000non,
  title={Non-parametric model for background subtraction},
  author={Elgammal, Ahmed and Harwood, David and Davis, Larry},
  booktitle={European conference on computer vision},
  pages={751--767},
  year={2000},
  organization={Springer}
}

