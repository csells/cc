I want a "cc" command to use at the command line in the shell that is available
globally on the PATH and when I type something like this:

$ cc create a folder in my projects folder for a new project called foo

it translates it into the following:

$ claude -p "create a folder in my projects folder for a new project called foo"

The intent is to give me a seamless way to work in my shell with normal shell
commands and also have access to the claude CLI for agentic work.

This would be done in the latest stable version of Rust using [the asupersync
crate](https://libraries.io/cargo/asupersync) for async work.

Any updates should result in a newly built version (with a --version flag)
running on the path. Users can learn about it via the --help flag.
