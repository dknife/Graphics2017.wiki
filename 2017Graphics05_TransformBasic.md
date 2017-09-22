### main.py

``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math
import myDraw as md


t = 0.0


def disp() :

    glClear(GL_COLOR_BUFFER_BIT)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, 1.0, 0.1, 1000)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(2,4,4, 0,0,0, 0,1,0)


    global t
    t += 0.01
    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    # draw objects
    md.drawAxes()

    glTranslatef(0,0,0)
    md.drawTeapotWithAxes(1,0,0)

    glTranslatef(1,0,0)
    md.drawTeapotWithAxes(0,1,0)

    glTranslatef(2,0,0)
    md.drawTeapotWithAxes(0,0,1)

    glTranslatef(-3, 1, 0)
    md.drawTeapotWithAxes(1,1,1)

    glFlush()


# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Test Window")

md.myGLInit()


# register callbacks
glutDisplayFunc(disp)
glutIdleFunc(disp)

# enter main infinite-loop
glutMainLoop()


```

### myDraw.py

``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math

def myGLInit() :

    glClearColor(0, 0.5, 0.5, 0)


def drawTeapotWithAxes(r,g,b) :
    glColor3f(r,g,b)
    glutWireTeapot(0.5)
    drawAxes()


def drawAxes() :
    glLineWidth(4)
    glBegin(GL_LINES)
    # x
    glColor3f(1,0,0)
    glVertex3f(0,0,0)
    glVertex3f(1,0,0)
    # y
    glColor3f(0,1,0)
    glVertex3f(0,0,0)
    glVertex3f(0,1,0)
    # z
    glColor3f(0,0,1)
    glVertex3f(0,0,0)
    glVertex3f(0,0,1)
    glEnd()
    glLineWidth(1)



```

