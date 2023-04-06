## Note
#### This is for advanced users only as it exposes the user to complicated maths and equasions!

# Installation
Get and install the editor into studio [here](https://www.roblox.com/library/13017586428/EasingStyle-Editor), It's completely free!

# Windows
## Equasion editor
Once installed correctly, in the Plugins tab should be a button to open the editor.

![easingEditor equasion editor](https://user-images.githubusercontent.com/102032123/230376809-ad84579b-10c1-45cb-b15d-68489df1e9d4.png)

To create an easing style you must provide the code editor a function with a number argument attached to the function.
```lua
return function(x) -- linear
   return x
end
```

In the example above, the x variable is the durationDelta, a number between 0 and 1 that determines the position of the tween.
The editor comes with pre-made easing equasions. To load a pre-made easing, click the "LOAD PRESET" button and select of the pre-made easing styles.

**THE FUNCTION MUST ALWAYS RETURN A NUMBER!**



## Grapth preview
The grapth window generates a grapth of the tweenDelta, or the function of the easing.

![thumb easing prev](https://user-images.githubusercontent.com/102032123/230375860-da4a5b6a-909e-4274-8e1e-8ecb161f9432.png)



## Easing Tester
The easing tester window allows the user to test the custom made easing style.
The ball represents the delta position of the tween in a line.

![easingEditor tester](https://user-images.githubusercontent.com/102032123/230376439-f664d838-24a1-48b1-8096-94afb886e6d9.png)


# Exporting the easing
The editor does not save the custom made easing style to the game's files, to add the easing to the game we must use the [TweenStep:AddCustomEasingStyle()](https://github.com/Davvex87/TweenStep/wiki/Usage-&-Examples#making-custom-easingstyles) function, copy the equasion from the editor, paste it in the TweenStep function and remove the "return" keyword from the start of the function.