The engine has the main file doing a lot of things

The first primary thing in the Current version has it run the Start function inside of StaterApp.java (app\source\main\java\engine\StarterApp.java)
This function is what controls how the game inside works. it creates the scene and it sets up all of the components and game objects
If you have ever worked with the unity engine you will understand this engine almost entirely instantly as this engine does its best to mimic it to probably dangerous legal levels 8l

You can also add your own custom components by creating a class and naming it whatever Then extending Component (#import engine.Behaviors.Component)
This will settup automaticaly transform and gameobject refrences. It also sets up a start() functions wich you need to @override to use in your custom class The same goes for the Per frame function called update() wich also needs to be overwritten.

To actually insert meshes or shaders currently you must reference them by file path directly in your systems file path (This will be changed shortly to use a different method) you can create a new mesh by calling their loadMeshFromFile or LoadShaderFromFile And with the in progress images it will include a LoadImageFromFile function. 

To create a material call new Material() and pass a SurfaceShader given from LoadShaderFromFile() This currently only loads the Materials Shader input but in the future will automaticaly setup all of the propertys the shader has. As for the moment to add a new property to a material you can call the CreateProperty function where you can either take a pre existing Material property or create a new one. 

to create a new material property call CreateProperty and pass in The Name (String), ThePropertyType (ShaderPropertyType) and the Property default value 
The currently only implimentd types are Vector3, Vector2, Matrix, Color, float, int, bool.

