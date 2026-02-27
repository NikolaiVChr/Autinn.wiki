## Excavi

A polyphonic complex oscillator featuring morphing waveforms, Through-Zero FM, screaming hard sync, and vintage analog degradation and drift.

![Autinn Excavi](images/excavi.png)


**Overview**
* Dual oscillator with master (A) and slave (B).
* Four basic morphable waveforms per oscillator.
* Age control over electronics degradation and resulting drift and waveform changes.  
* The drift is generated individually for master and slave and uses prime numbers to avoid repeating patterns the brain can pick up on.
* Analog waveforms with tube-like saturation.
* Cross modulation with through-zero FM (the slave's phase can go backwards when FM modulated by masters amplitude)
* Can toggle screaming hard sync
* External sync input.
* Triple anti-aliased; polyBLAMP, polyBLEP and oversample.
* Solo outputs, plus ring modulation and sum.

**Controls**
* The age setting is for how old the electronics are simulated to be. It affects both drift and waveform shape.
* Cross modulation is FM modulation of slave oscillator from master oscillator amplitude.  
Note that negative frequency from modulation is possible and will result in slave phase running backwards.
* Pressing the hard sync button will toggle the mode. When enabled the slave is synced to master each phase completion of master.

**Inputs**
* The polyphony of 1V/Oct for master will decide the polyphony of the module.
* If 1V/Oct for slave is not connected and 1V/Oct for master is, then master's will drive both.
* Age CV is 10 years per volt.
* Cross modulation CV is divided by 5 and then added to knob setting.
* Gain CV is 10V to reach 0 dB if knob is turned fully counter-clockwise.
* A pulse or gate signal on hard sync CV input will toggle the mode.
* Ext. sync CV will sync master oscillator.
* The shape CV inputs have not been added to VCV Rack yet, they will be in next Autinn release.

**CPU usage**
* This is not a cheap module to run, especially in polyphonic mode.

## Jette

Oscillator. Control the fundamental and its harmonics amplitudes with the sliders.

![Autinn Jette](https://i.postimg.cc/mgST4Pw4/image.png)

The button selects waveform.

Its possible to get output above -8V to 8V, depending on slider settings. At max slider settings, no more than 5.9V magnitude.

## Axe

A saw/square oscillator emulating 80'ties analog oscillators. Goes well with [[Bass]] module.

The age setting is for how old the electronics are simulated to be.

![Autinn Axe](images/axe.png)

## Saw

A special saw oscillator. Goes well with [[Bass]] module.

![Autinn Saw](https://i.postimg.cc/N0MvwpF8/image.png)

Approx. +-5V output.

## Square

A special square oscillator. Goes well with [[Bass]] module.

![Autinn Square](https://i.postimg.cc/XYn0sV0z/image.png)

Approx. +-5V output.

## Oxcart

Oscillator with a frequency knob and a CV in.

![Autinn Oxcart](https://i.postimg.cc/Z5jzg1bK/image.png)

It is a very aggresive sound.

Approx -1V to +5V output.

## Sjip

An oscillator with a very rounded waveform.

Approx. +-5V output.

![Autinn Sjip](https://i.postimg.cc/nc4JKXNm/image.png)

