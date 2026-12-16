---
layout: post
date: 2023-06-27
title: Installing gr-radio_astro on Ubuntu 20.04
summary:  Details for installing gr-radio_astro on Ubuntu 20.04
tags: ['School-Teachers', 'Students', 'Hobbyists' ]
categories: ['Telescope Software Setup']
---

Use this guide for an existing Ubuntu 20.04 system with GNU Radio 3.8. The frozen `gr38` tag preserves the original DSPIRA spectrometer and other astronomy programs. For a new installation, follow the [current DSPIRA guide](https://rail.wvu.edu/dspira/install-software/).

Complete the following steps:

   1. Open a terminal window in Ubuntu.

   2. Install gnuradio external python dependencies and SDR drivers by typing the following and hit enter:
   ```
      sudo apt install gnuradio gr-osmosdr airspy python3-h5py python3-ephem git cmake liborc-0.4-dev -y
   ```
   3. In a folder that does not already contain a `gr-radio_astro` directory, run `git clone --branch gr38 https://github.com/WVURAIL/radio-research-software.git gr-radio_astro`

   4. Switch to the gr-radio_astro directory: `cd gr-radio_astro`

   5. Run `git describe --tags --exact-match`. It should print `gr38`. Git may report a detached HEAD because the checkout uses a fixed tag.

   6. Make a build directory: `mkdir build`, and then move to it: `cd build`  
      
   7. Then run the following in the build directory:

      ```
      cmake ..
      sudo make
      sudo make install
      ```
**Additional Steps for setting the proper Python environment:**

   8. Open a terminal window.
   
   9. Make sure you are at the home directory (type and Enter `cd` ). Then type `gedit .bashrc` to open the *.bashrc* file in an editor.
   
   10. Scroll to the very bottom of this file, add a blank line, and then copy and paste the following code: `export PYTHONPATH=/usr/local/lib/python3/dist-packages:/usr/local/lib/python3.8/dist-packages:$PYTHONPATH`

   11. Save and close (x in upper right corner).
   
   12. Additionally you can create appropriate symbolic links
       1.  Check which python is the installed version of GNURadio by opening  `gnuradio-companion` in a terminal window and click on `Help --> About` and noting the python version on the dialog box that opens.  
       2.  Go to the following by typing: `cd /usr/local/lib/python3.8/dist-packages` or `cd /usr/local/lib/python3.9/dist-packages` for the appropriate python version. 
       3.  Type `ln -s /usr/local/lib/python3/dist-packages/radio_astro`   
 
**Check that the Installation was Successful**

   1.  *Restart your terminal window*. Run the program in Gnuradio:
         - In a terminal window type `gnuradio-companion`
         - Open the *spectrometer_w_cal.grc* program as follows: 
            
           `File --> Open --> gr-radio_astro --> examples --> DSPIRA --> spectrometer_w_cal.grc`
         - Plug an Airspy radio, with the LNA attached, into the USB port. Run the program by hitting the start triangle ("execute the flowgraph") on the menu bar at top. If no errors occur, you are all set!

#### Existing installations

Back up your receiver settings and any customized flowgraphs. The `gr38` tag stays at the same revision, so there are no branch updates to pull. For a fresh build, use a separate source directory. Installing the build can replace previously installed files.
