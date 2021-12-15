# 컨벤션

## 1. 네이밍 

## 2. 커밋 

## 3. 린트 

## 4. Issue & PR 

## 5. 칸반보드(MileStone), 이슈 등록 정리, PR 정리

## 6. Git Flow
### upstream/main
- 배포 단계 코드의 브랜치

### upstream/develope
- main 브랜치로부터 파생
- 개발된 기능들이 merge되는 브랜치

### origin/{type}/#이슈번호
- develope 브랜치로부터 파생
- 각 기능들이 가지게 되는 브랜치
- 실제 브랜치 명은 `{type}/#이슈번호`
- `e.g. feat/#237`

## 7. 라벨링

<blockquote>
<p><img src="https://camo.githubusercontent.com/0af6f5a6435cd0e701d297ace880df2f174224d11e177719b8606cc5a7efc31b/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f3030373563612f3030303030303f746578743d2b" alt="#0075ca" data-canonical-src="https://via.placeholder.com/15/0075ca/000000?text=+"> 문서<br>
<img src="https://camo.githubusercontent.com/b9e16cabdc7a392e85ebfe52eae6b9fec110f196d0bdb5ed94b272fa53ee69d7/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f6132656565662f3030303030303f746578743d2b" alt="#a2eeef" data-canonical-src="https://via.placeholder.com/15/a2eeef/000000?text=+"> 구현<br>
<img src="https://camo.githubusercontent.com/9bbb13464cdcc446520a855beb4b3d4f4f64fffc5fde97d91e472ca7e3f04e41/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f6539393639352f3030303030303f746578743d2b" alt="#e99695" data-canonical-src="https://via.placeholder.com/15/e99695/000000?text=+"> 프론트엔드<br>
<img src="https://camo.githubusercontent.com/94c80c3e6ee7b07710243399f6228b6d3a7c5dd1b96cef0c96e20c3f2bd0fea3/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f3634454238412f3030303030303f746578743d2b" alt="#64EB8A" data-canonical-src="https://via.placeholder.com/15/64EB8A/000000?text=+"> 백엔드<br>
<img src="https://camo.githubusercontent.com/78cbb355634b2b13617c907b62403b700a3d3aed94305e6d1a12e945fd462a08/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f6534653636392f3030303030303f746578743d2b" alt="#e4e669" data-canonical-src="https://via.placeholder.com/15/e4e669/000000?text=+"> 리팩토링<br>
<img src="https://camo.githubusercontent.com/90aa1fc903c8ea3ec2290b53ca2bd2141cfbb3f4d12bf26a354b38eb777980a4/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f6437336134612f3030303030303f746578743d2b" alt="#d73a4a" data-canonical-src="https://via.placeholder.com/15/d73a4a/000000?text=+"> 버그<br>
<img src="https://camo.githubusercontent.com/a92aab45ce958874f1b939bac5f98f69a7d6ab5e48e0209731d34aefa7c1a2fc/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f3435363335362f3030303030303f746578743d2b" alt="#456356" data-canonical-src="https://via.placeholder.com/15/456356/000000?text=+"> 세팅<br>
<img src="https://camo.githubusercontent.com/4a7e92f52584f96f520fa6835486500035b4fdec6c19ae8a5838691e8441f1d9/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f4142423346392f3030303030303f746578743d2b" alt="#ABB3F9" data-canonical-src="https://via.placeholder.com/15/ABB3F9/000000?text=+"> 학습<br>
<img src="https://camo.githubusercontent.com/c34434c4cc60b88452bfbbcd21b88dbbb6b0e63cdbe3d97d646bc27975ca9080/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f4530353430452f3030303030303f746578743d2b" alt="##E0540E" data-canonical-src="https://via.placeholder.com/15/#E0540E/000000?text=+"> 디자인<br>
<img src="https://camo.githubusercontent.com/1053802fe296e2584fc972747ea62d73fa79a470c73a1e1aa32802ce331f9748/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f4242373432332f3030303030303f746578743d2b" alt="#BB7423" data-canonical-src="https://via.placeholder.com/15/BB7423/000000?text=+"> 테스트<br>
<img src="https://camo.githubusercontent.com/ada979ffee62e23489dcd60738e6aa8253a3dc34a82c4484ae0560e507a5467d/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f4236463130422f3030303030303f746578743d2b" alt="#B6F10B" data-canonical-src="https://via.placeholder.com/15/B6F10B/000000?text=+"> 스타일<br>
<img src="https://camo.githubusercontent.com/e08347a3592462fea1ca9d62476a3e326d3b3ffa76e0cf5b7f99c83d62335985/68747470733a2f2f7669612e706c616365686f6c6465722e636f6d2f31352f3339333232312f3030303030303f746578743d2b" alt="#393221" data-canonical-src="https://via.placeholder.com/15/393221/000000?text=+"> 오류수정<br>

![image](https://user-images.githubusercontent.com/44153216/146135853-61622cfc-9365-4201-ad47-b656dca2aa79.png)
<img src="https://user-images.githubusercontent.com/44153216/146135853-61622cfc-9365-4201-ad47-b656dca2aa79.png" alt="#99D48F" data-canonical-src="https://via.placeholder.com/15/99D48F/000000?text=+"> chore</p>
</blockquote>

99D48F