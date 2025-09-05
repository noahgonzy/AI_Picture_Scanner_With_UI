Capstone Assignment: YOAT readme
19/09/2024
by: GNSNOA001 (Noah Gonsenhauser), BLGCHR003 (Christopher Blignaut), KMXMIN010 (Min Kim)


Usage: 
    ***NOTE***
    Due to lack of library maintenence, there is a chance the program will not function properly on macOS,
    specifically on ARM based macs.


    Step 1: Requirements
    the requirements for the program can be installed by navigating to the 
    top directory of the program using the following command:
    
    pip3 install -r "requirements.txt"


    Step 2:
    In order to use the program, one must run the yoat_GUI.py file using python:
    this can be accomplished either by right clicking the file in windows and clicking "open with" 
    and then selecting python.
    alternatively, one can run following command from the top directory of the program:
    
    python yoat_GUI.py 


    Step 3: select a file to open, either photo or video (.jpg, .png, .mov, .mp4)
    and perform whatever operations you wish on a given photo or video.


Files:
    requirements.txt: 
        This contains the libraries that the program needs to run properly. 
        Please install them before attempting to run the program.

    yoat_GUI.py: 
        This is the main runner file of the program, open this using python in order to use the program
    
    readme.txt:
        This is the file you are currently reading.
    
    Folders:
        ImageViewer:
            This folder contains the code for the image viewer and editor.
        
        VideoPlayer:
            This folder contains the code for the video player and editor.

        src:
            This folder contains the models used to scan both videos and images for objects.
