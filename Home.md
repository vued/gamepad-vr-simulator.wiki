Welcome to the gamepad-vr-simulator wiki!

To include this gamepad based VR simulator to you project, please do the following:

1. Add Unity XR interaction toolkit and set it up as described here: [https://docs.unity3d.com/Manual/configuring-project-for-xr.html](https://docs.unity3d.com/Manual/configuring-project-for-xr.html); You will not need any of plug-in providers as we don't use any HMD hardware
2. Include the new input system via Unity's package manager (for the gamepad input).
3. Add both scripts to your project. Add ControllerControlController to a new empty game object somewhere in the scene and reference the XR rig's main camera and base controllers. Add editor controller simulator to both, left and right, base controllers. ![Reference the XR rig components](https://github.com/vued/gamepad-vr-simulator/blob/master/Setting%20up%20controller%20control%20controller.png)
4. Run the project. Important note: You will have to manually re-enable the direct interactor scripts on the base controller. For some reason they are automatically deactivated. ![Enable script direct interactor after run.](https://github.com/vued/gamepad-vr-simulator/blob/master/Enable%20Direct%20Interactor%20after%20start.png)