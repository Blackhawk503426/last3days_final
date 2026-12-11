# 마지막 3일 (The Last Three Days)

PDF 기획서를 바탕으로 만든 브라우저용 생존 시뮬레이션 MVP입니다.

## 실행
- `index.html` 파일을 브라우저에서 열면 바로 플레이할 수 있습니다.
- 별도 설치, 서버, 데이터베이스가 필요하지 않습니다.

## GitHub Pages 배포
1. GitHub에서 새 Public repository를 만듭니다. 예: `the-last-three-days`
2. 이 프로젝트의 `index.html`과 `README.md`를 저장소 최상위(root)에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 `Deploy from a branch`를 선택합니다.
5. Branch는 `main`, 폴더는 `/(root)`를 선택하고 Save를 누릅니다.
6. 잠시 후 `https://깃허브아이디.github.io/the-last-three-days/` 형태의 주소에서 게임을 플레이할 수 있습니다.

## 구현 내용
- 3일 생존, 하루 4회 행동
- 생존자 3명과 특성별 채집 보너스
- 식량·나무·돌 자원 관리
- 임시 거처·저장고·모닥불 건설
- 휴식과 체력/포만도 관리
- 폭우·야생동물·부상 이벤트
- 생존 인원 및 상태에 따른 결과 화면

## 참고
현재 버전은 기획서의 MVP 범위를 바탕으로 한 웹 프로토타입입니다. 그래픽은 외부 이미지 파일 없이 SVG와 CSS로 구성해 GitHub Pages에서 별도 에셋 경로 문제 없이 동작하도록 했습니다.
