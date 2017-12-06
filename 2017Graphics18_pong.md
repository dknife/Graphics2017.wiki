``` python
import pygame
from pygame.locals import *
from sys import *
import random

WIDTH = 640
HEIGHT = 480
PADDLEW = 10
PADDLEH = 50


def waitForKeyPress():
    for event in pygame.event.get(QUIT): # get all the QUIT events
        pygame.quit()
        exit()
    for event in pygame.event.get(KEYUP): # get all the KEYUP events
        if event.key == K_ESCAPE:
            pygame.quit()
            exit()
        else :
            return event.key
    return None

def init() :
    global Screen, Font

    pygame.init()
    Screen = pygame.display.set_mode((WIDTH, HEIGHT), 0, 32)
    pygame.display.set_caption('Pong')

    Font = pygame.font.SysFont("freesansbold", 40)
    Logo = Font.render("MY PONG", True, (255, 255, 255))
    msg = Font.render("press any key to start", True, (255, 255, 255))
    Screen.blit(Logo, (WIDTH/2-70., HEIGHT/2-30.))
    Screen.blit(msg,  (WIDTH/2-130., HEIGHT/2+60.))

    while waitForKeyPress() == None:
        pygame.display.update()

def createObjects() :
    global Background, Paddle1, Paddle2, PaddleLoc, PaddleSpeed, \
        BallLoc, PlayerDirection, BallVelocity, Scores, imgBall

    # Creating 2 Paddles, a ball and background.
    Background = pygame.Surface((WIDTH, HEIGHT))
    Background.fill((0, 0, 255))
    Paddle = pygame.Surface((PADDLEW, PADDLEH))
    Paddle1 = Paddle.convert()
    Paddle1.fill((255, 255, 0))
    Paddle2 = Paddle.convert()
    Paddle2.fill((255, 0, 0))

    # some definitions
    PaddleLoc = [[10., HEIGHT/2  - PADDLEH/2.],[WIDTH-10-PADDLEW, HEIGHT/2 - PADDLEH/2.]]
    BallLoc = [WIDTH/2-8, HEIGHT/2-8]
    BallVelocity = [250., 250.]
    PaddleSpeed = 400.
    Scores = [0,0]

    imgBall = pygame.image.load("PokeBall.png")


def displayGameStatus(score, ballLoc, paddleLoc1, paddleLoc2) :
    global Background, Paddle1, Paddle2, Ball, imgBall
    scoreText0 = Font.render(str(score[0]), True, (255, 255, 255))
    scoreText1 = Font.render(str(score[1]), True, (255, 255, 255))
    Screen.blit(Background, (0, 0))
    frame = pygame.draw.rect(Screen, (0, 255, 0), Rect((5, 5), (WIDTH-10, HEIGHT-10)), 2)
    middle_line = pygame.draw.aaline(Screen, (255, 255, 255), (WIDTH/2, 5), (WIDTH/2, HEIGHT-5))
    Screen.blit(Paddle1, (paddleLoc1[0], paddleLoc1[1]))
    Screen.blit(Paddle2, (paddleLoc2[0], paddleLoc2[1]))
    Screen.blit(scoreText0, (WIDTH/4., HEIGHT/4.))
    Screen.blit(scoreText1, (WIDTH*3/4, HEIGHT/4))
    Screen.blit(imgBall,(ballLoc[0], ballLoc[1]))

def processInput() :
    global PlayerDirection

    for event in pygame.event.get():
        if event.type == QUIT:
            exit()
        if event.type == KEYDOWN:
            if event.key == K_ESCAPE:
                pygame.quit()
                exit()
            if event.key == K_UP:
                PlayerDirection = -1.
            elif event.key == K_DOWN:
                PlayerDirection = 1.
        elif event.type == KEYUP:
            PlayerDirection = 0.

def getTimeSincePreviousFrame(clock) :
    # movement of circle
    # Clock.tick(framerate=0) -> milliseconds
    time_passed = clock.tick(150)
    time_sec = time_passed / 1000.0
    return time_sec

def MoveBall(ballPosition, velocity, dt) :
    ballPosition[0] += velocity[0]*dt
    ballPosition[1] += velocity[1]*dt


def MovePlayerPaddle(loc, updown, speed, dt) :
    loc[1] += updown*speed*dt

def main() :
    global Background, Paddle1, Paddle2, PaddleLoc, PaddleSpeed, BallLoc, PlayerDirection, BallVelocity, Scores

    init()
    createObjects()

    # clock objects
    clock = pygame.time.Clock()


    PlayerDirection = 0.
    while True:  # Game Loop

        processInput()
        displayGameStatus(Scores, BallLoc, PaddleLoc[0], PaddleLoc[1])

        dt = getTimeSincePreviousFrame(clock)

        MoveBall(BallLoc, BallVelocity, dt)
        MovePlayerPaddle(PaddleLoc[0], PlayerDirection, PaddleSpeed, dt)

        PaddleMove = PaddleSpeed * dt

        # AI of the computer.
        if BallLoc[0] >= 305.:
            if not PaddleLoc[1][1] == BallLoc[1] + 7.5:
                if PaddleLoc[1][1] < BallLoc[1] + 7.5:
                    PaddleLoc[1][1] += PaddleMove
                if PaddleLoc[1][1] > BallLoc[1] - 42.5:
                    PaddleLoc[1][1] -= PaddleMove
            else:
                PaddleLoc[1][1] == BallLoc[1] + 7.5

        if PaddleLoc[0][1] >= 420.:
            PaddleLoc[0][1] = 420.
        elif PaddleLoc[0][1] <= 10.:
            PaddleLoc[0][1] = 10.
        if PaddleLoc[1][1] >= 420.:
            PaddleLoc[1][1] = 420.
        elif PaddleLoc[1][1] <= 10.:
            PaddleLoc[1][1] = 10.
        # since i don't know anything about collision, ball hitting Paddles goes like this.
        if BallLoc[0] <= PaddleLoc[0][0] + 10.:
            if BallLoc[1] >= PaddleLoc[0][1] - 7.5 and BallLoc[1] <= PaddleLoc[0][1] + 42.5:
                BallLoc[0] = 20.
                BallVelocity[0] = -BallVelocity[0]
        if BallLoc[0] >= PaddleLoc[1][0] - 15.:
            if BallLoc[1] >= PaddleLoc[1][1] - 7.5 and BallLoc[1] <= PaddleLoc[1][1] + 42.5:
                BallLoc[0] = 605.
                BallVelocity[0] = -BallVelocity[0]
        if BallLoc[0] < 5.:
            Scores[1] += 1
            BallLoc[0], BallLoc[1] = 320., 232.5
            PaddleLoc[0][1], Paddle_2_y = 215., 215.
        elif BallLoc[0] > 620.:
            Scores[0] += 1
            BallLoc[0], BallLoc[1] = 307.5, 232.5
            PaddleLoc[0][1], PaddleLoc[1][1] = 215., 215.
        if BallLoc[1] <= 10.:
            BallVelocity[1] = -BallVelocity[1]
            BallLoc[1] = 10.
        elif BallLoc[1] >= 457.5:
            BallVelocity[1] = -BallVelocity[1]
            BallLoc[1] = 457.5

        pygame.display.update()


if __name__ == '__main__':
    main()
```