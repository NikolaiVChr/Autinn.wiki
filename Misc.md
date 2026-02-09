# Effects and utils
## Coil

A spring reverb.

- Drive: Input amp.
- Reflection: How much energy is lost when vibration hit either end of the spring. 1.0 means no energy is lost, and 1.2 mean it defies physics and gain energy.
- Mix: Dry or wet.
- Tension: How much the spring is stretched out.
- Inertia: Spring size.
- Damp: Dampen the high freq. noisy oscillations by turning this down.

- Context menu: Number of coils can be adjusted. Note that it uses more CPU with more coils.

![Coil](images/coil.png)

## Rad

A Geiger-counter. From 0.02 to 50 milliroentgen.

Has trigger for manual detection and CV for radiation level. Atm. the background radiation cannot be turned off.

![Rad](images/rad.png)

## Fil

Overdrive effect (Schetzen Formula). Context menu offers x2, x4 and x8 oversampling.

![image](https://user-images.githubusercontent.com/3764194/146287383-693138ec-5818-4cef-9bce-94f5a9e1a6fa.png)

## Nap

Distortion effect (A. Jilkin Formula). Context menu offers x2 and x4 oversampling.

![image](https://user-images.githubusercontent.com/3764194/146287441-42f89aa6-ab66-4294-9e3f-f4b8a2c748ad.png)

## Imp

Triple band equalizer.

![image](https://user-images.githubusercontent.com/3764194/146287313-425aeebe-ed1c-42b5-a818-3ab6c1636a78.png)

## Digi

Digitizes a voltage, into discrete steps. Steps can be from 0V (smooth) to 1V (very jagged).

Can be used for audio rate as well as CV voltages.

![Autinn Digi](https://i.postimg.cc/vmqM1CkS/image.png)

## Deadband

This is a deadband. The width is how much the deadband zone should be on each side of origin of input.
Width can be from 0V to 5V. Zero width means the module does nothing.
Optionally the gap can be specified from 0% to 100%. Having a gap means the output will not start from 0V when it passes the width, at 100% gap everything within width will be 0V and everything outside will just as input.

![Autinn Digi](https://i.postimg.cc/28RYBQ9m/image.png)

## Conv

Converts to and from uni/bi CV voltages.

![Autinn Digi](https://i.postimg.cc/ZRWm6VhY/image.png)



## DC

AC to DC module.

![Autinn DC](https://i.postimg.cc/zBKtmgCS/image.png)

A typical use for this is to just measure DC offset of audio. Just connect the output to RJModules Display or Fundamentals Scope, and you get a readout of the value.
In theory you could also invert the polarity and add it to the audio, and then you have a DC blocker, this I haven't tested though.

The light will be green if DC is low, become more blue for negative DC and more red for positive DC. (lights reflect 1st poly channel)

Is meant for audio, not CV signals.

## Flopper

_Build after an idea by Jim Patchell_

Takes the top part of the wave from input 1, and the lower part from input 2 to output 1.

Does the opposite for output 2.

![Autinn Flopper](https://i.postimg.cc/fRz6xBc4/image.png)

The knob and CV determines which voltage the switch from top to bottom will take place.



## Vibrato

Vibrato effect with optional Flanger.

The vibrato is not only modulation of volume or pitch, it's true delay based vibrato.

![Autinn Vibrato](https://i.postimg.cc/5tNb2f7C/image.png)

No clipping.

## Vxy

This simulates a x-y coordinate field. Imagine the current point having a velocity vector that is turning with some random speed. That will move the point around in the field. When it hit a boundary (+-5V) it will bounce.

The speed knob sets the speed the point is moving with.

Suggested usage: For modulating other modules CV inputs in a smooth semi-random way.

+-5V output.

![Autinn Vxy](https://i.postimg.cc/W1z5NKm4/image.png)

## Aura

_This module has been removed from the plugin_

## Rails

_This module has been removed from the plugin_
