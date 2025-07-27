Welcome to the DistortionPlugin wiki!

Functions of the Distortion Unit:
1. Drive functionality.
2. Downsampling functionality.
3. Bit-depth functionality. 
4. Mix control functionality. 

# (ROADMAP)

Implementations next:
## 1: (Highest Impact): Oversampling
Digital distortion creates aliasing (unwanted, harsh high-frequency noise). Oversampling is the standard professional solution. It runs your distortion algorithm at a higher sample rate (e.g., 2x, 4x, 8x) and then filters out the aliasing before downsampling back to the host's rate.

Why it's important: It will immediately make your plugin sound cleaner, more analog, and less "cheap." It's the single biggest audio quality improvement you can make.

## 2: Add a Filter
Distortion adds a lot of high-frequency content. A filter is essential for shaping it.

Why it's important: A low-pass filter can tame harshness, and a high-pass filter before the distortion can prevent the low-end from getting muddy.

## 3: More Interesting Distortion Curves
tanh is a great starting point, but "Nani" is known for more unique, aggressive sounds.

Why it's important: This defines the core character of your plugin.

How to implement it: Modify your waveshaper function. Create an enum and a juce::AudioParameterChoice to let the user select different distortion types.

Curve Ideas:

Hard Clipping: sample = std::clamp(sample, -1.0f, 1.0f); (Very aggressive)
Foldback Distortion: sample = sin(sample * gain); (Creates wild, inharmonic tones)
Soft Clipping Polynomial: y = x - (x^3 / 3.0f); (A classic analog-style curve)

## 4: GUI and UX Polish
Make the plugin more fun and intuitive to use.

1. Custom Look and Feel: Create a class that inherits from juce::LookAndFeel_V4 and override functions like drawRotarySlider or drawLinearSlider to create a unique visual style. Set it in your editor's constructor with setLookAndFeel(&myCustomLookAndFeel);.

2. A "Macro" Knob: Add a big "Rage" or "Character" knob in the center of the UI. This one knob could control multiple parameters at once (e.g., as you turn it up, it increases Drive, decreases Bit Depth, and adds a bit of filter cutoff). This makes it easy to get powerful sounds quickly.

3. Visualizer: The most useful visualizer for a distortion plugin is a real-time oscilloscope showing the waveform before and after processing. This gives the user instant visual feedback on how they are mangling the sound.
