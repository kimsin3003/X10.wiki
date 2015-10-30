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

애니매이션 객체를 만드는 법을 보자. 

먼저 애니매이션 객체를 create()만 해놓고 프레임을 추가하는 방식을 많이 사용한다.   
```c++
//animation 생성
Animation * Animation::create();  //그냥 생성
```  
이후에 프레임을 추가하면 된다.  
```c++
addSpriteFrameWithFileName(const char *pszFileName)
//프레임으로 추가할 이미지의 파일이름을 입력하는 함수.

addSpriteFrame(cocos2d::CCSpriteFrame *pFrame)
//프레임으로 추가할 스프라이트프레임을 입력합니다.
```

아니면 벡터에 먼저 모아놓고 프레임벡터를 이용해서 생성해도 된다.  
```c++
Animation * Animation::createWithFrames(Vector<SpriteFrame*> ); 
//cocos Vector를 이용해 생성
```
  

아래는 저의 예제입니당.
```c++
//설정값
const int frameCut = 3; //사용될 프레임 개수
const int AniCharheight = 70; //캐릭터 크기
const int AniCharWidth = 32; //캐릭터 크기

auto aniSprite = Sprite::create(); //빈 스프라이트 하나 선언.
aniSprite->setPosition(100, 100);
this->addChild(aniSprite); //여기는 layer내부입니다. 

//프레임 벡터 만들기. 여기에 프레임을 다 집어 넣으시면 됩니다. 
Vector<SpriteFrame*> animFrames;

animFrames.reserve(frameCut);
for (int i = 0; i < frameCut; i++)
	animFrames.pushBack(SpriteFrame::create("res/animSprite2.png", Rect(AniCharWidth * i*3, AniCharheight, AniCharWidth, AniCharheight)));
	//같은 파일에 여러개의 이미지를 그려놓고, 위치만 바꾸어서 잘라 생성하는 방법입니다. 

// create the animation out of the frame
Animation* animation = Animation::createWithSpriteFrames(animFrames, 0.1f);
Animate* animate = Animate::create(animation);

// run it and repeat it forever
RepeatForever *aniAction = RepeatForever::create(animate); //액션을 만들어서
aniSprite->runAction(aniAction); //스프라이트(spr)에 실행

```

실행까지 이렇게 하면 됩니다. 