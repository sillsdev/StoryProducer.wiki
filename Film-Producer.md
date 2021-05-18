Film producer was initially created in 2019 as a separate application to Story Producer. This prototype version was intended to see if Story Producer could extend its functionality to use video files instead of just pictures. Eventually, the developer team determined that instead of a separate application, Film Producer should be incorporated into Story Producer. 

## Abstraction
The integration of Film Producer into Story Producer centralized around the abstraction layer that distinguished Story templates and Film templates. This is the key element that makes the distinction work.

<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/FilmProducer/AbstractionBasic.png" alt="Abstraction Example" width="40%"/>
<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/FilmProducer/AbstractionClasses.png" alt="Abstraction Example" width="40%"/>
<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/FilmProducer/AbstractionExample.png" alt="Abstraction Example" width="90%"/>

## Review + Adjust
Film Producer also introduced a new phase called "Review + Adjust". This phase allows the user to move the audio file to the correct position correlating to the video. This wasn't needed before because it was previously just a image with a Ken Burns effect. However, now it is important that the audio lines up with the video. This allows the user to position the audio file exactly where it needs to go.

<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/FilmProducer/ReviewAdjust.gif" alt="Review And Adjust Example" width="300"/>


## Video Creation (Exporting)
The key to video creation is FFmpeg. `VideoUtility.kt` controls all of the methods for exporting the video including speed, resolution, and much more. The `Producer.kt` abstraction controls the differences between Slide and Video exporting.