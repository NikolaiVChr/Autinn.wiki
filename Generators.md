## Fluencerator

When you press the generate button or trigger it by CV, it will generate a randomized melody phrase, that will start playing when current phrase ends.

The melody is not fully random, it follows some constraints borrowed from classical music theory to make the melody sound more pleasing to the ear.

Manipulating the setting knobs/CVs does nothing until generate is triggered. When a knobs CV input is connected the knob will move according to the +/5V CV input, so its either use CV or knob.

The expression knob goes smoothly from 40% (staccatissimo) to almost 100% (legato) of clock cycle note duration.

The output notes can wary in duration. If we define for example the input clock to be 16th notes, then it might output 16th, 8th and dotted 8ths.

The octave range it outputs cannot be changed, but if you need it higher or lower just add a VCV Octave module after it.

The tooltips on the rest of knobs should be self-explanatory. (I hope)

Context menu options:
* Keep gate open when following note is gliding
* Force all notes before a glide to have a duration of 1 clock cycle.

Hint: If using this module with Autinn Bass, then enable both those options.

![image](https://user-images.githubusercontent.com/3764194/146287074-48389ca7-a4c6-43b4-a517-ff90bbd6d0c0.png)


## Rebel

Will output a polyphonic chord from a single note. It will not quantize the note, so if its out of tune the chords will be similar out of tune, so that they fit.

It is by design not limited to diatonic chords, and there is no way to force it into that.

Trigger the 'NEW' CV to switch to another chord, it will choose a random one of its 14 chords.

The polyphonic 'GATE' output will indicate with either 0V or 10V if a poly channel output by 1V/Oct out is part of the chord. For example a power chord with only two notes will only use the 1st and 2nd channel, so this gates output will be (10V, 10V, 0V, 0V).

The output will include the inputted root note in 1st poly channel.

Hover mouse over a lit light to see which chord is in use.

![image](https://user-images.githubusercontent.com/3764194/146287184-339ae601-5e80-4c39-9b50-328c59271fd9.png)

## Myria

![Autinn Myria](images/myria.png)

Input a single root note, it will output a polyphony 16 voice chord.

You can control the chord type, the spread which is how dense the notes are clustered, and how many inversions.

The display will show from octave 0 to 5 the position of the notes.

## Au

![Autinn Au](images/au.png)

Input a polyphony 1v/ovt with up to 16 voices into CHORD.

Into SWARM you input 1v/oct the swarm note that the chord will converge around when ENV is high.

Into ENV input your envelope, I recommend very slow envelopes for effect. 0 to 10V expected.

It converges the entire 16 voice chord onto a 1 octave spread around the swarm note, when envelope is high. But not steady, there is some movement of the notes around the swarm note.