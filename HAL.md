(HAL is this experimental)
Hardware abstraction is made by separating code in 4 layers:
1. Kernel, direct access to components, computer, etc.
2. Drivers, undirect access to components
3. Security, avoid programs to use drivers that requires permission
4. Application

And of course a layer can only a access to adjacent layers.

This system will avoid direct component access to applications (unless it have the correct permission), so for example a virus can’t use direct component to remove .dir and have access to system directory.

Of course the Security layer can be turned off (wip) for testing some programs not adapted to Fuchas security, but adapted to direct OpenOS access (without using OpenOS libraries)

So for the OpenOS program launcher or any OpenComputers VM, it would be like that:
1. Kernel, direct access to components, computer, etc.
2. Drivers, undirect access to components
3. Security, avoid programs to use drivers that requires permission
4. Application (VM/Compatibility Layer)
5. OpenOS (program)

But if i made a "VM" driver this could permit this:
1. Kernel, direct access to components, computer, etc.
2. Drivers (VM driver)
3. OpenOS (program)