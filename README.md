# Morse code LED interface | Raspberry Pi and Tkinter

[Read the Python program](morsecode_gui.py)

This desktop application converts text into a sequence of visible LED pulses. A Tkinter event handler reads the entry, converts the text to uppercase and passes each character to the Morse encoder. GPIO output turns the timing sequence into light.

## Example

Compare E (one dot) with T (one dash), then try SOS (three dots, three dashes, three dots). Watch the gaps between letters as well as the duration of each flash.
