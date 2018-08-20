Welcome to the FMU-proxy wiki!

FMU-proxy is a framework for accessing FMUs in a language and platform independent way. This is achieved using well established RPC technologies. Due to the technologies involved, clients and servers for FMU-proxy can be written in almost any language, on any platform! 

Server implementations already exists for C++ and JVM, while clients implementations exists for C++, JVM, Python and JavaScript. And its easy to add more, as the RPC generates most of the code for you! 

FMU-proxy is different from other framework for distributed FMU invocations such as DACCOSIM, FMI GO! and Coral in that it completely separates itself from the master algorithm. FMU-proxy _just_ gives you access to an FMU over the wire. 

The idea is that other applications should use FMU-proxy for networking, in stead of each one creating their own solution.
