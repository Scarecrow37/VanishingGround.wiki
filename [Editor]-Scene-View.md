# Notion Page
[Scene View(Notion)](https://toothsome-diplodocus-209.notion.site/Scene-View-254ce05559d580468ddbf828ed08419e?source=copy_link)

## Scene View

![SceneView](https://github.com/user-attachments/assets/ddbba18f-7a63-450b-aa82-09ebff03894e)

## 주요 기능 및 사용법

### 카메라 조작 (Camera Control)

카메라 설정은 Scene Dock → Scene → Camera Setting을 통해 설정을 변경 할 수 있습니다.

![CameraControl](https://github.com/user-attachments/assets/4cf987b7-18be-4b97-ae72-62f75d710031)

- **카메라 이동 (Pan/Move):**
    - `마우스 오른쪽 버튼`을 누른 상태에서 `W`, `A`, `S`, `D` 키를 사용하여 카메라를 앞, 뒤, 좌, 우로 이동합니다.
    - `E` 키와 `Q` 키로 카메라를 위, 아래로 이동할 수 있습니다.
- **카메라 회전 (Rotation):**
    - **자유 이동(Free Camera):** `마우스 오른쪽 버튼`을 누른 상태로 마우스를 움직이면 카메라 시점이 자유롭게 회전합니다.
    - **중심점 기준 회전 (Orbit):** `Alt` 키와 `마우스 왼쪽 버튼`을 함께 누른 상태로 마우스를 움직이면, 현재 카메라의 중심점(Pivot)을 기준으로 공전하듯이 회전합니다.
- **카메라 이동 속도 조절 (Movement Speed):**
    - `마우스 오른쪽 버튼`을 누른 상태에서 `마우스 휠`을 스크롤하면 카메라의 이동 속도를 실시간으로 조절할 수 있습니다.
- **줌 (Zoom/Dolly):**
    - `마우스 휠`을 스크롤하여 카메라의 중심점(Pivot)으로부터 거리를 조절합니다. 이를 통해 줌 인/아웃 효과를 얻을 수 있습니다.
- **오브젝트 포커싱 (Focus):**
    - `Hierarchy` 창에서 오브젝트를 선택하고 `F` 키를 누르면, 해당 오브젝트의 위치로 카메라가 부드럽게 이동하며 포커싱합니다.
    - 이를 통해 넓은 씬에서도 원하는 오브젝트를 쉽게 찾고 중심으로 둘 수 있습니다.

### 기즈모 (Gizmo) 조작

`Hierarchy` 창에서 오브젝트를 선택하면 씬 뷰에 기즈모(Gizmo)가 나타나며, 이를 통해 오브젝트의 Transform(위치, 회전, 크기)을 시각적으로 조작할 수 있습니다.

![CameraControl 1](https://github.com/user-attachments/assets/450af1ef-67a7-4151-9069-8e4fd0d594e6)

- **조작 모드 변경:**
    - **이동 (Translate):** `W` 키
    - **회전 (Rotate):** `E` 키
    - **크기 (Scale):** `R` 키
    - **통합 (Universal):** `T` 키 (이동, 회전, 크기 조절을 한 번에 할 수 있는 기즈모)
- **좌표계 변경 (Coordinate System):**
    - `X` 키를 눌러 월드 좌표계(World Space)와 로컬 좌표계(Local Space)를 전환할 수 있습니다.
    - **월드 좌표계:** 씬의 글로벌 축을 기준으로 조작합니다.
    - **로컬 좌표계:** 오브젝트 자체의 축을 기준으로 조작합니다.
    

카메라, 라이트 컴포넌트도 아이콘을 통해 쉽게 선택 및 편집 가능하게 표시해줍니다.

![Gizmo](https://github.com/user-attachments/assets/8faaec5f-02b3-4b33-93e2-e5b65e6df073)

- 해당 기즈모들은 SceneDock → Scene→ Gizmo 메뉴에서 On/Off가 가능합니다.

### 오브젝트 선택 및 생성/복제 (Object Selection & Creation/Duplication)

![Duplication](https://github.com/user-attachments/assets/bc28a584-3d75-471c-be9b-d1ff44c14253)

- **오브젝트 선택 (Picking):**
    - 씬 뷰에서 `마우스 왼쪽 버튼`으로 오브젝트를 클릭하여 선택할 수 있습니다.
    - 선택된 오브젝트는 `Hierarchy` 창에서도 하이라이트되며, `Inspector` 창에 해당 오브젝트의 정보가 표시됩니다.
    - 아무것도 없는 공간을 클릭하거나 Esc를 누르면 선택이 해제됩니다.
- **오브젝트 복제 (Duplicate):**
    - 기즈모를 조작하는 중에 `Shift` 키를 누른 상태로 이동/회전/크기 조절을 시작하면, 조작 시작과 동시에 오브젝트가 복제되어 원본은 그대로 둔 채 새로운 오브젝트를 조작하게 됩니다.

### 스냅 (Snap) 기능

정밀한 오브젝트 배치를 위해 스냅 기능을 사용할 수 있습니다.

- **그리드 스냅 (Grid Snap):**
      
    ![GridSnap](https://github.com/user-attachments/assets/0a1808dd-067f-4b4d-b859-06d647cfd1f2)

    - 씬 뷰 좌측 상단의 `격자무늬 아이콘`을 우클릭하여 그리드 스냅을 활성화하고 스냅 단위를 설정할 수 있습니다.
    - 활성화되면 기즈모 조작 시 설정된 단위만큼 끊어서 움직입니다.
- **버텍스 스냅 (Vertex Snap):**
    
    ![Vertex_Snap](https://github.com/user-attachments/assets/bb947863-08bd-428f-b52c-26a60f20b7f9)

    - `격자무늬 아이콘` 우클릭 메뉴에서 버텍스 스냅을 활성화할 수 있습니다.
    - 활성화된 상태에서 오브젝트를 이동시키면, 근처에 있는 다른 오브젝트의 정점(Vertex)에 자동으로 달라붙습니다.
    - 이를 통해 오브젝트들을 절차적으로 정확하게 맞물리게 배치할 수 있습니다.

### 드래그 앤 드롭 (Drag & Drop)

- **Skybox 설정:**
    
    ![Skybox](https://github.com/user-attachments/assets/adef4f14-6cd6-4de6-88cf-b3c3e722cca9)

    - `.hdr` 확장자를 가진 파일을 `Asset` 창에서 씬 뷰로 드래그 앤 드롭하면, 해당 파일이 씬의 Skybox와 IBL(Image-Based Lighting)로 즉시 적용됩니다.
    - SceneDock → Scene → Sky box 탭에서 ENV, IBL 이미지를 각각 다르게 설정 할 수 있습니다.