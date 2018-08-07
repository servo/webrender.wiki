These are a few useful resources for hacking on WebRender.

# Overviews

* https://github.com/servo/webrender/wiki — high-level description of the architecture
* https://github.com/servo/webrender/issues — bug list; feel free to comment if you're interested in helping out with something
* https://air.mozilla.org/bay-area-rust-meetup-february-2016/ — talk explaining WebRender from a birds'-eye view

# Various links

* https://open.gl/ — modern OpenGL tutorial
* https://www.opengl.org/wiki/ — very useful resource for exhaustive explanations of OpenGL features
* The chromium/blink developers already try to use the gpu for drawing, see [here](https://www.chromium.org/developers/design-documents/gpu-accelerated-compositing-in-chrome) some documentation of their implementation. 

# Useful tools

Here is a list of useful tools to work on or with WebRender.

## overlay debugging

The ```RendererOption``` struct has a set of flags that can be set to enable displaying various debugging information on top of the rendered content. These can be toggled with keyborad shortcuts when running wrench or the examples (See the keyboard input handling code in [wrench/main.rs](https://github.com/servo/webrender/blob/master/wrench/src/main.rs)).

## wrench

WebRender debugging and testing tool

 - Live-editing of scenes described in yaml files.
 - Replay WebRender recordings.

This tool is under the [wrench](https://github.com/servo/webrender/tree/master/wrench) directory in this repository.
```cargo run -- --help``` in the wrench directory to see more information about how to use this tool.

## WebRender debug server

When compiled with the "debugger" feature flag, WebRender starts up a debug server that can be accessed with a browser. The web interface allows toggling overlay debugging information and visualizing useful information such as the display list, and batches.

example:

```bash
# go to wrench's directory
cd wrench
# show one of the test files with the debug server enabled
cargo run show reftests/image/tile-size.yaml --features 'webrender/debugger'
# show the web interface
firefox ../debugger/index.html
```

## apitrace

Works out of the box.

Project page: https://github.com/apitrace/apitrace

## nvidia linux debugger

Project page: https://developer.nvidia.com/linux-graphics-debugger

## Mesa environment variables (Linux) 

Mesa provides some useful environment variables, for example ```INTEL_DEBUG=perf``` adds performance logging to stdout.

See http://www.mesa3d.org/envvars.html for a comprehensive list.

## Profiling with the Gecko profiler

WebRender in Gecko is compatible with the built-in profiling infrastructure, however WebRender's threads are not recorded by default and must be added. The thread names to add in the profiler settings are:

- WRRenderBackend
- WRSceneBuilder
- WRWorker
- Renderer

You can copy and paste the following: `GeckoMain,Compositor,WRRenderBackend,WRSceneBuilder,WRWorker,Renderer`

## Built-in frame capture tool

WebRender has a debugging feature that serializes most of the internal state in a way that can be replayed in wrench (and inspected manually by looking at the generated text files).
This is integrated in Firefox Nightly and can be used by setting the `ENABLE_WR_RECORDING` environment variable and pressing `Ctrl + SHift + 3`. Upon hitting these keys a folder `wr-capture` will be created in the local directory (if you didn't start Firefox from a terminal, it's most likely in the home folder on Linux).

To replay the capture in wrench, use the `wrench load <capture-path>` command.

Kvark wrote some more info about the tool on [his blog](https://kvark.github.io/webrender/debug/ron/2018/01/23/wr-capture-infra.html).