# jaehongpyo.github.io

표재홍 교수님 홈페이지입니다. 별도 빌드 과정 없이 HTML 파일을 그대로 올리면 동작합니다.

주소: https://jaehongpyo.github.io

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 첫 화면 (소개, 연락처, 최근 논문) |
| `research.html` | 연구 분야 소개 |
| `publications.html` | 논문 목록 |
| `cv.html` | 학력, 경력 |
| `people.html` | 연구실 구성원, 졸업생 |
| `links.html` | 학회, 저널, 연구자 링크 |
| `assets/style.css` | 전체 디자인 |
| `assets/img/profile.jpg` | 교수님 사진 (직접 넣어야 함) |
| `papers/` | 논문 PDF (직접 넣어야 함) |

## 직접 넣어야 하는 파일

### 사진

`assets/img/profile.jpg` 이름으로 넣습니다. 세로가 긴 사진(가로 4 : 세로 5 정도)이 잘 맞습니다.
사진이 없으면 그 자리에 "JHP" 글자가 대신 표시됩니다.

### 논문 PDF

`papers/` 폴더에 기존 서버(`~jhpyo/Mydata/Papers/`)의 파일을 **같은 파일 이름으로** 넣습니다.
논문 목록의 PDF 버튼이 아래 이름을 가리킵니다.

```
DSFM_UZAWA.pdf          Nanof_fluid.pdf        Algori_DSFM_Stokes.pdf
GU2_density.pdf         DSFM_heat.pdf          DSFM.pdf
classfication.pdf       Full_BDF2_GU_Bou.pdf   Full_BDF2_GU.pdf
Gau_UZ_stabilized.pdf   theta_GU.pdf           gauge_exp.pdf
Efincitent_DDSFM.pdf    optimal_gauge.pdf      DDSFM_Helmholtz.pdf
interface_Hokkaido.pdf  Singular_Inter.pdf     DENSITY.pdf
Boussinesq.pdf          Gau_Uza.pdf            Normal_J.pdf
Gauge_J.pdf             Uzawa_J.pdf            unimorph.pdf
thesis.pdf
```

올리지 않을 PDF가 있으면 `publications.html`에서 해당 논문의
`<a href="papers/파일이름.pdf">PDF</a>` 부분을 지우면 됩니다.

## GitHub에 올리는 방법

1. 저장소 화면에서 **Add file → Upload files**를 누릅니다.
2. 이 폴더 **안의 내용물**(`index.html`, `assets` 폴더 등)을 모두 끌어다 놓습니다.
   폴더 자체가 아니라 안의 내용물을 올려야 합니다.
3. 아래쪽 **Commit changes**를 누릅니다.
4. 1~2분 뒤 https://jaehongpyo.github.io 에서 확인합니다.

브라우저 업로드는 한 번에 100개 파일, 파일 하나당 25MB까지 됩니다.

## 내용 고치기

저장소에서 파일을 열고 연필 아이콘(Edit)을 눌러 고친 뒤 Commit changes를 누르면 바로 반영됩니다.

### 논문 추가

`publications.html`에서 해당 연도 묶음에 아래 형식으로 한 항목을 추가합니다.
새 연도라면 `<div class="year-row">` 묶음 하나를 통째로 복사해 맨 위에 붙이고,
`start="..."` 숫자를 전체 논문 수에 맞게 바꿉니다.

```html
<li id="짧은-영문-이름">
  <span class="pub-title">논문 제목</span>
  <span class="pub-with">with 공저자 이름</span>
  <span class="pub-venue"><i>저널 이름</i>, 권 (연도), 쪽</span>
  <span class="pub-links"><a href="https://doi.org/...">DOI</a><a href="papers/파일.pdf">PDF</a></span>
</li>
```

첫 화면의 "Recent publications"는 `index.html`에 따로 들어 있으므로, 최근 논문이 바뀌면 그쪽도 함께 고칩니다.

### 날짜

각 페이지 맨 아래 "Last updated December 2026"은 파일마다 직접 고칩니다.
