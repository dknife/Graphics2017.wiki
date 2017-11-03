``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math

# Light Properties
Ld = [1,1,1,1]
Ls = [1,1,1,1]
# Material Properties
Md = [1,1,0,1]
Ms = [1,1,1,1]
shininess = [120]


# initialization
def GLinit() :

    glClearColor(0,0,1,0)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glLightfv(GL_LIGHT0, GL_DIFFUSE, Ld)
    glLightfv(GL_LIGHT0, GL_SPECULAR, Ls)
    glMaterialfv(GL_FRONT, GL_DIFFUSE, Md)
    glMaterialfv(GL_FRONT, GL_SPECULAR, Ms)
    glMaterialfv(GL_FRONT, GL_SHININESS, shininess)


# display callback
def display() :
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    # CAMERA SETTING
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60.0, 1.0, 0.1, 1000)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,2,4, 0,0,0, 0,1,0)
    glLightfv(GL_LIGHT0, GL_POSITION, [1,1,0,1])

    sqrt2 = math.sqrt(2.0)
    glBegin(GL_TRIANGLES)
    # triangle 1
    glNormal3fv([ 1/sqrt2,1/sqrt2,0])
    glVertex3fv([ 0, 1, 0])
    glVertex3fv([ 0, 1, 1])
    glVertex3fv([ 1, 0, 0])
    # triangle 2
    glNormal3fv([-1 / sqrt2, 1 / sqrt2, 0])
    glVertex3fv([ 0, 1, 0])
    glVertex3fv([-1, 0, 0])
    glVertex3fv([ 0, 1, 1])

    glEnd()
    glFlush()

# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE | GLUT_DEPTH |GLUT_RGBA)
glutInitWindowSize(600,600)
glutInitWindowPosition(10,10)
glutCreateWindow(b"Light on Triangles")


GLinit()

# register callbacks
glutDisplayFunc(display)

# enter main-loop
glutMainLoop()
```