``` python

from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math

def reshape(w,h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, w/h, 0.1, 1000)


def disp() :
    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)


    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(3, 3, 3, 0, 0, 0, 0, 1, 0)

    glutSolidTeapot(1.0)
    glFlush()


# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Test Window")

glClearColor(0, 0.0, 0.0, 0)


# register callbacks
glutDisplayFunc(disp)
glutReshapeFunc(reshape)

# enter main infinite-loop
glutMainLoop()
```