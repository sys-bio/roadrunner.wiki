Updated June, 2018

# Branches

The two branches that should always safely build are `master` and `develop`. All other branches are for the development of experimental features, so they may not build properly. 

If you are creating a new fix or feature, create a new branch from `develop`, and when you are done, pull it back in.

# LLVM

Right now, sources only build from an edited version of LLVM 3.5.2, a link to which is on the building from sources page.

We are currently in the process of transitioning to LLVM 6.0.0