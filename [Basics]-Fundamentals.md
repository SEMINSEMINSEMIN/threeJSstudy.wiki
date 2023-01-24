[해당 브랜치](https://github.com/SEMINSEMINSEMIN/threeJSstudy/tree/Basics_Fundamentals)
# 1. Three.js 기본 구조
<img width="968" alt="스크린샷 2023-01-24 오후 8 11 22" src="https://user-images.githubusercontent.com/104843477/214277027-907d25f8-91c1-4f70-8770-692d72ad1ab4.png">

<img width="622" alt="스크린샷 2023-01-24 오후 8 18 08" src="https://user-images.githubusercontent.com/104843477/214278356-d373956f-d517-4283-a423-e477dd6fac12.png">

## 1.1. Renderer
- 카메라에 담긴 장면을 웹사이트에 구현
- it renders (draws) the portion of the 3D scene that is inside the frustum of the camera as a 2D image to a canvas.
- [📎 frustrum이란?](https://blog.naver.com/ascd1212/222752708401)

## 1.2. Scene
- [scenegraph](https://threejs.org/manual/#en/scenegraph)의 최상위 노드
    - hierarchical parent/child tree like structure
    - Children are positioned and oriented relative to their parent.
    - 예를 들어 자동차가 움직이면, 자동차의 자식인 바퀴도 자동차를 따라 같이 움직임
- 여러 개의 3D 오브젝트와 빛들이 모인 장면, 배경색 및 안개 등의 요소 포함

## 1.3. Camera
- 장면을 화면에 담기 위한 카메라
- 카메라로 특정 위치를 비춰서 거기 안에 담긴 부분만 render에 데이터를 넘김
- 시야각, 종횡비, 카메라 시작 끝 지점, 카메라 위치 등 설정
- 카메라는 scenegraph 안에 꼭 있어야 하는 건 아님.
- 만약 카메라가 부모 노드 하에 있으면, 다른 오브젝트들과 마찬가지로 부모가 움직이면 따라 움직인다

## 1.4. Mesh
- 특정 Geometry를 특정 Material과 함께 그리는 것

## 1.5. Geometry
- sphere(구), cube 등과 같은 geometry(기하학)에서 vertex(꼭짓점) data를 나타냄

## 1.6. Material
- geometry를 그릴 때 사용하는 "surface" properties
- 색깔, 얼마나 빛나는지 등

## 1.7. Texture
- 불러온 이미지 파일, 캔버스로부터 생성된 이미지, 다른 scene으로부터 렌더링된 이미지

## 1.8. Light

# 2. [WebGLRenderer](https://threejs.org/docs/#api/en/renderers/WebGLRenderer)
- WebGLRenderer는 3D를 캔버스에 렌더링하기 위해 WebGL을 사용한다.

# 3. [PerspectiveCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera)
<img width="533" alt="스크린샷 2023-01-24 오후 10 26 04" src="https://user-images.githubusercontent.com/104843477/214306561-d78416b7-276f-4ad3-acf6-008f7814c2bf.png">

```js
new THREE.PerspectiveCamera(fov, aspect, near, far)
```
- fov(field of view): 수직 방향에서의 각도(degress)
- near보다 가깝거나 far보다 먼 것은 렌더링되지 않는다
- near and far planes의 높이는 fov에 의해 결정된다.
- near and far planes의 너비는 fov와 aspect에 의해 결정된다.
- 이 네 개의 세팅은 "frustum"을 정의한다.

# 4. [BoxGeometry](https://threejs.org/docs/#api/en/geometries/BoxGeometry)

# 5. [MeshBasicMaterial](https://threejs.org/docs/?q=meshbasi#api/en/materials/MeshBasicMaterial)
- not affected by lights

# 6. [requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)
- 애니메이션을 브라우저에서 돌리고 싶을 때 사용
- 콜백 함수를 전달 → 브라우저는 페이지를 리렌더하기 전마다 콜백 함수를 실행
- 대부분의 브라우저에서 background tabs 및 hidden iframe에서 requestAnimationFrame() 호출이 중지됨 → 성능 향상 및 배터리 개선

# 7. [DirectionalLight](https://threejs.org/docs/index.html?q=direc#api/en/lights/DirectionalLight)
- position과 target이 있음
- 둘 다 기본 값이 0, 0, 0

# 8. [MeshPhongMaterial](https://threejs.org/docs/?q=meshphon#api/en/materials/MeshPhongMaterial)
- MeshBasicMaterial과 달리 빛에 영향을 받음

# 출처
- https://threejs.org/manual/#en/fundamentals
- https://www.youtube.com/watch?v=ZvumCDpleyI&list=PLkbzizJk4Ae9hHI_YUD3fRv8xLfS3jGEW&index=3