``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math

Ld = [1,1,1,1]
Ls = [1,1,1,1]
Lp = [1,1,5,1]
Md = [1,1,0,1]
Ms = [1,1,1,1]
shininess = [127.0]

t = 0

def LightSet():
    glLightfv(GL_LIGHT0, GL_DIFFUSE, Ld)
    glLightfv(GL_LIGHT0, GL_SPECULAR, Ls)
    #spot light setting
    glLightf (GL_LIGHT0, GL_SPOT_CUTOFF, 45.0)
    glLightfv(GL_LIGHT0, GL_SPOT_DIRECTION, [0,0,-1])
    glLightf (GL_LIGHT0, GL_SPOT_EXPONENT, 3.0)
    #

    glMaterialfv(GL_FRONT, GL_DIFFUSE, Md)
    glMaterialfv(GL_FRONT, GL_SPECULAR, Ms)
    glMaterialfv(GL_FRONT, GL_SHININESS, shininess)

def LightPosition(t):
    Lp[0] = 5.0*math.sin(t)
    Lp[1] = 5.0*math.cos(t)
    glLightfv(GL_LIGHT0, GL_POSITION, Lp)

def glInit() :
    glClearColor(0,1,0,1)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_DEPTH_TEST)
    LightSet()


def disp() :
    global t
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    # CAMERA
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    #gluPerspective(60, 1.0, 0.1, 1000)
    glOrtho(-6,6,-6,6, -100,100)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,10, 0,0,0, 0,1,0)

    t+= 0.01
    LightPosition(t)
    # OBJECTS
    for x in range(-5, 6) :
        for y in range(-5, 6) :
            glPushMatrix()
            glTranslatef(x, y, 0)
            glutSolidSphere(0.5, 20,20)
            glPopMatrix()

    glFlush()

# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE | GLUT_DEPTH | GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(50,50)
glutCreateWindow(b'Hello Lights')

# initialization
glInit()

# register callbacks
glutDisplayFunc(disp)
glutIdleFunc(disp)


# enter main loop
glutMainLoop()
```