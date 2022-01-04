This is an experiment to provide the compatibility packages to replace the steam-linux-runtime and a crossdev/portage managed ROOT containing the cross-built packages required by Proton.

## How can this work?

The steam-runtime provides various libraries at versions which are maintained according to the runtime release, which is targeted by game makers.  This allows game developers to ensure their game works with a known set of libraries, which Valve maintains in a specific runtime release.  In Gentoo, we can emerge compatibility libraries which can meet the expectations of those games alongside the system version, as long as compatibility ebuilds are carefully crafted.  This can substantially reduce the memory requirements of running Steam since mostly normal system libraries will be used, and all of your usual optimisations apply.

I will put any needed compatibility ebuilds in this repository.

Proton is normally built against the current Steam Runtime and Steam SDK.  But it doesn't have to.  It uses mostly upstream libraries, and where they differ, it's mostly to enable them to build and work within the Proton system.  I have my own fork of Proton which builds on "my Gentoo system", as a first step.  It works.  Really well.  Even has built-in Gallium-Nine support, so it achieves excellent dx3d9 performance on supported hardware, and makes use of the system app-emulation/gallium-nine-standalone package. 

As part of the building process for Proton, it is necessary to have working i686-w64-mingw32 and x86_64-w64-mingw32 cross toolchains with POSIX-threads support.  So I made the modifications necessary to make this work.  The cross-pkg-config support wrapper from crossdev also needed modifying to work with the Proton build.  With those prerequisites met, it was possible to build Proton, but it occurred to me, it should be possible to use the cross-emerge framework to use Portage to build and manage the various components needed for Proton, and maybe even Proton itself.

## Next steps

I've currently managed to use cross-emerge to build the needed cross gstreamer libraries and all dependencies, I needed to make some changes to get this to work. In particular, portage "dobin" doesn't normally account the Windows executable suffix ".exe", where a lot of packages assumed the binary was just the name, and would fail to install.  Some packages didn't correctly build Windows DLLs, especially packages with simple Makefiles, instead of proper build systems.  For example, bzip2.

I now need to modify Proton to build against the "cross-emerged" packages, it should be straightforward.  But who knows...

## Why isn't there anything here yet?
There will be soon.  I want to focus on getting it working for me, before I encourage anybody else to try it and break their system!  If anybody is interested in helping, or wants to try it at their own risk, I would be quite happy to share what I have.  Leave me a message.
