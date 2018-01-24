<b>1. Access the GUI</b>

Once you have [accessed the Raspberry Pi desktop](https://github.com/Sovichea/mccdaq-pi3/blob/master/README.md), use the following commands to access the GUI via the terminal:

<p align ="center"><img src="https://github.com/Sovichea/mccdaq-pi3/blob/master/images/terminal_open.PNG" width="700"></p>

<b>2. Set the sampling rate</b>

It is recommended to set the sampling rate at 100 ms or higher.

<b>3. Choose the data acquisition channel</b>

The data acquisition channels can be chosen in one of two modes: Single Ended or Differential.

<u>Single Ended:</u> Choose up to 8 channels to read and display voltage from. These can output up to 10 V.

<u>Differential:</u> Choose up to 4 differential pairs to display the voltage difference between the two channels. Make sure to select the voltage saturation values to the right of the channel pair selection.

Note: The more channels you choose to display, the slower the plotting


<b>4. Start the data acquisition</b>

To start data acquisition press the Start button. This plots the acquired data in Volts vs sample number until the Stop button is pressed. During the data acquisition, the x-axis continuously re-adjusts to display the last 5-second interval. Plot interval and the Region of Interest functions cannot be used while the data is being acquired.

If the graph already contains plotted data, the start button triggers a dialog window to pop up allowing you to either start new acquisiton, or continue the current one. 

<p align ="center"><img src="https://github.com/Sovichea/mccdaq-pi3/blob/master/images/dialog_win.PNG" width="300"></p>

<b>5. Stop the data acquisition</b>

To stop the data acquisiton press the Stop button.

<b>6. Plot Interval</b>

The plot axes interval can be adjusted in 3 ways after the end of data acquisition.

<u>Scroll:</u> to abjust the axes using the scroll button of the mouse, hower over the plot.

<u>X and Y axis inputs:</u> Each of the axis values can be adjusted by typing the number into its corresponding box and pressing enter.

<u>Fit Plot:</u> The Fit Plot button sets both the x and y ranges to fit the data


