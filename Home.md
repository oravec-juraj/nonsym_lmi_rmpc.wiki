# Quasi-Non_Symmetric Input and Output Constraints in LMI-based Robust MPC 

This repository provides the supports for the paper *Quasi-Non_Symmetric Input and Output Constraints in LMI-based Robust MPC* written by [Juraj Oravec](https://www.kirp.chtf.stuba.sk/~oravec/index.phtml?&show_id=3&part=1&lang=sk&person_id=306645&lang=en), [Michal Kvasnica](https://www.kirp.chtf.stuba.sk/~kvasnica/index.phtml?&show_id=3&part=1&lang=sk&person_id=406210&lang=en), and [Monika Bakošová](https://www.kirp.chtf.stuba.sk/index.php?menu=2&submenu=0&part=1&show_id=3&person_id=401609&lang=en). The [paper](http://www.sciencedirect.com/science/article/pii/S2405896317322772) was published at [IFAC World Congress 2017 in Toulouse, France](https://www.ifac2017.org/). 

## Citation:

When you use the results of our research, please use the citation: 

[Juraj Oravec – Michal Kvasnica – Monika Bakošová: Quasi-Non-Symmetric Input and Output Constraints in LMI-based Robust MPC. Preprints of the 20th IFAC World Congress, Toulouse, France, pp. 11829–11834, 2017.](http://www.sciencedirect.com/science/article/pii/S2405896317322772)

BibTeX entry for use in LATEX with \usepackage{url}:

>@inproceedings{mup,

>author = {Oravec, J. and Kvasnica, M. and Bako\v{s}ov\'a, M.},

>title = {Quasi-Non-Symmetric Input and Output Constraints in LMI-based Robust MPC},

>booktitle = {Preprints of the 20th IFAC World Congress},

>year = {2017},

>pages = {11829--11834},

>address = {Toulouse, France},

> doi = {10.1016/j.ifacol.2017.08.1671},

>url = {https://github.com/oravec-juraj/nonsym_lmi_rmpc},

>}


## MATLAB Implementation

We have implemented the proposed algorithm to demonstrate the efficiency of the approach. 
The implementation is based on [MUP](https://bitbucket.org/oravec/mup/wiki/Home) toolbox and requires [YALMIP](http://users.isy.liu.se/johanl/yalmip/) toolbox and SDP solver (recommended SDP solvers are [MOSEK](https://www.mosek.com/) or [SeDuMi](http://sedumi.ie.lehigh.edu/)). We recommend to use [tbxManager](http://www.tbxmanager.com/) to download YALMIP and SeDuMi in comfortable way.

To run the numerical example of quasi-non-symmetric LMI-based robust MPC design download the package [rmpc_nonsym.zip](https://bitbucket.org/oravec/nonsym_lmi_rmpc/downloads/rmpc_nonsym.zip), extract the archive and set the path in MATLAB into the directory *rmpc_nonsym*. Then just type in MATLAB:

```
rmpc_nonsym demo
```

For further assistance contact Juraj Oravec by E-mail: *juraj.oravec@stuba.sk*