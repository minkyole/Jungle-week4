<div align="center">

# 📦 Week 04 · OBJ 임포트 · TObjectIterator

**OBJ/MTL 파서와 UObject 순회**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 4주차 · 팀 프로젝트*

</div>

---

## 📖 소개

외부 모델을 불러오는 OBJ/MTL 파서와, 살아 있는 UObject를 타입별로 순회하는 `TObjectIterator`를 만들었습니다.

## 🙋 내가 맡은 부분

| | 기⁠능 | 내⁠용 |
|:---:|---|---|
| 📄 | **OBJ / MTL 파⁠서** | 그⁠룹 · 머⁠티⁠리⁠얼 정⁠렬, 오⁠목 다⁠각⁠형 처⁠리, 축 변⁠환 |
| 🔁 | **TObjectIterator** | 버⁠킷 구⁠조 GUObjectArray 순⁠회, 파⁠생 클⁠래⁠스 제⁠외 옵⁠션, ImGui 패⁠널⁠에 적⁠용 |
| 🖼️ | **기⁠타** | 로⁠딩 이⁠미⁠지, Color · Material · Mesh 직⁠렬⁠화 |

> 📂 **주요 파일:** `FObjDecoder.*`, `TObjectIterator.h`, `FUObjectArray.*`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[.obj 파일] --> B[v · vt · vn ·<br/>f 파싱]
    B --> C[오목 다각형<br/>삼각화]
    C --> D[그룹 ·<br/>머티리얼별<br/>정렬]
    E[.mtl 파일] --> F[머티리얼 파싱]
    D --> G[축 변환]
    F --> G
    G --> H[StaticMesh<br/>생성]
```

## 🚀 빌드 및 실행

`MyEngine.slnx`를 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀⁠원 | 내 커⁠밋 |
|---|:---:|
| Kimyoungkyun-jg, minkyole, taehun01, gusdldi300 | 18개 (merge 제⁠외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week4/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
