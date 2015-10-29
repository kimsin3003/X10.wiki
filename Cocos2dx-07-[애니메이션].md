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

생성을 할때 프레임을 우르르 지정해 줄수도 있지만, 보통은 일단 create()만 해놓고 프레임을 추가하는 방식을 많이 사용한다.   
```c++
//animation 생성
Animation *animation = Animation::create();
animation->setDelayPerUnit(0.3);
```
  
이후에 프레임을 추가한다.  
```c++
addSpriteFrameWithFileName(const char *pszFileName)
//프레임으로 추가할 이미지의 파일이름을 입력하는 함수.
```
  
```c++
addSpriteFrame(cocos2d::CCSpriteFrame *pFrame)
//프레임으로 추가할 스프라이트프레임을 입력합니다.
```
  
```c++
Animate *animate = Animate::create(animation);

//애니매이션 프레임 추가
Vector<SpriteFrame*> animFrames;
animFrames.reserve(12);
animFrames.pushBack(SpriteFrame::create("Blue_Front1.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Front2.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Front3.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Left1.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Left2.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Left3.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Back1.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Back2.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Back3.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Right1.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Right2.png", Rect(0,0,65,81)));
animFrames.pushBack(SpriteFrame::create("Blue_Right3.png", Rect(0,0,65,81)));
// create the animation out of the frames
Animation* animation = Animation::createWithSpriteFrames(animFrames, 0.1f);
Animate* animate = Animate::create(animation);
// run it and repeat it forever
mySprite->runAction(RepeatForever::create(animate));
  
RepeatForever *action = RepeatForever::create(animate); //액션을 만들어서
spr->runAction(action); //스프라이트(spr)에 실행
```

실행까지 이렇게 하면 됩니다. 