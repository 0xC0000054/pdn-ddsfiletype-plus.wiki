## Installing the plugin

1. Close Paint.NET.
2. Place DdsFileTypePlus.dll, DdsFileTypePlusIO_x86.dll and DdsFileTypePlusIO_x64.dll in the Paint.NET FileTypes folder which is usually located in one the following locations depending on the Paint.NET version you have installed.

  Paint.NET Version |  FileTypes Folder Location
  --------|----------
  Classic | C:\Program Files\Paint.NET\FileTypes    
  Microsoft Store | Documents\paint.net App Files\FileTypes

3. Restart Paint.NET.

## Using the plugin

Due to a limitation of the Paint.NET plugin API you must rename the file to use the .dds2 file extension before the plugin can load it.   
For example, if your DDS file is named `MyFile.dds` you would rename it to `MyFile.dds2`.

### Creating and editing cube maps

See [[Cube Maps]]
