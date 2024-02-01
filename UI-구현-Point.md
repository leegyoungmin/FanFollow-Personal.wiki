## 상단 탭바 구성하기
하단 탭바가 존재하는 상황에서 사용자의 구분에 따른 화면을 변경해야 하는 UI를 구성하여야 하였습니다. 이에 대한 적절한 UI를 고민하게 되었고, 화면의 Depth를 늘리지 않는 방법 중 상단에 추가적인 탭바를 구성하는 것이 적절하다고 판단하였습니다. 이를 구현하기 위해서 UITabBarController를 상속하는 타입을 구성하였습니다.

다음은 해당 UI를 활용한 부분입니다.
|설정|탐색|
|:-:|:-:|
|<img width = "300px" img src= "https://github.com/Young-Child/FanFollow/assets/52390923/72b2bc7e-78f2-440f-bf80-408fc9eb0814">|<img width = "300px" img src= "https://github.com/Young-Child/FanFollow/assets/52390923/cff28c4f-5aea-4048-a024-9c7cdf6024ee">|

## BottomSheetViewController 구현으로 재사용성 향상
하단에서 올라는 Bottom Sheet은 iOS 15.0 이상에서만 정식적으로 제공하고 있습니다. 이를 해결하기 위해서 Custom한 ViewController를 구성하고, 자식 Controller를 삽입하는 방식을 통해서 해결하였습니다. 결과적으로 BottomSheetViewController 내부에는 다양한 뷰의 형태가 들어올 수 있고, 높이도 외부에서 변경 가능하도록 구현하였습니다.

다음은 해당 UI를 활용한 부분입니다.
|신고|탈퇴|
|:-:|:-:|
|<img width = "300px" img src= "https://github.com/Young-Child/FanFollow/assets/59204352/d903865e-2055-4e70-9a7d-27780aad4eaf">|<img width = "300px" img src= "https://github.com/Young-Child/FanFollow/assets/59204352/e65c8b29-2a0a-4da3-a162-7913c885bd31">|
