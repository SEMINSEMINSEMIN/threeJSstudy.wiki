# Three.js 기본 구조
<img width="968" alt="스크린샷 2023-01-24 오후 8 11 22" src="https://user-images.githubusercontent.com/104843477/214277027-907d25f8-91c1-4f70-8770-692d72ad1ab4.png">

<img width="622" alt="스크린샷 2023-01-24 오후 8 18 08" src="https://user-images.githubusercontent.com/104843477/214278356-d373956f-d517-4283-a423-e477dd6fac12.png">

## Renderer
- 카메라에 담긴 장면을 웹사이트에 구현해주는 렌더러

## Scene
- 최상위 노드
- 여러 개의 3D 오브젝트와 빛들이 모인 장면, 배경색 및 안개 등의 요소 포함

## Camera
- 장면을 화면에 담기 위한 카메라
- 카메라로 특정 위치를 비춰서 거기 안에 담긴 부분만 render에 데이터를 넘김
- 시야각, 종횡비, 카메라 시작 끝 지점, 카메라 위치 등 설정

# Window.requestAnimationFrame()
- [📎 mdn 링크](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)
- 애니메이션을 실행하고 싶을 때, 브라우저에게 다음 repaint전에 애니메이션을 업데이트하기 위해 특정 함수를 실행하도록 명령
- 콜백 함수를 아규먼트로 가

# 출처
- https://threejs.org/manual/#en/fundamentals
- https://www.youtube.com/watch?v=ZvumCDpleyI&list=PLkbzizJk4Ae9hHI_YUD3fRv8xLfS3jGEW&index=3