# 컨벤션

## 1. **Naming**

> [StyleShare swift-style-guide](https://github.com/StyleShare/swift-style-guide)를 참고했습니다.

- 변수, 상수, 함수 : lowerCamelCase
- 함수 이름의 경우 ‘주어+동사+목적어’ 형태로 작성
- will~~은~~ 특정 행위가 일어나기 직전, did는 특정 행위가 일어난 직후
- should는 Bool 값을 리턴하는 함수에 대해 적용
    ```swift
       func loginButtonDidTap() { }
    ```
        
- 클래스, 구조체 파일 : PascalCase
- 리소스(폴더, 파일) : kebab-case
- json 파일 : lowcase_snake_case
- 이미지 이름은 '형태_의미_상태' 순서
    - ex) button_login_on.png, button_login_off.png
- SnapKit 사용중에 속성은 왼쪽: left, 오른쪽: right 명칭으로 사용하기
- Storyboard ID는 'Controller'를 제외한 네이밍
<br>
&nbsp;&nbsp;
ex) MainViewController -> MainView

<br><br>

## 2. **폴더 구조 - MVVM 구조**

- Model
    - Data를 어떻게 가지고 있을지에 대한 구조
- View
    - UI 관련 코드
- ViewModel
    - View로 부터 전달받은 request를 해결할 logic과 Observer를 통해 변화를 감지하는 로직을 담고 있다
- Service
    - REST API 호출에 대한 로직들을 담고 있다
- Helper
    - Boxing 같은 Globally reusable 한 코드를 담고 있다
<br><br>

## 3. Commit

```markdown
# --- Head ---
# [BE/FE] Type: Message 
# Title은 최대 50글자 정도로만 입력
# Title 끝에 마침표 금지, 무엇을 했는지 명확하게 작성
### ex)
### [FE] feat: message

# --- Body ---
# - issue: (#tagNumber)

# --- Type ---
#   Feat    : 새로운 기능 추가
#   Fix     : 버그 수정
#   Style   : 코드 의미에 영향을 주지 않는 변경사항 (세미콜론, 줄 간격 등등)
#   Design  : Storyboard, UI 수정
#   Refactor: 코드 리팩토링
#   Test    : 모든 테스트 작업
#   Docs    : 문서 추가 및 수정
#   Chore   : 빌드 부분, 패키지 매니저, 세팅 관련 파일 추가 및 수정
#   Rename  : 파일 네이밍 변경
#   Remove  : 파일 제거
#   !HOTFIX  : 빠른 버그수정 필요(해당 내용이 오류일 경우 앱 크래시 증상 등등)
```
<br><br>

## 4. Issue & PR 

### Issue

```markdown
## 기능 설명

## 완료 조건
- [] 완료 조건 1
- [] 완료 조건 2
```

### PR

```markdown
1. 관련 이슈
    - closes (#이슈번호)
		
    closes는 예약어, merge가 되면 자동으로 issue가 close 된다.
    #이슈번호 => # 을 타이핑하면 자동으로 해당 이슈의 이름이 자동완성으로 뜬다.

2. 셀프 체크
    - [ ] Warning 발생 유무
    - [ ] Coding Convention 준수 여부

3. 최소 1명 이상의 approve가 있어야 merge 가능

4. Issue 만들 때 등록한 완료조건 완료 여부 체크 표시
    e.g. 완료 조건 1만 완성했을 경우
    - [x] 완료 조건 1
    - [ ] 완료 조건 2

5. Reviewer가 PR을 확인할 때 주의깊게 봐줬으면 하는 점 작성
```
<br><br>

## 5. 칸반보드(MileStone), 이슈 등록 정리, PR 정리

1. 칸반 보드는 milestone(Sprint) 단위로 관리한다.
2. PR과 issue는 반드시 1:1 매핑
3. issue에 Labeling 필수
4. Commit, PR과 issue 반드시 link 시키기 
    
    e.g. Commit Body 안에 - issue (#123) 필히 작성 
    
5. 칸반보드 To do 컬럼 안에 있던 issue 중 작업 시작한 issue는 반드시 In progress 컬럼으로 이동 
6. PR 날릴 때 closes 예약어 사용하기 (merge되는 issue가 Done 컬럼으로 이동 자동화)
<br><br>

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
<br><br>

## 7. 라벨링

<blockquote>

![#0075ca](https://via.placeholder.com/15/0075ca/000000?text=+) 문서  
![#a2eeef](https://via.placeholder.com/15/a2eeef/000000?text=+) 구현   
![#e99695](https://via.placeholder.com/15/e99695/000000?text=+) 프론트엔드  
![#64EB8A](https://via.placeholder.com/15/64EB8A/000000?text=+) 백엔드  
![#e4e669](https://via.placeholder.com/15/e4e669/000000?text=+) 리팩토링  
![#d73a4a](https://via.placeholder.com/15/d73a4a/000000?text=+) 버그   
![#456356](https://via.placeholder.com/15/456356/000000?text=+) 세팅  
![#ABB3F9](https://via.placeholder.com/15/ABB3F9/000000?text=+) 학습  
![#E0540E](https://via.placeholder.com/15/E0540E/000000?text=+) 디자인  
![#BB7423](https://via.placeholder.com/15/BB7423/000000?text=+) 테스트  
![#B6F10B](https://via.placeholder.com/15/B6F10B/000000?text=+) 스타일  
![#393221](https://via.placeholder.com/15/393221/000000?text=+) 오류수정<br>
![#99D48F](https://via.placeholder.com/15/99D48F/000000?text=+) chore

</blockquote>
