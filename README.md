# drug-activity-prediction

### Description
A machine learning app that predicts whether a given chemical compound is likely to inhibit molecule beta-secratase-1 (BACE-1) as a potential treatment for Alzheimer's disease using GNNs.

## Foreword

Amyloid precursor protein (APP) is highly abundant in the neuronal membrane, and is the precursor to amyloid plaque, whose buildup causes Alzheimer's disease. Enzymes alpha-secretase and beta-secratase will cleave APP into peptide fragments. Alpha-secratase cleaves APP into nontoxic p3 fragments, but beta-secretase will cleave APP into Abeta40 and Abeta42 fragments, which are toxic and cause misfolded aggregations that form plaques inside the brain, causing Alzheimer's disease. Studies show that introducing an inhibitor that reduces the activity of BACE-1 will prevent the formation of these toxic fragments and thus reduce the risk of Alzheimer's disease.

In this project, the degree of inhibition will be measured using the IC50 threshold: the concentration of molecule required to inhibit a biological process by 50%. 
- Lower IC50 = greater inhibition
- Higher IC50 = lower inhibition

Molecules will be input using the Simplified Molecular Input Line Entry System (SMILES), which represents a molecule as a string of characters.

Sources: 
BCH3052, University of Monash