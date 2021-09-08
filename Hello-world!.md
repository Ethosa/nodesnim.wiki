<div align="center">
  <h1>Hello world!</h1>
  <h3>With this, you can write hello world program step by step :eyes:</h3>
</div>

## So get started!
For begun we import `nodesnim` lib. I hope you don't need help with the library install? :eyes:  
if you still need - https://github.com/Ethosa/nodesnim#install
```nim
import nodesnim
```  

Then we create a window with specific params, for example:
```nim
Window("Hello, world!", 640, 360)
```
`"Hello, world"` is a window title.  
`640, 360` - is a window size.  
:eyes:

Now we can build our scene! :japanese_goblin:
For this, the library uses a specific syntax:
```nim
build:
  - Scene my_first_scene:
    - Label hello_world:
      call setText("Hello, world!")
      call setTextAlign(0.5, 0.5, 0.5, 0.5)
      call setSizeAnchor(1, 1)
      call setBackgroundColor(Color(31, 45, 62))
```
Let's get straights now.
`build` - is a macro for AST processing with YML-like syntax.  
`- Scene my_first_scene` - here we create new node with type `Scene` named `my_first_scene`.  
`- Label hello_world` - similarly with previous.  
`call setText("Hello, world!")` - this similarly with `hello_world.setText("Hello, world!")`.  

And in the end, for everything to work ...
```nim
addMainScene(my_first_scene)
windowLaunch()
```

Full code here: https://github.com/Ethosa/nodesnim/tree/master/examples/hello_world