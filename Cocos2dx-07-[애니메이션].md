### 0 애니매이션?
  
캐릭터에 애니매이션을 넣어야, 살아있는 듯 한 느낌이 든다고 해야 하나...  
여튼 게임 구현에 꼭 필요한 애니매이션!  
함께 구현해 보자. 

순서는 포통
* 1.스프라이트 생성 -> 2.애니매이션 만들기 -> 3.애니매이션을 스프라이트에 추가하고 실행  
의 순서로 진행한다. 
  
하나씩 살펴보자.   
  
### 1 스프라이트 생성. 
스프라이트 출력 참고.


### 2 애니매이션 생성

1. Animation을 만들고(Frame 설정),
2. Animate 라는 액션으로 바꾼다. 

생성을 할때 프레임을 우르르 지정해 줄수도 있지만, 보통은 일단 create()만 해놓고 프레임을 추가하는 방식을 많이 사용한다.   
아니면 벡터에 모아서 사용해도 된다. 
```c++
//animation 생성
Animation * Animation::create();  //그냥 생성
Animation * Animation::createWithFrames(Vector<SpriteFrame*> ); //cocos Vector를 이용해 생성
```  
이후에 프레임을 추가하면 된다.  
함수    
```c++
addSpriteFrameWithFileName(const char *pszFileName)
//프레임으로 추가할 이미지의 파일이름을 입력하는 함수.
```
  
```c++
addSpriteFrame(cocos2d::CCSpriteFrame *pFrame)
//프레임으로 추가할 스프라이트프레임을 입력합니다.
```
  

아니면 아래 예제처럼 프레임을 모은 벡터를 선언할 수도 있다. 그냥 이거보고하셈.
```c++
auto aniSprite = Sprite::create();
aniSprite->setPosition(100, 100);
this->addChild(aniSprite);

//애니매이션 프레임 추가
Vector<SpriteFrame*> animFrames;
const int frameCut = 3;//사용된 프레임 개수
const int AniCharheight = 70;
const int AniCharWidth = 32;

animFrames.reserve(frameCut);
for (int i = 0; i < frameCut; i++)
	animFrames.pushBack(SpriteFrame::create("res/animSprite2.png", Rect(AniCharWidth * i*3, AniCharheight, AniCharWidth, AniCharheight)));

// create the animation out of the frame
Animation* animation = Animation::createWithSpriteFrames(animFrames, 0.1f);
Animate* animate = Animate::create(animation);

// run it and repeat it forever
RepeatForever *aniAction = RepeatForever::create(animate); //액션을 만들어서
aniSprite->runAction(aniAction); //스프라이트(spr)에 실행

```

실행까지 이렇게 하면 됩니다. 