# Neural posterior estimation of contemporary genetic effective population size ($N_{e}$)
Andrew T. Jones
2026-12-01

## Introduction

Ne background and why this is needed

explain roughly how NPE works

## Methods

### Neural Network Designs

#### Single Sample

overview

nice diagram (mermaid?)

#### Multiple Samples

Plan I

Plan II

Just leave off cross sample relatedness

where differs from single sample

nice diagram mermaid?

### Training Simulations

#### Unlinked Loci

#### Linked Loci

#### Priors

#### Nuisance Parameters

missing data, founder freqencies, sample size ranges,

### Simulated Test Populations

### Estimates and Comparisons with other methods

## Results

### Neural Network Training and Performance

### Simulated Single Sample Data

    ℹ example.gen: simulating.
    ℹ example.gen: training.
    ✔ example.gen: trained in 10 min 3 s (1504 steps; kept the best network, loss
      0.461).

    Warning in NeuralNe::estimate_ne(): example.gen: training reached max_time before its loss levelled off: allowing
    more may make the estimate more precise

![Simple example with Ne=100, S=50, L=200
(SNPs)](figures/test_plot-1.png)

![Posterior for Simple example with Ne=100, S=50, L=200
(SNPs)](figures/test_plot2-1.png)

compare with OneSamp and LDNe

### Simulated Multiple Sample Data

Compare with temporal and ComboNe

### Example with real data

island foxes?

## Discussion

limitations

how to install software

potential to make simulations more complicated age structure etc

cliffhanger for paper II

## Acknowledgments

Probably need to mention AI help with writing software, will say in the
git repo anyway but should also be maximally transparent.

References is just everthing in the bib file for now.

## References

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-ba2016" class="csl-entry">

Ba, Jimmy Lei, Jamie Ryan Kiros, and Geoffrey E. Hinton. 2016. *Layer
Normalization*. <https://arxiv.org/abs/1607.06450>.

</div>

<div id="ref-balding1995" class="csl-entry">

Balding, David J., and Richard A. Nichols. 1995. “A Method for
Quantifying Differentiation Between Populations at Multi-Allelic Loci
and Its Implications for Investigating Identity and Paternity.”
*Genetica* 96 (1-2): 3–12. <https://doi.org/10.1007/BF01441146>.

</div>

<div id="ref-baumdicker2022" class="csl-entry">

Baumdicker, Franz, Gertjan Bisschop, Daniel Goldstein, et al. 2022.
“Efficient Ancestry and Mutation Simulation with Msprime 1.0.”
*Genetics* 220 (3): iyab229. <https://doi.org/10.1093/genetics/iyab229>.

</div>

<div id="ref-bishop1994" class="csl-entry">

Bishop, Christopher M. 1994. *Mixture Density Networks*. NCRG/94/004.
Neural Computing Research Group, Aston University.

</div>

<div id="ref-cook2006" class="csl-entry">

Cook, Samantha R., Andrew Gelman, and Donald B. Rubin. 2006. “Validation
of Software for Bayesian Models Using Posterior Quantiles.” *Journal of
Computational and Graphical Statistics* 15 (3): 675–92.
<https://doi.org/10.1198/106186006X136976>.

</div>

<div id="ref-crow1988" class="csl-entry">

Crow, James F., and Carter Denniston. 1988. “Inbreeding and Variance
Effective Population Numbers.” *Evolution* 42 (3): 482–95.
<https://doi.org/10.1111/j.1558-5646.1988.tb04154.x>.

</div>

<div id="ref-neestimator2017" class="csl-entry">

<span class="nocase">Do, Chi et al.</span> 2017. *NeEstimator V2.1:
Documents Shipped with the Program ("Ne Calculations", "on Burrows
Coefficients", "Implementation of Jackknife Process on Samples", and the
Help File)*.

</div>

<div id="ref-do2014" class="csl-entry">

Do, C., R. S. Waples, D. Peel, G. M. Macbeth, B. J. Tillett, and J. R.
Ovenden. 2014. “NeEstimator V2: Re-Implementation of Software for the
Estimation of Contemporary Effective Population Size (Ne) from Genetic
Data.” *Molecular Ecology Resources* 14 (1): 209–14.
<https://doi.org/10.1111/1755-0998.12157>.

</div>

<div id="ref-elfwing2018" class="csl-entry">

Elfwing, Stefan, Eiji Uchibe, and Kenji Doya. 2018. “Sigmoid-Weighted
Linear Units for Neural Network Function Approximation in Reinforcement
Learning.” *Neural Networks* 107: 3–11.
<https://doi.org/10.1016/j.neunet.2017.12.012>.

</div>

<div id="ref-ewens1979" class="csl-entry">

Ewens, Warren J. 1979. *Mathematical Population Genetics*.
Springer-Verlag, Berlin.

</div>

<div id="ref-fu1995" class="csl-entry">

Fu, Yun-Xin. 1995. “Statistical Properties of Segregating Sites.”
*Theoretical Population Biology* 48 (2): 172–97.
<https://doi.org/10.1006/tpbi.1995.1025>.

</div>

<div id="ref-haldane1919" class="csl-entry">

Haldane, J. B. S. 1919. “The Combination of Linkage Values, and the
Calculation of Distances Between the Loci of Linked Factors.” *Journal
of Genetics* 8 (4): 299–309.

</div>

<div id="ref-haller2019" class="csl-entry">

Haller, Benjamin C., Jared Galloway, Jerome Kelleher, Philipp W. Messer,
and Peter L. Ralph. 2019. “Tree-Sequence Recording in SLiM Opens New
Horizons for Forward-Time Simulation of Whole Genomes.” *Molecular
Ecology Resources* 19 (2): 552–66.
<https://doi.org/10.1111/1755-0998.12968>.

</div>

<div id="ref-hendrycks2016" class="csl-entry">

Hendrycks, Dan, and Kevin Gimpel. 2016. *Gaussian Error Linear Units
(GELUs)*. <https://arxiv.org/abs/1606.08415>.

</div>

<div id="ref-hill1972" class="csl-entry">

Hill, William G. 1972. “Effective Size of Populations with Overlapping
Generations.” *Theoretical Population Biology* 3 (3): 278–89.
<https://doi.org/10.1016/0040-5809(72)90004-4>.

</div>

<div id="ref-hill1981" class="csl-entry">

Hill, William G. 1981. “Estimation of Effective Population Size from
Data on Linkage Disequilibrium.” *Genetical Research* 38 (3): 209–16.
<https://doi.org/10.1017/s0016672300020553>.

</div>

<div id="ref-hong2024" class="csl-entry">

Hong, Aaron, Rebecca G. Cheek, Suhashi Nihara De Silva, et al. 2024.
“ONeSAMP 3.0: Estimation of Effective Population Size via Single
Nucleotide Polymorphism Data from One Population.” *G3: Genes, Genomes,
Genetics* 14 (10): jkae153. <https://doi.org/10.1093/g3journal/jkae153>.

</div>

<div id="ref-ldneci" class="csl-entry">

Jones, Andrew T. 2017. *LDNe_CI: R Code for Confidence Intervals of the
Linkage Disequilibrium Method*.
<https://github.com/andrewthomasjones/LDNe_CI>.

</div>

<div id="ref-jones2016" class="csl-entry">

Jones, Andrew T., Jennifer R. Ovenden, and You-Gan Wang. 2016. “Improved
Confidence Intervals for the Linkage Disequilibrium Method for
Estimating Effective Population Size.” *Heredity* 117 (4): 217–23.
<https://doi.org/10.1038/hdy.2016.19>.

</div>

<div id="ref-jorde2007" class="csl-entry">

Jorde, Per Erik, and Nils Ryman. 2007. “Unbiased Estimator for Genetic
Drift and Effective Population Size.” *Genetics* 177 (2): 927–35.
<https://doi.org/10.1534/genetics.107.075481>.

</div>

<div id="ref-loshchilov2019" class="csl-entry">

Loshchilov, Ilya, and Frank Hutter. 2019. “Decoupled Weight Decay
Regularization.” *International Conference on Learning Representations*.

</div>

<div id="ref-min2026" class="csl-entry">

Min, Jiseon, Yuxin Ning, Nathaniel S. Pope, Franz Baumdicker, and Andrew
D. Kern. 2026. “Neural Posterior Estimation for Population Genetics.”
*Genetics* 233 (3): iyag107. <https://doi.org/10.1093/genetics/iyag107>.

</div>

<div id="ref-nei1978" class="csl-entry">

Nei, Masatoshi. 1978. “Estimation of Average Heterozygosity and Genetic
Distance from a Small Number of Individuals.” *Genetics* 89 (3): 583–90.
<https://doi.org/10.1093/genetics/89.3.583>.

</div>

<div id="ref-nei1981" class="csl-entry">

Nei, Masatoshi, and Fumio Tajima. 1981. “Genetic Drift and Estimation of
Effective Population Size.” *Genetics* 98 (3): 625–40.
<https://doi.org/10.1093/genetics/98.3.625>.

</div>

<div id="ref-nelson2020" class="csl-entry">

Nelson, Dominic, Jerome Kelleher, Aaron P. Ragsdale, Claudia Moreau, Gil
McVean, and Simon Gravel. 2020. “Accounting for Long-Range Correlations
in Genome-Wide Simulations of Large Cohorts.” *PLOS Genetics* 16 (5):
e1008619. <https://doi.org/10.1371/journal.pgen.1008619>.

</div>

<div id="ref-ohta1973" class="csl-entry">

Ohta, Tomoko, and Motoo Kimura. 1973. “A Model of Mutation Appropriate
to Estimate the Number of Electrophoretically Detectable Alleles in a
Finite Population.” *Genetical Research* 22 (2): 201–4.
<https://doi.org/10.1017/s0016672300012994>.

</div>

<div id="ref-papamakarios2016" class="csl-entry">

Papamakarios, George, and Iain Murray. 2016. “Fast Epsilon-Free
Inference of Simulation Models with Bayesian Conditional Density
Estimation.” *Advances in Neural Information Processing Systems 29*.

</div>

<div id="ref-pascanu2013" class="csl-entry">

Pascanu, Razvan, Tomas Mikolov, and Yoshua Bengio. 2013. “On the
Difficulty of Training Recurrent Neural Networks.” *Proceedings of the
30th International Conference on Machine Learning*, JMLR: w&CP, vol. 28:
1310–18.

</div>

<div id="ref-patterson2006" class="csl-entry">

Patterson, Nick, Alkes L. Price, and David Reich. 2006. “Population
Structure and Eigenanalysis.” *PLOS Genetics* 2 (12): e190.
<https://doi.org/10.1371/journal.pgen.0020190>.

</div>

<div id="ref-peel2013" class="csl-entry">

Peel, D., R. S. Waples, G. M. Macbeth, C. Do, and J. R. Ovenden. 2013.
“Accounting for Missing Data in the Estimation of Contemporary Genetic
Effective Population Size (Ne).” *Molecular Ecology Resources* 13 (2):
243–53. <https://doi.org/10.1111/1755-0998.12049>.

</div>

<div id="ref-reeves2016" class="csl-entry">

Reeves, Patrick A., Cheryl L. Bowker, Christa E. Fettig, Luke R.
Tembrock, and Christopher M. Richards. 2016. “Effect of Error and
Missing Data on Population Structure Inference Using Microsatellite
Data.” *bioRxiv*, ahead of print. <https://doi.org/10.1101/080630>.

</div>

<div id="ref-rousset2008" class="csl-entry">

Rousset, François. 2008. “Genepop’007: A Complete Re-Implementation of
the Genepop Software for Windows and Linux.” *Molecular Ecology
Resources* 8 (1): 103–6.
<https://doi.org/10.1111/j.1471-8286.2007.01931.x>.

</div>

<div id="ref-tallmon2008" class="csl-entry">

Tallmon, David A., Ally Koyuk, Gordon Luikart, and Mark A. Beaumont.
2008. “ONeSAMP: A Program to Estimate Effective Population Size Using
Approximate Bayesian Computation.” *Molecular Ecology Resources* 8 (2):
299–301. <https://doi.org/10.1111/j.1471-8286.2007.01997.x>.

</div>

<div id="ref-tallmon2004" class="csl-entry">

Tallmon, David A., Gordon Luikart, and Mark A. Beaumont. 2004.
“Comparative Evaluation of a New Effective Population Size Estimator
Based on Approximate Bayesian Computation.” *Genetics* 167 (2): 977–88.
<https://doi.org/10.1534/genetics.103.026146>.

</div>

<div id="ref-vanraden2008" class="csl-entry">

VanRaden, Paul M. 2008. “Efficient Methods to Compute Genomic
Predictions.” *Journal of Dairy Science* 91 (11): 4414–23.
<https://doi.org/10.3168/jds.2007-0980>.

</div>

<div id="ref-wakeley2012" class="csl-entry">

Wakeley, John, Léandra King, Bobbi S. Low, and Sohini Ramachandran.
2012. “Gene Genealogies Within a Fixed Pedigree, and the Robustness of
<span class="nocase">Kingman’s</span> Coalescent.” *Genetics* 190 (4):
1433–45. <https://doi.org/10.1534/genetics.111.135574>.

</div>

<div id="ref-wang2024" class="csl-entry">

Wang, Zijian, Jan Hasenauer, and Yannik Schälte. 2024. “Missing Data in
Amortized Simulation-Based Neural Posterior Estimation.” *PLOS
Computational Biology* 20 (6): e1012184.
<https://doi.org/10.1371/journal.pcbi.1012184>.

</div>

<div id="ref-waples1989" class="csl-entry">

Waples, Robin S. 1989. “A Generalized Approach for Estimating Effective
Population Size from Temporal Changes in Allele Frequency.” *Genetics*
121 (2): 379–91. <https://doi.org/10.1093/genetics/121.2.379>.

</div>

<div id="ref-waples2005" class="csl-entry">

Waples, Robin S. 2005. “Genetic Estimates of Contemporary Effective
Population Size: To What Time Periods Do the Estimates Apply?”
*Molecular Ecology* 14 (11): 3335–52.
<https://doi.org/10.1111/j.1365-294X.2005.02673.x>.

</div>

<div id="ref-waples2006" class="csl-entry">

Waples, Robin S. 2006. “A Bias Correction for Estimates of Effective
Population Size Based on Linkage Disequilibrium at Unlinked Gene
Loci\*.” *Conservation Genetics* 7 (2): 167–84.
<https://doi.org/10.1007/s10592-005-9100-y>.

</div>

<div id="ref-waples2024" class="csl-entry">

Waples, Robin S. 2024. “Practical Application of the Linkage
Disequilibrium Method for Estimating Contemporary Effective Population
Size: A Review.” *Molecular Ecology Resources* 24 (1): e13879.
<https://doi.org/10.1111/1755-0998.13879>.

</div>

<div id="ref-waples2026" class="csl-entry">

Waples, Robin S. 2026. “Combining Multiple Genetic Estimates of Ne.”
*Molecular Ecology Resources* 26 (3): e70114.
<https://doi.org/10.1111/1755-0998.70114>.

</div>

<div id="ref-waples2010" class="csl-entry">

Waples, Robin S., and Chi Do. 2010. “Linkage Disequilibrium Estimates of
Contemporary Ne Using Highly Variable Genetic Markers: A Largely
Untapped Resource for Applied Conservation and Evolution.” *Evolutionary
Applications* 3 (3): 244–62.
<https://doi.org/10.1111/j.1752-4571.2009.00104.x>.

</div>

<div id="ref-waples2011" class="csl-entry">

Waples, Robin S., and Phillip R. England. 2011. “Estimating Contemporary
Effective Population Size on the Basis of Linkage Disequilibrium in the
Face of Migration.” *Genetics* 189 (2): 633–44.
<https://doi.org/10.1534/genetics.111.132233>.

</div>

<div id="ref-waples2009" class="csl-entry">

Waples, Robin S., and James R. Faulkner. 2009. “Modelling Evolutionary
Processes in Small Populations: Not as Ideal as You Think.” *Molecular
Ecology* 18 (9): 1834–47.
<https://doi.org/10.1111/j.1365-294x.2009.04157.x>.

</div>

<div id="ref-waples2022" class="csl-entry">

Waples, Robin S., Ryan K. Waples, and Eric J. Ward. 2022.
“Pseudoreplication in Genomic-Scale Data Sets.” *Molecular Ecology
Resources* 22 (2): 503–18. <https://doi.org/10.1111/1755-0998.13482>.

</div>

<div id="ref-waples2016" class="csl-entry">

Waples, Ryan K., Wesley A. Larson, and Robin S. Waples. 2016.
“Estimating Contemporary Effective Population Size in Non-Model Species
Using Linkage Disequilibrium Across Thousands of Loci.” *Heredity* 117
(4): 233–40. <https://doi.org/10.1038/hdy.2016.60>.

</div>

<div id="ref-weir1979" class="csl-entry">

Weir, Bruce S. 1979. “Inferences about Linkage Disequilibrium.”
*Biometrics* 35 (1): 235–54. <https://doi.org/10.2307/2529947>.

</div>

<div id="ref-wright1931" class="csl-entry">

Wright, Sewall. 1931. “Evolution in Mendelian Populations.” *Genetics*
16 (2): 97–159. <https://doi.org/10.1093/genetics/16.2.97>.

</div>

<div id="ref-yi2022" class="csl-entry">

Yi, Xueling, and Emily K. Latch. 2022. “Nonrandom Missing Data Can Bias
Principal Component Analysis Inference of Population Genetic Structure.”
*Molecular Ecology Resources* 22 (2): 602–11.
<https://doi.org/10.1111/1755-0998.13498>.

</div>

<div id="ref-zaheer2017" class="csl-entry">

Zaheer, Manzil, Satwik Kottur, Siamak Ravanbakhsh, Barnabás Póczos,
Ruslan Salakhutdinov, and Alexander J. Smola. 2017. “Deep Sets.”
*Advances in Neural Information Processing Systems 30*.

</div>

</div>
