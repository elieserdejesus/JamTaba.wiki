In Jamtaba you can have up to two independent channels each of which can have one additional sub channel (standalone version only) or one channel plus a video stream. The two channels and video stream are sent to the jam room separate from each other so others in the room can adjust the mix in their local computers. 

To add a second channel, just click on the wheel at the right side of the text box and select “Add Channel”. If you want to add sub channels, just click “Add sub channel”. To activate the video stream, just click the camera icon located at the bottom of the local channels. Video will always use the second channel.

[[/images/Jamtaba_Manual/camera_icon.jpg|camera icon]]

There’s an option for removing channels and sub channels too!

[[/images/Jamtaba_Manual/presets menu.jpg|presets menu]]

NOTES:

1. Sub channels are not available in the VST/AU Plugin version. 
2. To stop sending video to the room just click the camera image again.
3. If you have more than one camera available, Jamtaba will recognize all of them and allow you to choose the one you want to use during your jam session.
4. In previous versions up to 2.1.4, video is streamed using channel 1. It is recommended to upgrade to 2.1.5 for best results and compatibility.

When you start Jamtaba for the first time, the instrument name for one or two channels will be blank showing a Jamtaba icon in your local tracks. Just choose what's your instrument of choice from the icons available for others to see during a jam. The video stream is always off when Jamtaba starts.

[[/images/Jamtaba_Manual/instrument_icons.jpg|instrument icons]]

Please remember that process of encoding the audio and video streams to be sent over the internet is a very CPU intensive process, so for slow computers the use of one channel (and one subchannel if you need) only and no video is recommended.

Another important thing to keep in mind is that the use of two channels doubles the amount of upload bandwidth required. Video stream can be very demanding on the upstream side too. This means that if you have a slow internet connection you should use one channel (plus one subchannel) only and no video stream. For more information on this topic, please go to the item **Encoder Quality** in the [[Setting up Jamtaba|Setting-up-Jamtaba]] and [[Appendix|Appendix]] pages.

* _**Input Channel Presets:**_

Presets are very useful when you want to keep your input channel’s configuration for later use. Saved presets include VST Plugins used, faders and pan positions and channels names. To do this, just click **Save Preset** and choose a name for the file and the location in your Hard Disk. To Load a Preset choose from the side Menu or click **Load Preset** to use a previously stored file. To delete a Preset, choose from the **Delete Preset** list. A confirmation dialog will appear in this case.

[[/images/Jamtaba_Manual/presets menu2.jpg|presets menu2]]

If you need to use a clean track, just click **Reset Track Controls** and start from scratch. Editing Preset names has to be done manually. See [[Appendix|Appendix]] for more information.

* _**The Midi Tools Button:**_

If you press this button you’ll find options to configure the split keyboard function of Jamtaba. This menu will allow you to use one Midi interface to control several midi tracks by selecting which range of keys will control a specific track.

[[/images/Jamtaba_Manual/midi tools.jpg|midi tools]]

NOTE: The Midi Tools Button is not available in the VST/AU Plugin version. 

_**Route Midi Input to first Subchannel:**_

[[/images/Jamtaba_Manual/route midi.jpg|route midi]]

Use this checkbox when you need to input additional midi data to a channel. Because each channel (and subchannel) is allowed only one input at a time, you can use a subchannel to add a second input at the same time (useful for Vocoders, Loopers, etc.).

 In this case, all midi data that comes in the **second subchannel** will be routed to the first subchannel and added to it's input. It uses the second subchannel as an additional midi input for the first subchannel. An indication will appear in the upper section of the second subchannel when enabled:

[[/images/Jamtaba_Manual/route midi_arrow_2.jpg|route midi_arrow_2]]

Another application of this feature is the possibility to have two different midi input sources for one plugin. For example you can load kontakt in the first subchannel and control it with two keyboards or one keyboard and a control pad, etc.

NOTE: When using the routing midi function all audio realted controls for the second subchannel will be disabled.

[[/images/Jamtaba_Manual/disabled_subchannel.jpg|disabled_subchannel]]

***
* [[PREVIOUS: Local Controls Section|Local-Controls-Section]].

* [[NEXT:Recording your Jams in multitracks|Recording-your-Jams-in-multitracks]].