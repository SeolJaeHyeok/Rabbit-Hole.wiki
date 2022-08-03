## 1. MarkDown Editor
이번 프로젝트에서는 Markdown 문법을 지원하기로 결정했기 때문에 Markdown Editor가 요구됐고 이를 [Toast UI](https://ui.toast.com/tui-editor)에서 제공하는 Editor로 사용하기로 했습니다.

해당 Editor에서 발생한 문제는 크게 2가지입니다.

#### 첫째, Editor가 포함된 페이지를 렌더링할 때 **페이지의 포커싱이 Editor로 강제되는 현상**이 발생했습니다.

문제를 해결하기 위해 검색을 해보니 이 문제는 Editor 자체에서 명시적으로 Editor로 포커싱을 해주고 있어서 발생한 문제였습니다.<br />
사실 사용자가 게시글 상세 페이지로 접근했을 때 기대하는 것은 게시글의 내용이 보여지는 것인데 바로 댓글 입력창으로 포커싱이 된다면 UX적인 관점에서 손해라고 생각해서 이를 해결해야만 했습니다.<br />

그래서 저는 Editor가 화면에 보여지는 여부를 체크하는 `isVisible` 상태 값을 하나 정의하고 이 값을 `setTimeout` 함수를 활용하여 의도적으로 조정했습니다. <br />
<img width="186" alt="스크린샷 2022-08-03 오후 2 59 10" src="https://user-images.githubusercontent.com/71430291/182535036-b57b548e-8907-4100-adec-fa23d16d7925.png">

그리고 `isVisible`를 Editor로 넘겨 이 값에 따라 `visibility` 속성을 조절하여 페이지가 렌더링 된 이후에 화면에 보여질 수 있도록 조정을 해줬습니다.

<img width="515" alt="스크린샷 2022-08-03 오후 2 58 23" src="https://user-images.githubusercontent.com/71430291/182534914-fd908359-7783-43b7-b895-84eb419c364b.png">



#### 둘째, 기존 내용을 불러올 때 **문자열로 불러오는 문제**가 발생했습니다.
프로젝트나 게시글을 수정할 때 사용자는 기존의 정보가 그대로 담겨져 있는 Form을 기대할 것이라고 생각했습니다.
그래서 아래와 수정을 할 때 기존 데이터를 불러와서 Editor의 `initialValue`로 설정하여 화면에 보여줄 수 있도록 구현했습니다.

<img width="356" alt="스크린샷 2022-08-03 오후 3 09 58" src="https://user-images.githubusercontent.com/71430291/182536444-237f51c1-8663-488e-a239-7280301e62f0.png">

데이터를 불러와 `initialValue`로 설정해 화면에 보여주는 것까지는 성공했지만 문제는 `initialValue`가 Markdown 문법이 적용되는 것이 아닌 단순 문자열로 보이는 것을 확인했습니다.
이를 해결하기 위해 Editor 컴포넌트 내부에서 `initialValue`가 있는 경우 `setMarkDown` 함수를 활용하여 Markdown이 적용된 결과로 보여질 수 있게 만들어 해결하였습니다.

<img width="566" alt="스크린샷 2022-08-03 오후 3 14 57" src="https://user-images.githubusercontent.com/71430291/182537162-fd6710a5-1225-4ac1-9e8b-df9a63d913a5.png">

<br />
<br />
위 두 문제 이외에도 하나의 화면에 Editor가 두 개가 존재하면 발생하는 문제, Form을 제출하면 Editor 내부의 값이 초기화되지 않은 문제 등이 있었지만 무사히 해결할 수 있었습니다.

## 2. React-Hook-Form

## 3. React-Query

## 4. 좋아요 실시간 적용

## 5. 조회수 증가