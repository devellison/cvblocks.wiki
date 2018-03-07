# CVBlocks Wiki
Welcome! Just getting started here..
I'm hosting CVBlocks at https://www.bzlearning.com/cvblocks/ if you want to play with it.

See the [README.md](https://github.com/devellison/cvblocks/blob/master/README.md) for current build instructions.  You can build it and run it locally as well - there is no server component required.  If it is hosted though, to use the camera you'll need to be running HTTPS.

## File information
I'm using the [Blockly Developer Tools](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html) (`./output/blockly/demos/blockfactory/index.html` locally after pulling the dependencies down) to create and modify the blocks and toolbox when possible.  I save all the .xml output from it to the `./templates/` directory.  `build.py` is then used to modify them and insert them into `index.html` for the build.

All of the Javascript is stored in the `./src` directory.

### Important files
* `./build.py` - Script to pull the templates together into `index.html`
* `./get_deps.py` - Script to retrieve the dependencies for CVBlocks, placing them into `./output/`
* `./output/` - Build directory created by the scripts above. `./output/index.html` is the CVBlocks landing page.
* `./src/cvblocks.css` - Style sheet for CVBlocks
* `./src/cvblocks.js` - Mostly glue code between CVBlocks and HTML interface.
* `./src/cvblocks_blocks.js` - Blockly block definitions for CVBlocks
* `./src/cvblocks_core.js` - Core javascript for CVBlocks
* `./src/cvblocks_functions.js` - Function implementations for blocks called by generated code
* `./src/cvblocks_gen.js` - Code generators for the blocks
* `./templates/block_library.xml` - Blockly Developer Tools block library.
* `./templates/index_template.html` - `Index.html` with markers where the XML defs should be inserted
* `./templates/toolbox.xml` - Blockly Developer Tools toolbox definition.
* `./templates/workspace_blocks.xml` - Blockly Developer Tools workspace definition

## Current Roadmap
### High Priority
* Histogram canvas and other basic visual analytics.
* Typed variables for images, contours, etc.
* Rework contours with new typed variable setup
* Fix onFrame pipeline so that conditionals don't break step selections.

### Medium priority:
* Block unit testing
* Implement all the (relevant?) things in OpenCV.js.

### Longer term:
* Really want a slider block for numeric controls
* Get all the things in OpenCV into OpenCV.js.  Noticeably missing
parts that I really want so far: LUT()

## Acknowledgements 
CVBlocks is my attempt to glue together a couple of really awesome Open Source projects, [OpenCV](https://github.com/opencv/opencv) and [Blockly](https://github.com/google/blockly).  Without the hard work of the people who have worked on those it simply wouldn't exist.  Many thanks also to Eli Grey for [FileSaver.js](https://github.com/eligrey/FileSaver.js ), which made saving design files a breeze.