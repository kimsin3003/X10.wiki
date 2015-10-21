##1. 좌표계와 앵커 포인트

###좌표계  
- 일반적인 좌표계  
![](http://pds22.egloos.com/pds/201207/03/22/c0128122_4ff252fd5e1a0.png)
- cocos2d 좌표계  
![](http://pds22.egloos.com/pds/201207/03/22/c0128122_4ff253918d365.png)  

###앵커포인트
이미지나 텍스트와 같은 객체를 출력할 때 기준이 되는 점을 말한다.
(0,0)일때 맨 왼쪽 아래를 기준으로 하며, (1,1)일 때 맨 오른쪽 위를 기준으로 한다.

##2. 이미지 출력

cocos2d에서 이미지를 출력하려면 Sprite이미지 객체를 만들어서 사용해야한다. 스프라이트는 단순히 이미지를 말하는 것이 아니라, 이미지의 정보도 포함하고 있는 객체이다.

```c++
bool HelloWorld::init()  
{
	if(!Layer::int()){
		return false;
	}
	auto spr = Strprite::create("Icon57.png");//스프라이트 생성
	spr->setAnchorPopint(Point(0.5,0.5));//앵커포인트 설정
	spr->setPosition(Point(100,100));//위치 설정
	this->addChild(spr);

	return true;
}
```
  
Strprite::create("Icon57.png", Rect(0,0,30,30))와 같이 쓰면,  
이미지를 지정한 크기만큼만 출력되게 할 수도 있다.

##3. 텍스트 출력

##4. 메뉴 버튼 생성
