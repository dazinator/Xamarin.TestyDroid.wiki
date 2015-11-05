# Important Environment Variable
When a TeamCity build agent calls out to TestyDroid.exe to launch an emulator, the likelihood is, that the user account the process is running under does not have a directory for the AVD images configured.

The simplest way to fix this, is to add a new environment variable on the build agent machine: `ANDROID_SDK_HOME` and set this to the path containing the ".android" folder which contains your AVD images. i simply copied the ".android" folder under my user directory, to a location on the build agent, and then set the ANDROID_SDK_HOME environment variable pointing to it.

Then restart the Team City build agent windows service.

# Build Step
When calling TestyDroid.exe from a TeamCity build step, remember to use the `-r TeamCity` argument so that TestyDroid.exe will output test results in a TeamCity format. This will make them appear as a tab on the TeamCity UI.

