Solutions to common problems that developers run into can be found below.

Please note that this is a living document so feel free to add anything that you believe may be useful using the format:

```
## Brief Problem Description
<how to solve said problem>
```

## Hot reloading of modifications is not working
If you are developing the web application and you run into the problem where modifications that you are making are not being reflected in the served web application, either without you rebuilding the app or at all, follow the instructions below.

If modifications to the web application source code are not reflected in the served web application at all,
1. Open a Google Chrome window and navigate to the served web application
2. Right click and select "Inspect"
3. Click the "Network" tab at the top of the resulting menu
4. Click the checkbox corresponding to "Disable cache"

If modifications to the web application source code are not reflected in the served web application without you rebuilding the app,
1. Open a new terminal to the root directory of the repository
2. Run `cd groundstation/static && npm run watch`