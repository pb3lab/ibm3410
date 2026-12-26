# Cloud-based Tutorials on AI for Protein Design
### Institute for Biological and Medical Engineering [(IIBM)](http://iibm.uc.cl), Pontificia Universidad Catolica de Chile
### ANID – Millennium Science Initiative Program – Millennium Institute for Integrative Biology [(iBio)](http://ibio.cl)
##
## Introduction
This is an ever-evolving set of tutorials on AI for Protein Design to be executed over a **Google Colab** free cloud-computing environment.

These tutorials were created November 2025 and January 2026 as part of the **IBM3410 AI for Protein Design course** for full execution over Google Colab and remote accesibility via web browsers.

Each tutorial includes a brief introduction, installation instructions of the software to be used in each session and several programming, visualization and data analysis activities to be achieved during the tutorial. Some of the activities can be performed either using Colab or using the Terminal from Colab, for an experience that is closer to the use of command-line scripts for running these different software.

## Description of the Tutorials

The following is a brief description of each tutorial, along with the software used for each task:

### ColabFold (AF2/AF3/OF3) Tutorials

| Tutorial | Description                           | Software                                                        |
|--------|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Lab.01 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/af/AlphaFold2.ipynb) | Protein structure prediction using ColabFold with AF2 weights | AlphaFold2 [1], MMseqs2 [2], ColabFold [3] |
| Lab.02 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/af/AlphaFold3_of3.ipynb) | Protein structure prediction using ColabFold with AF3/OF3 weights | AlphaFold3 [4], OpenFold3 [5], MMseqs2 [2], ColabFold [3] |
| [Tutorial](https://github.com/pb3lab/ibm3410/blob/18963c5bdcce4aaf1fde400ddc81c1bf2c7d9194/tutorials/af/AFtutorial_MatiasMachado.pdf) | Tutorial on protein structure prediction using AF2 and AF3 | AlphaFold3 [4], OpenFold3 [5], MMseqs2 [2], ColabFold [3] |

### MPNN Tutorials

| Tutorial | Description                           | Software                                                        |
|--------|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Lab.01 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/mpnn/MPNN_full_redesign_test.ipynb) | Full Sequence Redesign of Natural Proteins with MPNN | AlphaFold2 [1], MMseqs2 [2], ColabFold [3], ProteinMPNN [6], LigandMPNN [7], SolubleMPNN [8] |
| Lab.02 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/mpnn/MPNN_native_enzyme_redesign.ipynb) | Native sequence redesign with MPNN and evolutionary information | AlphaFold2 [1], MMseqs2 [2], ColabFold [3], ProteinMPNN [6], LigandMPNN [7], SolubleMPNN [8] |

### RFDiffusion3 Tutorials

| Tutorial | Description                           | Software                                                        |
|--------|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Lab.01 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/rfd3/RFD3_unconditional_design.ipynb) | Unconditional *de novo* protein design with RFDiffusion3 | RFDiffusion3 [10], ProteinMPNN [6], LigandMPNN [7], SolubleMPNN [8], AlphaFold3 [4], OpenFold3 [5], Boltz-2 [11], RoseTTAFold3 [12], AtomWorks [12], 3dmol.js [13], Biotite [14], MMseqs2 [2], ColabFold [3] |
| Lab.02 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/rfd3/RFD3_unconditional_symmetry_design.ipynb) | Unconditional *de novo* symmetric protein design with RFDiffusion3 | RFDiffusion3 [10], ProteinMPNN [6], LigandMPNN [7], SolubleMPNN [8], AlphaFold3 [4], OpenFold3 [5], Boltz-2 [11], RoseTTAFold3 [12], AtomWorks [12], 3dmol.js [13], Biotite [14], MMseqs2 [2], ColabFold [3] |
| Lab.03 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/rfd3/RFD3_protein_binder_design.ipynb) | *De novo* protein binder design with RFDiffusion3 | RFDiffusion3 [10], ProteinMPNN [6], LigandMPNN [7], SolubleMPNN [8], AlphaFold3 [4], OpenFold3 [5], Boltz-2 [11], RoseTTAFold3 [12], AtomWorks [12], 3dmol.js [13], Biotite [14], MMseqs2 [2], ColabFold [3], biopython [15], py3Dmol [13], ipSAE [16], GEMMI [17] |
| Lab.04 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/rfd3/RFD3_protein_binder_design-hbond.ipynb) | *De novo* protein & protein-ligand binder design using h-bond conditioning with RFDiffusion3 | RFDiffusion3 [10], ProteinMPNN [6], LigandMPNN [7], SolubleMPNN [8], AlphaFold3 [4], OpenFold3 [5], Boltz-2 [11], RoseTTAFold3 [12], AtomWorks [12], 3dmol.js [13], Biotite [14], MMseqs2 [2], ColabFold [3], biopython [15], py3Dmol [13], ipSAE [16], GEMMI [17], HBPLUS [18] |
| Lab.05 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/rfd3/RFD3_glycoprotein_binder_design.ipynb) | *De novo* glycoprotein binder design with RFDiffusion3 | RFDiffusion3 [10], ProteinMPNN [6], LigandMPNN [7], SolubleMPNN [8], AlphaFold3 [4], OpenFold3 [5], Boltz-2 [11], RoseTTAFold3 [12], AtomWorks [12], 3dmol.js [13], Biotite [14], MMseqs2 [2], ColabFold [3], biopython [15], py3Dmol [13], ipSAE [16], GEMMI [17], HBPLUS [18] |
| Lab.06 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/rfd3/RFD3_glycoprotein_binder_design.ipynb) | *De novo* macrocycle design and macrocycle binder design with RFDiffusion3 | RFDiffusion3 [1], ProteinMPNN [2], LigandMPNN [3], SolubleMPNN [4], AfCycDesign [19], Boltz-2 [7], RoseTTAFold3 [8], AtomWorks [8], 3dmol.js [13], Biotite [14], MMseqs2 [2], ColabFold [3], biopython [15], py3Dmol [13], ipSAE [16], HBPLUS [17], GEMMI [19] |
| Lab.07 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/rfd3/RFD3_enzyme_design.ipynb) | *De novo* enzyme design with RFDiffusion3 | RFDiffusion3 [10], LigandMPNN [7], AlphaFold3 [4], OpenFold3 [5], Boltz-2 [11], RoseTTAFold3 [12], AtomWorks [12], 3dmol.js [13], Biotite [14], MMseqs2 [2], ColabFold [3], biopython [15], py3Dmol [13], GEMMI [17] |

## Hallucination Tutorials

| Tutorial | Description                           | Software                                                        |
|--------|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Lab.01 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pb3lab/ibm3410/blob/master/tutorials/hallucination/bindcraft.ipynb) | Design of different protein binder modalities with BindCraft2 | AlphaFold2 [1], ColabDesign [20], ProteinMPNN [6], HyperMPNN [21] |


## Authors and Contributors
- Cesar A. Ramirez-Sarmiento (Pontificia Universidad Católica de Chile)
- Max Beining (Leipzig University - Initial Colab Tutorials on RFDiffusion3)
- Sergey Ovchinnikov (MIT - Colab notebooks of AlphaFold2 and AlphaFold3/OpenFold3)
- David Nannemann (Rosetta Design Group LLC - Example enzyme design campaign with a serine hydrolase)
- Benjamin Fry (Harvard University – Initial notebook on MPNN redesign of natural proteins)
- Martin Pacesa (University of Zurich – Colab notebook of BindCraft2)

## Licensing / Weights
The AlphaFold3 model weights, available at the official [AlphaFold3 GitHub](https://github.com/google-deepmind/alphafold3), require requesting access directly from Google DeepMind under their [terms of use](https://github.com/google-deepmind/alphafold3/blob/main/WEIGHTS_TERMS_OF_USE.md). Foundry (RFDiffusion3/RoseTTaFold3/MPNN), ProteinMPNN, LigandMPNN, SolubleMPNN, LASErMPNN, OpenFold3, AlphaFold2 and Boltz-2 model weights are open-source and can be downloaded automatically for use.

## Funding
ANID FONDECYT Regular 1240205, ANID Millennium Science Initiative Program (ICN17_022)

## References
1. Jumper J, Evans R, Pritzel A, Green T, Figurnov M, Ronneberger O, Tunyasuvunakool K, Bates R, Žídek A, Potapenko A, Bridgland A, Meyer C, Kohl SAA, Ballard AJ, Cowie A, Romera-Paredes B, Nikolov S, Jain R, Adler J, Back T, Petersen S, Reiman D, Clancy E, Zielinski M, Steinegger M, Pacholska M, Berghammer T, Bodenstein S, Silver D, Vinyals O, Senior AW, Kavukcuoglu K, Kohli P, Hassabis D. Highly accurate protein structure prediction with AlphaFold. Nature. 2021;596(7873):583-589. doi: 10.1038/s41586-021-03819-2.
2. Steinegger M, Söding J. MMseqs2 enables sensitive protein sequence searching for the analysis of massive data sets. Nat Biotechnol. 2017;35(11):1026-1028. doi: 10.1038/nbt.3988.
3. Mirdita M, Schütze K, Moriwaki Y, Heo L, Ovchinnikov S, Steinegger M. ColabFold: making protein folding accessible to all. Nat Methods. 2022;19(6):679-682. doi: 10.1038/s41592-022-01488-1.
4. Abramson J, Adler J, Dunger J, Evans R, Green T, Pritzel A, Ronneberger O, Willmore L, Ballard AJ, Bambrick J, Bodenstein SW, Evans DA, Hung CC, O'Neill M, Reiman D, Tunyasuvunakool K, Wu Z, Žemgulytė A, Arvaniti E, Beattie C, Bertolli O, Bridgland A, Cherepanov A, Congreve M, Cowen-Rivers AI, Cowie A, Figurnov M, Fuchs FB, Gladman H, Jain R, Khan YA, Low CMR, Perlin K, Potapenko A, Savy P, Singh S, Stecula A, Thillaisundaram A, Tong C, Yakneen S, Zhong ED, Zielinski M, Žídek A, Bapst V, Kohli P, Jaderberg M, Hassabis D, Jumper JM. Accurate structure prediction of biomolecular interactions with AlphaFold 3. Nature. 2024;630(8016):493-500. doi: 10.1038/s41586-024-07487-w.
5. Ahdritz G, Bouatta N, Floristean C, Kadyan S, Xia Q, Gerecke W, O'Donnell TJ, Berenberg D, Fisk I, Zanichelli N, Zhang B, Nowaczynski A, Wang B, Stepniewska-Dziubinska MM, Zhang S, Ojewole A, Guney ME, Biderman S, Watkins AM, Ra S, Lorenzo PR, Nivon L, Weitzner B, Ban YA, Chen S, Zhang M, Li C, Song SL, He Y, Sorger PK, Mostaque E, Zhang Z, Bonneau R, AlQuraishi M. OpenFold: retraining AlphaFold2 yields new insights into its learning mechanisms and capacity for generalization. Nat Methods. 2024;21(8):1514-1524. doi: 10.1038/s41592-024-02272-z.
6. Dauparas J, Anishchenko I, Bennett N, Bai H, Ragotte RJ, Milles LF, Wicky BIM, Courbet A, de Haas RJ, Bethel N, Leung PJY, Huddy TF, Pellock S, Tischer D, Chan F, Koepnick B, Nguyen H, Kang A, Sankaran B, Bera AK, King NP, Baker D. Robust deep learning-based protein sequence design using ProteinMPNN. Science. 2022;378(6615):49-56. doi: 10.1126/science.add2187.
7. Dauparas J, Lee GR, Pecoraro R, An L, Anishchenko I, Glasscock C, Baker D. Atomic context-conditioned protein sequence design using LigandMPNN. Nat Methods. 2025;22(4):717-723. doi: 10.1038/s41592-025-02626-1.
8. Goverde CA, Pacesa M, Goldbach N, Dornfeld LJ, Balbi PEM, Georgeon S, Rosset S, Kapoor S, Choudhury J, Dauparas J, Schellhaas C, Kozlov S, Baker D, Ovchinnikov S, Vecchio AJ, Correia BE. Computational design of soluble and functional membrane protein analogues. Nature. 2024;631(8020):449-458. doi: 10.1038/s41586-024-07601-y.
9. Fry B, Slaw K, Polizzi NF. Zero-shot design of drug-binding proteins via neural iterative selection-expansion. Nature. 2026;656(8126):237-249. doi: 10.1038/s41586-026-10670-w.
10. Butcher J, Krishna R, Mitra R, Woodbury SM, Kim D, Brent RI, Li Y, Corley N, Favor A, Chen A, Kim PT, Funk J, Reinoso GB, Wu K, Muraishi A, Eisenach HE, Salike S, Mathis S, Thompson TR, Ruder A, Sehgal E, Kubaney A, Chen J, Politanska Y, Coventry B, Zhang O, Hardy FJ, Qiang B, Didi K, Kazman M, Schaaf LL, DiMaio F, Baker D. Atomic functional site scaffolding in biopolymers with RFdiffusion3. Science. 2026;eaeh2982. doi: 10.1126/science.aeh2982.
11. Passaro S, Corso G, Wohlwend J, Reveiz M, Thaler S, Somnath VR, Getz N, Portnoi T, Roy J, Stark H, Kwabi-Addo D, Beaini D, Jaakkola T, Barzilay R. Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction. bioRxiv. 2025;2025.06.14.659707. doi: 10.1101/2025.06.14.659707.
12. Corley N, Mathis S, Krishna R, Bauer MS, Thompson TR, Ahern W, Kazman MW, Brent RI, Didi K, Kubaney A, McHugh L, Nagle A, Favor A, Kshirsagar M, Sturmfels P, Li Y, Butcher J, Qiang B, Schaaf LL, Mitra R, Campbell K, Zhang O, Weissman R, Humphreys IR, Cong Q, Funk J, Sonthalia S, Liò P, Baker D, DiMaio F. Accelerating Biomolecular Modeling with AtomWorks and RF3. bioRxiv. 2025;2025.08.14.670328. doi: 10.1101/2025.08.14.670328.
13. Rego N, Koes D. 3Dmol.js: molecular visualization with WebGL. Bioinformatics. 2015;31(8):1322-4. doi: 10.1093/bioinformatics/btu829.
14. Kunzmann P, Müller TD, Greil M, Krumbach JH, Anter JM, Bauer D, Islam F, Hamacher K. Biotite: new tools for a versatile Python bioinformatics library. BMC Bioinformatics. 2023 Jun 5;24(1):236. doi: 10.1186/s12859-023-05345-6.
15. Cock PJ, Antao T, Chang JT, Chapman BA, Cox CJ, Dalke A, Friedberg I, Hamelryck T, Kauff F, Wilczynski B, de Hoon MJ. Biopython: freely available Python tools for computational molecular biology and bioinformatics. Bioinformatics. 2009;25(11):1422-3. doi: 10.1093/bioinformatics/btp163.
16. Dunbrack RL Jr. RēsipSAEloquunt: What's wrong with AlphaFold's ipTM score and how to fix it. bioRxiv. 2025;2025.02.10.637595. doi: 10.1101/2025.02.10.637595.
17. Wojdyr M. GEMMI: A library for structural biology. J Open Source Soft. 2022;7(73):4200, doi: 10.21105/joss.04200
18. McDonald IK, Thornton JM. Satisfying hydrogen bonding potential in proteins. J Mol Biol. 1994;238(5):777-93. doi: 10.1006/jmbi.1994.1334.
19. Rettie SA, Campbell KV, Bera AK, Kang A, Kozlov S, Bueso YF, De La Cruz J, Ahlrichs M, Cheng S, Gerben SR, Lamb M, Murray A, Adebomi V, Zhou G, DiMaio F, Ovchinnikov S, Bhardwaj G. Cyclic peptide structure prediction and design using AlphaFold2. Nat Commun. 2025;16(1):4730. doi: 10.1038/s41467-025-59940-7.
20. Ovchinnikov S. ColabDesign: Making Protein Design accessible to all via Google Colab!. https://github.com/sokrypton/ColabDesign
21. Ertelt M, Schlegel P, Beining M, Kaysser L, Meiler J, Schoeder CT. HyperMPNN – A general strategy to design thermostable proteins learned from hyperthermophiles. bioRxiv 2024;2024.11.26.625397. doi: 10.1101/2024.11.26.625397
