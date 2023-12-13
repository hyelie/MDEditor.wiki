## Minutes of Meetings on [MM-DD-YYYY hh:mm ~ hh:mm]
Author : [Hyeil Jeong](@hyelie)

#### Venue
장소에 관해 작성

#### Members in Present
| Name         | Attendance        | Role |
| ------------ | ----------------- | ---- |
| Hyeil Jeong  | O or X            |      |
| Donghun Shin |                   |      |
| Minsu Sun    |                   |      |
| Hawoo Jung   |                   |      |
| Hyeonsik Ham |                   |      |
| Yonghwan Kim |                   |      |

## Agenda
- [see problems](https://csed332.postech.ac.kr/md_editor/md_editor/-/wikis/Miscellaneous/Problems%20of%20Original%20plugin)에 적힌 내용은 수식 렌더에 관한 내용인데, 우리가 수식을 다루지 않았기 때문에, 이 부분보다는 내부적으로 불안정하고 터지는 모습을 gif로 따야 할 것 같다.
- user scenario
  - 지금은 줄글만 보여주고 있는데, 동작 그 자체를 gif로 따서 보여주면 좋을 것 같다.
  - [레퍼](https://csed332.postech.ac.kr/team7-2019/team7_project)
  - 빠진 내용
    - new block은 있는데, delete block이 없다.
    - multi-block separate는 있는데, multi-block union은 없다.
- 지금 [readme](https://csed332.postech.ac.kr/md_editor/md_editor/-/tree/develop?ref_type=heads)
- user story
  - 이젠 각자 했던 것들 정리해야 합니다...
  - + documentation에 있는 user story 삭제할까요?
- test driven development
  - 어떤 내용을 추가해야 할까요?
- 프로젝트 구성도와, 어떤 모듈이 어떻게 동작하는지(전체적인 구조도)를 하나 만들면 좋을 것 같다. 우리가 사용하고 있는 대표적인 변수들(MarkdownEditorImpl, BlockManager, Block, MultilineBlock, SinglelineBlock, Keylistener가 어떠한 방식으로 동작하는지 문서 하나를 파면 좋을 것 같다.
- issue board에 있는 것들 다 closed로 옮겨야 합니다
- 최종에는 필요없는 import 없애야 하고, 사용하지 않는 함수 다 없애야 합니다. 패키지 구성도 조금 손봐야 할 것 같고, javadoc을 작성해야 합니다. 커버리지도 나와야 합니다.


## Meeting Notes
- 수정사항
  - 명칭 Easy Markdown Editor로 수정
- 표 수정 - 
- 하우 - user scenario
- 민수 - 테스트 커버리지
- 용환 - 디자인
- 혜일 - 코드 및 패키지 다듬기, 자바독
- 현식 - 클래스 구조도
- 혜일 - 기존 에디터 문제점
- TDD에 어떤 내용?
- 혜일 - feature에 줄긋기 넣고 이미지 삭제, 리드미와 wiki에서 wysiwyg 삭제

## Deliverables by next meeting
다음 미팅 때 논의해야 할 내용이나 다음 미팅 시간 등 작성