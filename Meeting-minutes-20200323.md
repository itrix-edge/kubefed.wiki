Weekly work report:

1. kubefed run failed on Xavier.
2. According to the log description, the problem may be the program cannot run on ARM64 architecture.
3. Check official release info and git issues, we can't confirm whether it can support ARM64.
4. Check makefile, found that it reserved ARM parameters. 
5. Try to rebuild code and docker image.
6. The kubefed's api kubefedctl can run now.

Next week, Kevin will test to deploy Kubefed controller-manager by helm. 

