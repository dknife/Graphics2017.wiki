``` python

from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math


angle = 0.0

def drawRect() :

    glBegin(GL_LINE_LOOP)
    glVertex2f(-1, 1)
    glVertex2f(-1,-1)
    glVertex2f( 1,-1)
    glVertex2f( 1, 1)
    glEnd()




def disp() :
    global angle
    angle += 0.001

    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, 1.0, 0.1, 1000)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(4.0*math.cos(angle),4,4.0*math.sin(angle), 0,0,0, 0,1,0)

    # drawing
    glColor3f(1,1,0)
    drawRect()

    glColor3f(1, 1, 0)
    glTranslatef(0,0,1)
    drawRect()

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
glutIdleFunc(disp)

# enter main infinite-loop
glutMainLoop()

```