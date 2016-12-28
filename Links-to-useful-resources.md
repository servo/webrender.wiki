These are a few useful resources for hacking on WebRender.

# Overviews

* https://github.com/servo/webrender/wiki — high-level description of the architecture
* https://github.com/servo/webrender/issues — bug list; feel free to comment if you're interested in helping out with something
* https://air.mozilla.org/bay-area-rust-meetup-february-2016/ — talk explaining WebRender from a birds'-eye view

# OpenGL

* https://open.gl/ — modern OpenGL tutorial
* https://www.opengl.org/wiki/ — very useful resource for exhaustive explanations of OpenGL features

# Useful tools

Here is a list of useful tools to work on or with WebRender.

## overlay debugging

The ```RendererOption``` struct has two boolean fields which can be used to add some debugging information on top of the rendered content:

 - ```debug``` shows the tiles and the number of primitive affecting each tile.
 - ```enable_profiler``` to display some coarse profiling information as well as the number of frames per seconds, number of batches, etc.

## wrench

WebRender debugging and testing tool

 - Live-editing of scenes described in yaml files.
 - Replay WebRender recordings.

This tool is under the [wrench](https://github.com/servo/webrender/tree/master/wrench) directory in this repository.
```cargo run --help``` in the wrench directory to see more information about how to use this tool.

## apitrace

Seems to work out of the box, at least with simple WebRender test cases.

Project page: https://github.com/apitrace/apitrace

## nvidia linux debugger

Project page: https://developer.nvidia.com/linux-graphics-debugger

## Mesa environment variables (Linux) 

Mesa provides some useful environment variables, for example ```INTEL_DEBUG=perf``` adds performance logging in stdout.

See http://www.mesa3d.org/envvars.html for a comprehensive list.
