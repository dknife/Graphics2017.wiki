``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *


def disp() :

    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, 1.0, 0.1, 1000)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(2,2,2, 0,0,0, 0,1,0)

    # drawing
    glColor3f(1,1,0)
    glutWireSphere(1.0, 10, 10)
    glFlush()


# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)

glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Camera Test")

## INIT
glClearColor(0, 0.0, 0.0, 0)

# register callbacks
glutDisplayFunc(disp)
glutIdleFunc(disp)

# enter main infinite-loop
glutMainLoop()
```