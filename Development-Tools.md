# Setup Notes on the Mac

The Texas course makes use of Windows based software to grade and provide tools such as a logic analyser, oscilloscope etc.
They also provide the lab software and related examples as projects for the Windows based Keil IDE

For this students need to use a Windows OS based environment, Wine etc will not work

Note: ReactOS or Windows server OS will not work, at least not easily.

* Set up a Windows VM on your Mac (it took me over three days to apply the Windows updates for Windows 7)
* Install the "free" version of Kiel 5.x from the Kiel website
* Download the Windows drives for the MSP432P development kit
* Download the TeXas sofware

See https://edx-org-utaustinx.s3.amazonaws.com/UT601x/RTOSdownload.html for details.

You will also probably need to apply the patches listed [here](https://courses.edx.org/courses/course-v1:UTAustinX+UT.RTBN.12.01x+3T2016/info). At the time of writing they were dated 20/Sept/16.

On you Mac system use Wine to run the TeXAS extractor to some location. You'll need to apply the patches again. It's
convenient to delete the lab files for the TMC board if you are only using the MSP device (or vice versa)

In Virtual Box create a shared folder so your Windows dev system has read/write access to the files you just extracted
on the Mac.

You can then use your Mac tools for SCC, editing etc and use Keil on the Windows side to compile and debug

When you connect your board to the Mac use the device settings => USB menu to pass the connection to the Windows OS.
Then use the USB filters option so that when you connect the board it always gets passed through to Windows.

