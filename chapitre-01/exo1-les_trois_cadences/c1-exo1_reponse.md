This code is a simple function that tells us how many milliseconds remain for free use after an expected 8 milliseconds of use for each frame rate in a VR mask
From our simple frame rate calculator, for 120 frames per second, our program has a total of about 0.3 milliseconds to run in order to avoid a bad experience given that 8 milliseconds are used by VR headset hardware.

- About 0.3 milliseconds computaional time for our program for a frame rate of 120Hz
- About 3.1 milliseconds computaional time for our program for a frame rate of 90Hz
- At the frame rate of 72, your code gets about 5.88889 milliseconds to run and do all necessary calculations

This means than at these different frame rates, assuming the machine or headset takes 8ms to capture movements, and and all other physical material contraints such as time for data transmission, organization and all othe behind the scenes jobs, in order to still be able to deliver at the required frame rate without causing sickness, the code builder's code, models and other dependencies must run in the given times above, That is 0.3 seconds for a 120 frame rate, 3.1 seconds for a 90 frame rate and 5.9 seconds for a 72 frame rate.
