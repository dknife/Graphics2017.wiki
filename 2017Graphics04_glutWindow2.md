``` python

from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *


def disp() :
    glFlush()

# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Test Window")

# register callbacks
glutDisplayFunc(disp)

# enter main infinite-loop
glutMainLoop()


```