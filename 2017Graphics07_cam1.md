``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *


def reshape(neolbi, nopi) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50,neolbi/nopi,0.1,1000)
    glViewport(0,0, neolbi, nopi)


def disp() :

    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,1,3, 0,0,0, 0,1,0)

    # drawing
    glColor3f(1,1,0)
    glutWireSphere(1.0, 10, 10)
    glTranslatef(0,0,-2)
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
glutReshapeFunc(reshape)


# enter main infinite-loop
glutMainLoop()
```