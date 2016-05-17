<h3>Here are the results of comparing Pylearn2 and Keras on a network with 4 layers (50 nodes per layer), a batch size of 64, and a learning rate of .1:</h3>

<em>NOTE: all times are in seconds and all tests were performed on a NVIDIA GTX Titan Black</em>

<ul>
    <li>Pylearn2</li>
        <ul>
            <li>Output of GNU time: 5271.118u 51.766s 1:28:49.52 99.8%      0+0k 0+2792io 0pf+0w</li>
            <li>From the log file output by Pylearn2:</li>
                <ul>
                    <li>sum of total_seconds_last_epoch: 5295.7</li>
                    <li>sum of training_seconds_last_epoch: 5275.2788772581</li>
                    <li>sum of "Time this Epoch: ": 5275.278879999999</li>
                </ul>
        </ul>
    <li>Keras</li>
        <ul>
            <li>Output of GNU time: 7235.804u 179.259s 2:03:56.90 99.7%     0+0k 71400+1209384io 310pf+0w</li>
            <li>sum of times in the log file (output by verbosity level 2 of Keras): 7078.0</li>
        </ul>
</ul>
