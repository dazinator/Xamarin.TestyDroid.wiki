
1. In Visual Studio, add a new project, and select "Unit Test App" from the Android sub menu:


2. In your new project, open "AndroidManifest.xml" and make a note of the package name - you will need this later.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android" package="yourpackagename" android:versionCode="1" android:versionName="1.0" android:installLocation="auto">
	...
</manifest>
```

3. Next, add a new class to your tests project that looks like this:

```c#
namespace Your.Default.Namespace
{
    [Instrumentation(Name = "your.default.namespace.TestInstrumentation")]
    public class TestInstrumentation : TestSuiteInstrumentation
    {
        public TestInstrumentation(IntPtr handle, JniHandleOwnership transfer) : base(handle, transfer)
        {
        }

        protected override void AddTests()
        {           
            AddTest(Assembly.GetExecutingAssembly());
        }
    }
}
```

Note: You will obviously want to put it in the correct namespace for your project. The important thing is the attribute above this class. The Name property of this attribute must be set to the namespace of this class, in lower case, plus the class name in the correct case! 

Make a note of this value - will refer to this as the `ClassPath`

Together, the `PackageName` and the `ClassPath` allow us to identify and launch the instrument (run the tests) on the android device.

4. Add the `Xamarin.TestyDroid` NuGet package to your solution. Found on NuGet here: https://www.nuget.org/packages/Xamarin.TestyDroid/

**The next steps you will most likely want to put in your automated build process (like Team City) etc:**

5. Do a release build of your tests project to produce which produces an APK file.

6. Run Xamarin.TestyDroid.exe with the necessary arguments - it will launch an emulator, load your AVD, install your tests APK, and kick off the tests, reporting the tests outcome.

You can run Xamarin.TestyDroid from the Package Manager Console in VS if you wish to test this:

Example (substitute arguments as necessary) - see README for decription of arguments.
```
Xamarin.TestyDroid.exe -e "C:\Program Files (x86)\Android\android-sdk\tools\emulator.exe" -d "C:\Program Files (x86)\Android\android-sdk\platform-tools\adb.exe" -f "src\YouTestsProject\bin\Release\your.tests.apk-Signed.apk" -i "AVD_GalaxyNexus_ToolsForApacheCordova" -n "package name" -c "your.default.namespace.TestInstrumentation" -w 120 -v
```


