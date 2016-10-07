
### Terms related to granularity of the experiment

**Trial** : A trial is a response to an stimulus event presented to the subject. Is it the smallest atomic element in an experiment. 

**Mini-block** : A short sequence (4-6 trials) in which only the 1st trial is collected as a data point for analysis, and the rest serve to train the subject. For instance, in a task switching experiment, you might want the subject to do the same task 5 times in a row before switching them to a different task.

**Block** : A sequence of trials that are presented to the subject in one sitting. If the subject is being tested for more than maybe 20 minutes the sequences of trials should be arranged into blocks so that there aren't biases from the subject being tired.   

**Session** : A sequence of blocks. A session might last 2 hours, and you might need more than one session if you either have a very long sequence of trials you want to show to a single subject, or if you need them to come in multiple times to train them before collecting data.

**Subject-level** : The entire sequence of trials shown to a single subject. You might not show all sequences of trials to every subject (there may be too many) so you can also have cross-subject constraints. 

___
### Terms related to analysis of the experiment

**Factor** : A factor is a variable being tested. For instance in the Strupe test, two factors are the color of the word and the text of the word. 


&nbsp;&nbsp;&nbsp;&nbsp;**Factor of interest** : A variable that will later be analyzed, ie in the Strupe test "word color" is likely a factor of interest.

&nbsp;&nbsp;&nbsp;&nbsp;**Confounding factor** : A variable that will not be used for analysis, but needs to be controlled. An example is if the subject is asked to push one button for "response A" and another button for "response B", "which button is the correct answer" is a confounding variable. The transitions of which button holds the correct answer is another confounding variable- if the correct answer is always the same button, this might bias the subject's response time.

&nbsp;&nbsp;&nbsp;&nbsp;**Misc factor** : Wasn't sure what to call these, but sometimes there are also factors that should be pseudo-random, but it isn't important to the experiment that they are balanced. An example is the specific colors in the Strupe test: if you rerun the Strupe test with different distributions of colors you expect to see the same results, so which specific colors you use shouldn't bias the results. 

**Level** : A level is a possible value of a factor. For instance, in the Strupe test the levels might be "red" and "blue". Levels can also be continuous, for instance, a factor could be the speed of some object moving across a screen, and the levels could be rates between 0 and 1.

**Cell** : A cell is a cross product of all levels relevant factors. For the Strupe experiment we might have 4 cells: < redWord, redText >, < redWord, blueText >, < blueWord, redText >, < blueWord, blueText >. To have enough data for sound statistics, you need to collect many datapoints for each cell (say 20). 


