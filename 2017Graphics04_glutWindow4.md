### main.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math
import myDraw

t = 0.0



def disp() :
    global t
    t += 0.01
    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    # draw objects
    myDraw.drawMyCircle(t)
    glFlush()

# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Test Window")

myDraw.myGLInit()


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


def drawMyCircle(time) :

    # a Circle
    angle = 0.0
    angleStep = 2.0 * 3.141592 / 100.0

    glBegin(GL_LINE_LOOP)
    for i in range(0, 100):
        angle += angleStep
        glVertex2f(math.cos(angle), math.sin(angle))
    glEnd()

    # a Rotating Line
    glBegin(GL_LINES)
    glColor(1, 1, 0)
    glVertex2f(0, 0)
    glColor(0, 1, 0)

    glVertex2f(math.cos(time), math.sin(time))
    glEnd()


```