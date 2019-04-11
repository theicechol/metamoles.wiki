## Use Cases

**Basic**

**Train the regression/ML prior to deployment:** This use case begins when a developer inputs the PubChem ID of a molecule. This use case ends when the model has accessed all the training data. Components:

- Enzyme data collection
- Compound data collection
- Data generation for model
  * Comparisons
- Regression/ML selection
- Train the model with generated data

**Test the regression/ML:** This use case starts when a developer uses known information to test the reliability of the model. This case ends when the model meets a level of accuracy that is appropriate for deployment. Components:

- Trained model
- Withheld data

**Check for existing enzyme to create ending molecule:** This use case starts when a user inputs the PubChem ID of a molecule. This use case ends when the known enzymatic transformations are searched and a yes/no answer regarding the production of the compound with known enzymes is given. Components:

- User input ID
- Enzyme data collection
  * All enzyme reactions info
  * SMILES of products, etc
- Compound data collection
  * SMILES
- Comparison of input to known enzymatic products

**Search for promiscuous enzyme to create input molecule:** This use case starts when a user inputs the PubChem ID of a molecule with no enzymatic transformation into the Metamoles package. This use case ends when a prediction about an enzyme that could produce the input molecule is made. Components:

- User input ID
- Enzyme data collection
  * Promiscuous reactions info
  * SMILES of products, etc
- Compound data collection
  * SMILES
- Data generation for model
- Comparison of products for each enzyme
- Model output
  * Prediction
  * Quality of prediction

**Search for a pathway to create ending molecule:** This use case starts when a user inputs the PubChem ID of a starting and ending molecule into the Metamoles package. This use case ends when a prediction about a pathway of enzymes that could produce the ending molecule from the starting molecule is made. Components:

- User input (starting ID, ending ID)
- Enzyme data collection
- Promiscuous reactions info
  * SMILES
- Compound data collection
  * SMILES
- Data generation for model
  * Comparison of products for each enzyme
  * Comparison of pathways
- Model output
  * Prediction of pathway
  * Quality of pathway prediction


**Advanced**

- Real time search (calculate when called) versus recent update search (some data on hand)?
- Explore enzyme promiscuity (look at what’s happening in the background)
- Report experimental outcomes (positive and negative if people use our prediction)
- Offer different ML models or prediction methods (edited)
