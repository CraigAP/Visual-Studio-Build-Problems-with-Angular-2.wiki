I'm trying to use Angular2 and TypeScript in Visual Studio 2015.  Initially I had lots of problems with TypeScript configurations.  I've downloaded the latest version of VS 2015, and it's looking much better.  I followed the directions in [this helpful tutorial](https://www.typescriptlang.org/docs/handbook/asp-net-core.html) pretty closely and got to the point where TypeScript works perfectly.

I then moved on to the "Add Angular 2" section of the tutorial.  After making the changes called for there, I can no longer build the project.  I get the error: "MSB6006 "tsc.exe" exited with code 1".

If I checkout the "addtypescript" commit, undoing the Angular changes, it builds again.  The changes for Angular seem small and straight-forward, but they cause this error.

I would be interested to see if others are having this problem and have found a solution.
