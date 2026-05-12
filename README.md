----

[TOC]

----



# \_VR\_Basic Package

## Folder
- rclick P, Assets; create folder \_VR\_Basic
- rclick P, Assets, \_VR\_Basic create folder Materials
- rclick P, Assets, \_VR\_Basic create folder Scripts
- rclick P, Assets, \_VR\_Basic create folder Prefabs
    
## Environment
- all temporary, for testing purposes
- rclick P, Assets; create Material, rename Red, Vector Color: Red
- rclick P, Assets; create Material, rename Red, Vector Color: Green
- rclick P, Assets; create Material, rename Red, Vector Color: Blue
- rclick P, Assets; create Material, rename Red, Vector Color: Yellow
- rclick H; create directory; rename Environment
- rclick H, Environment; create 3D, Cube
    - Position: 0 0 0
    - Scale: 10 0.01 10
    - Rotation: 0 0 0
- rclick H, Environment; create 3D, Cylinder
    - Position: -4 1 4
    - Rotation: 0 0 0
    - Scale: 0 0 0
- rclick H, Environment; create 3D, Cylinder
    - Position: 0 1 4
    - Rotation: 0 0 0
    - Scale: 0 0 0
- rclick H, Environment; create 3D, Cylinder
    - Position: 4 1 4
    - Rotation: 0 0 0
    - Scale: 0 0 0
- drag Assets, Yellow onto H, Environment, Ground
- drag Assets, Green onto H, Environment, Green Cylinder
- drag Assets, Red onto H, Environment, Red Cylinder
- drag Assets, Blue onto H, Environment, Blue Cylinder
    <img src="042-Environment_For_Testing.png" width="400">

## Project Settings
- XR Plug-In Management
    - install
    - wait
    - XR Plug-In Management 
        - [x] OpenXR
    - OpenXR
        - Enabled Interaction Profiles
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">

     Oculus Touch Controller Profile
     Meta Quest Touch Pro Controller Profile 
     Meta Quest Touch Plus Controller Profile
</pre>
- Close



## XR Interaction Toolkit
- Package Manager
    - Unity Registry
    - find XR Interaction Toolkit
    - note: 3.4.1 - April 03, 2026
    - [Install]
    - wait
    - Samples
        - [Import]
        - wait
        - Close
- Project Settings, Project Validation
    - Fix All
    - wait

## Create Rig
- rclick H; create empty, rename VR Player
### Head
- drag H, Main Camera as child of VR Player
- H, VR Player, Main Camera
    - add comp, "Tracked Pose Driver (Input System)"
    <img src="042-Tracked_Pose_Driver.png" width="400">
- save, run, observe yourself in game
- Project Validation popped up
    - it wants to bring in TextMesh Pro - TMP Essentials
    - that is OK, [EDIT] - Import TMP Essentials - wait - Close
    - Close
- H, VR Player, Main Camera; Projection, Clipping Planes Near: 0.01 

### Left Hand
- rclick H, VR Player, create empty; rename Left Hand
    - add comp, "Tracked Pose Driver (Input System)"
    <img src="042-Tracked_Pose_Driver_Left.png" width="400">
- rclick H, VR Player, Left Hand; add Sphere
    - disable Sphere Collider [ ]
    - Scale 0.1 0.1 0.1

### Right Hand
- rclick H, VR Player, create empty; rename Right Hand
    - add comp, "Tracked Pose Driver (Input System)"
    <img src="042-Tracked_Pose_Driver_Right.png" width="400">
- rclick H, VR Player, Left Hand; add Cube
    - disable Box Collider [ ]
    - Scale 0.1 0.1 0.1

### Body (Sorta)
- H, VR Player; add component called XR Origin
- H, VR Player; create empty, rename Camera Offset
    - Position 0 1.35 0
- drag H, VR Player, Main Camera onto Camera Offset
    - Position 0 0 0
- H, VR Player
    - assignments:
    <img src="042-XR_Origin.png" width="400">
- save, run, observe yourself in game
    - see a sphere for left, and a cube for right
    - FF: replace these later

## Locomotion
### Input Action Map
- steal the one from Samples (or build your own)
- drag:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
Assets/Samples/XR Interaction Toolkit/3.4.1/Starter Assets/XRI Default Input Actions.inputactions
</pre>
- into P, Assets, \_VR\_Basic
- H, Player, I ; add component Input Action Manager
    - Action Assets, add element, XRI Default Input Actions

### Character Controller Component
- H, VR Player, add component Character Controller 
    - Radius: 0.1 (was 0.5)
    - Height: 1.35 (was 2.0)
    - Center: 0 1.35/2 0 (was 0 1 0)

### Add Locomotion
- rclick H, VR Player, create empty, rename Locomotion
- add component Locomotion Mediator
- it adds XR Body Transformer
    - default values are typically ok
    - confirm: VR Player as XR Origin 
    - confirm: Use Character Controller [x]
- rclick H, VR Player, Locomotion; create empty, rename Move
    - add component: Continuous Move Provider
    - drag Locomotion into Mediator
    - Forward Source: (drag in) Main Camera
    - Left Hand Move Input: XRI Left Locomotion/Move
    - Right Hand Move Input: None (no movement on right hand)
- rclick H, VR Player, Locomotion; create empty, rename Turn
    - add component Snap Turn Provider
        - drag Locomotion into Mediator
        - note this one turns you in 45 degree snaps (configurable)
        - Left Hand Turn: None
        - Right Hand Turn Input: XRI Right Locomotion/Snap Turn
    - add component Continuous Turn Provider
        - drag Locomotion into Mediator
        - Left Hand Turn: None
        - Right Hand Turn Input: XRI Right Locomotion/Turn
- Disable Continuous for now
- save, test

## Add VR UI
### Build a Canvas
- rclick H; UI(Canvas), Canvas; rename VR UI Canvas
- dclick H, VR UI Canvas; switch to 2D
- rclick H, VR UI Canvas; UI, Panel (add a Panel to Canvas)
- rclick H, VR UI Canvas, Panel; UI, Text-TextMeshPro.
    - Text: Example UI
    - use alignment icons to center verti and hori
    - Font Size: 66
    - Position: -6.5 188 0
    - Width: 1065, Height: 190
    - Vertex Color: 333333
- rclick H, VR UI Canvas; UI, Button-TextMeshPro
    - Width: 200 Height: 65 
    - Pos X: -20 Pos Y:33 Pos Z: 0 
- H, VR UI Canvas, Button, Text
    - Font Size: 46
- rclick H, VR UI Canvas; UI, Scrollbar
    - Pos X: -20 Pos Y:-50  Pos Z:0 
    - Width 550 Height: 45

### Bring Canvas into 3D Space
- exit 2D space 
- H, VR UI Canvas
    - Render Mode: World Space
    - Scale: 0.001 0.001 0.001
    - Position: -0.5 1.5 0 (for now)
    - Rotation: 0 -90 0
- dclick the H, VR UI Canvas
- test in VR, adjust. The UI should be on your left.

## Add Ray Interactor

### Add Ray to Right Hand
- rclick H, Player, Right Hand; add XR, Ray Interactor
    - Handedness: Right
    - UI Interaction [X] 
    - observe UI Press Input and UI Scroll Input options appear
        - Item one: XRI Right Interaction/UI Press
        - Item two: XRI Right Interaction/UI Press Value
        - Item three: XRI Right Interaction/UI Scroll
    - Translate Input: XRI Right Interaction/Translate Manipulation
    - Rotate Input: XRI Right Interaction/Rotate Manipulation
    - Directional Input, Scale Toggle Input and Scale Over Time Input; leave as None
    - scroll down to Input Configuration
    - Select Input top: XRI Right Interaction/Select
    - Select Input bottom: XRI Right Interaction/Select Value
    - Activate Input top: XRI Right Interaction/Activate
    - Activate Input bottom: XRI Right Interaction/Activate Value

### Configure EventSystem
- select H, EventSystem
- observe the Input System UI Module; it allows working with mouse.
    - disable
- copy:
Assets/samples/XR Interaction Toolkit/3.4.1/Starter Assets/Presets/XRI Default XR UI Input Module.preset
- to: P, Assets, \_VR\_Basic, Presets


- add component XR UI Input Module
find the doohicky with the lines and adjuster bars beside the name of the component
looks like:
----|-
--|---
- assign: XRI Default XR UI Input Module

### Add Trackability to the VR UI Canvas
- select H, VR UI Canvas
    - add component Tracked Device Graphic RayCaster
- this should be enough to get use started; save and test in VR

### Disable Ray when not on valid
- H, Player, Right Hand, Ray Interactor
    - set the Invalid Color Gradient, set Alpha channel to 0 
    - (pick the top slider, this causes the alpha to appear below, which you then drag to 0 )
- H, Player, Right Hand, Ray Interactor
    - in component XR Ray Interactor
    - observe the Interaction Layer Mask is Everything
    - pull that down, add Layer called Ray
    - Max recast distance 2 (default is 30)

## Replace Sphere and Cube Hands with Controllers
- from the Samples, we can borrow prefabs, models, and materials
- P, Assets, \_VR\_Basic; create folders: Materials, Models, Prefabs
- bring in the Samples (Package Manager, XR Interaction Toolkit, Samples, Import)
- copy:
find under P, Assets, Samples, XR Interaction Toolkit, 3.4.0, Starter Assets, Prefabs, Controllers
- XR Controller Left and XR Controller Right
- into P, Assets, \_VR\_Basic, Prefabs
- also copy Materials
- also copy Models
- delete the P, Assets, Samples
- note Unity is smart enough to adjust the locations
- if you bring the files in from a file manager system, you will need to assign models in prefabs
- and assign materials in models; huge time consumer
- if you got everything, it will look like this
<img src="042-Left_Hand_Controller_Prefab.png" width="400">
- run tests
- notes (this will be useful later):
    - Left Trigger maps to: XRI Left Interaction/Activate Value
    - Left ThumbStick: XRI Left/Thumbstick
    - Left Grip: XRI Left Interaction/Select   

## Gravity and Jumping
-  H, VR Player, Locomotion, Move
    - Use Gravity [ ]  (Disable)
    - drag in Locomotion into Mediator
         - set Transformation Priority: 10
-  H, VR Player
    - Layer: Ignore Raycast (when asked, No, This object only)
-  H, VR Player, Locomotion; create empty; rename Jump
    - add component: Jump Provider
        - drag in Locomotion into Mediator
        - Jump Input : XRI Right Locomotion/Jump (into both )
        - note: (by default, this is the “A” button on the right controller)
        - which is: PrimaryButton [RightHand XR Controller]
    - add component: Gravity Provider
        - Mediator: Locomotion

## Tweak Controller Models Visual
- H,VR Player, Left Hand, XR Controller Left
    - Rotation: -90 180 0
- H,VR Player, Left Hand, XR Controller Right
    - Rotation: -90 180 0
- H,VR Player, Left Hand, Ray Interactor
    - Rotation: 90 0 0

## make the VR UI descendant of VR Player
- child of camera offset; UI will appear/move based on joystick movement, very stable
    - Position: .1 1.5 1
- alternatively, track camera; UI appears where you are looking, moves around based on HMD
- track camera instead of offset
    - Position: 0 0 1.5

## Create a VR Player Controller
- script to demonstrate how to catch
- rclick P, Assets, \_VR\_Basic, Scripts; create MonoBehaviourScript; rename VRPlayerController
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">

    [Header("Right Controller Actions")]
    [Tooltip("Link to the 'XRI RightHand/PrimaryButton' action")]
    public InputActionReference rightPrimaryButton; // A button

    [Tooltip("Link to the 'XRI RightHand/SecondaryButton' action")]
    public InputActionReference rightSecondaryButton; // B button

    [Header("Left Controller Actions")]
    [Tooltip("Link to the 'XRI LeftHand/PrimaryButton' action")]
    public InputActionReference leftPrimaryButton; // X button

    [Tooltip("Link to the 'XRI LeftHand/SecondaryButton' action")]
    public InputActionReference leftSecondaryButton; // Y button
</pre>
- add code to subscribe for events
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
 private void OnEnable()
 {
     // Subscribe to events for button press (when button is first pressed)
     rightPrimaryButton.action.performed += OnAButtonPressed;
     rightSecondaryButton.action.performed += OnBButtonPressed;
     leftPrimaryButton.action.performed += OnXButtonPressed;
     leftSecondaryButton.action.performed += OnYButtonPressed;

     // Don't forget to enable the actions
     rightPrimaryButton.action.Enable();
     rightSecondaryButton.action.Enable();
     leftPrimaryButton.action.Enable();
     leftSecondaryButton.action.Enable();
 }
 private void OnDisable()
 {
     // Unsubscribe from events and disable actions
     rightPrimaryButton.action.performed -= OnAButtonPressed;
     rightSecondaryButton.action.performed -= OnBButtonPressed;
     leftPrimaryButton.action.performed -= OnXButtonPressed;
     leftSecondaryButton.action.performed -= OnYButtonPressed;

     rightPrimaryButton.action.Disable();
     rightSecondaryButton.action.Disable();
     leftPrimaryButton.action.Disable();
     leftSecondaryButton.action.Disable();
 }
</pre>
- add the handlers
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    private void OnAButtonPressed(InputAction.CallbackContext context)
    {
        Debug.Log("A Button Pressed!");
    }

    private void OnBButtonPressed(InputAction.CallbackContext context)
    {
        Debug.Log("B Button Pressed!");
    }

    private void OnXButtonPressed(InputAction.CallbackContext context)
    {
        Debug.Log("X Button Pressed!");
    }

    private void OnYButtonPressed(InputAction.CallbackContext context)
    {
        Debug.Log("Y Button Pressed!");
    }
</pre>
- save, return to unity
- drag P, Assets, \_VR\_Basic, Scripts; VRPlayerController onto H, VR Player
- dclick P, Assets, \_VR\_Basic, XRI Default Input Actions
- add action map: + map, XRI RightHand and XRI LeftHand
<img src="042-Add_Input_Mapping_Entry.png" width="400">
- Right Primary Button, select XRI RightHand/PrimaryButton.
- Right Secondary Button, select XRI RightHand/SecondaryButton.
- Left Primary Button, select XRI LeftHand/PrimaryButton.
- Left Secondary Button, select XRI LeftHand/SecondaryButton.
<img src="042-VR_Player_Controller_Script.png" width="400">

- open script
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    [Header("UI Panels")]
    public GameObject VR_UI;
</pre>
- modify a button (Y) to toggle the VR UI
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    private void OnYButtonPressed(InputAction.CallbackContext context)
    {
        Debug.Log("Y Button Pressed!");
        if (VR_UI == null) return;

        if (VR_UI.activeSelf == false)
        {
            VR_UI.SetActive(true);
        }
        else
        {
            VR_UI.SetActive(false);
        }
    }
</pre>
- save, unity
- in script: VR_UI:  VR UI Canvas
- run, test: press buttons, see logging, A jumps, Y toggles the UI:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
[16:04:04] Y Button Pressed!
UnityEngine.Debug:Log (object)

[16:04:05] Y Button Pressed!
UnityEngine.Debug:Log (object)

[16:04:06] X Button Pressed!
UnityEngine.Debug:Log (object)

[16:04:07] B Button Pressed!
UnityEngine.Debug:Log (object)

[16:04:08] A Button Pressed!
UnityEngine.Debug:Log (object)
</pre>

- next, lets add a trigger
- open script VRPlayerController
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    [Tooltip("Link to the 'XRI RightHand/Trigger' action")]
    public InputActionReference rightTrigger; // Trigger
</pre>
- enable/disable
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    private void OnEnable()
    {
...
        rightTrigger.action.performed += OnRightTriggerPressed;
...
        rightTrigger.action.Enable();
...
    }

    private void OnDisable()
    {
...
        rightTrigger.action.performed -= OnRightTriggerPressed;

...
        rightTrigger.action.Disable();
    }
</pre>

- add a handler
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
private void OnRightTriggerPressed(InputAction.CallbackContext context)
{
    Debug.Log("Right Trigger Pressed!");
}
</pre>
- save
- map XRI RightHand/Trigger
- and assign it on the Right Trigger
- note: We can map other controls as needed, like Grip etc:
<img src="042-VR_Player_Controller_Script_v2.png" width="400">

## add interactable
- create a cube
- add component XR Grab Interactable
    - Interaction Layer Mask: Ray
    - note: you can now "grab" the box with the ray


## Grabbing
### Adjust Rig: Left Hand
- rclick H, VR Player, Left Hand; create empty; rename Left Direct Interactor
    - add component: XR Direct Interactor
    - Interaction Layer, add layer: Grabbable, set to : Grabbable
    - Handedness: Left
    - Improve Accuracy With Sphere Collider [x]
    - Input Configuration
        - Select Input, search for Select, choose XRI Left Interaction/Select
        - Select Input, search for Select, choose XRI Left Interaction/Select Value
        - Activate Input, search for Activate, choose XRI Left Interaction/Activate
        - Activate Input, search for Activate, choose XRI Left Interaction/Activate Value
    - add component: Sphere Collider
        - Is Trigger [x]
        - Radius: 0.1
### Adjust Rig: Right Hand
- click the Left Hand interactor, duplicate, rename to Right Direct Interactor
- drag it under the Right Hand
    - Handedness: Right
    - Input Configuration
        - Select Input:   XRI Right Interaction/Select
        - Select Input:   XRI Right Interaction/Select Value
        - Activate Input: XRI Right Interaction/Activate
        - Activate Input: XRI Right Interaction/Activate Value
### Add something to grab
- rclick H, Environment; create 3D-Cube, rename Grab Ball
    - Position: 0.3 1.05 2
    - Rotation: 0 0 0 
    - Scale: 0.1 0.1 0.1
    - (Change its colour; I made it Magenta)
    - add component, XR Grab Interactable
    - set its Interaction Layer Mask: Grabbable
- at this point you can VR test, and should be able to grab the cube. 
- it will snap to the grabbing hand (grip to grab)
- the other cube will respond only the Ray

## Climbing
### Add A Climb Motion
- rclick H, VR Player, Locomotion; create empty; rename Climb
    - add comp: Climb Provider
    - Mediator: Locomotion

### Add a Climbing wall
- H, Environment; create empty; rename to Climbing Wall
    - Position : -4 5/2 0
- H, Environment; Climbing Wall; create 3D - Cube; rename Wall
    - Position: 0 0 0
    - Rotation: 0 0 0
    - Scale: 0.5 5 5
- H, Environment, Climbing Wall; create 3D-Cube, rename Grip
    - Position: 0.3 -0.5 0
    - Rotation: 0 0 0
    - Scale: 0.1 0.1 0.5
    - change the color (to non gray)
    - add component: Climb Interactable
    - is kinematic [x]
    - Interaction Layer Mask : Grabbable
    - Distance Calculation Mode: Collider Volume
- prefab that, and duplicate
<img src="042-XR_Climbable_Ladder.png" width="400">
- run, should be able to pull up


## Teleport
### Add Locomotion element
- rclick H, VR Player, Locomotion; create empty, rename Teleportation 
    - add component; Teleportation Provider
    - Mediator: Locomotion
### Add visual element
- note: get this from the Samples
<pre>
XR Interaction Toolkit; 3.2.1; Starter Assets; Prefabs; Interactors
</pre>
- drag Teleportation Interactor prefab into P, Assets, \_VR\_Basic, Prefabs
- drag P, Assets, \_VR\_Basic, Prefabs to H, VR Player, Right Hand 
    - set its position to 0 0 0
    - set Handedness to: Right
    - under Input Configuration
    - Select Input; XRI Right Locomotion/Teleport Mode
### Add a teleport target
- note: the ray that comes from the right hand needs to “hit” something
- H, Environment, Ground
    - Add component, Teleportation Area
    - observe Colliders list, drag the Box (or equivalent) collider in
    - Distance Calculation Mode: Collider Volume
    - Interaction Layer Mask: Teleport 

### Toggle teleport on button click
- by default, above is just active. So, code
- rclick P, Assets, \_VR\_Basic, Scripts; create MonoBehaviourScript, rename TeleportationActivator
- drag script onto H, VR Player, Right Hand
- open script
<pre>
    [SerializeField] private XRRayInteractor teleportInteractor;
    [SerializeField] private InputActionProperty teleportActivatorAction;

    void Start()
    {
        teleportInteractor.gameObject.SetActive(false);
        teleportActivatorAction.action.performed += Action_performed;
    }

    private void Action_performed(InputAction.CallbackContext obj)
    {
        teleportInteractor.gameObject.SetActive(true);
    }

    void Update()
    {
        if (teleportActivatorAction.action.WasReleasedThisFrame())
        {
            teleportInteractor.gameObject.SetActive(false);
        }
    }
</pre>

- save, unity
- H, VR Player, Right Hand
    - Teleport Interactor: Teleport Interactor
    - Teleport Activator Action, set to use reference
    - Teleport Activator Action: XRI Right Locomotion/Teleport Mode
- now the ray only appears when you move the right joystick

### Add a Teleport Pad
- find:
<pre>
Samples\XR Interaction Toolkit\3.4.1\Starter Assets\DemoAssets\Prefabs\Teleport\Teleport Anchor.prefab
</pre>
- drag Teleport Anchor.prefab  onto H, Environment; rename Teleport_0
    - Position:0 2 4 (on top of cylinder)
    - Rotation: 0 180 0  (the blue arrow indicates which way you face)
    - Scale: 1 1 1
- dupe H, Environment, Teleport_0; rename: Teleport Anchor_1
    - Position: -4 2 4 
- dupe H, Environment, Teleport_0; rename: Teleport Anchor_2
    - Position: 4 2 4 
- run, you can teleport to pads, or anywhere on ground





## Packaging VR Basic
- drag H, VR Player into P, Assets, \_VR\_Basic, Prefabs
- (optional) drag H, Environment into P, Assets, \_VR\_Basic, Prefabs
- (optional) move P, VR Playground, * into  P, Assets, \_VR\_Basic, Materials
- rclick P, Assets, \_VR\_Basic; Export As Asset Package
- unselect TextMesh Pro stuff
- without the optional, would look like this:
<img src="042-VR_Basic_Package_Contents.png" width="400">
- with the optional, there will be addiotnal content under 
- save wherever, I put it here:
<pre>
unity_projects\Prefab_Packages\VR_Basic.unitypackage
</pre>
## Notes
- to use this package you will need:
    - TextMeshPro 
    - XR and XRI Toolkit

# Demo  Basic VR Package

## Setup
- create a 3D (URP) Core project
- Name: Demo Basic VR Package
- Remove the Readme Assets from URP (once it eventually finishes loading)

## Project Settings
- Open Project Settings
- XR Plug-In Management
    - install
    - wait
    - XR Plug-In Management 
        - [x] OpenXR
    - OpenXR
        - Enabled Interaction Profiles
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
     Oculus Touch Controller Profile
     Meta Quest Touch Pro Controller Profile 
     Meta Quest Touch Plus Controller Profile
</pre>
- Close

## XR Interaction Toolkit
- Package Manager
    - Unity Registry
    - find XR Interaction Toolkit
    - note: 3.4.1 - April 03, 2026
    - [Install]
    - wait
- Project Settings, Project Validation
    - Fix All

## Our Package
- rclick P, Assets; Import Package-Custom Package; import VR_Basic.unitypackage
- drag Environment onto H
- drag VR Player onto H
- if (when) prompted, Import TMP Essentials

## Cleanup
- delete (or disable)  the H, Main Camera 

# Development Log
<pre>
* 114110c - fix/feature HUD positioning (Steve F, 15 seconds ago)
* 3ad80d6 - move environment into _VR_Basic (Steve F, 83 minutes ago)
* 0567c2f - add in teleportation, and in how to package (Steve F, 14 hours ago)
* 48b5478 - re-org vr playground, create Grip prefab, duplicate (Steve F, 18 hours ago)
* f1caf44 - implement direct grabbing (Steve F, 19 hours ago)
* 0a2bcbe - add grab interactable ball (Steve F, 3 days ago)
* 525a0fd - create a VR Controller Script (Steve F, 3 days ago)
* b835ea0 - tweak the orientation of the controller model (Steve F, 3 days ago)
* f0b5da7 - add jump (Steve F, 3 days ago)
* f1d9144 - add controller prefabs, their models and skins, and assign as right and left hands (Steve F, 3 days ago)
* deb60dc - add presets, setup ray on right hand, setup UI for VR interaction (Steve F, 3 days ago)
* 1737dcc - removed samples, added VR UI Canvas (Steve F, 3 days ago)
* ad46435 - fixed Input Action Manager on VR Player (Steve F, 4 days ago)
* 0f2bd3c - add locomotion, move, turn (Steve F, 4 days ago)
* bc899cc - Create a rig; left hand, right hand, and origin (Steve F, 4 days ago)
* e75793c - Create a rig; left hand, right hand, and origin (Steve F, 4 days ago)
* 7ecf923 - create project, create a test environment (Steve F, 4 days ago)
</pre>


