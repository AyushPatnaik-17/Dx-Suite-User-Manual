# **Design Xperience Suite: How-To Manual**

# **Installation**

1. Right-click on the `DxSuite_Setup.exe` setup file and select **Run as Administrator**.

    <img src="images/installation-1.png" alt="Setup wizard - Setup exe" width="500" height="300">
    <img src="images/installation-2.png" alt="Setup wizard - install screen" width="500" height="400">
<br>

2. If **Design Xperience Suite** is already installed, a pop-up warning to override existing files will appear. Click **Yes** to update.

    <img src="images/InstallerWarning.png" alt="Setup wizard - Setup exe" >

3. Follow the setup wizard, then click **Finish** to complete the installation.
    
    <img src="images/installation-3.png" alt="Setup wizard - Finish Screen " width="300">

    > **Note:** Turn off the "Launch DxSuite" toggle before finishing setup.

---

## **Meta Link**

DX Suite is a PC-VR application that streams to your Quest 3 headset via Meta Link, which is launched automatically when you start DX Suite.

**Wired connection:** Connect the Quest 3 to your PC using a USB-C cable that supports data transfer (USB 3.0 or higher recommended). When prompted in the headset, allow USB debugging.

**Wireless connection (Air Link):** Ensure both your PC and headset are on the same Wi-Fi network, ideally 5GHz or 6GHz, for a stable connection.

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


## **Launching DX Suite**

Launch DX Suite directly from your PC by clicking the DX Suite icon on the desktop or in the Start menu.

<img src="images/Dx Desktop.png" alt="Link" width="300"><br><br>or<br>
<img src="images/Dx Start Menu.png" alt="Link" width="375">

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


## **License Activation**

Once Dx Suite launches for the first time on a device, you'll be greeted with the License Activation screen.

1. Enter the license key provided by Innovate Labs.
2. Wait while the license is authenticated and the device is registered.
    <br>
    <img src="images/License.png" alt="License Page" width="500">

    > **Note:** This is a one-time process that only occurs on first launch.

---

## **Headset Activation**

DX Suite automatically prepares your headset for the XR application. Make sure your headset is powered on, connected, and has **USB Debugging** enabled.

It automatically disables the headset's proximity sensor, configures the boundary, and launches Link on the headset.

<br>
    <img src="images/HeadsetActivation.png" alt="License Page" width="500">

---
<br>
<br>

## **Projects Page**

The Projects page lists all your created projects. Hover over a project card and click on it to launch it. The scene and model will then load on your headset.

<img src="images/NewProjectMenu.png" alt="Project Menu" width="500"> 

### **Creating a New Project**

1. Click on the `Create Project` button on the top bar.
<img src="images/CreateProjectButton.png" alt="Create Project" width="500">

2. Enter a project name and, optionally, a description.
<img src="images/CreateProjectMenu.png" alt="Create Project" width="500">

3. A new model can be uploaded by clicking on the `Upload GLB File` section. Browse to the desired `.glb` file and select it.'
<img src="images/Upload Model Button.png" alt="Create Project" width="500">
<img src="images/File Browser.png" width="500">

4. Click on `Next`

   <img src="images/CreateProjectMenu_Next.png" alt="Create Project" width="500">

5. Select the desired model from the model list and click `Create Project`.

    <img src="images/Model List.png" alt="Model List" width=300>

### **Editing and deleting a Project**

Click on the **3 dots** on the right side of the project card for the **Options menu**
<img src="images/Project3Dots.png" width="500">
<img src="images/ProjectOptionsMenu.png" width="300">

##### **Editing**
Click **Edit** in the options menu to open the edit menu. From here, the project's name and description can be updated. 

<img src="images/Edit Menu.png" width="300">

##### **Deleting**

Click on the **delete** in the **options menu** and click on **Delete** when prompted.

<img src="images/DeleteWarning.png" width="300">

> **Note:** Deleted projects cannot be recovered.

### **Search**

- **Project Search:** Use the search bar at the top to search through all projects.
<img src="images/Project Search.png" width="400">

- **Model Search:** Within the model list, use the model search to search through all available/uploaded models.

    <img src="images/ModelSearch.png" width="300">

---

## **The Main Menu**

The hand menu is your point of contact for managing how you interact with your data.

- The **left side** of the menu (`1`) is the **Mode Panel**. It displays the _Project Name_ (Just above Model Placement Tab) and it lists all interaction modes available in DX Suite:
    - *Model Placement*
    - *Reach Interaction*
    - *Movement Interaction*
    - *Rotation Interaction*
    
    The Mode panel also includes an **Exit** button to quit the application.

- The **right side** of the menu (`2`) is the actions panel, containing functionality specific to the selected mode.

    <img src="images/Hand Menu.png">

## **VR Menu**

The VR Menu lets you switch between Passthrough and VR Environments.

#### **Passthrough Mode**

Passthrough shows a live view of your real-world surroundings through the headset cameras and is the default mode. The **Transparency slider** adjusts how much of the environment is visible, letting you blend between your real surroundings and the virtual scene.

<img src="images/VrMenu.png" width=300>

#### **VR Mode**

A VR Environment is a fully virtual scene that replaces your real-world surroundings. The **environment carousel** lets you browse and switch between the available environments, and the **rotation slider** is used to rotate the selected environment to your preferred orientation.

<img src="images/VrMenu_VR.png" width=300>

## **Wrist Controls**

Looking at your left hand reveals the menu control buttons.

- **Main Menu** - Brings the main menu in front of you, revealing it if it was minimized.
- **VR Menu** - Brings the VR Menu closer to your wrist. It auto-hides after a few moments of inactivity.
- **Minimize** - Hides both menus for an unobstructed view of the environment.

> *Note*: Press and hold any menu button to make that menu track your wrist's movement, letting you reposition it in your environment.

<img src="images/WristButtons.png" width="300">
<img src="images/WristMenu.png" width="380">

---

## **Model Placement Mode: Using the Model Manipulator**

When a project launches, you begin directly in Model Placement mode, which is used to move and rotate the model within your space.

### **Movement**

Movement is toggled on by default when a project launches. With the Movement toggle enabled, move the model using the X (Red), Y (Green), and Z (Blue) gizmo handles — either by grabbing them directly with your hands or using ray interaction.

<img src="images/Movement.png" width="600">
<img src="images/Ray Interaction.png" width="600">

Alternatively, use the **Adjust Position** section to move the model manually: enter a value (in mm) for each axis independently, then click **Apply**.

<img src="images/Adjust Position.png" width="400">

### **Rotation**

Enable the Rotation toggle to rotate the model using the X (Red), Y (Green), and Z (Blue) axis handles.

<img src="images/Rotation.png">

Alternatively, use the **Adjust Rotation** section to rotate the model manually: enter a value (in degrees) for each axis independently, then click **Apply**.

<img src="images/Adjust Rotation.png" width="400">

### **Hide & Reset Buttons**

**Hide Handle**: Shows or hides the gizmo handles — useful when you want to walk around the model without accidentally moving or rotating it.

**Reset Model**: Resets the model to its original position and orientation, as it was when the project launched.

<img src="images/Hide & Reset.png" width="400">

---

## **Creating Interactions**

### **Overview**

An Interaction defines how a user can act on one or more parts of the model to validate ergonomic or serviceability requirements - such as checking whether a part is reachable, or simulating how a part moves or rotates during a task. Design Xperience Suite supports three interaction types: **Reach**, **Movement**, and **Rotation**. Movement and Rotation are documented together in this guide, as their setup is nearly identical - the key difference being that Movement translates selected parts relative to a reference point (pivot), while Rotation rotates selected parts about that pivot.

Each interaction type can contain any number of individual interactions. Interactions created under a given type are associated only with that type, and you can switch between interaction types and individual interactions as needed.

<img src="images/InteractionDetails.png" width="600">

### **Common Interaction Features**

These features are shared across all interaction types.

#### **Creating an Interaction**

1. Select the desired interaction type tab (Reach, Movement, or Rotation).
2. Click **Create Interaction**.
3. A new interaction is added under that type, ready for parts to be assigned.

<img src="images/CreateInteractionButton.png" width="500">

#### **Renaming an Interaction**

1. Select the interaction you want to rename.
2. Click the **Rename** option.
3. Enter the new name and click on **Save**.

<img src="images/EditInteraction.png" width="400">
<img src="images/InteractionRenamePanel.png" width="400">

#### **Deleting an Interaction**

1. Select the interaction you want to remove.
2. Click **Delete**.
3. Confirm the deletion when prompted.

<img src="images/DeleteInteraction.png" width="400">
<img src="images/DeleteInteractionWarning.png" width="400">

#### **Managing Parts via Mesh List**

##### **Adding a Part to an Interaction**

1. Select the interaction you want to configure.
2. Click **Select Meshes** in the interaction details Panel.
   
    <img src="images/MeshListButton.png" width="300">

1. Choose the part(s) you want to include from the mesh list. Selected Parts will be highlighted in translucent **Light Purple**

    <img src="images/Selection Highlight.png" width="400">

2. Confirm your selection by clicking on **Save Selection (2)** to add them to the interaction.
    <img src="images/SelectedMeshesMeshList.png" width="500">
    >**Note:** Use the **Mesh Search (1)** to find a required part by it's name

3. All selected meshes can also be removed by clicking on the **Clear all (3)** button.
Selected Meshes can be deselected by either de-toggling the part in the mesh list or by clicking on the **"-" (4)** button beside the part name under the **Selected Mesh Section**.

1. All the added parts will appear in the interaction details section under **Added Meshes**
    
    <img src="images/AddedMeshes.png" width="500">

<br>

>Parts added to an interaction get highlighted with tranlucent **Red**  
<img src="images/Red Part.png" width="300">

>After a successful interaction, the corresponding part will turn translucent **Green** 
<img src="images/Green Part.png" width="300">

##### **Removing a Part from an Interaction**

1. Select the interaction you want to edit.
2. Open the mesh list via **Select Meshes**.
3. Deselect the part(s) you want to remove.
4. Confirm to update the interaction.

>**Note:** Refer to the previous section about adding parts to an interaction

### **Reach Interaction**

Reach Interaction is used to validate whether selected parts are within a user's reach. Once a part is added to a Reach interaction, touching it with either your hand or a tool from the Tool Library highlights it **green** and triggers a feedback sound, confirming a valid reach. Touching any other part turns it **red** and displays an **"Interference Detected"** message.

<img src="images/ValidReachTool.png" width="215">
<img src="images/Interference Detected.png" width="400">

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

#### **Tool Library**

The Tool Library is a pre-defined set of tools that can be used in place of your hand for reach validation, letting you test reach scenarios that involve holding or using a tool to access a part.
Click on the **Tool Library** button to access it.

<img src="images/ToolLibraryButton.png" width="400">
<img src="images/ToolLibrary.png" width="400">
<img src="images/Tool Usage.png" width="400">

### **Movement & Rotation Interaction**

Movement and Rotation interactions follow the same setup process, differing only in behavior: **Movement** translates the selected parts relative to a pivot, while **Rotation** rotates the selected parts about a pivot.

In addition to selecting parts via the mesh list, Movement and Rotation interactions require you to choose a **pivot point** from the list of parts, and let you configure additional settings via the Parameter Window.

#### **Pivot Selection**

1. Select the interaction you want to configure.
2. Choose **Select Pivot**.
3. Pick the part that will act as the pivot for the movement or rotation and click on **Save Selection**.

    <img src="images/Edit Pivot Button.png" width="400">
    <img src="images/Pivot List.png" width="400">

    >Pivot can be removed either by detoggling the selected part or by clicking on the **Clear** Button 
4. Selecting any part as pivot will spawn an indicator object called **Pivot Indicator** that acts as a visual reference for the orientation and position of the selection part.

    <img src="images/Pivot Indicator.png" width="300">

#### **Parameter Window**

The Parameter Window lets you configure how the selected parts move or rotate about the selected selected pivot point:

<img src="images/Parameter Widnow.png" width="400">

- **Axis**: Choose the axis of movement or rotation. Defaults to **X**.
    <img src="images/Parameter Axis.png" width="300">

- **Constraint Toggle**: Set the interaction as **Unconstrained** (default) or **Constrained**.
  
- **Thresholds**: If Constrained is selected, set the **minimum** and **maximum** limits within which the movement or rotation is allowed to operate.