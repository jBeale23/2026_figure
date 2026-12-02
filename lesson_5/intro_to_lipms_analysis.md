# Lesson 5: An Introduction to LiP-MS Analysis
---
## Objectives
 - Learn why Structural Proteomics can be Useful
 - Learn what LiP-MS is
 - Learn the Basics of LiP-MS Analysis via FLiPPR
---
### Updating the Repository
As with last week, we'll get started today by updating our local repository using the instructions from [lesson 1](../lesson_1/intro_to_stats.md).

---
### Why Structural Proteomics
After working with traditional abundance proteomics in lessons 3 and 4, you likely noticed that there were very few features which offered compelling explanations for what differentiates individuals with Schizophrenia from individuals without it. Similarly, Schizophrenia also lacks clear genetic markers which are broadly applicable for diagnosis and explaining variability in treatment response.<sup>1</sup> Similar patterns are observed in neurodegenerative illness, but such disorders are typically associated with a failure to maintain the healthy, folded form of proteins.<sup>2</sup>


Given the lack of clear genetic or protein abundance markers for these disorders and their associations with the accumulation of misfolded proteins, surveying the structure of these proteins may assist in identifying the underlying mechanistic pathways involved in disease progression. Structural proteomics techniques aim to do just that.


1. See [this paper from Gottesman and Shields](https://www.pnas.org/doi/abs/10.1073/pnas.58.1.199) for further reading on the genetics of schizophrenia.
2. See [this paper from Tarbox et. al.](https://www.science.org/doi/10.1126/sciadv.adt3778) for further reading on proteostasis loss with age, and [this paper from Nissley et. al.](https://pubmed.ncbi.nlm.nih.gov/35654797/) for further reading on the proteostasis network.

---
### What is LiP-MS?
Limited Proteolysis Mass Spectrometry (LiP-MS) is a structural proteomics technique which encodes information about the structure of proteins using short treatments with a sequence agnostic protease. This allows for proteome-wide assessment of structural changes between conditions.


#### How Does it Work?
Proteinase K (PK), a sequence agnostic protease, cuts proteins at any surface accessible region. The resulting fragments from this digestion are then digested again with Trypsin, a K/R specific protease, and then run via mass spectrometry.


Because of PK's lack of specificity and the subsequent digestion by Trypsin, any fragments which were cut by PK will have one termini which is a K or R, and one which is any other amino acid. As the only determinant of where PK cuts is surface accessibility, changes in protein structure, binding interactions, and surface modifications which are associated with a given condition will result in different abundances of these "Half-Tryptic" peptides. By determining if there have been significant changes in the abundance of these between conditions which have been treated with PK -- in the same way as we determined if there were abundance changes for standard mass spectrometry -- we can find instances where a structural alteration occurred in a protein.


#### What Does it Tell Us?
At a baseline, all LiP-MS tells us is that there was a change in surface accessibility in a protein, but from there we can ask further questions, such as:
- What pathways is the altered protein involved in?
- Where in the structure of the protein do we detect the change, and what does that tell us about what may be happening?
  - E.G. What does it mean if an alteration is occurring at the active site of an enzyme?
- What happens if we intentionally alter that protein in a model system? Do we reproduce the effects of the disorder we were studying?


For further reading on LiP-MS, see the original paper on it from the [Picotti Lab](https://www.nature.com/articles/nbt.2999).

---
### How Do We Analyze It?
Currently in the Fried lab, we typically analyze LiP-MS data using two pieces of software [FragPipe](https://github.com/Nesvilab/FragPipe) and [FLiPPR](https://pmc.ncbi.nlm.nih.gov/articles/PMC11590172/). FragPipe handles the process of searching through mass spectrometer outputs to identify what peptides are present in a given sample, while FLiPPR handles the downstream data analysis, largely using techniques which we discussed in lesson 2.


As FragPipe is quite computationally demanding, we'll work with data which has already been processed by it, and then load said data directly into FLiPPR.


1. To get started, open the `basic_flippr_study.ipynb` file in the `lesson_5` subdirectory of your local repository using Visual Studio Code.
2. Follow the instructions provided in the notebook until you reach the "Challenges" section, and then return here.

---
## Challenges
These are extra activities which shouldn't take you all that long, but will help reinforce some of the things we've practiced today. We'll discuss them during our next lesson, so don't worry if you aren't able to figure something out.
1. Run a new FLiPPR study across various `ion.max_missing_thresh` values to find the optimal and maximum values.
2. Commit the changes you've made to GitHub.
