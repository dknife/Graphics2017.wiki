<h2><a href="https://github.com/dknife/dknife.github.io/wiki">강영민 홈페이지로 돌아가기</a></h2>

### 2017-2학기 동명대학교 게임공학과

### 3D 그래픽스 프로그래밍 (2017학년도 2학기)
--------------------------------

수업의 목표: 게임과 3차원 콘텐츠 제작에 필요한 그래픽스 관련 지식을 이해하고 OpenGL을 이용하여 구현한다.

#### 실습 환경

[Python](https://www.python.org/downloads/) download and install

[PyCharm IDE](https://www.jetbrains.com/pycharm/download/#section=windows) download and install

[pyOpenGL] py -m pip install pyOpenGL

[GLUT](https://github.com/dknife/Graphics2017/raw/master/download/glut32.dll) glut32.lib >> C:\Windows\SysWoW64

#### [[성적확인]]

#### 강의 교재

게임프로그래머를 위한 수학과 OpenGL 프로그래밍 - 강영민 - GS인터비전

#### 수시

수시 1: 간단한 구현 (깊이버퍼와 계층적 모델링 관련 테스트) 10월 13일 예정

#### 과제

과제 1: 자신의 컴퓨터에 python을 이용한 opengl 프로그램 환경을 구축하라.

숙제 2: (아름다운) 원을 그려온다.

숙제 3: 실습 4-4의 내용을 수정하여 카메라가 전후로 움직이는 애니메이션을 생성한다.

숙제 4: 실습 5-4의 내용을 수정하여 BODY에 ARM 2 개가 연결되고, 각각의 ARM에 두 개 씩의 손이 달리는 모델을 구현하라.

숙제 5: 실습 10의 내용을 수정하여 옷의 표면이 부드럽게 렌더링되게 법선 벡터 설정의 방법을 수정해 보라.

------------------

#### 기말고사 


#### 실습

##### 실습 1

[[실습 1-1 pyOpenGL 실행 테스트|2017Graphics00_pyOpenGL_start]]

##### 실습 2

[[실습 2-1 python 기초 1 (변수, if, for)|2017Graphics02_python1]]

[[실습 2-2 python 기초 2 (함수, 다중반환)|2017Graphics02_python2]]

##### 실습 3

[[실습 3-1 glut로 윈도 생성|2017Graphics03_glutWindow]]


##### 실습 4

[[실습 4-1 glut로 윈도 생성 복습|2017Graphics04_glutWindow2]]

[[실습 4-2 콜백 등록, 버퍼 클리어|2017Graphics04_glutWindow3]]

[[실습 4-3 코드 분할|2017Graphics04_glutWindow4]]

[[실습 4-4 카메라 조작|2017Graphics04_glutWindow5]]

##### 실습 5

[[실습 5-1 변환 기초|2017Graphics05_TransformBasic]]

[[실습 5-2 변환 연습|2017Graphics05_ManyXlateAndRots]]

[[실습 5-3 스케일 포함|2017Graphics05_Scale]]

[[실습 5-4 계층적 모델 시작|2017Graphics05_Hierarchy]]


##### 실습 6 계층적 모델링

<img src=https://github.com/dknife/Graphics2017/blob/master/images/solar.JPG height=150>

[[실습 6-1 계층적 모델 - 태양계 시작|2017Graphics06_SolarSystem]]

[[실습 6-2 계층적 모델 - 태양계 완성|2017Graphics06_SolarSystemCompleted]]

[[실습 6-3 박스를 그리기 위한 기본 코드|2017Graphics06_boxBasic]]

[[실습 6-4 깊이 버퍼를 활용한 박스 그리기|2017Graphics06_boxWDepthBffr]]

##### 실습 7 카메라

[[실습 7-1 카메라 기초|2017Graphics07_camBasic]]

[[실습 7-2 카메라 개선1 (종횡비, 뷰포트)|2017Graphics07_cam1]]

[[실습 7-2 카메라 개선2 (카메라 전환) |2017Graphics07_cam2]]

##### 실습 8 조명

[[실습 8-0 조명 기초|2017Graphics07_LightBasic]]

[[실습 8-1 조명 적용 1|2017Graphics08_Light1]]

[[실습 8-2 조명 적용 2|2017Graphics08_Light2]]


##### 실습 9 조명 2

[[ 실습 9-1 조명 테스트 기본코드|2017Graphics09_LightBase]]

[[ 실습 9-2 조명 테스트 - 방향광|2017Graphics09_dirLight]]

[[ 실습 9-3 조명 테스트 - 집중광원|2017Graphics09_spotLight]]

[[ 실습 9-4 조명 테스트 - 집중광원 쇼|2017Graphics09_spotLightShow]]


##### 실습 9 조명 3

[[ 실습 10-1 법선 벡터를 지정한 조명|2017Graphics10_LightAndNormal]]

[[ 실습 10-2 법선 벡터를 계산하는 조명 예제|2017Graphics10_LightAndNormal2]]

[[ 실습 10-3 MeshLoader 선으로 그리기|2017Graphics10_meshLoader]]

[[ 실습 10-4 MeshLoader 면으로 그리기|2017Graphics10_meshLoader2]]

<a href="https://raw.githubusercontent.com/dknife/Graphics2017/master/ExCode/Mesh/cloth.txt">옷 모델 메시</a>

<a href="https://raw.githubusercontent.com/dknife/Graphics2017/master/ExCode/Mesh/complex.txt">마네킹 메시</a>

##### 메시 로더 2

[[ 실습 11-4 MeshLoader 부드러운 표면 그리기|2017Graphics10_meshLoader3]]

##### 텍스처 매핑 시작

[[ 실습 12-1 이미지 생성하여 붙이기|2017Graphics12_TEXTURE0]]

[[ 실습 12-2 이미지 파일 읽어 텍스처로 쓰기|2017Graphics12_TEXTURE1]]

##### 복수의 텍스처

[[ 실습 13-1 두 개의 텍스처를 읽어 사용하는 단순한 방법|2017Graphics13_MultipleTEXTURE1]]

[[ 실습 13-2 glGenTextures와 glBindTexture로 두 개의 텍스처 사용|2017Graphics13_MultipleTEXTURE2]]

[[ 실습 13-3 주전자 객체에 텍스처 적용|2017Graphics13_MultipleTEXTURE3]]

[[ 실습 13-3 텍스처 좌표 자동 생성|2017Graphics13_MultipleTEXTURE4]]

##### 이중 텍스처

[[ 실습 14-1 멀티텍스처 1|2017Graphics14_MultiTEXTURE]]

[[ 실습 14-2 멀티텍스처 2|2017Graphics14_MultiTEXTURE2]]

##### ACCUM 버퍼 사용

[[ 실습 15-1 모션 블러|2017Graphics15_MOTIONBLUR]]

[[ 실습 15-2 카메라 초점|2017Graphics15_outFocus]]

##### Blending

[[ 실습 16-1 간단한 블렌딩|2017Graphics16_simpleblend]]

[[ 실습 16-2 투명한 입체|2017Graphics16_transparentvolume]]

[[ 실습 16-3 컬러 마스킹을 이용한 투명한 입체 개선|2017Graphics16_colormask]]


##### Stencil

[[ 실습 17-1 간단한 스텐실|2017Graphics17_stencil]]

[[ 실습 17-2 스텐실 거울|2017Graphics17_mirror]]

[[ 실습 17-3 Stencil, buffer masking, blending, multi-texture|2017Graphics17_allinone]]

##### pyGame

[[ 실습 18-0 pyGame 기본코드|2017Graphics18_pygame]]

[PokeBall.png](https://github.com/dknife/Graphics2017/blob/master/ExCode/pygame/PokeBall.png)

###### 간단한 게임 만들기

[[Step0|2017Graphics18_step0]]

[[Step1|2017Graphics18_step1]]

[[Step2|2017Graphics18_step2]]

[[Step3|2017Graphics18_step3]]

[[Step4|2017Graphics18_step4]]

[[Step5|2017Graphics18_step5]]

[[Step6|2017Graphics18_step6]]


[[ 실습 18-1 간단한 게임|2017Graphics18_pong]]

-----------------------

##### 강의 참고 자료

<img src="https://github.com/dknife/Graphics2017/blob/master/images/shader.JPG" height=150>
[[쉐이더 프로그래밍|2017Graphics_glslExample]]<br>

데이터: 메시 1 <a href="https://raw.githubusercontent.com/dknife/Graphics2017/master/ExCode/Mesh/cloth.txt">옷 모델 메시</a>
메시 2 <a href="https://raw.githubusercontent.com/dknife/Graphics2017/master/ExCode/Mesh/complex.txt">마네킹 메시</a>

<img src="https://github.com/dknife/Graphics2017/blob/master/images/mesh.JPG" height=150>
[[ 메시 로딩 |2017Graphics_meshBasic]]<br>


<img src="https://github.com/dknife/Graphics2017/blob/master/images/texture.JPG" height=150>
[[ 텍스처 로딩 | 2017Graphics_textureBasic]] : PIL project가 중단되어 Pillow (PIL fork) 설치 




#### 강의 노트 

[강의 1 - 강의 소개](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec1_Intro.pdf)

[강의 2 - 그래픽스 소개](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec2_GraphicsIntro.pdf)

[강의 3 - OpenGL 실습 시작](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec3_OpenGLIntro.pdf)

[강의 4 - 변환](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec4_OpenGLTransform.pdf)

[강의 5 - 카메라](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec5_OGLCamera.pdf)

[강의 6 - 조명 1](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec6_OGLLightingA.pdf)

[강의 7 - 조명 2](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec7_OGLLightingB.pdf)

[강의 8 - 텍스처](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec8_textureA.pdf)

[강의 9 - 다중 텍스처](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Lec9_multitexture.pdf)

[강의 10 - 프래그먼트](https://github.com/dknife/Graphics2017/raw/master/LectureNotes/Fragment%20Techniques.pptx)

----------------


#### 수시평가


[[실습 8-1 조명 기초|2017Graphics07_Light]]




