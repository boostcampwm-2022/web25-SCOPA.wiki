## Front-End 테스트 관련 학습정리
- [Front-End 테스트에 대한 학습정리(블로그에 작성)](https://welcome-to-my-it-world.tistory.com/14) <br>
- [Lighthouse 학습정리(블로그에 작성)](https://welcome-to-my-it-world.tistory.com/19)<br>
- [크롬개발자 도구 학습정리(블로그에 작성)](https://welcome-to-my-it-world.tistory.com/20)<br>

## 중간검사 결과
- [Lighthouse 검사결과](https://github.com/boostcampwm-2022/web25-SCOPA/wiki/Lighthouse-%EC%A4%91%EA%B0%84%EA%B2%80%EC%82%AC-%EA%B2%B0%EA%B3%BC)

## 검사결과 분석
### 성능 부문 개선사항

[**로고이미지 width, height 지정 필요]**

#### 왜 로고이미지 width, height가 필요한 걸까?
- 화면의 랜더링 과정에서, 레이아웃 계산은 한 번만 일어나지 않는다.
- 레이아웃 과정에서 요소들은 다른 요소들의 배치에도 영향을 받고 재계산 과정이 일어나므로, 보통 랜더링 절차 중 많은 비용이 든다.
- 이미지의 경우, 이미지가 다운로드되기 시작하고 브라우저가 크기를 결정할 수 있을 때만 이미지에 대한 공간을 할당할 수 있기 때문에, 이미지가 로드되면 각 이미지가 화면에 나타날 때 페이지의 재배치가 발생한다.
- [Cumulative Layout Shift(누적 레이아웃 이동, CLS)](https://web.dev/cls) 의 발생원인
    - **크기가 정해지지 않은 이미지**
    - 크기가 정해지지 않은 광고, 임베드 및 iframe
    - 동적으로 주입된 콘텐츠
    - FOIT/FOUT을 유발하는 웹 글꼴
    - DOM을 업데이트하기 전에 네트워크 응답을 대기하는 작업
- [참고자료1](https://web.dev/optimize-cls/), [참고자료2](https://wit.nts-corp.com/2020/12/28/6240)
#### 개선방향
이미지 요소에 `width`및 `height`크기 속성을 포함시켜주자!

------
[**메인화면에서 비중이 큰 script 요소 비용 절감 필요]**

#### 화면 랜더링 요소 중에서 비중이 높은 요소를 줄이면 개선에 효과적이지 않을까?
- Summary 부분을 보면, script의 비중이 높다.
- 특히 프로필 박스를 만드는 과정에서 스크립트 평가나 함수호출이 길게 일어나는 것을 고려할 때, 프로필박스를 생성하는 JS코드에서 시간이 오래 걸리는 것으로 사료된다.
- 최대 페인트 요소가 프로필 박스 내부 코드뷰어인 것으로 보아, 특히 코드뷰어 부분에서 시간이 오래 걸리는 것으로 판단된다.

#### 개선방향
- React Memoization 기능(useMemo 등)을 활용해서, 같은 코드의 경우에는 memoization 기능을 활용하게 함으로써 성능을 향상시킬 수 있을 것이다.

-----

### 접근성 부문 개선사항

**[버튼 이름 설정]**
#### 왜 버튼에 이름이 필요한가?
- Screen reader(컴퓨터의 화면 낭독 소프트웨어)를 위해서이다.
- Screen reader 사용자들은 접근가능한 이름이 없는 `role="link"`, `role="button"`, `role="menuitem"` 요소의 목적을 구분할 수 없다.
- 버튼에는 화면 판독기 사용자를 위한 대상, 목적, 기능 또는 작업을 명확하게 설명하는 식별 가능한 텍스트가 필요하다.

#### 개선방향
아래의 button-name 규칙을 참고하여, 버튼에 네이밍을 해주자!
- button-name 규칙 <br>
각 `button`요소와 요소 `role="button"`에 다음 특성 중 하나가 있는지 확인한다. <br>
    - 화면 판독기 사용자가 식별할 수 있는 내부 텍스트
    - 비어 있지 않은 `aria-label`속성
    - `aria-labelledby` 을 이용하여, 스크린 리더 사용자가 식별할 수 있는 텍스트가 있는 요소를 가리킴
    - `role="presentation"`또는 `role="none"`(ARIA 1.1) 단, tab order가 아님(`tabindex="-1"`)
    
    5가지 markup pattern 예시
    
    ```html
    <button id="text">Name</button>
    ```
    
    ```html
    <button id="al" aria-label="Name"></button>
    ```
    
    ```html
    <button id="alb" aria-labelledby="labeldiv"></button>
    <div id="labeldiv">Button label</div>
    ```
    
    ```html
    <button id="combo" aria-label="Aria Name">Name</button>
    ```
    
    ```html
    <button id="buttonTitle" title="Title"></button>
    ```
- [참고자료](https://dequeuniversity.com/rules/axe/4.4/button-name?utm_source=lighthouse&utm_medium=devtools)

## 개선결과
- 메인 페이지
![image](https://user-images.githubusercontent.com/58356151/206375505-26195377-4f41-41ff-b760-b774bc0b1dc9.png)
- 로그인 페이지
![image](https://user-images.githubusercontent.com/58356151/206377749-90edf664-2f96-4b7c-ae4e-27655c94fae3.png)
- 회원가입 페이지
![image](https://user-images.githubusercontent.com/58356151/206377782-ae2ae05e-a897-4587-92f3-043f8d0028b9.png)

[**로고이미지 width, height 지정 필요]** <br>
[**메인화면에서 비중이 큰 script 요소 비용 절감 필요]**
- 서비스 특성 상 코드로 개인을 어필하는 것이기 때문에 같은 코드는 거의 없을 것으로 사료됨 
- 오히려 Memoization 기능의 경우 종속성 비교나 메모 기능 자체에서 오는 성능저하가 있을 수 있을 것으로 판단되어 도입하지 않기로 최종 결정하였다.
**[버튼 이름 설정]**
