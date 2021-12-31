List of response code translations for developers:

| Code       | Name                 | Explanation                                                                                  |
|------------|----------------------|----------------------------------------------------------------------------------------------|
| 0          | **CENTAUROS_ALL_OK** | No error has occurred,  operation performed as expected                                      |
| 1          | **EIO**              | There was an IO error, this could be many things  such as a file not existing on disk        |
| 2          | **EINVARG**          | 1 or more of the arguments passed  to a function were invalid                                |
| 3          | **ENOMEM**           | The OS has run out of memory and  could not allocate the requested memory                    |
| 4          | **EBADPATH**         | The path specified could not be resolved                                                     |
| 5          | **EFSNOTUS**         | The part of the filesystem that was trying to  be accessed could not due to ownership rights |
| 6          | **ERDONLY**          | The file is read-only and cannot be written to                                               |
| 7          | **EUNIMP**           | The function being called is unimplemented                                                   |
| 8          | **EISTKN**           | The process or process slot requested is in use and cannot be issued                         |

These codes are defined in [status.h](https://github.com/JustAnother-Programmer/Centaur-OS/blob/main/src/status.h).