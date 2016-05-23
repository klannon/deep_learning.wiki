<h1>Hi Matt!</h1>
<h3>So if you've looked at the Keras branch at all, you're probably thinking that I reorganized just about everything.</h3>
<p>I think it was justified and hopefully the explanation I give here will help you agree that it was too.</p>

<h3>I figured a good place to start would be with the directory structure of the Keras branch</h3>

<em>NOTE: If you haven't re-cloned/renamed the directory that has the code in it to "deep_learning" instead of "deep-learning," I'd recommend starting there <a href="http://stackoverflow.com/questions/7583652/python-module-with-a-dash-or-hyphen-in-its-name">Why?</a></em><br>
<em>NOTE (2): If you could also (temporarily, if you are still planning on using Pylearn2) change/append the directory containing the "deep_learning" repository to your <code>PYTHONPATH</code></em><br>
<em> META NOTE: The reason for all of this is so we can import things under the namespace deep_learning.  If the <code>PYTHONPATH</code> is set to the same directory as the "deep_learning" repo, then we can't import under the deep_learning namespace.</em>
<br>

<h4><code>deep_learning</code></h4>
<h5>--- <code>analysis</code> : same code as what is in <code>template/analysis</code> on the master branch</h5>
<h5>--- <code>dashboard</code> : Last week I decided it would be neat if instead of having to run individual scripts to graph data each time we want to make a plot, we could have a consistent data serialization format that could be read/written to file.  I decided on <a href="https://developers.google.com/protocol-buffers/docs/pythontutorial#defining-your-protocol-format">Google's Protocol Buffers</a>.  More info on those can be found on the Google site.  Even though this isn't what they were originally designed for by Google, the thing that I found neat was the idea that we could add new fields to the data schema without having to radically change our code.  All it would take is recompiling our <code>.proto</code> file using <code>protoc YOUR_FILE.proto --python_out=$DESTINATION_DIR</code> and we would have an updated copy of the Python bindings.  This relates to the <code>deep_learning/dashboard</code> code because the dashboard code knows how to read information about how long epochs took and what the classification accuracy was for that epoch from the format saved to file by the protocol buffers.  You can check out <a href="https://github.com/DayOfThePenguin/deep-learning-dashboard">my original implementation</a>.  I've updated the version of the dashboard that is in this repository to look for files in the <code>deep_learning/data</code> directory, which I'll explain below.</h5>
<h5>--- <code>data</code> : I always thought the whole idea of having a template directory that we would copy and paste into someplace else to do experiments was kind of ugly and didn't make it very easy for us to share our data, so I thought it would be nice if we had one place to put everything: the text files containing the training information, the saved numpy arrays, and the results of our trainings.  I liked Pylearn2's concept of "datasets," so I thought it would be a nice organizational construct to add to our new code.  I added <a href="https://github.com/klannon/deep_learning/wiki/Thoughts-on-datasets">another page</a> to the wiki describing my ideas about datasets and how to add new ones.</h5>
<h5>--- <code>preprocessing</code> : same code as what is in <code>proprocessing</code> on the master branch, though it is not currently used by any of the scripts</h5>
<h5>--- <code>protobuf</code> : directory containing the protocol buffers data schema (.proto files) and the compiled python classes so everyone doesn't have to compile them.  Please read Google's description of how protocol buffers work before you edit the .proto files.</h5>
<h5>--- <code>template</code> : same code as what is in <code>template/code> on the master branch, with the addition of some of my experiments with using Keras in it</h5>
<h5>--- <code>utils</code> : utility modules that I wrote to deal with making .npz archives for a dataset from the text files and json config file in its <code>deep_learning/data/DATASET_NAME</code> directory.  The <code>dataset</code> module contains code that implements the dataset abstraction that I describe on the other wiki page I linked to above.</h5>
<br>
That about does it for the work I've done over the past two weeks.  You should be able to reach me intermittently by text over the next two weeks and I will do my best to answer any questions you have.
<br>
Best,
<br>
-Colin