## 교육 진행
1. 앱 설명 및 아키텍쳐 설명
2. Re-training에 사용할 free image set
   * <https://www.stockfreeimages.com/6833470/Cup-and-cup-mat.html>
3. Inferring 속도 개선 방안
   * python 기반의 웹 서버 프로그램 작성
   * 클라우드 서버 메모리에 Inferring 프로그램을 상주시켜놓는 방법(?)
4. 이미지 훈련 요청시, 잘못된 사진을 전송할 경우 학습이 왜곡되는 현상을 막을 방안
5. 사용자의 수준을 고려하여 언어 변경
   * 아이들은 save, retry와 같은 버튼의 의미를 이해하기가 어렵다.

## 과제 및 다음 할 일
1. 목표 사용자(Target) 설정
1. Image recognition 결과에 한글 추가
1. Card book 카테고리 대표 이미지 단순화
1. Card book 학습 방법 변경
   - Activity depth 조절 및 UI 변경
   - 한글도 함께 학습할 수 있도록 추가
   - Time Stamp 추가
1. Collection 기능 용도 및 이름 변경
   - 현재 학습 진행상황을 검토할 수 있는 기능(Target : 보호자)
   - 언어 변경(영어 - 한글)
1. Inferring 속도 개선
   - 두번째 방법 사용
1. 꾸준한 Image training으로 인식 범위 넓히기