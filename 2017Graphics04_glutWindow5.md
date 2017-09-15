### main.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math
import myDraw as md


t = 0.0


def disp() :

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(15, 1.0, 0.1, 100)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,2,5, 0,0,0, 0,1,0)


    global t
    t += 0.01
    # reset buffe
    glClear(GL_COLOR_BUFFER_BIT)

    # draw objects
    for i in range(0,10) :
        md.drawMyCircle(t, -i*0.5)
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
    glLineWidth(4)
    glClearColor(0, 0.5, 0.5, 0)


def drawMyCircle(time, zVal) :

    # a Circle
    angle = 0.0
    angleStep = 2.0 * 3.141592 / 100.0

    glBegin(GL_LINE_LOOP)
    for i in range(0, 100):
        angle += angleStep
        glVertex3f(math.cos(angle), math.sin(angle), zVal)
    glEnd()

    # a Rotating Line
    glBegin(GL_LINES)
    glColor(1, 1, 0)
    glVertex3f(0, 0, zVal)
    glColor(0, 1, 0)

    glVertex3f(math.cos(time), math.sin(time), zVal)
    glEnd()


```