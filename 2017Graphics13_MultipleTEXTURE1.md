``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

# install Pilllow package, then you can use PIL
from PIL import Image
import numpy as np

def loadImage(imageName) :
    img = Image.open(imageName)
    img_data = np.array(list(img.getdata()), np.uint8)
    return img.size[0], img.size[1], img_data


imgW1, imgH1, myImage1 = loadImage("tiger.jpg")
imgW2, imgH2, myImage2 = loadImage("monkey.jpg")

def GLinit() :
    global imgW1, imgH1, myImage1, imgW2, imgH2, myImage2
    glClearColor(0, 0, 0, 1)
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW2, imgH2, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage2)
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW1, imgH1, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage1)

    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_NEAREST)
    glEnable(GL_TEXTURE_2D)




def myDisp ():
    global t
    glClear(GL_COLOR_BUFFER_BIT)

    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW2, imgH2, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage2)

    glBegin(GL_QUADS)
    glTexCoord2fv([0, 1])
    glVertex2fv([0, 0])
    glTexCoord2fv([1, 1])
    glVertex2fv([1, 0])
    glTexCoord2fv([1, 0])
    glVertex2fv([1, 1])
    glTexCoord2fv([0, 0])
    glVertex2fv([0, 1])
    glEnd()

    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW1, imgH1, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage1)
    glBegin(GL_QUADS)
    glTexCoord2fv([0, 1])
    glVertex2fv([-1, 0])
    glTexCoord2fv([1, 1])
    glVertex2fv([ 0, 0])
    glTexCoord2fv([1, 0])
    glVertex2fv([ 0, 1])
    glTexCoord2fv([0, 0])
    glVertex2fv([-1, 1])
    glEnd()


    glFlush()


# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)
glutInitWindowPosition(0,0)
glutInitWindowSize(512,512)
glutCreateWindow(b'my texture')

# initialization
GLinit()


# callback registration
glutDisplayFunc(myDisp)
glutIdleFunc(myDisp)


# enter main loop
glutMainLoop()
```