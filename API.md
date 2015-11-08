#Manager  
##Game Manager : 충돌 체크, 각 객체들의 상태에 따른 메소드 호출  
Play(): 매 프레임마다 게임 전체 로직을 실행시키는 함수. 게임 씬에서 프레임마다 업데이트 시켜줘야한다.   
CheckCollide(Bullet* bullet, vector<Target*> targets) : 내부함수로 충돌체크 뒤에 Bullet에 Target의 이펙트를 적용시킨다.
##Bullet Manager : 탄환 관리  
##Target Manger : 타깃 관리
  
#Base Game Object  
Bullet     

Target    

Sling  
  
#Derived Game Object  
Bullet -> various bullets and explosion    

Target -> various targets and enemy  
  
#Layer  
Game Layer    

UI Layer  
    
#Scene  
Game Scene  
  
  
  
