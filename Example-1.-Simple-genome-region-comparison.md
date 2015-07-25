In this example we will compare two ~50 Kb prophage regions from different _Salmonella_ genomes. The files needed for this example are in Easyfig_example1_files. (available to download from http://sourceforge.net/projects/easyfig/files/)

**_A: Comparison of two genomic regions._**

1. Launch Easyfig.

**LOAD ANNOTATION FILES:**

2. Click the Add feature file button immediately underneath the "Annotation files" box to navigate to the Easyfig_example1_files folder

3. Select the Newport_Gifsy.gbk file and click ( open )

4. Click the Add feature file button again

5. Select the LT2_Gifsy.gbk file in the Easyfig_example1_files folder and click ( open )

**LOAD BLAST COMPARISON FILE:**

6. Click the Add blast file (** …** ) immediately underneath "Blast files" box; navigate to the Easyfig_example1_files folder and select:

Newport_Gifsy1_v_LT2_Gifsy1.blastn.out

**SPECIFY OUTPUT FILE**

7. Click ( Save as ), enter example1.bmp in the box and click ( Save )

**CREATE FIGURE**

8. Click ( **Create Figure** ). Easyfig progress will be displayed in the yellow dialog box.

9. Open the folder where you saved the Easyfig image and open it with your favourite image-viewer.

 
![](https://github.com/mjsull/Easyfig/blob/gh-pages/images/exam1.gif)

**_B: Invert the LT2 region to obtain a clearer comparison_**

1. Click Image on the menu bar and select Subregion

2. In the popup window, double-Click on the second file, select the "Reverse" radio button and click ( Save & Close )

 

3. Close the Subregion window using (close)

4. **CREATE FIGURE** as described in part 1A.

![](https://github.com/mjsull/Easyfig/blob/gh-pages/images/exam2.gif)

**_C: Colour the coding-sequence (CDS) features_**

**

 

**1. Click Image on the menu bar and select Annotation

 

2. Unclick the "gene" radio button under the "Include following features" section of the Annotation Window

 

3. Click the "CDS" radio button

 

4. (Optional) Add a scale by entering 5000 in the "Length of scale legend (in base pairs)" box found in the figure window accessible from Image dropdown menu.

 

5. **CREATE FIGURE** as described in part 1A.

![](https://github.com/mjsull/Easyfig/blob/gh-pages/images/exam3.gif)

Colours can be added to any feature from within Easyfig using a pop-up colour palette, or by adding a /colour feature qualifier to the annotation file (as has been done for these examples). The /colour qualifiers can be added using an annotation tool such as Artemis [www.sanger.ac.uk/resources/software/artemis/][4], or by editing the annotation file in a text editor. Both Artemis colour codes (0-18) and standard RGB colour codes (/colour=255 0 0) are interpreted by Easyfig.

 

In the example files loaded in parts A and B, the Artemis colour codes have been added to the CDS features e.g.

 

     CDS             4038..4265  
                     /locus_tag="STM2585A"  
                     /note="similar to pagK"  
                     /codon_start=1  
                     /transl_table=11  
                     /product="PagK-like protein"  
                     /protein_id="NP_461521.1"  
                     /db_xref="GI:16765906"  
                     /db_xref="GeneID:1254108"  
**                     /colour=10**

 

By default, gene features are shown, which is why all the features are the same colour in exercise A and B.

 

******D: Zoom in on a ~15kb subregion at one end of the sequences****

 

**

1. Access the subregion window from the Image dropdown menu; click on file 01 and then enter 32599 and 50099 in the Min and Max "Range" boxes located directly under the list of annotation files

 

2. Click (change cutoffs)

 

3. Click on file 02 and then enter 1 and 15000 in the Min and Max "Range" boxes and click (change cutoffs)

IMPORTANT: remember that the second Annotation file (LT2_Gifsy.gbk) has been inverted, This has been taken into account when entering the subregion range  
  
4\. Close the subregion window with (close)

 

5. Click on ( Generate blastn Files ) to generate the BLAST comparison files for these subregions (a pop-up box will ask you where you want to save the BLAST files – default is usually in the Easyfig_example1_files folder)

 

4. **CREATE FIGURE** as described in part 1A.

In the new image, the scale is still 5000 bp, but the image is zoomed in on the variable region. The minimum BLAST identity value is shown in the yellow dialog box after each figure is drawn – this can be used to calibrate the BLAST identity scale shown on the right (i.e. in this case the matches range from 100% (darkest) to 85% (lightest)). 

  
![](https://github.com/mjsull/Easyfig/blob/gh-pages/images/exam4.gif)

 

As described in the manual there are many ways to customise the image further e.g. the following list shows a few of the options available:

- Feature rendering type from arrows to boxes or pointers  
- Colours of any of the features  
- Thickness of any lines  
- Height of BLAST matches  
- Height of features  
- Width of figure  
- Type of image file (bmp is default, but svg [scalable vector graphics] files can be produced by changing the file type)  
- Add a gene legend or label the genes**