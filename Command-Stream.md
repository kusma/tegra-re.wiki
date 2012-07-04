The following sequence:

    glClearColor(0.0, 1.0, 1.0, 1.0);
    glClear(GL_COLOR_BUFFER_BIT);
    glFlush();`

Performs the following (`open("/dev/nvhost-gr2d", O_RDWR) = 15`):

    write(15, "\22\0\0\0\1\0\0\0\1\0\0\0\1\0\0\0", 16) = 16
    write(15, "\240x\t\356\214\0\0\0\31\0\0\0", 12) = 12
    write(15, "\240x\t\356\264\0\0\0 t\t\356\0\0\0\0", 16) = 16
    ioctl(15, HIDIOCGRDESCSIZE or HIDIOCGVERSION, 0xbeb8421c) = 0`

Followed by:

    glClearColor(1.0, 0.0, 1.0, 1.0);
    glClear(GL_COLOR_BUFFER_BIT);
    glFlush();`

Which produces:

    write(15, "\22\0\0\0\1\0\0\0\1\0\0\0\1\0\0\0", 16) = 16
    write(15, "@b\v\356\214\0\0\0\31\0\0\0", 12) = 12
    write(15, "@b\v\356\264\0\0\0\0\177\t\356\0\0\0\0", 16) = 16
    ioctl(15, HIDIOCGRDESCSIZE or HIDIOCGVERSION, 0xbe8fb21c) = 0
