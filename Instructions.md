**Instructions for use**

First, a model file must be prepared from BiGG. To download a model from BiGG, go to the model’s page, for example http://bigg.ucsd.edu/models/iRC1080, and click the SBML model download button. The file that will download will be in the .gz zipped format and must be extracted before you can use it. To collect the reactions, run the following code in python, replacing the file path in brackets with your own (note, the r before the file path is important as python will interpret backslashes, with the \U in particular opening a Unicode escape):

`import cobra`

`model_mixo = cobra.io.read_sbml_model(r"C:\Users\iRC1080.xml")`

`for reaction in model_mixo.reactions:`

`    print(reaction)`

This will print every reaction in your model on a separate line in your interpreter. These can then be copied all together and pasted into a .txt file.
With your .txt file ready, run the code from https://github.com/j-robs/BiGGtoEscher in python and you will see the following message:

enter name of file containing reaction list:

After which you may enter your file name if it is saved in the same folder as the program, or the full file path if not. Press enter and you will receive this message:

name your output file:

Following which you may enter a suitable name for the map that you will be able to recognise.
Next, the following message will appear:

Enter BiGG ID for desired reaction (case sensitive!) then press enter to add the next.
To use all BiGG IDs from dataset, type 'all' then press enter.
When you are done, type 'done', then press enter.

And you may begin entering the names of your desired reactions, one by one. Note that these reactions must be present in your input file and you must spell them correctly, else the following error will appear:

Reaction not found. Check spelling and make sure the reaction is present in your input file.

If this occurs simply check for the correct spelling (or that your reaction is indeed there) and try again. Do not forget that BiGG IDs are case sensitive.
Entering ‘all’ will cause the program to collect every single reaction. Note that this program is not currently suitable for pathways much over 30 reactions, so doing this with a full model may cause problems. It is only recommended to use all if your reaction file has been curated to only contain your desired reactions.
When you are finished, you may enter ‘done’ and press enter. This will exit the program, and you will find your JSON map in the folder containing the program.
