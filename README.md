[https://uos-milab.github.io/](https://uos-milab.github.io/)

# MILab Website

서울시립대학교 Machine Intelligence Lab의 홈페이지입니다.

- 순수 HTML, CSS, JavaScript로 구성되어 별도 설치나 빌드가 필요 없습니다.
- Home, Members, Research, Publications, Gallery, Contact를 각각 독립된 페이지로 구성했습니다.
- 모든 경로가 상대 경로라 GitHub Pages에 그대로 동작합니다.

## 페이지 구성

- `index.html`: Home (`/`)
- `home.html`: Home으로 이동하는 별칭
- `members.html`: Members
- `research.html`: Research
- `publications.html`: Publications
- `gallery.html`: Gallery
- `contact.html`: Contact

## 로컬에서 확인

로컬에서 페이지와 메뉴 링크를 확인하려면 프로젝트 폴더에서 아래 명령을 실행하세요.

```bash
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000`을 엽니다.

## 콘텐츠 수정

- 구성원과 논문 데이터: `script.js` (구성원 추가 및 논문 추가 시, 해당 js 파일에 추가하시면 됩니다.)
- 페이지 문구와 연락처: 각 HTML 파일
- 색상과 레이아웃: `styles.css`
- 구성원 사진: `assets/images/members/`
- 논문 이미지: `assets/images/publications/`
- Home 대표 이미지: `assets/images/hero-machine-vision.webp`

## GitHub Pages

이 폴더의 파일을 저장소 최상위에 올리고 저장소의 Pages 설정에서 배포 소스를
선택합니다. 빌드 과정이 없는 정적 사이트이므로 루트의 `index.html`이 바로
서비스됩니다. 사이트맵은 `/sitemap.xml`에서 확인할 수 있습니다.

## 배포 전 확인할 항목

- `script.js`에 공개된 구성원 정보가 최신인지 확인
- 새 논문이나 구성원이 생기면 데이터와 사진을 함께 추가
- 실제 배포 주소가 정해지면 각 페이지의 메타데이터와 공유 이미지 경로 확인
- 커스텀 도메인 사용 시 해당 서비스의 DNS 안내에 따라 레코드 연결
