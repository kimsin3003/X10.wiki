## 0. 게임 데이터 관리  

## 1. Vector  
cocos2d 자체적으로 사용하는 데이터 구조.  
여러개의 객체들을 관리할때 편함.
맨 앞글자 대문자임을 주목! STL vector와는 다름!
cocos2d 내부클래스만 담을 수 있다.  

### API  
```c++

//예시를 위해 Sprite* 를 저장하는 벡터...
Vector<Sprite*> sprites; //벡터 선언.
void clear(); // 벡터를 비운다.
void pushBack( Sprite* obj ); //벡터에 원소 추가
void eraseObject( Sprite* obj ); //벡터에서 obj 원소 삭제
bool contains( Sprite* obj ); //벡터에 obj 원소가 있는지 확인
```

