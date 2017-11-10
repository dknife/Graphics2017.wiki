``` python

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from PIL import Image
import numpy as np

def loadImage(imageName) :
    img = Image.open(imageName)
    img_data = np.array(list(img.getdata()), np.uint8)
    return img.size[0], img.size[1], img_data

#### create my own image
myImage = [
    [[0, 0, 255],[0, 0, 255],[0, 0, 255],[0, 0, 255]],
    [[255, 255, 0],[0, 0, 0],[0, 0, 0],[0, 255, 0]],
    [[255, 255, 0],[0, 0, 0],[0, 0, 0],[0, 255, 0]],
    [[255, 0, 0],[255, 0, 0],[255, 0, 0],[255, 0, 0]]
    ]

imgW = len(myImage[0])
imgH = len(myImage)


imgW, imgH, myImage = loadImage("monkey.jpg")

print(imgW, imgH)

def GLinit() :
    global imgW, imgH, myImage
    glClearColor(0, 0, 0, 1)
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW, imgH, 0, GL_RGB, GL_UNSIGNED_BYTE, myImage)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_NEAREST)
    glEnable(GL_TEXTURE_2D)


def myDisp ():
    glClear(GL_COLOR_BUFFER_BIT)

    glBegin(GL_QUADS)
    glTexCoord2fv([0, 2])
    glVertex2fv([-1, -1])
    glTexCoord2fv([2, 2])
    glVertex2fv([1, -1])
    glTexCoord2fv([2, 0])
    glVertex2fv([1, 1])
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


# enter main loop
glutMainLoop()


```