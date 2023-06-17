### Features:
- Automatically organize ungrouped material properties by their underlying type (Eg. Textures, Ranges, Floats, etc.)
- Group properties together that follow the convetion [Group GroupName].
- Search for properties
- Display enabled passes.
- "Edit Shader" button that also works with Amplify Shader Editor.

Really useful for Node-based or AI-generated shaders that have a lot of properties exposed.

![image](https://github.com/KrisDevelopment/OrganizedShaderGUI/assets/35272196/65d361b8-855a-411b-9e15-5ce0d036d649)

Groups are defined directly in the property's public name. For example, a property named ` [Group World-Blend-Options] "World blend enabled" ` will appear as part of a new World-Blend-Options group. Supports only one word for a group name (deeming hyphens necessary if the words are multi-component).

The name of the Shader GUI is "KrisDevelopment.OrganizedShaderGUI". Placing this string in the Custom Shader GUI field of Amplify or as CustomEditor in your HLSL code will draw the shaders with it.

HLSL Example:

![image](https://github.com/KrisDevelopment/OrganizedShaderGUI/assets/35272196/1a9a29c6-acd6-4705-8314-c9367d2f882f)

Amplify Example:

![image](https://github.com/KrisDevelopment/OrganizedShaderGUI/assets/35272196/f6f9d802-2bf4-4f0c-9ea8-c840c2e53771)

The GUI also supports searching for properties. Here's an example:

![image](https://github.com/KrisDevelopment/OrganizedShaderGUI/assets/35272196/e118ad2d-6d25-4b32-9119-50c8b3241a2f)
