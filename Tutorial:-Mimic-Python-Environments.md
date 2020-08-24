**Python 2.7:** Since 01.01.2020 Python 2 is no longer supported by the Python Software Foundation and should therefore no longer be used.  
**Neurodebian:** Don't use the neurodebian package, it is badly outdated.


**Step by step - How to create a similar Python environment on your office PC:**
- Go to: https://www.anaconda.com/distribution/ and download the latest Anaconda Distribution (we will manually downgrade to Python 3.6 later)
- Open a terminal and change the directory to your /Download/ folder with `cd ~/Downloads/`. Use `bash Anaconda3*.sh` to start the installer and follow the instructions
- Reboot your system and open the terminal again. Use `conda install python=3.7` to set the systems default Python interpreter to 3.6.9.final.0
- Caution: If you don’t want your default interpreter to be Python 3.7 you need to create a virtual environment using `conda create -n psypy3 python=3.7`
- Check with conda info if the changes were applied to your system
- Go to https://github.com/psychopy/psychopy/ and download version 3.2.4 via git into a folder of your choice using `git clone` in the terminal
- We need to install the GUI dependencies next using conda. You can do this via `conda install wxpython`
- Even though we might not use it, we have to install the libwebkitgtk library as well
- The corresponding terminal command is: `sudo apt-get install libwebkitgtk-1.0-0`
- We also need to install additional Python Psychtoolbox bindings with `sudo apt-get install libusb-1.0-0-dev portaudio19-dev libasound2-dev`
- Navigate to your cloned Psychopy repo and use: `python setup.py build` and afterwards `python setup.py install` to finish the installation
- Verify your Psychopy installation via the terminal with: `psychopy`