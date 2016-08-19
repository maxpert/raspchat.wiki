## Building

In order to compile and run RaspChat you would need
 * **Go 1.5+**
 * **Node 5+ (with npm)**

## Building

Clone the GitHub repository:

        $ git clone https://github.com/maxpert/raspchat.git
        $ cd raspchat

Download required dependencies

        $ ./get_dependencies.sh

To build a distribution package, run:

        $ ./build_dist.sh

This builds the executables, server static resources in `dist` folder.