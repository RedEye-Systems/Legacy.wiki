# Release v5.0 Particle Pipeline

 * Added module phyisics: updates particle manager using fixed, timed-steps or engine par delta time.
 * Added particle emitter: stores simulation data and handles particle iteration
 * Added particle emitter gameobject component: places referenced particle emitter resource in the scene.
 * Added new particle resources:
    * Emission: stores spawning and phyical properties
    * Rendering: stores orientation, graphics and lighting properties
    * Emitter: stores an emission resource and rendering resource
 * Added emitter workspace: editor window that comfortably allows modifying all the different properties of a simulation. Includes a viewport with its own camera and controls.
 * Improved GPU memory usage. Increased maximum supported rendering lights from 64 to 203 for light components and up to 508 for particle point lights.
 * Added primitive resource manager: reference counts loaded primitives
 * Added physics and rendering profiling methods to measure each system's performance.

# Release v4.0 ***Big Chunky Update***

* Graphics:
    * Added and implemented **Deferred Light Shading**!
        * New render pipeline can toggle lighting modes.
        * **Added Component Light**!
        * Support for material Shininess value.
    * Added **Commponent Water**!
        * Implemented **dynamic foam** on water!
          * New shader's internal values are parsed and uploaded to the shader. You may now request the depth texture generated each frame.
        * Because of new render pipeline, we configured a water component that works automatically with and without deferring.
        * Implemented procedure automatically generate your own water resource. You may select if you want deferred or not (**engine scene**, everything we use on the engine you can implemented it step by step with our editor tools!).
* **Performance**:
    * Implemented Gameobject's and components' Hash Table (RE_GOManager class). 
        * **Hash Table removes using new's, delete's and UUID** (windows). Now using UID (unsigned long long) generated with our random generator (playing with **bitwise operators**) to reference any gamepbject or component.
        * Upgraded Hash Table array's to **dynamic arrays**, increasing array size when full.
        * Implemented RE_GOManager on scene and gameobjects resources (Model, Scene and Prefab).
        * **New serialization** based on Hash Table direct memory copying.
        * Using Hash Tables allows **x3 faster iteration** in scene elements. All data is neatly stored together and removes using pointers to access all elements.
    * Code CleanUp:
        * **Removing warning**s.
        * Implementing **C++ casts** (dynamic, static, const and reinterpret).
        * **Zero recursivity** methods.
        * **Removing App pointer**, welcome static values.
    * Fixed some OpenGL errors and warnings. We found them thanks to adding new debug log polling from opengl.
* Resources:
    * Implemented **erase resources**. It updates other resources with dependencies.
    * Visual upgrade on panel assets.
    * Fixed thumbnails; although an issue remains where some gameobjects and material thumbnails don't render properly.
* Usability
    * Implemented **destroy GameObject**!
    * Added create prefab from any gameobject of hierarchy.
    * Added **Gizmo** (ImGuizmo).
    * Added and implemented **Commands!** You can do and redo all transformation changes!
    * New window monitoring all scene transforms (debug pruposes).
    * Added **OpenGL Debug Output**. Now automatcally send logs to console!
    * "New Scene" and "Save Scene" Buttons. PopUp window opens before closing if current scene changes haven't been save.
* Implemented all primitives from **par_shapes.h**
* Added functional Grid Component!
* Added and implemented new AudioModule with **Wwise**!
    * You can configure the folder of output from wwise editor inside of engine folder for **hot reloading** new changes inmediatly!
    * Added new audio module panel which to send calls to Wwise.
* Added internal custom profiling. Key method calls are recorded when starting profiling session. Session may be paused and resumed later on. Having recorded at least a method displays a button to save session to file and another to clear them.
* Current WIP issues:
    * [Thumbnail camera not positioning correctly for rendered icons](https://github.com/juliamauri/RedEye-Engine/issues/3)
    * [Primitive's AABBs do not enclose geometry](https://github.com/juliamauri/RedEye-Engine/issues/2)
    * [Thumbnail not rendering models and crashing](https://github.com/juliamauri/RedEye-Engine/issues/1)

# Release v3.2

* Added and implemented **EASTL** and EA libraries' dependencies. Good bye STD.
* Fixed **Dynamic AABB Tree** crash.

# Release v3.1

* Added **shader parsing** for uniform values.
* Added **Dynamic AABB Tree**
* Added **Gerstner Wave Shader**
* Added **Spherical Skybox**
* Added **Thumbnails** for assets panel

# Pre-Release v3.0

* Added **Default Material and Shader resources** for a little start.
* Added **Grid and Plane primitive component**. You can make your own materials.
    * Plane can **convert to mesh**, for change it's material.
* Added **Material Editor Window**. You can make your own materials.
* Added **Shader Editor Window**. You can compile your own shader and select/edit or create shader files.
* Complete **New resource system**. The biggest internal change.
    * Added and implemented **New resource class** to manage all files from assets. Contains information about the resource and  it's resource can be identified by the meta referenced all importable assets. All information on assets is redeable and the new resources created by the user it's serialized in JSON and all the files on library the name is md5 and it's serialized by binary.
        * Added **Model, Texture and SkyBox resources** with import settings.
        * Added **Scene and Prefab resources** for gameobject serialization.
        * Added **Material resource** compartible with model importer.
        * Added **Shader resource** for customizable shaders.
    * Added **Assets Panel**. Shows all resources from assets folders and you can drop any type of files/folder/zip, the engine will copy and detect the importable files. You can select the resource and watch the resource information on inspector panel.
    * Added **Read Asset Changes** for detecting any dropped file and import. Own virtual filesystem of assets directory.
    * Added **New resource manager** that handles all recources with **reference counting** for memory management.

# Release v2.0
* Added **Scene Serialization** on Play. Scene's root is saved as prefab until stop resets scene from prefab.
* Added **Mouse Picking** using Raycast optimized using a **Quadtree**.
* Added **Frustum Culling**. Activating camera's "override cull" will swap the frustum used for culling scene. Frustum culling can be disabled through configuration window. It uses Quadtree to collect intersections quicker.
* Added **Camera Aspect Ratio**. Options include: Fit Window, Square 1x1, Traditional TV 4x3, Movietone 16x9 and Personalized. Personalized aspect ratio allows user to freely set camera's aspect ratio. Window resize adapts camera and viewport.
* Added Event System. Used to dynamically control scene game objects and make calls between managers/modules/importers...
* Added **Skybox**.