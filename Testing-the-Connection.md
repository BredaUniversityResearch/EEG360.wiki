# Setup
It is possible to run the project without EPrime,you can use any packet sender application to send and receive messages from the EEG360 software.
To do so, make sure you have all the requirements installed (without Eprime), and use 

# Software
We use PacketSender to test the connection ourselves: https://packetsender.com/download

# Steps
Use the same steps as described in: https://github.com/BredaUniversityResearch/EEG360/wiki/Hardware-&-Software-Requirements
But, instead of running EPrime you do the following:
1. Fill in the name to save the message
2. Fill the text / command you want to send into the ASCII field
3. Fill the address and port based on the Address and Port found in the config.json file
4. Press Save to save the message for later use
5. Press Send to send the message
6. The message should be received by the EEG360 software

# Example Command
## Show Valence Question
"type=valence|text=How negative or positive did you feel <br> while watching the video?|amount=9|label1=Very Negative|label2=|label3=|label4=|label5=|label6=|label7=|label8=|label9=Very Positive"
## Show 360 Video
"type=360video|filename=TestVideo.mp4"
