``` python

from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

x = 1.0

def disp() :
    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    #draw a triangle
    glBegin(GL_LINES)
    glColor(1,0,0)
    glVertex2f(0,0)
    glColor(0,1,0)
    global x
    x -= 0.0001
    glVertex2f(x,0)
    glEnd()
    glFlush()

# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Test Window")

# register callbacks
glutDisplayFunc(disp)
glutIdleFunc(disp)

# enter main infinite-loop
glutMainLoop()


```