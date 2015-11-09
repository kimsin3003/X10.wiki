## 0. 게임 데이터 관리  

## 1. Vector  
cocos2d 자체적으로 사용하는 데이터 구조.  
여러개의 객체들을 관리할때 편함.
맨 앞글자 대문자임을 주목! STL vector와는 다름!
cocos2d 내부클래스만 담을 수 있다.  

### API  
```c++
//예시를 위해 Sprite* 를 저장하는 벡터 예제코드입니다. 
Vector<Sprite*> sprites; //벡터 선언.
void clear(); // 벡터를 비운다.
void pushBack( Sprite* obj ); //벡터에 원소 추가
void eraseObject( Sprite* obj ); //벡터에서 obj 원소 삭제
bool contains( Sprite* obj ); //벡터에 obj 원소가 있는지 확인
```
  
## 2. UserDefault  
데이터 저장소. iOS에서 제공하는 것과 이름이 같음.  
웹브라우저의 쿠키처럼 문자열로 된 Key값으로 value를 저장할 수 있음.  

### 저장 API
```c++
UserDefault::getInstance() //이런식으로 인스턴스를 가져와 사용한다. 
UserDefault::getInstance()->setBoolForKey(const char *pKey, bool value) 
//value로 bool 값을 저장함.  
UserDefault::getInstance()->setDoubleForKey(const char *pKey, double value)
//value로 double 값을 저장함.  
UserDefault::getInstance()->setFloatForKey(...) //이하 매개변수 생략
 //value로 float 값을 저장함.  
UserDefault::getInstance()->setIntergerForKey(...)
 //value로 int 값을 저장함.  
UserDefault::getInstance()->setStringForKey(...)
 //value로 string 값을 저장함.  
```
### 로드 API  
```c++
UserDefault::getInstance()->getBoolForKey(const char *pKey);  //bool값 저장되있는것 불러옴.
UserDefault::getInstance()->getDoubleForKey(const char *pKey); //double값 저장되어있는것 불러옴.
//...이하 생략 ...//

UserDefault::getInstance()->getBoolForKey(const char *pKey, bool defaultValue);
//이렇게 지정하면, 키값에 해당하는 데이터가 없다면, 뒤의 디폴트를 생성하고 불러옴. 
```
  
### 파일로 저장
```c++
UserDefault::getInstance()->flush();
//현재 UserDefault 정보를 Xml파일로 저장한다.
```
이 함수를 불러오지 않으면 메모리에만 남아있다가, 프로그램 종료시 삭제됨.  
따라서, 최고기록을 남기려던가, 여러 기록을 영구히 저장하고 싶다면,  
종료전에 반드시 flush!  

간단하죠?