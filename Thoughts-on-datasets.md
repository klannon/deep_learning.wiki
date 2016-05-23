For the <code>deep_learning/data</code> directory, my vision was a place to keep the following:
<ul>
    <li>Training data (in the form of original .txt files)<.li>
    <li>Training data (in the form of saved .npz archives of numpy arrays)</li>
    <li>Results of our experiments so we can share them through github (in the form of binary serialized Protocol Buffers with the extension .experiment)</li>
</ul>

The way I envisioned doing this was by creating a new directory for each dataset (see the data folder on the Keras branch) and sorting all of the data we have (for all coordinate systems) in this folder.
<br>
Obviously it would be pretty difficult to have our code discover the right files to use for training and testing (and figure out which coordinate system they are in), so for each dataset, I imagine having a json file with the same name as the dataset that simply describes where in the dataset directory the .txt files are located.  See for example: https://github.com/klannon/deep_learning/blob/keras/data/OSU_TTBAR/OSU_TTBAR.json.  This would remove our dependence on the PYLEARN2_DATA_PATH environment variable.  Though the dataset folders in the data directory do not currently contain the text files with the training data, you can move them there on your machine.  I didn't want to commit the 250 Mb txt files to Github.