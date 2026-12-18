# APT4NextGenBCI v0.1: Adoption Prediction Tool for NextGen Bundled Crop Insurance [IN PROGRESS]
APT4NextGenBCI is an Adoption Prediction Toolbox for Next Gen Bundled crop insurance products. It combines risk metrics (from crop simulation models, agronomic trials, surveys, and climate data) with readily available demographic and farm level survey data to predict whether particular features of agricultural practices and insurance products can be bundled to increase adoption.

The advantage of the tool is that it can be used in data limited environments in that one needs only industry level features of insurance products and long term experimental trial estimates from even one location. These are then matched to farmer characteristics from separate survey datasets. 

## The integrated bundling and adoption tool

It relies on a differentiated demand modeling approach. This approach has been commonly used in industrial organization literature to evaluate the bundling potential and demand for new vehicle market (minivans by Petrin 2002), online newspapers (Gentkzow 2007) and multi-channel television (Crawford et al 2012).  Figure below shows the APT4NextGenBCI framework. One starts by defining characteristics of the agricultural technologies to be bundled. This involves computing risk metrics of the technologies including the relationship to shocks (through copula). One then studies the existing crop insurance market to identify features of the current products. Combining these with demographic data in each market (e.g., district), one can then estimate the effects of each characteristic as interacted with farmer demographics to predict adoption of each of the bundle of agricultural technologies and insurance bundles. 

For new hypothetical bundles, their characteristics can then be used to predict whether these would penetrate the market. 

![Visualization tool](APT_Diagram.png)

# Steps 

## Step 1: Assess plausible adoption pathways for sustainable agricultural technology and insurance products
Using existing adoption surveys and evidence on adoption pathways of the practices, one can compute the farm and farmer characteristics to segment the market and identify locations & farmers to target with a bundled product. 

## Step 2: Collate a database of agricultural technology risk related characteristics and crop insurance characteristics

One needs to collect characteristics of agricultural technologies to be bundled with crop insurance from long term experiments, panel data, literature and expert opinions. These characteristics include potential net returns, potential CV of net returns, conditional value at risk, and copula. One also needs to collect characteristics of crop insurance products from insurance companies.

## Step 3: Estimate a differentiated demand model using market level data on adoption
Using only market level data on the share of farming adopting each agricultural technology and the share of farmers adopting each crop insurance product, one can then combine this with farmer characteristics data from surveys, to estimate the effects of these features and farmer characteristics on the adoption of crop insurance bundles.

The supply side aspects of the market can be included as instrumental variables. 

## Step 4: Predict the bundling and adoption potential of bundles
Using the demand model, predict the bundling and adoption potential of the hypothetical bundles. 

# The Algorithm 
The algorithm is a contraction mapping GMM approach pioneered by Berry, Levinsohn and Pakes (BLP) in the industrial organization literature. The python package pyblp is used. The algorithm is in APT4NextGenBCI_Main_Model.py and APT4NextGenBCI_Main_Model.qmd. The data and code can also visualized the html file: APT4NextGenBCI_Main_Model.html

# Acknowledgements
We acknowledge financial support from the People of the United States through US Government support to global food security. We also acknowledge support from the Sustainable Farming program of the CGIAR. All errors are our own.

# References
Crawford, Gregory S., and Ali Yurukoglu. 2012. "The Welfare Effects of Bundling in Multichannel Television Markets." American Economic Review 102 (2): 643–85.
Doi: 10.1257/aer.102.2.643

Gentzkow, Matthew. 2007. "Valuing New Goods in a Model with Complementarity: Online Newspapers." American Economic Review 97 (3): 713–744. Doi: 10.1257/aer.97.3.713

Kuehne, G., Llewellyn, R., Pannell, D.J., Wilkinson, R., Dolling, P., Ouzman, J., and Ewing, M. 2017. "Predicting farmer uptake of new agricultural practices: A tool for research, extension and policy". Agricultural Systems 156: 115-125. Doi: 10.1016/j.agsy.2017.06.007. 

Petrin, A. 2002. "Quantifying the Benefits of New Products: The Case of the Minivan". Journal of Political Economy 110 (4). Doi: https://doi.org/10.1086/340779. 
