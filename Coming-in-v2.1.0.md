# Modules coming soon in v2.1.0

## Fluencerator

When you press the generate button or trigger it by CV, it will generate a randomized melody phrase, that will start playing when current phrase ends.

The melody is not fully random, it follows some constraints borrowed from classical music theory to make the melody sound more pleasing to the ear.

Manipulating the setting knobs/CVs does nothing until generate is triggered. When a knobs CV input is connected the knob will move according to the +/5V CV input, so its either use CV or knob.

The expression knob goes smoothly from 40% (staccatissimo) to almost 100% (legato) of clock cycle note duration.

The output notes can wary in duration. If we define for example the input clock to be 16th notes, then it might output 16th, 8th and dotted 8ths.

The octave range it outputs cannot be changed, but if you need it higher or lower just add a VCV Octave module after it.

The tooltips on the rest of knobs should be self-explanatory. (I hope)

![image](https://user-images.githubusercontent.com/3764194/146287074-48389ca7-a4c6-43b4-a517-ff90bbd6d0c0.png)

## Rebel

Will output a polyphonic chord from a single note. It will not quantize the note, so if its out of tune the chords will be similar out of tune, so that they fit.

It is by design not limited to diatonic chords, and there is no way to force it into that.

Trigger the 'NEW' CV to switch to another chord, it will choose a random one of its 14 chords.

The polyphonic 'GATE' output will indicate with either 0V or 10V if a poly channel output by 1V/Oct out is part of the chord. For example a power chord with only two notes will only use the 1st and 2nd channel, so this gates output will be (10V, 10V, 0V, 0V).

The output will include the inputted root note in 1st poly channel.

Hover mouse over a lit light to see which chord is in use.

![image](https://user-images.githubusercontent.com/3764194/146287184-339ae601-5e80-4c39-9b50-328c59271fd9.png)

## Non

Non is a limiter, see documentation for Zod to understand how to use it.

It you get get crackling at heavy limiting with shortish attack and release, I recommend putting the input signal into sidechain inputs also, but EQed to remove low (and maybe mid) frequencies.

![image](https://user-images.githubusercontent.com/3764194/146287139-ee074bef-d70a-40a0-9b83-770e96374b09.png)

## 6 Channel Mixer

The buttons toggle between NORMAL, MUTE, SOLO. Hope the rest is self-explanatory.

Muting will mute a channels output plus its feed into FX A and/or FX B.

![image](https://user-images.githubusercontent.com/3764194/146287344-713391d4-5aa2-49e4-9564-22241732d72f.png)

## Fil

Overdrive effect (Schetzen Formula). Context menu offers x2, x4 and x8 oversampling.

![image](https://user-images.githubusercontent.com/3764194/146287383-693138ec-5818-4cef-9bce-94f5a9e1a6fa.png)

## Nap

Distortion effect (A. Jilkin Formula). Context menu offers x2 and x4 oversampling.

![image](https://user-images.githubusercontent.com/3764194/146287441-42f89aa6-ab66-4294-9e3f-f4b8a2c748ad.png)

## Imp

Triple band equalizer.

![image](https://user-images.githubusercontent.com/3764194/146287313-425aeebe-ed1c-42b5-a818-3ab6c1636a78.png)
