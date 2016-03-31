# Welcome to the systeMHC wiki!

## Brief description of workflow:

* input are mzXML files from Pride which where analysed as part of the [eLife](http://elifesciences.org/content/early/2015/07/08/eLife.07661) paper. Priority = MHC class I peptides (not class II from Mtb mzXML files).
* Annotation of mzXML files including IEDB metadata
* 2-3 search engines: comet, myrimatch, (msgf+) for identification of MHC peptides from centroided MS/MS data.
* TPP - peptide prophet and iprophet for rescoring and fdr estimation
* [NetMHCcons 1.1](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?netMHCcons) for filtering/verification and annotation of identified peptides
* recomputation of the fdr for verified peptides
* spectrast for swath library creation
* Data visualization (heat map (see figure 2 in eLife) and distribution of predicted HLA binding affinities (see Figure 2—figure supplement 4 and Figure 2—figure supplement 5; other visualization tools are optional)
* Create a R/Bioconductor package and/or an open source graphical user interface 
* Validation using a new HLA peptidomics dataset (Buffy samples acquired in Tübingen; data stored in OpenBis)
* Build the database, design website and implementation (www.systemhcatlas.org)
* Publication

The workflow is implemented using the [applicake plumbing toolkiet](https://github.com/applicake-tools)

Open questions : 
* how does the output of the workflow looks like:
    - meta information about sample
    - annotation of the identified peptides

## Sample input and output

* [sample input metadata](https://github.com/SysteMHC/systeMHC/blob/master/documentation/input_v2.txt)
* [sample output](https://github.com/SysteMHC/systeMHC/blob/master/documentation/output_2.txt)

## getting all the required code

    sudo apt-get install git

    git clone https://github.com/systemhc/systemhc
    git clone https://github.com/SysteMHC/SysteMHC_Binaries
    git clone https://github.com/SysteMHC/RnetMHC
    git clone https://github.com/SysteMHC/SysteMHC_Data
    git clone https://github.com/applicake-tools/applicake
    git clone https://github.com/applicake-tools/toolscake


at a later stage we might use git [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

## Related projects:

[applicake](https://github.com/applicake-tools)

![aboutSystemMHC](https://github.com/SysteMHC/systeMHC/blob/master/blobs/images/MainDiagram.jpg)

![dataRepresentation](https://github.com/SysteMHC/systeMHC/blob/master/blobs/images/NoteSysteMHC.png)


## Related projects

[immuneepitope](http://tools.immuneepitope.org/main/)

[iedb](http://www.iedb.org/result_v3.php?cookie_id=af321f)


