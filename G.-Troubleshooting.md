# Troubleshooting
This wiki page is dedicated to common troubleshooting problems that you might encounter while installing and using brains-py.

## ImportError: DLL load failed while importing win32api: The specified module could not be found.

The win32api library is needed in order to handle multi-threading on Windows machines. This is required in order to make sure that once a program starts sending data to the devices, using the driver, this can be stopped safely. 

This error is caused by a difference in the installation between the library versions. Sometimes, pypiwin32 automatically installs the library pywin32 in an incorrect version. The problem can be solved by running the following command in your environment:

`pip install --upgrade pywin32==225`