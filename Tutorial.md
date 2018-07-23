This tutorial explains how to use LoopDesigner to store and assemble Loop constructs.

## Adding parts
### Adding one part
1. Select **Add -> Add part** from the top right menu:

![](images/tutorial/AddPart.png)

This will open an 'Add new part' form in the main area of the designer.

2. Fill in the required information:
    * **Part name:** Type in a name of a new part.
    * **GenBank file:** click to select a file, containing the sequence of a new part. Note that it should have no overhangs or flanking restriction sites. They will be added automatically. Alternatively use **Sequence** field to enter the sequence manually.
    * **Baseseq:** Select one of the Base sequences. This will determine a plasmid for the new part. Most probably you want to select 'L0'. See more info about BaseSeqs on the [Tables](https://github.com/HaseloffLab/LoopDB/wiki/Tables#baseseq-table) page and in [Setting up a schema](https://github.com/HaseloffLab/LoopDB/wiki/Loop-Designer:-Getting-Started#setting-up-a-schema) section.
    * **Backbone:** Select one of the Backbones. This will determine the adapter overhangs to use for the new part.

3. Click on the **Save** button in the bottom of the form. If no errors appear, you will be able to find your new part in the corresponding folder in the navigation panel:

![](images/tutorial/Navigate.png)

4. Click on the part to view its sequence and a plasmid map. Use action buttons above the plasmid map to edit the name of the part, download the complete sequence of the plasmid or delete it:

![](images/tutorial/Operate.png)

### Adding multiple parts

You can alternatively add multiple parts, stored in a multi-line FASTA file. Note that, as in case with one part, the sequences should be bare, i.e. contain no sequences of the plasmid, restriction enzyme sites or overhangs.

1. Select **Add -> Add multiple parts** from the top right menu:

![](images/tutorial/AddMultiple.png)

2. Click inside **FASTA file** field and select the file you want to upload.
3. Click on the **Upload** button in the bottom of the form. This should generate a new form with one row per each sequence in the selected FASTA file:

![](images/tutorial/MultipleForm.png)

4. Select the **Baseseq** and **Backbone** for each of the parts and click on the **Save** button in the bottom of the form. This should add your parts to the corresponding folder in the navigation panel.

## Assembling parts

1. Select **Add -> Assemble part** from the top right menu:

![](images/tutorial/AssemblePart.png)

2. This will open an 'Assemble new part' form in the main area of the designer.

3. Start by selecting the **Backbone** you want to use for the assembly.

4. You will be then asked to select the first part for the assembly. On this and consecutive steps the choice of parts will be limited to those, having a 5' adapter overhang matching the 3' adapter overhang of the previous part, or the 5' receiver overhang of the selected backbone for the first part. If you have a part in your collection, but it is not it the list, check that it has the right backbone assigned and that you are selecting it on the right step of the assembly.

5. The assembly automatically finishes, when the 3' adapter overhang of the selected part matches the 3' receiver overhang of the plasmid. At this point you will be asked to enter a name for the new part and save it by clicking **Finalise**.

6. If you select a part, which doesn't have a matching overhang you will be presented with an 'Can't find parts to proceed assembly.' message. You can go backward stepwise by clicking the **Back** button in the bottom of the form.

## Understanding assembly protocol

When you select a part with a level higher that zero from you collection, you will see a protocol table below the sequence panel. The number of columns correspond to the number of children parts, that make up the part you've selected. The three rows contain information about the names of the backbone and all the children, the lengths of the complete plasmids and concentration they should be diluted to in order to use them in the standard Loop Assembly protocol (using 1 uL of each of the children parts and 1 uL of the backbone).

We suggest to copy tables of all the parts you want to assemble in one big table, print it out and take to the bench, where it will guide you during the assembly.