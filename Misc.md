# Effects and utils
## Digi

Digitizes a voltage, into discrete steps. Steps can be from 0V (smooth) to 1V (very jagged).

Can be used for audio rate as well as CV voltages.

![Autinn Digi](https://s19.postimg.cc/jns6hsopf/digi_b.png)

## Deadband

This is a deadband. The width is how much the deadband zone should be on each side of origin of input.
Width can be from 0V to 5V.
Optionally the gap can be specified from 0% to 100%. Having a gap means the output will not start from 0V when it passes the width, at 100% gap everything within width will be 0V and everything outside will just as input.

![Autinn Digi](https://s19.postimg.cc/ckkb26qzn/deadband_b.png)

## Conv

Converts to and from uni/bi CV voltages.

![Autinn Digi](https://s19.postimg.cc/y6zbj6uoz/conv_b.png)



## DC

AC to DC module.

![Autinn DC](https://s19.postimg.cc/4f2940flf/dc_b.png)

A typical use for this is to just measure DC offset of audio. Just connect the output to RJModules Display or Fundamentals Scope, and you get a readout of the value.
In theory you could also invert the polarity and add it to the audio, and then you have a DC blocker, this I haven't tested though.

The light will be green if DC is low, become more blue for negative DC and more red for positive DC.

Is meant for audio, not CV signals.

## Flopper

Takes the top part of the wave from input 1, and the lower part from input 2 to output 1.

Does the opposite for output 2.

![Autinn Flopper](https://s19.postimg.cc/jns6htbur/flopper_b.png)

The knob and CV determines which voltage the switch from top to bottom will take place.



## Vibrato

Vibrato effect with optional Flanger.

The vibrato is not only modulation of volume or pitch, its delay based.

![Autinn Vibrato](https://s19.postimg.cc/w6tg5yk4j/vibrato_b.png)

No clipping.



## Vxy

This simulates a x-y coordinate field. Imagine the current point having a velocity vector that is turning with some random speed. That will move the point around in the field. When it hit a boundary (+-5V) it will stay there until the velocity vector directs it away from the boundary again. For this reason the outputs tend to spend around half their time at the extremes.

The speed knob sets the speed the point is moving with.

Suggested usage: For modulating other modules CV inputs in a smooth semi-random way.

+-5V output.

![Autinn Vxy](https://s19.postimg.cc/54l1ggnvn/vxy_b.png)

## Aura

It uses ITD and IID to make stereo panning for headphones.

![Autinn Aura](https://s19.postimg.cc/66v7ywjir/aura_b.png)

Use CV to control which pitch is the main freq in the input signal.

You have to press the apply button each time you change the source listening angle with the knob.

## Rails

_This module will be removed in next Autinn version._

Mono to fake stereo converter. It doesn't pan, the output power is still the same in both channels, but a delay in one channel.

![Autinn Rails](https://s19.postimg.cc/k0jko0wpf/rails_b.png)