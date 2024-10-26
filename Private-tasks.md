# Private tasks
Private tasks are tasks that can be called as a dependency from another task, but not as entry point for the file. Here's an example:
```
say = echo

private init():
    @echo off

private hello(init):
    $(say) hello world

run(hello):
    $(say) hi!
```
In this example, you can call the file with `run` as entry point, but not `init` or `hello`.