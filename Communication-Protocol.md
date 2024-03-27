The following types of presentation are available:

type options: setting, text, image, video, valence, arousal, question

Descriptions and parameter options per type:

# type=setting (NOT AVAILABLE ATM)
### Description: 
This changes the appearance of the experiment. So far, it only adjusts the background color. Other options may be implemented later, as needed.
### Parameters:
bgcolor=#RRGGBB (hexadecimal colour code)(Could transparency be relevant here?)
### Return value:
“Continue”
“Error: description”

# type=text 
### Description: 
Displays text in the VR environment. The text is in a fixed position relative to the participant/VR goggles. (Is that called diegetic?). If duration=”buttonpress”, a button is shown, if duration is set to a number of milliseconds, there no button is shown. The button text is always “Continue” (for now ).
### Parameters:
text =a string of text using http://digitalnativestudios.com/textmeshpro/docs/ \
duration=either a number indicating the duration in milliseconds, or “buttonpress” indicating that the text is shown on screen. If a duration is added, then the continue button will not be shown.
### Return value:
“OnScreen” Is send when the text is presented on screen.\
“Continue” Is send when either the participant has clicked the Continue button or the duration has elapsed.\
“Error: description” Is send when the provided input cannot be processed.

# type=360image 
### Description: 
Displays a 360image in the VR environment. The image is in a fixed position relative to the participant/VR goggles. (Is that called diegetic?). Accepted image types are: .jpg and .png
### Parameters:
filename=the filename with extension as a string (e.g. image.png). \
duration=either a number indicating the duration in milliseconds, or 0 indicating that this state waits for a user response. \
rotation=value used to rotate an image around its center point, handy for showing images from different angles (e.g., “0,90,0”) 
### Return value:
“OnScreen” Is send when the image is presented on the VR goggles.\
“Continue” Is send when either the participant has clicked the Continue button or the duration has elapsed.\
“Error: description” Is send when the provided input cannot be processed. \
**Example**: type=360image|name=image.jpg|duration=0

# type=360video 
### Description: 
Displays a 360video in the VR environment. If the video is a 360 video then it is shown all around the participant. Accepted video formats are: .mp4 , .avi, .wmv
### Parameters:
filename=the filename with extension as a string (e.g. “video.mp4”). \
duration=[deze gebruiken we dan niet meer, toch? De video speelt gewoon tot het eind]. \
rotation=value used to rotate a video around its center point, handy for showing videos from different angles (e.g., “0,90,0”) 
### Return value:
“OnScreen” Is send when the video is presented on the VR goggles.
“Continue” Is send when the video has finished.\
“Error: description” Is send when the provided input cannot be processed.

# type=360videoambisonic
### Description: 
Displays a 360video in the VR environment with embedded ambisonic audio. 
Accepted video format is: .mp4
### Parameters:
filename=the filename with extension as a string (e.g. “video.mp4”). \
duration=[deze gebruiken we dan niet meer, toch? De video speelt gewoon tot het eind]. \
rotation=value used to rotate a video around its center point, handy for showing videos from different angles (e.g., “0,90,0”) 
### Return value:
“OnScreen” Is send when the video is presented on the VR goggles.
“Continue” Is send when the video has finished.\
“Error: description” Is send when the provided input cannot be processed.

# type=valence 
### Description: 
Shows a question with valence-type Self-assessment mannequins (SAM) as response options. There are 5 SAM options which can be expanded to 9 by adding neutral filler options in between. All answer options are buttons that have a highlight effect when pointed at, and can be selected through the controller trigger.
### Parameters:
question=a string of text. \
nof_answers=5 or 9.\
label1=string of text\
labeln=string of text, where n = [1-nof_answers]
### Return value:
“OnScreen” Is send when the question is presented on the VR goggles.\
“Answer=n” Is send when the participant has chosen an answer, where n = [1-nof_answers].\
“Error: description” Is send when the provided input cannot be processed.

# type=arousal 
### Description: 
Shows a question with arousal-type Self-assessment mannequins (SAM) as response options. There are 5 SAM options which can be expanded to 9 by adding neutral filler options in between. All answer options are buttons that have a highlight effect when pointed at, and can be selected through the controller trigger.
### Parameters:
question=a string of text. \
nof_answers=5 or 9.\
label1=string of text\
labeln=string of text, where n = [1-nof_answers]
### Return value:
“OnScreen” Is send when the question is presented on the VR goggles.\
“Answer=n” Is send when the participant has chosen an answer, where n = [1-nof_answers].\
“Error: description” Is send when the provided input cannot be processed.

# type=question 
### Description: 
Shows a question with neutral-type response options. All answer options are buttons that have a highlight effect when pointed at, and can be selected through the controller trigger.
### Parameters:
question=a string of text. \
nof_answers=5 or 9.\
label1=string of text\
labeln=string of text, where n = [1-nof_answers]
### Return value:
“OnScreen” Is send when the question is presented on the VR goggles.\
“Answer=n” Is send when the participant has chosen an answer, where n = [1-nof_answers].\
“Error: description” Is send when the provided input cannot be processed.

# type=focus
### Description: 
Shows a large + sign, with no background, in the central canvas location 
### Parameters:
label1 =a hex value (#00FF0050), this is the color that the current, and future, indicators will use, until the label1 is set again when calling focus \
duration=either a number indicating the duration in milliseconds, or “buttonpress” indicating that the text is shown on screen. If a duration is added, then the continue button will not be shown. 
### Return value:
“OnScreen” Is send when the focuspoint is presented on the VR goggles. \
“Continue” Is send when the focuspoint has ended. 

# type=log
### Description: 
Adds a custom message to the logfile, this is a single message that does not generate a reply, and will store all log in a vr_log.txt file in the persistant datapath (same location as config.json) 
### Parameters:
text= the text shown in the log \
label1 = optional to provide a type name in the log, not supplying a label will default the type to log 
### Return value:
No return value is send, it’s an immediate interaction. The log is stored in the datapath of the application 
