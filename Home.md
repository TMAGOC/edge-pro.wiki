# EDGE-pro<br>Prokaryotic transcriptome analysis system

## About EDGE-pro

**EDGE-pro** (**E**stimated **D**egree of **G**ene **E**xpression in **PRO**karyotes) is an
efficient software system to estimate gene expression levels in prokaryotic genomes from RNA-seq
data. EDGE-pro uses Bowtie2 for alignment and then estimates expression directly from the alignment
results.  
  
EDGE-pro includes routines to assign reads aligning to overlapping gene regions accurately. 15% or
more of bacterial genes overlap other genes, making this a significant problem for bacterial
RNA-seq, one that is generally ignored by programs designed for eukaryotic RNA-seq experiments.    

## Obtaining the Software

This software is 
<a href="https://opensource.org/">OSI Certified Open Source Software<img src="https://upload.wikimedia.org/wikipedia/commons/c/c0/Osi_standard_logo.png" alt="OSI Approved" width="60"></a>
   
Click to [download the EDGE-pro software (v1.3.1)](ftp://ftp.ccb.jhu.edu/pub/software/EDGE-pro/EDGE_pro_v1.3.1.tar.gz) (Released 05/31/2013)   
   
To extract the files to the current directory type  
```   
tar -vxf EDGE_pro_v1.3.1.tar.gz
```
       
The software was developed and tested on a Linux x86_64 system. Instructions for other platforms are provided in the [MANUAL](MANUAL).  
   
## Questions/Comments/Requests

Send an e-mail to [edge.comments@gmail.com](mailto:edge.comments@gmail.com).    
   
## References

Please reference our paper:  
T. Magoc, D. Wood, and S.L. Salzberg. 
[EDGE-pro: Estimated Degree of Gene Expression in Prokaryotic Genomes](https://www.la-press.com/edge-pro-estimated-degree-of-gene-expression-in-prokaryotic-genomes-article-a3586-abstract).
Evolutionary Bioinformatics vol.9, pp.127-136, 2013.    
   
## Funding

This work is supported in part by NIH grants R01-LM006845-S, R01-HG006677, and R01-HG006102 to S.L. Salzberg.
