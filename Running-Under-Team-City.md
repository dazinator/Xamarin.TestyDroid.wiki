# Important Environment Variable
When a TeamCity build agent calls out to TestyDroid.exe to launch an emulator, the likelihood is, that the user account the process is running under does not have a directory for the AVD images configured.

The simplest way to fix this, is to add a new environment variable on the build agent machine: `ANDROID_SDK_HOME` and set this to the path containing the ".android" folder which contains your AVD images. i simply copied the ".android" folder under my user directory, to a location on the build agent, and then set the ANDROID_SDK_HOME environment variable pointing to it.

Then restart the Team City build agent windows service.

# Build Step
When calling TestyDroid.exe from a TeamCity build step, remember to use the `-r TeamCity` argument so that TestyDroid.exe will output test results in a TeamCity format. This will make them appear as a tab on the TeamCity UI.

# Single Instance Mode
Sometimes, an emulator may not be `killed` and this can lead to it hanging around on your build machine. When calling TestyDroid.exe you can make it check for an already running instance of an Android device, and do different things. Use the `-s` argument (or `--single-instance-mode` is the long version of this) with one of the following:

* `Abort` - Will check for an emulator that is already running on the same port and will throw an exception of one is found. This is the Default.
* `KillExisting`- Will kill the existing emulator that is running on the same port, before launching the new instance.
* `ReuseExisting` - Will re-use the existing emulator that is already running on the same port, else will launch a new one. If it has re-used an existing one, it will leave it open afterwards. This is recommended if you want speedier builds, as you can leave the emulator running which results in a time reduction as no longer need to wait for the device to boot.
* `ReuseExistingThenKill` - Will re-use the existing emulator that is already running on the same port, else will launch a new one. Will kill the emulator afterwards.