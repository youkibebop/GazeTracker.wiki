# Welcome to the Gaze Tracker wiki!

## Project Contributors:
Youki Iijima - iijima.youki@gmail.com

Yiwei (Ethan) Shi

Crystal Hu

## User Stories
## Functional

| ID   | Priority | As a… | I want to…                                                   | So that…                                                     | Acceptance Criteria                                          | Status               |
| ---- | -------- | ----- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------- |
| 1    | High     | User  | Track and record the movement of my pupils                   | The pupil's position can be mapped to a point on my computer screen | When the user records a video of their face, the centre of the pupil is detected and its movement is tracked accurately. | Complete.            |
| 2    | High     | User  | Locate the coordinates and dimensions of my face in a video frame | My facial landmark features can be extracted.                | Given a video frame of a face, the application accurately detects a single user's face. / Abnormal Case:  When there are more than 2 faces in frame. The application detects only one user’s face. | Complete.            |
| 3    | High     | User  | Locate the coordinates and dimensions of my eyes in a video frame | My pupil can be detected and their positions can be extracted. | Given an image of a face, the application locates the coordinates and dimensions of a single user's eyes./ Abnormal Case: When the classifier used to detect eyes classifies more than 2 regions as ‘eyes’. The application should only detect the user’s eyes. | Complete.            |
| 4    | Low      | User  | Process images of my eye with morphological image processing techniques | My pupil can be isolated, and its centroid position can be located and stored | Given an image of an eye, the application processes the image using morphological techniques, and accurately detects the centroid of the pupil. | Complete. Won't Use. |
| 5    | High     | User  | Have the direction of my eye's focus accurately mapped to a point on my computer screen | The data can be processed for visualisation as a heatmap     | Given a video frame of a face, the pupil's position in the camera frame is mapped to a point on the user's computer screen, and it accurately represents the direction of the user's gaze. | Complete.            |
| 6    | High     | User  | Store the recorded eye data                                  | The data can be mapped to relative locations on the user’s computer display. | Given a set of values representing pupil positions in a video frame, data is recorded in a 2D table, so that it can be used to generated a heatmap. | Won't Do             |
| 7    | High     | User  | Smooth and normalise the captured data                       | It can be visualised as a heatmap                            | Given a set of values stored, in a 2D table, a generated heatmap should accurately represent a distribution of the pupil's positional values. Since the eye tracking data capture is limited in its accuracy, the heatmap data should be smoothed and normalised to more appropriately represent the distribution of values, with more gradual gradients, typical of a heatmap. | Won't Do             |
| 8    | High     | User  | Use a live webcam video to capture my eye's movement         | I can analyse how my attention was diverted and focused when browsing a web-page in real-tie | The user’s webcam captures a live video of their eye movement, and the live webcam video is readable and able to be processed. | Complete             |
| 9    | High     | User  | Process my eye movement in real time                         | The results of the eye movement analysis are immediately available to me for viewing and reflection. | Given a stream of video frames, the system processes the user’s eye movement immediately, within 100ms and immediately reveals results. / The resolution is too high, which would increase the processing time. In this case, the webcam output should be scaled appropriately | Complete             |
| 10   | High     | User  | Calibrate the gaze tracking neural network with my facial features | my gaze can be effectively predicted and analysed            | The user is instructed to look at various points in a screen, and uses their mouse to confirm that they are looking at each of these points. The data captured at each of these points are used in a function, which maps the positional data of the user's pupil to a corresponding point on the user's computer screen. The calibration data is used to map these points. / Abnormal Case: When the user doesn’t correctly follow the prompts, the guidance process resets . | Complete             |
| 11   | High     | User  | access the gaze tracking application as a Chrome plugin      | I have quick access to gaze tracking in my browser           | The application can be accessed by pressing a chrome plugin button in the Chrome browser, and it runs within the web page the user is browsing without disrupting their usage of the page. | Complete             |
| 12   | High     | User  | To locate the coordinates of my main facial features (landmarks) | that I can generate an appropriate dataset for neural network training. | The user’s 64 main facial landmark features are accurately identified and a coloured graphic displays the location of each of these landmarks’ coordinates | Complete             |
| 13   | Low      | User  | Have the app detect when I am blinking                       | it does not make a gaze prediction when my eyes are closed.  | When a user blinks, it is successfully detected by the system, and a prediction is not generated. | Won't Do             |
| 14   | Medium   | User  | identify what specific HTML elements I am looking at         | I can analyse what words, phrases and images, which capture my attention. | When a user focuses on a particular HTML element, the details of that element are stored and accessible to the user. | Won't Do             |
| 15   | High     | User  | capture my mouse position                                    | its coordinates can represent the focus point of my gaze.    | Mouse position as XY coordinates is captured accurately when the mouse is clicked or a key is pressed. | Complete             |
| 16   | High     | User  | extract an image of my eyes from a live webcam stream        | my eyes' image can be used as an input in a neural network.  | A rectangular image capturing the user’s eyes is extracted from a live webcam stream’s video frame. | Complete             |
| 17   | High     | User  | Map an image of my eyes to the cursor's XY coordinates at any given moment | the image of my eyes can be used as input training data in a neural network, where the curor position is the expected output. | The capture image of the user's eye is mapped to a cursor position. | Complete             |
| 18   | High     | User  | train a convolutional neural network using images of my eyes, mapped to a cursor's position | the location of my gaze can be predicted                     | A convolutional neural network is functional and can be trained. A prediction model is generated and used to predict the location of the user’s gaze. The convolutional neural network can intake data representing images of the user’s eyes. The convolutional neural network can intake data representing a cursor’s XY position. | Complete             |
| 19   | High     | User  | Use a convolutional neural network to predict the location of my gaze | I can analyse how my attention changes over time.            | A red circle accurately and reliably displays the predicted location of the user’s gaze in the browser. | Complete             |
| 20   | Medium   | User  | Trained convolutional network models to be saved in and loaded from a browser’s local storage | gaze tracker works on all tabs and persists through refreshes | Data representing a trained neural network is saved in an appropriate structure inside the Chrome Browser’s local storage. This data can be loaded from various tabs. | Complete             |
| 21   | Low      | User  | Be able to save trained convolutional neural network models between different browser sessions | I don’t have to train a new model every time I open the application | Data representing a trained neural network is saved in an appropriate structure inside a JSON file. | To Do                |
| 22   | Low      | User  | Be able to load a locally-stored trained convolutional neural network models when starting new browser sessions | I don’t have to train a new model every time I open the application | Data representing a trained neural network is saved in an appropriate structure inside a JSON file. | To Do                |
| 23   | High     | User  | Inject the app's UI elements into the HTML page I am browsing | the gaze tracking is cleanly integrated into my browser and tracks my interaction with the web page without disrupting my usage of it. | The UI elements of the appplication are integrated into the user's webpage as an overlay and do not disrupt the user's interaction with the page. | Complete             |




## Non-Functional

| ID   | Priority | As a… | I want to…                                                   | So that…                                                     | Acceptance Criteria                                          | Status   |
| ---- | -------- | ----- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
| 24   | Medium   | User  | Be guided through a calibration process through interaction with the UI | my eye movement can be mapped to a function, which predicts where I am directing m gaze | When the user begins the calibration process, they are guided through a simple multi step process begins, which is easier for the user to follow. | Complete |
| 25   | High     | User  | Visualise the gaze tracking predictions as a heatmap         | I can analyse what I have focused on in my web browser window | Heatmap is overlaid on the user’s browser. And it accurately represents what the user looked at. | Complete |
| 26   | High     | User  | Assign different colour ranges for the heatmap               | my behaviour can be clearly visualised and the visualisation is easy to understand | The interface provides an option to adjust the colours used, to optimise the interpretability of the heatmap. | Complete |
| 27   | High     | User  | Overlay the heatmap visualisation over the webpage I am viewing | I can visualise how I focused my attention on that page      | The heatmap is overlaid over a PNG image of the user's screen, which they were viewing. | Complete |
| 28   | Medium   | User  | Have quick access to the plugin                              | My behaviour can be tracked immediately                      | The application is available as a Chrome plugin. And the user can access all the features within a small pop up window immediately. | Complete |
| 29   | Low      | User  | Have unique analysis for web pages with different layouts    | The data is tailored to each web page                        | For different web pages, the heatmap will reveal different results, depending on the layout of each webpage. | Won't Do |
| 30   | Medium   | User  | Clearly know the working status of the plugin including the backend driven program | I can be aware that I won't be tracked when I am not intended to | When the user is not currently tracking their eyes, the application does not record the user through the webcam. The application also provides an indication as to whether it is recording or not recording. | Complete |
| 31   | Medium   | User  | Be able to record my screen using the app                    | I can thoroughly analyse how my attention is diverted        | A video is generated, which shows the development of a heatmap as the user interacts with a page through the UI, and thus change their direction of focus. / Abnormal Case: The screen recording was very long and the file is too large to process. The application shows an error message. | Won't Do |
| 32   | Medium   | User  | Adjust the plugin settings for usage thresholds              | I can track more personalised data                           | The UI provides settings to adjust the application settings to suit the environment in which the user is operating, so that they can more accurately track their eye movement. | Won't Do |
| 33   | Low      | Admin | View the analytical data of each user                        | I can consider how to develop future web pages               | Concise summaries of captured data, and heatmap data structure representations in an interpretable form are recorded for data analytics. | Won't Do |
| 34   | High     | User  | Have a concise and consistent UI design                      | The plugin functions are easy to learn, memorable and satisfying to use and view | The plugin functions are easy to learn and remember. The plugin features clear documentation and instructions, and is intuitive to interpret. | Complete |
| 35   | Low      | User  | Secure any personal information generated or used by the app | I can maintain privacy online                                | The data generated by the Gaze Tracker is not vulnerable to attack or access by malicious parties. | Won't Do |
| 36   | High     | User  | view a live video of my webcam stream                        | I can use it to calibrate the facial tracking mechanisms of the application. | A live video of the user’s face captured by their webcam is displayed in the top left corner of the browser. No errors are thrown in the Chrome browser error console. | Complete |
| 37   | High     | User  | Have the key facial landmark features displayed over the webcam stream video as a graphical overlay | I can see that my face is being accurately tracked           | A 'mask' is overlaid on top of the live webcam feed of the user's face. The mask fits the user's face and moves as the user moves. | Complete |

## Contributions by User Story
| Task                                                         | Chris | Crystal | Ethan | Youki                                                        |
| ------------------------------------------------------------ | ----- | ------- | ----- | ------------------------------------------------------------ |
| US 1 - [Pupil Tracking.]|       |         |       | X                                                            |
| US 2 - [Facial Landmark Tracking.] |       |         |       | X                                                            |
| US 3 - [Eye Tracking] |       |         |       | X                                                            |
| US 4 - [Morphological Image Processing.]|       |         |       | X                                                            |
| US 5 - [Locating point of gaze]|       |         |       | X                                                            |
| US 6                                                         |       |         |       |                                                              |
| US 7                                                         |       |         |       |                                                              |
| US 8 -  [Live webcam capture.]|       |         | X     | X                                                            |
| US 9 - [Real Time Eye-Tracking]|       |         |       | X                                                            |
| US 10 - [Gaze Tracking Calibration]|       |         | X     | X                                                            |
| US 11 - [Access Application as Chrome Plugin.]|       |         | X     | X|
| US 12 - [Locate Coordinates of main facial features.] |       |         |       | X                                                            |
| US 13 -                                                      |       |         |       |                                                              |
| US 14 -                                                      |       |         |       |                                                              |
| US 15 - [Real-time Mouse Capture]|       | X       |       | X                                                            |
| US 16 - [Extracting images of user's eyes]|       |         |       | X                                                            |
| US 17 - [Mapping images of user's eyes to cursor position]|       |         |       | X                                                            |
| US 18 - [Designing Convolutional Neural Network] |       |         |       | X                                                            |
| US 19 - [Generate Prediction using Convolutional Neural Network]|       |         |       | X                                                            |
| US 20 - [Saving and Loading Trained neural networks]|       |         |       | X                                                            |
| US 21                                                        |       |         |       |                                                              |
| US 22                                                        |       |         |       |                                                              |
| US 23 - [UI overlay in the user's active webpage] |       |         | X     | X(|
| US 24 - [Guided Calibration Process]|       |         | X     |                                                              |
| US 25 - Heatmap Generation                                   |       | X       |       |                                                              |
| US 26 - Heatmap Colours                                      |       | X       |       |                                                              |
| US 27 - Heatmap Visualisation as graphical overlay |       |         |       | X                                                            |
| US 28 - [Activate plugin when pressing toolbar button] |       |         | X     |                                                              |
| US 29                                                        |       |         |       |                                                              |
| US 30 - [See whether the plugin is active or not] |       |         |       | X                                                            |
| US 31                                                        |       |         |       |                                                              |
| US 32                                                        |       |         |       |                                                              |
| US 33                                                        |       |         |       |                                                              |
| US 34 - [Concise and Consistent UI Design] |       |         | X     | X|
| US 35                                                        |       |         |       |                                                              |
| US 36 - Overlay of live webcam stream|       |         |       | X                                                            |
| US 37 - Displaying facial landmark features as a mask on webcam stream. |       |         |       | X                                                            |
| US 38 - Configuring buttons to trigger application functions |       |         |       | X                                                            |
| Chrome plugin UI Design                                      |       | X       | X     |                                                              |